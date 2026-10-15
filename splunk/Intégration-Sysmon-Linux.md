# Intégration de Sysmon for Linux dans Splunk

---

## 1. Objectif

Centraliser les événements Sysmon Linux dans Splunk afin de :

* analyser les processus et connexions réseau
* détecter les comportements suspects
* corréler avec auditd et autres sources SOC

---

## 2. Architecture

```text id="s1"
Linux (Sysmon)
   ↓
syslog / journald
   ↓
Splunk Universal Forwarder
   ↓
Splunk Indexer
   ↓
Search Head
```

---

## 3. Prérequis

### Côté Linux

* Sysmon installé et actif
* logs visibles via syslog ou journald

### Côté Splunk

* Universal Forwarder opérationnel
* index `linux_sysmon` créé
* accès Search Head

---

## 4. Configuration du Forwarder

## 4.1 inputs.conf

Sysmon est généralement ingéré via syslog :

```ini id="s2"
[monitor:///var/log/syslog]
disabled = false
index = linux_sysmon
sourcetype = syslog
```

---

## 4.2 Redémarrage forwarder

```bash id="s3"
sudo /opt/splunkforwarder/bin/splunk restart
```

---

## 5. Création de l’index Splunk

Créer :

```text id="s4"
linux_sysmon
```

Usage :

* télémétrie processus
* réseau
* comportement système

---

## 6. Vérification de l’ingestion

### Recherche de base

```spl id="s5"
index=linux_sysmon
```

---

### Filtrer Sysmon

```spl id="s6"
index=linux_sysmon Sysmon
```

---

### EventID Process Creation

```spl id="s7"
index=linux_sysmon "EventID=1"
```

---

### EventID Network Connection

```spl id="s8"
index=linux_sysmon "EventID=3"
```

---

## 7. Parsing et champs attendus

Selon configuration Sysmon :

* `EventID`
* `Image`
* `CommandLine`
* `User`
* `ParentImage`
* `DestinationIp`
* `DestinationPort`

---

## 8. Requêtes SPL utiles

### Process monitoring

```spl id="s9"
index=linux_sysmon EventID=1
| table _time Image CommandLine User ParentImage
```

---

### Connexions réseau suspectes

```spl id="s10"
index=linux_sysmon EventID=3
| table _time Image DestinationIp DestinationPort
```

---

### Activité globale par utilisateur

```spl id="s11"
index=linux_sysmon
| stats count by User
```

---

## 9. Bonnes pratiques

* séparer les index (`linux_sysmon`)
* filtrer Sysmon pour réduire bruit
* surveiller EventID 1 et 3 en priorité SOC
* corréler avec `auditd`
* centraliser logs syslog proprement (éviter doublons)

---

## 10. Dépannage

### Pas de logs Sysmon

* vérifier service Sysmon
* vérifier syslog
* vérifier forwarder

---

### Trop de bruit

* ajuster configuration Sysmon XML
* filtrer EventID inutiles

---

## 11. Conclusion

Sysmon dans Splunk permet :

* visibilité processus
* analyse réseau
* détection comportementale

Il complète parfaitement auditd :

| auditd             | Sysmon             |
| ------------------ | ------------------ |
| kernel audit       | EDR-like telemetry |
| fichiers + syscall | processus + réseau |

---

## 12. Suite logique

Prochaine étape :

* corrélation **Auditd + Sysmon**
* ajout **Suricata**
* création détections MITRE ATT&CK multi-sources
* dashboards SOC unifiés

---

