# SOC Dashboard Splunk — Auditd + Sysmon + Suricata

Objectif : construire un **dashboard unique SOC** basé sur tes 3 sources sans dépendre des apps SplunkBase.

---

## 1. Structure du dashboard

```text id="d1"
SOC Overview
│
├── 1. Activity Overview (toutes sources)
├── 2. Process Activity (Sysmon)
├── 3. File Integrity (Auditd)
├── 4. Network Activity (Suricata)
├── 5. Suspicious Events (corrélation)
└── 6. Top Entities (host/user/ip)
```

---

## 2. Panels SPL

## 2.1 Vue globale SOC

```spl id="d2"
(index=linux_file_integrity OR index=linux_sysmon OR index=network_security_logs)
| timechart count by index
```

---

## 2.2 Activité processus (Sysmon)

```spl id="d3"
index=linux_sysmon EventID=1
| timechart count by host
```

---

## 2.3 Connexions réseau (Sysmon + Suricata)

```spl id="d4"
(index=linux_sysmon EventID=3 OR index=network_security_logs)
| timechart count by host
```

---

## 2.4 Intégrité fichiers (Auditd)

```spl id="d5"
index=linux_file_integrity sourcetype=linux:auditd
| timechart count by type
```

---

## 2.5 Activité suspecte (corrélation simple)

```spl id="d6"
(index=linux_sysmon EventID=1 OR index=linux_file_integrity OR index=network_security_logs)
| stats count by host, index
```

---

## 2.6 Exécutions sensibles (Auditd)

```spl id="d7"
index=linux_file_integrity sourcetype=linux:auditd type=EXECVE
| stats count by exe
| sort - count
```

---

## 2.7 Process suspects Sysmon

```spl id="d8"
index=linux_sysmon EventID=1
| stats count by Image, CommandLine
| sort - count
```

---

## 2.8 Top IP détectées (Suricata)

```spl id="d9"
index=network_security_logs
| stats count by src_ip, dest_ip
| sort - count
```

---

## 3. KPIs SOC (à afficher en haut)

### 3.1 Volume total événements

```spl id="d10"
index=linux_file_integrity OR index=linux_sysmon OR index=network_security_logs
| stats count
```

---

### 3.2 Hosts actifs

```spl id="d11"
index=linux_sysmon OR index=linux_file_integrity
| stats dc(host)
```

---

### 3.3 Activité critique (approximation)

```spl id="d12"
index=linux_file_integrity type=SYSCALL OR index=linux_sysmon EventID=1
| stats count
```

---

## 4. Layout recommandé (Splunk Dashboard Studio)

```text id="d13"
[ KPI ROW ]
- Events total
- Active hosts
- Suspicious events

[ ROW 1 ]
- SOC Overview chart

[ ROW 2 ]
- Sysmon Process activity
- Auditd file activity

[ ROW 3 ]
- Network activity (Sysmon + Suricata)

[ ROW 4 ]
- Correlation panel
- Top IP / Top executables
```

---

## 5. Logique SOC du dashboard

Ce dashboard permet :

### Endpoint visibility

* Sysmon → comportement processus
* Auditd → modifications système

### Network visibility

* Suricata → trafic et détections IDS

### Correlation

* exécution → modification → communication réseau

---

## 6. Améliorations possibles (niveau avancé)

## 6.1 Ajouter MITRE ATT&CK tags

```spl
| eval mitre="T1059"
```

---

## 6.2 Détection simple d’attaque

```spl id="d14"
(index=linux_sysmon EventID=1)
| transaction host maxspan=10m
```

---

## 6.3 Baseline utilisateur

```spl id="d15"
index=linux_sysmon
| stats count by User, Image
```

---

## 7. Résultat attendu

On obtiens un dashboard capable de :

* détecter exécution suspecte
* suivre modifications système
* voir trafic réseau
* corréler comportement multi-sources

---
