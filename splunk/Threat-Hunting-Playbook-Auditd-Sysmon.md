# Threat Hunting Playbook — Auditd + Sysmon + Suricata

---

## 1. Objectif

Passer d’une logique **détection (alertes)** à une logique **chasse proactive (threat hunting)**.

Identifier :

* comportements anormaux non alertés
* chaînes d’attaque discrètes
* activités latérales
* actions “low and slow”

---

## 2. Sources utilisées

* **Auditd** → modifications système, privilèges, fichiers critiques
* **Sysmon Linux** → processus + réseau
* **Suricata** → trafic suspect / signatures réseau

---

## 3. Méthodologie SOC

Approche en 4 étapes :

```text id="h1"
1. Hypothèse
2. Recherche SPL
3. Analyse comportement
4. Validation / escalation
```

---

## 4. Hypothèses de chasse (use cases)

---

## 4.1 Exécution inhabituelle de binaire

### Hypothèse 1

Un binaire système est utilisé de manière non standard.

### SPL h2

```spl id="h2"
index=linux_sysmon EventID=1
| stats count by Image, CommandLine, User
| sort - count
```

### Indicateurs

* bash depuis process non interactif
* python utilisé par service système

---

## 4.2 Modification fichiers sensibles sans alerte

### Hypothèse 2

Un fichier critique est modifié discrètement.

### SPL h3

```spl id="h3"
index=linux_file_integrity
| search file="/etc/*" OR file="/root/*"
| stats count by file, exe, uid
```

---

## 4.3 Élévation de privilèges silencieuse

### Hypothèse 3

Escalade via sudo ou abuse de permissions.

### SPL h4

```spl id="h4"
index=linux_file_integrity OR index=linux_sysmon
| search uid=0 OR auid=0
| stats count by host, exe, CommandLine
```

---

## 4.4 Communication réseau inhabituelle

### Hypothèse 4

Un host interne communique vers une IP externe rare.

### SPL h5

```spl id="h5"
index=linux_sysmon EventID=3 OR index=network_security_logs
| search NOT dest_ip IN ("10.*","192.168.*","172.16.*")
| stats count by dest_ip, host
| sort - count
```

---

## 4.5 Chaîne d’exécution suspecte

### Hypothèse 5

Process → modification → réseau

### SPL h6

```spl id="h6"
(index=linux_sysmon EventID=1)
OR (index=linux_file_integrity)
OR (index=network_security_logs)
| transaction host maxspan=10m
| table _time host index Image file dest_ip CommandLine
```

---

## 5. Analyse comportementale

### 5.1 Top processus exécutés

```spl id="h7"
index=linux_sysmon EventID=1
| stats count by Image
| sort - count
```

---

### 5.2 Utilisateurs actifs anormaux

```spl id="h8"
index=linux_sysmon OR index=linux_file_integrity
| stats count by User
| sort - count
```

---

### 5.3 Fichiers les plus modifiés

```spl id="h9"
index=linux_file_integrity
| stats count by file
| sort - count
```

---

## 6. Détection d’anomalies (approche baseline)

### Principe

Comparer activité actuelle vs normale.

```spl id="h10"
index=linux_sysmon
| timechart count by Image
```

---

## 7. Hunting avancé (faible bruit)

### 7.1 Exécution hors heures habituelles

```spl id="h11"
index=linux_sysmon EventID=1
| eval hour=strftime(_time,"%H")
| search hour<6 OR hour>20
```

---

### 7.2 Process suspects (chemins atypiques)

```spl id="h12"
index=linux_sysmon EventID=1
| search Image="*/tmp/*" OR Image="*/dev/shm/*"
```

---

### 7.3 Connexions rares

```spl id="h13"
index=linux_sysmon EventID=3
| stats count by dest_ip
| sort count asc
```

---

## 8. Triage SOC

Chaque finding est classé :

| Niveau   | Action            |
| -------- | ----------------- |
| Low      | ignore / baseline |
| Medium   | monitor           |
| High     | investigation     |
| Critical | incident          |

---

## 9. Mapping MITRE ATT&CK

| Technique                  | Source            |
| -------------------------- | ----------------- |
| T1059 Execution            | Sysmon            |
| T1548 Privilege Escalation | Auditd            |
| T1071 Network              | Sysmon / Suricata |
| T1083 File Discovery       | Auditd            |

---

## 10. Bonnes pratiques hunting

* toujours partir d’une hypothèse
* éviter requêtes trop larges
* comparer temporellement
* croiser au moins 2 sources
* documenter chaque chasse

---

## 11. Conclusion

Le threat hunting permet de :

* détecter ce que les alertes ne voient pas
* identifier comportements faibles signaux
* enrichir les règles SOC
* améliorer continuellement la détection

---

## 12. Suite logique

Dernière évolution naturelle du lab :

* enrichment Threat Intelligence (IP/domaines)
* intégration Wazuh / EDR
* automatisation SOAR
* machine learning basique sur logs

---
