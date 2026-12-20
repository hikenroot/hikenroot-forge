# GOAD Troubleshooting — License Automation False Negative

**Author:** hik3nR00t
**Date:** December 18, 2026
**Lab:** GOAD v3 — HikenRoot Forge
**Severity:** High — 4 of 5 VMs not monitored for 4 months, no rearm would ever have been triggered

**Follow-up to:** [License & Trust Recovery](GOAD-troubleshooting-license-trust-recovery.md) (August 2026)

---

## Problem

After the August incident, a weekly scheduled task was deployed on DC01 to
check the evaluation license of all 5 GOAD VMs and rearm them below a
threshold (`GOAD-License-AutoRearm.ps1`). On August 21, a manual run reported
**5/5 "Fully licensed"**, and the automation was considered operational.

On December 18, `slmgr /dlv` on DC01 showed a contradiction:

```
Name: Windows(R), ServerDatacenterEval edition
Timebased activation expiration: 87676 minute(s) (61 day(s))
```

An Eval edition with 61 days left cannot be "Fully licensed". The tool was
wrong, and `slmgr` is the reference.

---

## Root Cause Analysis

Two independent defects. Each one was enough to disable the automation.

### Issue 1 — DPAPI scope: credentials unreadable by the scheduled task

Weekly log since August 23:

```
[OK]    KINGSLANDING - Fully licensed, no action needed
[ERROR] WINTERFELL - Failed to load credential: ... "password" is null.
[ERROR] WINTERFELL - No credential available, cannot query remotely
```

![](assets/autorearm-log-password-null.png)

Only the local VM was checked. The 4 remote VMs failed at credential loading.

- **Hypothesis "relative path": rejected.** The path is built with
  `Join-Path $CredDir`, and a missing file would log `Cred file missing`.
- **Hypothesis "DPAPI scope": confirmed.** The credential files were created
  with `ConvertFrom-SecureString` **without a key**. This uses DPAPI, which is
  bound to the profile of the user who encrypted the file (`administrator`).
  The task ran as `SYSTEM`.

Test: decryption from a throwaway `SYSTEM` task that logs its own identity.

```powershell
$r = try {
  Get-Content "C:\GOAD-Maintenance\north-cred.txt" |
    ConvertTo-SecureString -ErrorAction Stop | Out-Null
  "OK"
} catch { "FAIL - $($_.Exception.Message)" }
"$r | user: $(whoami)" | Out-File "C:\GOAD-Maintenance\test-dpapi.out"
```

```
FAIL - The system cannot find the path specified. | user: nt authority\system
```

![](assets/autorearm-dpapi-system-failure.png)

The message is misleading. The missing item is not the file but the user's
**DPAPI master key**, which does not exist in the `SYSTEM` profile.
`ConvertTo-SecureString` returns `$null`, and the `PSCredential` constructor
throws.

> A `>` redirection inside a scheduled task action argument is not
> interpreted. The test script must write its own output.

### Issue 2 — The regex never matched the remaining days

```powershell
if ($text -match "Notification")                  { return 0 }
if ($text -match "Time remaining:\s*(\d+)\s*day") { return [int]$Matches[1] }
if ($text -match "Licensed")                      { return 999 }   # 999 = fully licensed
```

Actual `slmgr /dli` output on an evaluation edition:

```
License Status: Licensed
Timebased activation expiration: 87649 minute(s) (61 day(s))
```

![](assets/autorearm-slmgr-dli-timebased.png)

`Time remaining:` does not exist in this output, so the check falls through to
`Licensed`, which is true for an active evaluation. The function returns `999`
and the script never rearms. This defect was there from day one: the August
"5/5 Fully licensed" was a **false positive**.

---

## Resolution

### Step 1 — Run the task under the account that encrypted the credentials

```powershell
$c = Get-Credential "$env:USERDOMAIN\administrator"
Set-ScheduledTask -TaskName GOAD-License-AutoRearm `
  -User $c.UserName -Password $c.GetNetworkCredential().Password
```

If this account's password changes, it must be updated in the task.

### Step 2 — Fix the regex (line 52)

```powershell
if ($text -match "Timebased activation expiration:\s*\d+\s*minute\(s\)\s*\((\d+)\s*day") { return [int]$Matches[1] }
```

### Step 3 — Lower the threshold from 30 to 15 days

A rearm **resets** the timer to 180 days, it does not add 180. Every day left
at rearm time is lost. The task runs weekly, so 15 days still tolerates one
missed run.

| Threshold | One missed weekly run | Days lost per rearm |
|-----------|-----------------------|---------------------|
| 30 days | safe | up to 30 |
| **15 days** | **safe (1 to 7 days left at next run)** | **up to 15** |
| 10 days | expiration risk | up to 10 |

---

## Verification

![](assets/autorearm-5-of-5.png)

```
KINGSLANDING - 61 days remaining
WINTERFELL   - 180 days remaining
MEEREEN      - 61 days remaining
CASTELBLACK  - 61 days remaining
BRAAVOS      - 61 days remaining
VMs rearmed: 0 / 5
```

WINTERFELL and CASTELBLACK only became reachable after the
[DC NTDS Failure & Recovery](GOAD-troubleshooting-dc-ntds-failure-recovery.md).
WINTERFELL was then detected at 0 days and rearmed automatically.

---

## Final State

| VM | Monitored | Days remaining | Next automatic rearm |
|----|-----------|----------------|----------------------|
| DC01 (Forest Root) | ✅ | 61 | Feb 7, 2027 |
| DC02 (Child Domain) | ✅ | 180 | June 2027 |
| DC03 (External Forest) | ✅ | 61 | Feb 7, 2027 |
| SRV02 (Member Server) | ✅ | 61 | Feb 7, 2027 |
| SRV03 (Member Server) | ✅ | 61 | Feb 7, 2027 |

---

## Lessons Learned

1. **A monitoring tool that never reports a problem is suspect** — validate it against the reference source (`slmgr`), not against its own log
2. **Missing data must raise an alert** — a parsing failure returned a "healthy" value (`999`)
3. **`ConvertFrom-SecureString` without a key = DPAPI = one user, one machine** — a secret encrypted by an administrator is unreadable by `SYSTEM`
4. **Never write a regex without the real command output in front of you**
5. **Test a scheduled task in its own context** — and make it log `whoami`
6. **Prefer structured data** — `SoftwareLicensingProduct` (`GracePeriodRemaining` in minutes, `Description` containing `TIMEBASED_EVAL`) avoids text and language dependent parsing

```powershell
Get-CimInstance SoftwareLicensingProduct -Filter `
  "ApplicationID='55c92734-d682-4d71-983e-d6ec3f16059f' AND PartialProductKey IS NOT NULL" |
  Select-Object Name, LicenseStatus, @{n='Days';e={[math]::Round($_.GracePeriodRemaining/1440)}}
```

---

## MITRE ATT&CK Relevance

| Technique | ID | Relevance |
|-----------|-----|-----------|
| Unsecured Credentials: Credentials In Files | T1552.001 | Admin credentials stored on disk, protected only by DPAPI |
| Credentials from Password Stores | T1555 | DPAPI-protected secrets are a standard post-exploitation target |
| Scheduled Task/Job: Scheduled Task | T1053.005 | Execution context (`SYSTEM` vs user) defines which secrets are reachable |

---

*hik3nR00t — HikenRoot Forge — GOAD Troubleshooting*
