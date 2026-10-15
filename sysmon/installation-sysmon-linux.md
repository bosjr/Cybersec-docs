# docs/sysmon/installation-sysmon-linux.md

## Installation et configuration de Sysmon for Linux

---

## 1. Objectif

Sysmon for Linux permet de collecter une télémétrie système avancée :

* création de processus
* connexions réseau
* accès fichiers
* chargement de bibliothèques
* événements DNS (selon configuration)

Il complète **auditd** en apportant une vision **comportementale orientée EDR**.

---

## 2. Architecture

```text id="sys1"
Linux (Sysmon)
   ↓
journald / syslog
   ↓
Splunk Universal Forwarder
   ↓
Splunk (index + TA)
```

---

## 3. Prérequis

* Linux Ubuntu / Debian / RHEL
* systemd (recommandé)
* accès root/sudo
* connectivité internet (installation)

---

## 4. Installation de Sysmon for Linux

## 4.1 Installation paquet

### Debian / Ubuntu

Téléchargement :

```bash id="sys2"
wget https://github.com/microsoft/SysmonForLinux/releases/latest/download/sysmonforlinux
```

Installation (selon format disponible) :

```bash id="sys3"
sudo dpkg -i sysmon*.deb
```

---

## 4.2 Vérification installation

```bash id="sys4"
sysmon -?
```

ou

```bash id="sys5"
sysmon -s
```

---

## 5. Configuration Sysmon

## 5.1 Récupération d’une configuration

Exemple (modular sysmon config) :

```bash id="sys6"
wget https://raw.githubusercontent.com/olafhartong/sysmon-modular/master/sysmonconfig.xml
```

---

## 5.2 Installation configuration

```bash id="sys7"
sudo sysmon -accepteula -i sysmonconfig.xml
```

---

## 5.3 Vérification configuration

```bash id="sys8"
sudo sysmon -c
```

---

## 6. Service Sysmon

### Vérification service

```bash id="sys9"
systemctl status sysmon
```

### Logs système

```bash id="sys10"
journalctl -u sysmon
```

---

## 7. Génération des événements

Sysmon produit des événements via le système Linux :

* syslog
* journald

Exemples :

```text id="sys11"
EventID 1  → Process Create
EventID 3  → Network Connection
EventID 11 → File Create
```

---

## 8. Collecte via Splunk Universal Forwarder

## 8.1 inputs.conf

```ini id="sys12"
[monitor:///var/log/syslog]
disabled = false
index = linux_sysmon
sourcetype = syslog
```

---

## 8.2 Redémarrage Forwarder

```bash id="sys13"
sudo /opt/splunkforwarder/bin/splunk restart
```

---

## 9. Création index Splunk

Créer :

```text id="sys14"
linux_sysmon
```

---

## 10. Vérification dans Splunk

### Recherche globale

```spl id="sys15"
index=linux_sysmon
```

---

### Process creation

```spl id="sys16"
index=linux_sysmon "EventID=1"
```

---

### Network connections

```spl id="sys17"
index=linux_sysmon "EventID=3"
```

---

### File creation

```spl id="sys18"
index=linux_sysmon "EventID=11"
```

---

## 11. Champs importants Sysmon

Selon configuration :

* `Image`
* `CommandLine`
* `User`
* `ParentImage`
* `DestinationIp`
* `DestinationPort`
* `EventID`

---

## 12. Bonnes pratiques

* utiliser une configuration Sysmon standardisée (olafhartong recommandé)
* filtrer les événements inutiles (bruit élevé sinon)
* séparer index Sysmon (`linux_sysmon`)
* corréler avec auditd pour meilleure visibilité
* surveiller EventID 1 et 3 en priorité SOC

---

## 13. Dépannage

### Pas d’événements

* vérifier service Sysmon
* vérifier syslog/journald
* vérifier forwarder

---

### Bruit excessif

* ajuster configuration XML Sysmon
* filtrer EventID non pertinents

---

## 14. Conclusion

Sysmon for Linux apporte une visibilité comportementale complémentaire à auditd :

| auditd             | Sysmon                 |
| ------------------ | ---------------------- |
| système bas niveau | comportement processus |
| conformité         | détection activité     |
| kernel audit       | EDR-like telemetry     |

---