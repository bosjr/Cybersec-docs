# Alerting SOC Splunk — Auditd + Sysmon + Suricata

Objectif : transformer ton environnement en **détection active (niveau SOC)** avec alertes corrélées.

---

## 1. Objectif des alertes

Détecter automatiquement :

* exécution suspecte (Sysmon)
* élévation de privilèges (Auditd)
* activité réseau anormale (Suricata)
* chaînes d’attaq#ue multi-étapes

---

## 2. Organisation Splunk

Créer un espace logique :

```text id="a1"
Settings → Searches, reports, alerts
```

Nommer les alertes avec préfixe :

* `SOC - Auditd - ...`
* `SOC - Sysmon - ...`
* `SOC - Network - ...`
* `SOC - Correlation - ...`

---

## 3. Alertes fondamentales

## 3.1 Exécution de shell suspect (Sysmon)

```spl id="a2"
index=linux_sysmon EventID=1
| search Image="*/bash" OR Image="*/sh" OR Image="*/python*"
```

### Type d’alerte

* Trigger : sur résultat > 0
* Severity : Medium

---

## 3.2 Élévation de privilèges (Auditd)

```spl id="a3"
index=linux_file_integrity sourcetype=linux:auditd
| search auid=0 OR uid=0
```

### Indicateur SOC

* activité root
* sudo abuse

---

## 3.3 Modification fichiers sensibles

```spl id="a4"
index=linux_file_integrity
| search file="/etc/passwd" OR file="/etc/shadow" OR file="/etc/sudoers"
```

### Sévérité

* High

---

## 3.4 Connexion réseau externe (Sysmon + Suricata)

```spl id="a5"
(index=linux_sysmon EventID=3 OR index=network_security_logs)
| search dest_ip!="10.*" AND dest_ip!="192.168.*"
```

---

## 3.5 Exécution + réseau (corrélation simple)

```spl id="a6"
(index=linux_sysmon EventID=1 OR index=linux_sysmon EventID=3)
| transaction host maxspan=5m
```

---

## 4. Alertes corrélées (SOC niveau 2)

## 4.1 Chaîne d’attaque simplifiée

```spl id="a7"
(index=linux_sysmon EventID=1)
OR (index=linux_file_integrity)
OR (index=network_security_logs)
| stats count by host
```

### Interprétation :

* activité multi-source = suspect

---

## 4.2 Privilege + exécution + réseau

```spl id="a8"
(index=linux_file_integrity OR index=linux_sysmon OR index=network_security_logs)
| stats values(index) by host
| where mvcount(values(index)) >= 2
```

---

## 5. Configuration des alertes Splunk

## 5.1 Création

Dans Splunk :

```text id="a9"
Search → Save As → Alert
```

---

## 5.2 Paramètres recommandés

| Paramètre | Valeur                 |
| --------- | ---------------------- |
| Type      | Real-time ou Scheduled |
| Schedule  | 5 min                  |
| Trigger   | Number of results > 0  |
| Throttle  | 10–30 min              |
| Severity  | Medium/High            |

---

## 5.3 Actions possibles

* email SOC
* webhook (future SOAR)
* log internal index
* ticketing (Jira / TheHive)

---

## 6. Mapping MITRE ATT&CK

| Source           | Technique                     |
| ---------------- | ----------------------------- |
| Sysmon EventID 1 | T1059 (Command Execution)     |
| Sysmon EventID 3 | T1071 (Network Communication) |
| Auditd           | T1548 (Privilege Escalation)  |
| Suricata         | T1041 (Exfiltration)          |

---

## 7. Bonnes pratiques SOC

* éviter alertes trop bruyantes (Sysmon filtrage)
* utiliser `throttle` pour éviter spam SOC
* prioriser corrélation multi-sources
* enrichir avec IP reputation (future étape)
* séparer alertes par criticité

---