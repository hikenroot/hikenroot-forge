# GOAD Troubleshooting — Défaillance NTDS d'un contrôleur de domaine & reprise

**Auteur :** hik3nR00t
**Date :** 18 décembre 2026
**Lab :** GOAD v3 — HikenRoot Forge
**Sévérité :** Critique — domaine enfant `north.sevenkingdoms.local` sans aucun contrôleur disponible

---

## Problème

DC02 (WINTERFELL, 192.168.10.11) était injoignable. C'est le seul contrôleur de
domaine du domaine enfant `north.sevenkingdoms.local`. Le test a été lancé
depuis DC01, sur le même sous-réseau :

```
Test-NetConnection 192.168.10.11 -Port 5985
WARNING: Ping to 192.168.10.11 failed with status: DestinationHostUnreachable
```

Sur un même sous-réseau, aucun routeur n'intervient : la machine ne répondait
même pas en ARP. Proxmox affichait la VM en `running`, et un redémarrage depuis
l'interface web a échoué :

```
QEMU Guest Agent is not running - VM 107 qmp command 'guest-ping' failed - got timeout
TASK ERROR: VM quit/powerdown failed - got timeout
```

La console noVNC montrait l'état réel : une boucle de démarrage sur écran bleu.

![](assets/dc02-bsod-c00002e2.png)

---

## Analyse de la cause racine

### Problème 1 — NTDS ne s'initialise pas (`0xc00002e2`)

`0xc00002e2` correspond à `STATUS_DS_INIT_FAILURE` : les services de domaine
Active Directory ne démarrent pas. Sur un contrôleur de domaine, LSASS ne peut
pas fonctionner sans eux. Windows plante et redémarre en boucle.

Causes documentées : base `ntds.dit` ou journaux de transactions ESE
endommagés, volume plein, ou permissions incorrectes sur le dossier NTDS. Le
déclencheur le plus probable est une **coupure de courant en novembre 2026**,
qui a interrompu la base ESE pendant une écriture.

> **Non démontré :** la base n'a pas été examinée (`esentutl /mh` en mode
> DSRM). La corruption reste la cause la plus probable, mais c'est une
> déduction.

### Problème 2 — Les sauvegardes nocturnes contenaient l'état corrompu

La tâche PBS quotidienne fonctionne en mode `snapshot`. Sans agent invité
actif, le système de fichiers ne peut pas être gelé : chaque sauvegarde est
seulement cohérente comme après une coupure. Toutes les sauvegardes
nocturnes prises après la panne ont copié le disque cassé.

Les restaurations ont été testées sur un **VMID temporaire (907)**, jamais
par-dessus la VM 107 :

| Sauvegarde | Résultat |
|------------|----------|
| 2026-12-06 | ❌ `0xc00002e2` |
| 2026-11-29 | ❌ `0xc00002e2` |
| **2025-12-03 (Golden, protégée)** | ✅ Démarrage normal |

### Problème 3 — Le DC restauré avait un an de retard sur la forêt

La Golden a démarré, mais la forêt l'a rejetée :

```
repadmin /replsummary
 KINGSLANDING   >60 days    4 / 4   (5) Access is denied.
```

Deux secrets sont renouvelés automatiquement tous les 30 jours par défaut. La
Golden ne connaissait que leur valeur de 2025 :

| Secret | Détenu par | Symptôme |
|--------|------------|----------|
| Mot de passe de l'approbation parent-enfant (`north` ↔ `sevenkingdoms`) | Objets d'approbation sur DC01 et DC02 | Réplication `Access is denied`, `nltest /sc_query` → `ERROR_ACCESS_DENIED` |
| Mot de passe du compte machine de SRV02 (CASTELBLACK) | SRV02 et DC02 | WinRM `Access is denied`, `Test-ComputerSecureChannel` → `False` |

![](assets/dc02-nltest-trust-access-denied.png)

La base dépasse la durée de vie des objets supprimés (180 jours), mais aucun
événement 2042 n'a été journalisé : la réplication n'était donc pas bloquée
pour ce motif.

---

## Résolution

### Étape 1 — Figer la VM défaillante

```bash
qm stop 107
```

Cette commande arrête les écritures répétées sur le disque à chaque cycle de
démarrage. La VM 107 reste intacte tant qu'une restauration fonctionnelle
n'est pas validée.

