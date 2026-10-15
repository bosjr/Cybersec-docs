# Corrélation SOC : Auditd + Sysmon + Suricata dans Splunk

---

## 1. Objectif

Mettre en place une vision SOC unifiée en corrélant trois sources :

* **Auditd** → activité système Linux (kernel, fichiers, privilèges)
* **Sysmon Linux** → comportement processus et réseau
* **Suricata** → trafic réseau et détection IDS/IPS

Objectif final :

* détecter des chaînes d’attaque complètes
* relier activité hôte + réseau
* améliorer la détection MITRE ATT&CK

---

## 2. Architecture globale

```text id="c1"
        Linux Host
   ┌────────┼────────┐
   │        │        │
auditd   sysmon   suricata
   │        │        │
   └────────┼────────┘
            │
   Splunk Universal Forwarder
            │
      Splunk Indexer
            │
        Search Head
```

---

## 3. Pré-requis

### Sources actives

* auditd → index `linux_file_integrity`
* sysmon → index `linux_sysmon`
* suricata → index `network_security_logs`

### Splunk

* indexes créés
* Universal Forwarder configuré
* TA installés si disponibles

---

## 4. Normalisation des données

### Auditd

```spl id="c2"
index=linux_file_integrity sourcetype=linux:auditd
```

### Sysmon

```spl id="c3"
index=linux_sysmon
```

### Suricata

```spl id="c4"
index=network_security_logs sourcetype=suricata
```

---

## 5. Cas de corrélation SOC

---

## 5.1 Exécution suspecte + connexion réseau

### Hypothèse 1

Un processus suspect est lancé puis communique sur le réseau.

### SPL

```spl id="c5"
(index=linux_sysmon EventID=1)
OR
(index=network_security_logs)
| transaction host maxspan=5m
| table _time host Image CommandLine dest_ip dest_port
```

---

## 5.2 Modification de fichier critique + trafic réseau

### Hypothèse 2

Modification système suivie de communication externe.

```spl id="c6"
(index=linux_file_integrity OR index=network_security_logs)
| stats values(file) values(dest_ip) by host
```

---

## 5.3 Élévation de privilèges + activité réseau

### Hypothèse 3

sudo / root activity + communication réseau

```spl id="c7"
index=linux_file_integrity OR index=linux_sysmon
| search "sudo" OR uid=0 OR auid=0
| stats count by host, exe, CommandLine
```

---

## 6. Détection de chaînes d’attaque (kill chain simplifiée)

### Étapes typiques

1. Sysmon EventID=1 → exécution binaire suspect
2. Auditd → modification fichier système
3. Suricata → connexion réseau externe

---

### SPL corrélation simple

```spl id="c8"
(index=linux_sysmon EventID=1)
OR (index=linux_file_integrity)
OR (index=network_security_logs)
| sort _time
| table _time host index sourcetype exe cmdline
```

---

## 7. Mapping MITRE ATT&CK

| Source   | Technique                                                |
| -------- | -------------------------------------------------------- |
| auditd   | T1055 (Process Injection), T1548 (Privilege Escalation)  |
| sysmon   | T1059 (Command Execution), T1071 (Network Communication) |
| suricata | T1071 / T1041 (Exfiltration)                             |

---

## 8. Bonnes pratiques SOC

* séparer les indexes par source
* normaliser les champs si possible (CIM Splunk)
* éviter surcharge Sysmon (filtrage XML)
* enrichir avec DNS / GeoIP Suricata
* corrélation basée sur `host + time window`

---

## 9. Dépannage

### Pas de corrélation

* vérifier horodatage (timezone)
* vérifier index alignment
* vérifier ingestion complète

---

### Trop de bruit

* filtrer Sysmon EventID non critiques
* réduire règles Suricata trop verbeuses
* limiter auditd rules non essentielles

---

## 10. Conclusion

La corrélation des trois sources permet :

* vision complète endpoint + réseau
* détection d’attaques multi-étapes
* amélioration forte des capacités SOC
* base pour détection MITRE ATT&CK avancée

---

## 11. Suite possible

Prochain niveau :

* dashboards SOC unifiés (Splunk dashboard studio)
* alertes corrélées (multi-index detection)
* enrichment Threat Intelligence
* intégration Wazuh / EDR

---