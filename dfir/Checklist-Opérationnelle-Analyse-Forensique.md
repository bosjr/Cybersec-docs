# ✅ Checklist Opérationnelle — Analyse Forensique Windows (DFIR)

> **Règle d'or :** Travaillez toujours en **UTC**, ne modifiez jamais les fichiers sources (travaillez sur des copies parsées) et **corroborez chaque preuve** avec au moins deux artefacts indépendants.

---

## 📦 Phase 1 : Préparation & Triage Automatisé

- [ ] **Vérifier le fuseau horaire du système analysé :**
  - Clé de registre : `SYSTEM\CurrentControlSet\Control\TimeZoneInformation`
- [ ] **Identifier les comptes utilisateurs actifs et suspects :**
  - Dossier `C:\Users\` + ruche `SAM\Domains\Account\Users`
- [ ] **Lancer le parsing massif des artefacts (EZ Tools) :**
  ```powershell
  mkdir C:\Parsed
  .\MFTECmd.exe -f "C:\$MFT" --csv C:\Parsed --csvf mft.csv
  .\MFTECmd.exe -f "C:\$Extend\$J" --mft "C:\$MFT" --csv C:\Parsed --csvf usnjrnl.csv
  .\PECmd.exe -d "C:\Windows\Prefetch" --csv C:\Parsed --csvf prefetch.csv
  .\AmcacheParser.exe -f "C:\Windows\AppCompat\Programs\Amcache.hve" --csv C:\Parsed
  .\AppCompatCacheParser.exe -f "C:\Windows\System32\config\SYSTEM" --csv C:\Parsed
  .\LECmd.exe -d "C:\Users" --csv C:\Parsed --csvf lnk.csv
  .\JLECmd.exe -d "C:\Users" --csv C:\Parsed --csvf jumplists.csv
  .\SBECmd.exe -d "C:\Users" --csv C:\Parsed
  .\RBCmd.exe -d "C:\$Recycle.Bin" --csv C:\Parsed --csvf recyclebin.csv
  .\EvtxECmd\EvtxECmd.exe -d "C:\Windows\System32\winevt\Logs" --csv C:\Parsed --csvf evtx.csv
  .\SrumECmd.exe -f "C:\Windows\System32\sru\SRUDB.dat" --csv C:\Parsed
  ```

---

## 🔐 Phase 2 : Authentification & Sessions (Qui et Quand ?)

- [ ] **Connexions réussies (`Security.evtx` — Event ID `4624`) :**
  - *Logon Type 2* : Interactive (clavier/écran local)
  - *Logon Type 3* : Réseau (accès partage SMB / mouvement latéral)
  - *Logon Type 10* : RemoteInteractive (RDP)
- [ ] **Tentatives de brute-force (`Security.evtx` — Event ID `4625`)**
- [ ] **Sessions RDP détaillées (`TerminalServices-LocalSessionManager%4Operational.evtx`) :**
  - Event ID `21` (ouverture de session), `24` (déconnexion), `25` (reconnexion)
- [ ] **Création / élévation de comptes (`Security.evtx`) :**
  - Event ID `4720` (nouvel utilisateur), `4732` (ajout à un groupe local type *Administrators*)

---

## ⚙️ Phase 3 : Exécution de Programmes & Scripts (Qu'est-ce qui a tourné ?)

- [ ] **Prefetch (`prefetch.csv` / `prefetch_Timeline.csv`) :**
  - Repérer les outils suspects (`7z.exe`, `rar.exe`, `powershell.exe`, `cmd.exe`, `psexec.exe`, `mimikatz.exe`, etc.)
  - Vérifier le compteur d'exécution (`RunCount`) et les 8 dernières heures d'exécution.
- [ ] **Amcache (`*Amcache*.csv`) & ShimCache (`*AppCompatCache*.csv`) :**
  - Vérifier les binaires exécutés depuis des dossiers inhabituels (`C:\Temp`, `C:\Users\Public`, `AppData\Local\Temp`, clés USB) et récupérer leurs hash SHA-1.
- [ ] **UserAssist (`NTUSER.DAT\...\Explorer\UserAssist`) :**
  - Programmes lancés via l'interface graphique (GUI) par l'utilisateur.
- [ ] **Historique PowerShell & Lignes de commande :**
  - `C:\Users\<user>\AppData\Roaming\Microsoft\Windows\PowerShell\PSReadLine\ConsoleHost_history.txt`
  - Journaux `Microsoft-Windows-PowerShell%4Operational.evtx` (Event ID `4103` et `4104`)
  - Journal `Security.evtx` (Event ID `4688` — création de processus)

---

## 📂 Phase 4 : Accès aux Fichiers & Navigation (Qu'a-t-il consulté ?)

- [ ] **Navigation dans les dossiers (`*UsrClass_shellbags.csv`) :**
  - Prouve l'ouverture de dossiers locaux, réseau ou amovibles dans l'Explorateur Windows (`FirstInteracted` / `LastInteracted`).
- [ ] **Fichiers ouverts (`lnk.csv` et `jumplists_AutomaticDestinations.csv`) :**
  - Liste les documents ouverts (PDF, Office, archives, médias) et leur chemin d'origine.
- [ ] **Recherches dans l'Explorateur Windows (`NTUSER.DAT\...\Explorer\WordWheelQuery`) :**
  - Vérifier `MRUListEx` (position `0` = recherche la plus récente).
- [ ] **Boîtes de dialogue Ouvrir/Enregistrer (`NTUSER.DAT\...\Explorer\ComDlg32`) :**
  - `OpenSavePidlMRU` (fichiers ouverts/sauvegardés) et `LastVisitedPidlMRU` (applications utilisées).
- [ ] **Périphériques USB connectés (si vol de données physique) :**
  - `SYSTEM\CurrentControlSet\Enum\USBSTOR` (modèle et numéro de série)
  - `Microsoft-Windows-Partition%4Diagnostic.evtx` (Event ID `1006`)

---

## 🌐 Phase 5 : Activité Réseau, Navigateurs & Exfiltration (Où sont parties les données ?)

- [ ] **Historique de navigation (`History` SQLite — Chrome / Edge / Firefox) :**
  - Tables `urls`, `keyword_search_terms` et `downloads`.
  - Repérer les recherches web suspectes et les accès aux services cloud (WeTransfer, Mega, Dropbox, Google Drive, Pastebin).
- [ ] **Cookies & Sessions web (`Network\Cookies` SQLite) :**
  - Vérifier les cookies créés/modifiés lors d'un transfert ou d'une connexion.
  - Conversion timestamp WebKit en UTC : `[DateTime]::FromFileTimeUtc(<VALEUR> * 10).ToString("yyyy-MM-dd HH:mm:ss")`
- [ ] **Volume de données envoyées par processus (`*SRUDB*.csv`) :**
  - Trier la colonne `BytesSent` par ordre décroissant pour identifier quel processus a envoyé le plus de données sur le réseau.

---

## 🛡️ Phase 6 : Persistance (En cas d'intrusion externe / Malware)

- [ ] **Clés Run / RunOnce :**
  - `HKLM\Software\Microsoft\Windows\CurrentVersion\Run` (et `RunOnce`)
  - `HKCU\Software\Microsoft\Windows\CurrentVersion\Run` (et `RunOnce`)
- [ ] **Tâches planifiées :**
  - Dossier `C:\Windows\System32\Tasks\`
  - Journal `Microsoft-Windows-TaskScheduler%4Operational.evtx` (Event ID `106` = création, `200`/`201` = exécution)
- [ ] **Services Windows :**
  - Journal `System.evtx` (Event ID `7045` = nouveau service installé)
  - Ruche `SYSTEM\CurrentControlSet\Services`
- [ ] **Dossier Démarrage (`Startup`) :**
  - `C:\ProgramData\Microsoft\Windows\Start Menu\Programs\Startup`
  - `C:\Users\<user>\AppData\Roaming\Microsoft\Windows\Start Menu\Programs\Startup`

---

## 🧹 Phase 7 : Anti-Forensics, Nettoyage & Récupération (Qu'a-t-il essayé de cacher ?)

- [ ] **Suppressions de fichiers (`usnjrnl.csv`) :**
  - Filtrer sur `UpdateReasons` contenant `FileDelete` ou `RenameOldName` autour de la fin de session.
- [ ] **Corbeille Windows (`recyclebin.csv` et `C:\$Recycle.Bin\<SID>\`) :**
  - Vérifier les fichiers `$I...` (métadonnées) et récupérer les fichiers `$R...` (contenu intact).
- [ ] **Effacement de l'historique Windows :**
  - Suppression massive de fichiers `.lnk` dans `Recent` (visible dans `usnjrnl.csv`).
  - Vidage des clés de registre `RecentDocs` / `TypedPaths`.
- [ ] **Effacement des journaux d'événements :**
  - `Security.evtx` — Event ID `1102` (journal d'audit effacé)
  - `System.evtx` — Event ID `104` (journal système effacé)
- [ ] **Détection de Timestomping (`mft.csv`) :**
  - Comparer `Created0x10` (`$STANDARD_INFORMATION`) et `Created0x30` (`$FILE_NAME`) : si `0x10 < 0x30`, l'horodatage a été manipulé.

---

## 📝 Phase 8 : Rédaction du Rapport & Timeline Finale

- [ ] **Consolider tous les événements clés dans un tableau chronologique unique en UTC.**
- [ ] **Lister les IOCs (*Indicators of Compromise*) :** noms de fichiers, hash SHA-1/SHA-256, adresses IP, domaines/URLs, comptes compromis.
- [ ] **Formuler des recommandations concrètes :** correction des permissions (ACL), règles DLP/EDR, alertes SIEM, durcissement des journaux d'audit.
