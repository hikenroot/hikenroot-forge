# GOAD Troubleshooting — Faux négatif de l'automatisation des licences

**Auteur :** hik3nR00t
**Date :** 18 décembre 2026
**Lab :** GOAD v3 — HikenRoot Forge
**Sévérité :** Élevée — 4 VMs sur 5 non supervisées pendant 4 mois, aucun réarmement n'aurait jamais été déclenché

**Suite de :** [License & Trust Recovery](GOAD-troubleshooting-licence-trust-recovery.fr.md) (août 2026)

---

## Problème

Après l'incident d'août, une tâche planifiée hebdomadaire a été déployée sur
DC01. Le script `GOAD-License-AutoRearm.ps1` vérifie la licence d'évaluation
des 5 VMs GOAD et les réarme sous un seuil. Le 21 août, une exécution manuelle
a indiqué **5/5 « Fully licensed »**, et l'automatisation a été considérée
comme opérationnelle.

Le 18 décembre, `slmgr /dlv` sur DC01 a montré une contradiction :

```
Name: Windows(R), ServerDatacenterEval edition
Timebased activation expiration: 87676 minute(s) (61 day(s))
```

Une édition Eval avec 61 jours restants ne peut pas être « Fully licensed ».
L'outil se trompait, et `slmgr` fait référence.

---

## Analyse de la cause racine

Il y avait deux défauts indépendants, et chacun suffisait à rendre
l'automatisation inopérante.

### Problème 1 — Portée DPAPI : identifiants illisibles pour la tâche planifiée

Journal hebdomadaire depuis le 23 août :

```
[OK]    KINGSLANDING - Fully licensed, no action needed
[ERROR] WINTERFELL - Failed to load credential: ... "password" is null.
[ERROR] WINTERFELL - No credential available, cannot query remotely
```

![](assets/autorearm-log-password-null.png)

Seule la VM locale était vérifiée. Les 4 VMs distantes échouaient au
chargement de l'identifiant.

- **Hypothèse « chemin relatif » : écartée.** Le chemin est construit avec
  `Join-Path $CredDir`, et un fichier absent journaliserait `Cred file missing`.
- **Hypothèse « portée DPAPI » : confirmée.** Les fichiers d'identifiants ont
  été créés avec `ConvertFrom-SecureString` **sans clé**. Ce mode utilise
  DPAPI, lié au profil de l'utilisateur qui a chiffré le fichier
  (`administrator`). Or la tâche tournait en `SYSTEM`.

Test : déchiffrement depuis une tâche `SYSTEM` jetable, qui journalise sa
propre identité.

```powershell
$r = try {
  Get-Content "C:\GOAD-Maintenance\north-cred.txt" |
    ConvertTo-SecureString -ErrorAction Stop | Out-Null
  "OK"
} catch { "ECHEC - $($_.Exception.Message)" }
"$r | user: $(whoami)" | Out-File "C:\GOAD-Maintenance\test-dpapi.out"
```

```
ECHEC - The system cannot find the path specified. | user: nt authority\system
```

![](assets/autorearm-dpapi-system-failure.png)

Le message est trompeur. Ce n'est pas le fichier qui manque, mais la **clé
maîtresse DPAPI** de l'utilisateur, absente du profil `SYSTEM`.
`ConvertTo-SecureString` renvoie `$null`, et le constructeur `PSCredential`
lève une exception.

> Une redirection `>` dans l'argument d'une action de tâche planifiée n'est
> pas interprétée. Le script de test doit écrire lui-même son résultat.

### Problème 2 — L'expression régulière ne trouvait jamais les jours restants

```powershell
if ($text -match "Notification")                  { return 0 }
if ($text -match "Time remaining:\s*(\d+)\s*day") { return [int]$Matches[1] }
if ($text -match "Licensed")                      { return 999 }   # 999 = sous licence
```

Sortie réelle de `slmgr /dli` sur une édition d'évaluation :

```
License Status: Licensed
Timebased activation expiration: 87649 minute(s) (61 day(s))
```

![](assets/autorearm-slmgr-dli-timebased.png)

`Time remaining:` n'existe pas dans cette sortie. Le test suivant porte sur
`Licensed`, ce qui est vrai pour une évaluation active : la fonction renvoie
`999` et le script ne réarme jamais. Ce défaut existait dès le premier jour :
le « 5/5 Fully licensed » d'août était un **faux positif**.