### Étape 2 — Restaurer la Golden sur un VMID temporaire

```bash
qmrestore PBS:backup/vm/107/2025-12-03T16:01:22Z 907 --storage local
qm start 907
```

La Golden contient les mots de passe d'origine du déploiement. Les mots de
passe modifiés depuis n'existent pas dans cette base.

### Étape 3 — Réinitialiser l'approbation parent-enfant des deux côtés

```powershell
# Sur DC01 (KINGSLANDING)
netdom trust sevenkingdoms.local /domain:north.sevenkingdoms.local /resetOneSide /passwordT:<secret> /userO:administrator /passwordO:*

# Sur DC02 (WINTERFELL)
netdom trust north.sevenkingdoms.local /domain:sevenkingdoms.local /resetOneSide /passwordT:<secret> /userO:administrator /passwordO:*
```

La réplication échouait encore après la réinitialisation. Le canal sécurisé
et les tickets Kerberos du compte `SYSTEM` (session `0x3e7`) étaient encore en
cache :

```powershell
# Sur DC02
nltest /sc_reset:sevenkingdoms.local
klist purge -li 0x3e7

# Sur DC01
klist purge -li 0x3e7
```

```
Trusted DC Name \\kingslanding.sevenkingdoms.local
Trusted DC Connection Status Status = 0 0x0 NERR_Success
```

![](assets/dc02-nltest-sc-reset-success.png)

### Étape 4 — Forcer la réplication

`repadmin /replsummary` n'affiche que les tentatives passées. Une
synchronisation en mode tiré a donc été forcée depuis DC02 :

```powershell
repadmin /syncall /Ade
```

La sortie mentionnait les sites `Paris-HQ` et `North-Office`, créés après la
Golden, qui ne connaissait que `Default-First-Site-Name`. La partition de
configuration actuelle avait donc bien été répliquée vers DC02.

### Étape 5 — Retour sur le VMID 107

```powershell
Stop-Computer -Force      # arrêt propre depuis Windows, jamais d'arrêt brutal sur un DC
```
```bash
vzdump 907 --storage PBS --mode stop
qmrestore PBS:backup/vm/907/2026-12-18T19:35:08Z 107 --storage local --force
qm set 107 --name DC02 --onboot 1
qm destroy 907
```

Deux erreurs sont apparues juste après le démarrage. Il ne faut pas les
confondre :

| Erreur | Cause | Correction |
|--------|-------|------------|
| **8453** — Replication access was denied | `/syncall /AdeP` : le `P` majuscule **pousse** depuis DC02. `north\administrator` n'a pas de droit de réplication sur les partitions schéma et configuration, qui couvrent toute la forêt. | Tirer au lieu de pousser : `/syncall /Ade` |
| **1908** — Could not find the domain controller for this domain | Réplication tentée avant que le DNS et Netlogon soient prêts | Transitoire, résolue après le démarrage complet |

```powershell
nltest /dsgetdc:sevenkingdoms.local     # DC: \\kingslanding.sevenkingdoms.local
repadmin /syncall /Ade
repadmin /replsummary
```

![](assets/dc02-replsummary-ok.png)

### Étape 6 — Réparer le canal sécurisé du serveur membre

SRV02 refusait toujours les connexions avec un compte du domaine. Le test se
fait avec un compte **local** :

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

### Étape 7 — Licence

Restaurer la Golden a aussi restauré la date d'installation de 2025 : DC02
était à **0 jour** de licence d'évaluation. L'automatisation de réarmement l'a
détecté et l'a réarmé (voir [Faux négatif de l'automatisation des licences](GOAD-troubleshooting-licence-automation-false-negative.fr.md)).

---

## Vérification

```
repadmin /replsummary
Source DSA      largest delta   fails/total
 KINGSLANDING   :48s             0 / 4
 WINTERFELL     02m:15s          0 / 4
```

Automatisation des licences, après la reprise :

```
KINGSLANDING - 61 days remaining
WINTERFELL   - 180 days remaining
MEEREEN      - 61 days remaining
CASTELBLACK  - 61 days remaining
BRAAVOS      - 61 days remaining
```

---

## État final

