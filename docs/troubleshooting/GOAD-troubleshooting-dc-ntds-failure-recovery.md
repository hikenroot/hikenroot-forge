# GOAD Troubleshooting — Domain Controller NTDS Failure & Recovery

**Author:** hik3nR00t
**Date:** December 18, 2026
**Lab:** GOAD v3 — HikenRoot Forge
**Severity:** Critical — Child domain `north.sevenkingdoms.local` without any available domain controller

---

## Problem

DC02 (WINTERFELL, 192.168.10.11), the only domain controller of the child
domain `north.sevenkingdoms.local`, was unreachable. From DC01, on the same
subnet:

```
Test-NetConnection 192.168.10.11 -Port 5985
WARNING: Ping to 192.168.10.11 failed with status: DestinationHostUnreachable
```

Same subnet, so no router is involved: the host did not even answer ARP.
Proxmox reported the VM as `running`, and a reboot from the web UI failed:

```
QEMU Guest Agent is not running - VM 107 qmp command 'guest-ping' failed - got timeout
TASK ERROR: VM quit/powerdown failed - got timeout
```

The noVNC console showed the actual state: a boot loop on a blue screen.

![](assets/dc02-bsod-c00002e2.png)

---

## Root Cause Analysis

### Issue 1 — NTDS fails to initialize (`0xc00002e2`)

`0xc00002e2` is `STATUS_DS_INIT_FAILURE`: Active Directory Domain Services
cannot start. On a domain controller, LSASS cannot run without it, so Windows
crashes and reboots in a loop.

Documented causes: a damaged `ntds.dit` database or ESE transaction logs, a
full volume, or wrong permissions on the NTDS folder. The most likely trigger
is a **power outage in November 2026**: the ESE database was interrupted
during a write.

> **Not proven:** the database was not inspected (`esentutl /mh` in DSRM).
> Corruption remains the most likely cause, but it is an inference.

### Issue 2 — Nightly backups contained the corrupted state

The daily PBS job runs in `snapshot` mode. Without a running guest agent,
the file system cannot be frozen, so each backup is only crash-consistent.
Every nightly backup taken after the failure copied the broken disk.

Restores were tested on a **temporary VMID (907)**, never over VM 107:

| Backup | Result |
|--------|--------|
| 2026-12-06 | ❌ `0xc00002e2` |
| 2026-11-29 | ❌ `0xc00002e2` |
| **2025-12-03 (Golden, protected)** | ✅ Boots normally |

### Issue 3 — The restored DC was one year behind the forest

The Golden backup booted, but the forest rejected it:

```
repadmin /replsummary
 KINGSLANDING   >60 days    4 / 4   (5) Access is denied.
```

Two secrets rotate automatically every 30 days by default. The Golden only
knew their 2025 values:

| Secret | Held by | Symptom |
|--------|---------|---------|
| Parent-child trust password (`north` ↔ `sevenkingdoms`) | Trusted Domain Objects on DC01 and DC02 | Replication `Access is denied`, `nltest /sc_query` → `ERROR_ACCESS_DENIED` |
| Machine account password of SRV02 (CASTELBLACK) | SRV02 and DC02 | WinRM `Access is denied`, `Test-ComputerSecureChannel` → `False` |

![](assets/dc02-nltest-trust-access-denied.png)

The base is older than the 180-day tombstone lifetime, but no event 2042 was
logged, so replication was not blocked on that ground.

---

## Resolution

### Step 1 — Freeze the failed VM

```bash
qm stop 107
```

This stops repeated writes to the disk at every boot cycle. VM 107 is kept
intact until a working restore is validated.

### Step 2 — Restore the Golden on a temporary VMID

```bash
qmrestore PBS:backup/vm/107/2025-12-03T16:01:22Z 907 --storage local
qm start 907
```

The Golden contains the original deployment passwords. Passwords changed
after deployment do not exist in this database.

### Step 3 — Reset the parent-child trust on both sides

```powershell
# On DC01 (KINGSLANDING)
netdom trust sevenkingdoms.local /domain:north.sevenkingdoms.local /resetOneSide /passwordT:<secret> /userO:administrator /passwordO:*

# On DC02 (WINTERFELL)
netdom trust north.sevenkingdoms.local /domain:sevenkingdoms.local /resetOneSide /passwordT:<secret> /userO:administrator /passwordO:*
```

Replication still failed after the reset. The secure channel and the Kerberos
tickets of the `SYSTEM` account (logon session `0x3e7`) were still cached:

```powershell
# On DC02
nltest /sc_reset:sevenkingdoms.local
klist purge -li 0x3e7

# On DC01
klist purge -li 0x3e7
```

```
Trusted DC Name \\kingslanding.sevenkingdoms.local
Trusted DC Connection Status Status = 0 0x0 NERR_Success
```

![](assets/dc02-nltest-sc-reset-success.png)

### Step 4 — Force replication

`repadmin /replsummary` only reports past attempts. A pull synchronization
was forced from DC02:

```powershell
repadmin /syncall /Ade
```

The output listed the sites `Paris-HQ` and `North-Office`, created after the
Golden. The Golden only knew `Default-First-Site-Name`, which confirms that
the current configuration partition replicated to DC02.

### Step 5 — Move back to VMID 107

```powershell
Stop-Computer -Force      # clean shutdown from Windows, never a hard stop on a DC
```
```bash
vzdump 907 --storage PBS --mode stop
qmrestore PBS:backup/vm/907/2026-12-18T19:35:08Z 107 --storage local --force
qm set 107 --name DC02 --onboot 1
qm destroy 907
```