---

## Résolution

### Étape 1 — Exécuter la tâche sous le compte qui a chiffré les identifiants

```powershell
$c = Get-Credential "$env:USERDOMAIN\administrator"
Set-ScheduledTask -TaskName GOAD-License-AutoRearm `
  -User $c.UserName -Password $c.GetNetworkCredential().Password
```

Si le mot de passe de ce compte change, il faut le mettre à jour dans la tâche.

### Étape 2 — Corriger l'expression régulière (ligne 52)

```powershell
if ($text -match "Timebased activation expiration:\s*\d+\s*minute\(s\)\s*\((\d+)\s*day") { return [int]$Matches[1] }
```

### Étape 3 — Abaisser le seuil de 30 à 15 jours

Un réarmement **remet** le compteur à 180 jours, il n'en ajoute pas 180. Chaque
jour restant au moment du réarmement est perdu. La tâche étant hebdomadaire,
un seuil de 15 jours tolère encore un passage manqué.

| Seuil | Un passage hebdomadaire manqué | Jours perdus par réarmement |
|-------|--------------------------------|-----------------------------|
| 30 jours | sans risque | jusqu'à 30 |
| **15 jours** | **sans risque (1 à 7 jours restants au passage suivant)** | **jusqu'à 15** |
| 10 jours | risque d'expiration | jusqu'à 10 |

---

## Vérification

![](assets/autorearm-5-of-5.png)

```
KINGSLANDING - 61 days remaining
WINTERFELL   - 180 days remaining
MEEREEN      - 61 days remaining
CASTELBLACK  - 61 days remaining
BRAAVOS      - 61 days remaining
VMs rearmed: 0 / 5
```

WINTERFELL et CASTELBLACK ne sont redevenues joignables qu'après la
[défaillance NTDS du DC et sa reprise](GOAD-troubleshooting-dc-ntds-failure-recovery.fr.md).
WINTERFELL a alors été détectée à 0 jour et réarmée automatiquement.

---

## État final

| VM | Supervisée | Jours restants | Prochain réarmement automatique |
|----|------------|----------------|---------------------------------|
| DC01 (racine de forêt) | ✅ | 61 | 7 février 2027 |
| DC02 (domaine enfant) | ✅ | 180 | Juin 2027 |
| DC03 (forêt externe) | ✅ | 61 | 7 février 2027 |
| SRV02 (serveur membre) | ✅ | 61 | 7 février 2027 |
| SRV03 (serveur membre) | ✅ | 61 | 7 février 2027 |

---

## Enseignements

1. **Un outil de supervision qui ne signale jamais rien est suspect** : il faut le confronter à la source de référence (`slmgr`), pas à son propre journal
2. **Une donnée manquante doit déclencher une alerte** : un échec d'analyse renvoyait une valeur « saine » (`999`)
3. **`ConvertFrom-SecureString` sans clé = DPAPI = un utilisateur, une machine** : un secret chiffré par un administrateur est illisible pour `SYSTEM`
4. **Ne jamais écrire une expression régulière sans avoir la vraie sortie de la commande sous les yeux**
5. **Tester une tâche planifiée dans son propre contexte**, en lui faisant journaliser `whoami`
6. **Préférer les données structurées** : `SoftwareLicensingProduct` (`GracePeriodRemaining` en minutes, `Description` contenant `TIMEBASED_EVAL`) évite l'analyse de texte et la dépendance à la langue

```powershell
Get-CimInstance SoftwareLicensingProduct -Filter `
  "ApplicationID='55c92734-d682-4d71-983e-d6ec3f16059f' AND PartialProductKey IS NOT NULL" |
  Select-Object Name, LicenseStatus, @{n='Jours';e={[math]::Round($_.GracePeriodRemaining/1440)}}
```

---

## Pertinence MITRE ATT&CK

| Technique | ID | Pertinence |
|-----------|-----|------------|
| Unsecured Credentials: Credentials In Files | T1552.001 | Identifiants administrateur stockés sur disque, protégés uniquement par DPAPI |
| Credentials from Password Stores | T1555 | Les secrets protégés par DPAPI sont une cible classique en post-exploitation |
| Scheduled Task/Job: Scheduled Task | T1053.005 | Le contexte d'exécution (`SYSTEM` ou utilisateur) détermine les secrets accessibles |

---

*hik3nR00t — HikenRoot Forge — GOAD Troubleshooting*