| VM | Rôle | Réplication | Approbation / canal sécurisé | Licence |
|----|------|-------------|------------------------------|---------|
| DC01 (racine de forêt) | Contrôleur de domaine | ✅ 0 / 4 | ✅ | ✅ 61 jours |
| DC02 (domaine enfant) | Contrôleur de domaine | ✅ 0 / 4 — restauré | ✅ Approbation réinitialisée | ✅ 180 jours — réarmé |
| DC03 (forêt externe) | Contrôleur de domaine | — | ✅ | ✅ 61 jours |
| SRV02 (serveur membre) | MSSQL + IIS | — | ✅ Réparé | ✅ 61 jours |
| SRV03 (serveur membre) | MSSQL + CA | — | ✅ | ✅ 61 jours |

---

## Enseignements

1. **`qm status: running` ne signifie pas que Windows fonctionne** : seule la console montre l'état de l'invité
2. **Agent invité activé mais non installé** : *Shutdown* et *Reboot* échouent depuis Proxmox, et les sauvegardes à chaud ne sont pas cohérentes. Il faut installer l'agent ou désactiver l'option
3. **Restaurer à côté, jamais par-dessus** : chaque sauvegarde se teste sur un VMID temporaire, la VM défaillante reste intacte
4. **Des sauvegardes nocturnes d'un système corrompu ne sont pas des sauvegardes** : seule la Golden protégée a permis la reprise
5. **Un DC restauré ramène des secrets périmés** : mots de passe d'approbation et comptes machines des membres doivent être resynchronisés un par un
6. **Vider les caches avant de conclure qu'une réinitialisation a échoué** : `nltest /sc_reset` et `klist purge -li 0x3e7`
7. **`/syncall` avec `P` majuscule pousse, sans `P` il tire** : pousser dans le mauvais sens produit une 8453 sans rapport avec la panne
8. **Un seul DC par domaine est un point de défaillance unique** : en production, un second DC répliquerait le domaine au lieu d'une restauration d'image
9. **Onduleur avec arrêt propre (NUT)** : le déclencheur initial est une coupure de courant

---

## Transposition en production

| Situation de production | Même mécanisme |
|-------------------------|----------------|
| Hyperviseur sans onduleur, ou onduleur sans arrêt des VM | Corruption de bases transactionnelles (AD, SQL Server, Exchange) |
| DC restauré depuis un snapshot ou une image de VM | Secrets d'approbation et de comptes machines périmés, risque de retour arrière des USN sans prise en charge de VM-GenerationID |
| Rétention de sauvegarde courte sans test de restauration | Tous les points de restauration disponibles contiennent la panne |
| Domaine ou site avec un seul DC | Perte totale de l'authentification sur ce domaine |

Procédure standard en production avec un second DC sain : on ne restaure pas
le DC défaillant. On nettoie ses métadonnées (`ntdsutil`), puis on promeut un
nouveau DC qui se réplique depuis son partenaire. La restauration d'image n'a
été retenue ici que parce que DC02 était le seul DC de son domaine.

---

## Détection

| Source | Event ID | Signification |
|--------|----------|---------------|
| System — NETLOGON | 5719 | Aucun contrôleur de domaine disponible pour une session sécurisée |
| System — NETLOGON | 3210 | Échec d'authentification de l'ordinateur auprès d'un DC (canal sécurisé) |
| Directory Service | 2042 | Intervalle de réplication supérieur à la durée de vie des objets supprimés |
| Directory Service | 2095 | Retour arrière des USN détecté |

---

## Pertinence MITRE ATT&CK

Cette reprise s'appuie sur les mêmes mécanismes que ceux visés par les attaquants :

| Technique | ID | Pertinence |
|-----------|-----|------------|
| OS Credential Dumping: DCSync | T1003.006 | L'erreur 8453 porte sur le droit de réplication qu'abuse DCSync (`Replicating Directory Changes`) |
| Domain Policy Modification: Domain Trust Modification | T1484.002 | `netdom /resetOneSide` modifie le secret de l'approbation |
| Valid Accounts: Domain | T1078.002 | La reprise a dépendu des identifiants d'origine du déploiement |
| Inhibit System Recovery | T1490 | Même résultat qu'une attaque sur les sauvegardes : aucun point de restauration sain |

---

*hik3nR00t — HikenRoot Forge — GOAD Troubleshooting*