Two errors appeared right after boot. They must not be confused:

| Error | Cause | Fix |
|-------|-------|-----|
| **8453** — Replication access was denied | `/syncall /AdeP`: the uppercase `P` **pushes** from DC02. `north\administrator` has no replication rights on the forest-wide schema and configuration partitions. | Pull instead: `/syncall /Ade` |
| **1908** — Could not find the domain controller for this domain | Replication attempted before DNS and Netlogon were ready | Transient, cleared after full startup |

```powershell
nltest /dsgetdc:sevenkingdoms.local     # DC: \\kingslanding.sevenkingdoms.local
repadmin /syncall /Ade
repadmin /replsummary
```

![](assets/dc02-replsummary-ok.png)

### Step 6 — Repair the member server secure channel

SRV02 still refused domain logons. Test from a **local** account:

```powershell
Test-ComputerSecureChannel -Verbose
```
```
False
VERBOSE: The secure channel between the local computer and the domain north.sevenkingdoms.local is broken.
```

![](assets/srv02-secure-channel-false.png)

```powershell
Test-ComputerSecureChannel -Repair -Credential north\administrator    # → True
```

### Step 7 — License

Restoring the Golden also restored the 2025 installation date: DC02 was at
**0 days** of evaluation license. The rearm automation detected it and rearmed
it (see [License Automation False Negative](GOAD-troubleshooting-license-automation-false-negative.md)).

---

## Verification

```
repadmin /replsummary
Source DSA      largest delta   fails/total
 KINGSLANDING   :48s             0 / 4
 WINTERFELL     02m:15s          0 / 4
```

License automation, after recovery:

```
KINGSLANDING - 61 days remaining
WINTERFELL   - 180 days remaining
MEEREEN      - 61 days remaining
CASTELBLACK  - 61 days remaining
BRAAVOS      - 61 days remaining
```

---

## Final State

| VM | Role | Replication | Trust / Secure channel | License |
|----|------|-------------|------------------------|---------|
| DC01 (Forest Root) | Domain Controller | ✅ 0 / 4 | ✅ | ✅ 61 days |
| DC02 (Child Domain) | Domain Controller | ✅ 0 / 4 — restored | ✅ Trust reset | ✅ 180 days — rearmed |
| DC03 (External Forest) | Domain Controller | — | ✅ | ✅ 61 days |
| SRV02 (Member Server) | MSSQL + IIS | — | ✅ Repaired | ✅ 61 days |
| SRV03 (Member Server) | MSSQL + CA | — | ✅ | ✅ 61 days |

---

## Lessons Learned

1. **`qm status: running` does not mean Windows is running** — only the console shows the guest state
2. **Guest agent enabled but not installed** breaks Shutdown/Reboot from Proxmox and prevents consistent hot backups — install it or disable the option
3. **Restore next to, never over** — test each backup on a temporary VMID while the failed VM stays untouched
4. **Nightly backups of a corrupted system are not backups** — only the protected Golden allowed recovery
5. **A restored DC brings back stale secrets** — trust passwords and member machine accounts must be resynchronized one by one
6. **Clear the caches before concluding a reset failed** — `nltest /sc_reset` and `klist purge -li 0x3e7`
7. **`/syncall` with uppercase `P` pushes, without it pulls** — pushing in the wrong direction produces an unrelated 8453
8. **A single DC per domain is a single point of failure** — in production, a second DC would replicate the domain back instead of restoring an image
9. **UPS with graceful shutdown (NUT)** — the root trigger was a power outage

---

## Production Relevance

| Production situation | Same mechanism |
|----------------------|----------------|
| Hypervisor without UPS, or UPS without VM shutdown | Corruption of transactional databases (AD, SQL Server, Exchange) |
| DC restored from a VM snapshot or image | Stale trust and machine account secrets, USN rollback risk without VM-GenerationID support |
| Short backup retention without restore tests | Every available restore point contains the failure |
| Domain or site with one DC | Total loss of authentication for that domain |

Standard production procedure with a healthy second DC: do not restore the
failed DC. Run a metadata cleanup (`ntdsutil`), then promote a new DC that
replicates from its partner. Image restore was used here only because DC02
was the only DC of its domain.

---

## Detection

| Source | Event ID | Meaning |
|--------|----------|---------|
| System — NETLOGON | 5719 | No domain controller available for a secure session |
| System — NETLOGON | 3210 | Computer failed to authenticate with a DC (secure channel) |
| Directory Service | 2042 | Replication interval exceeds tombstone lifetime |
| Directory Service | 2095 | USN rollback detected |

---

## MITRE ATT&CK Relevance

This recovery uses the same mechanisms that attackers target:

| Technique | ID | Relevance |
|-----------|-----|-----------|
| OS Credential Dumping: DCSync | T1003.006 | Error 8453 is the replication right that DCSync abuses (`Replicating Directory Changes`) |
| Domain Policy Modification: Domain Trust Modification | T1484.002 | `netdom /resetOneSide` modifies the trust secret |
| Valid Accounts: Domain | T1078.002 | Recovery depended on the original deployment credentials |
| Inhibit System Recovery | T1490 | Same outcome as an attack on backups: no clean restore point |

---

*hik3nR00t — HikenRoot Forge — GOAD Troubleshooting*
