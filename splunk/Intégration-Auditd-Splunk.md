# Intégration d’Auditd dans Splunk (TA-linux_auditd)

---

## 1. Objectif

Centraliser les logs **Linux Auditd** dans Splunk afin de permettre :

* la détection d’activités système sensibles
* l’analyse forensic
* la corrélation SOC (MITRE ATT&CK)

---

## 2. Architecture

Flux de données :

```text id="u8y0qk"
Linux (auditd)
   ↓
Splunk Universal Forwarder
   ↓
Splunk Indexer
   ↓
Search Head (TA + dashboards)
```

---

## 3. Prérequis

### Côté Linux

* auditd installé et actif
* accès root/sudo
* logs présents :

```text
/var/log/audit/audit.log
```

### Côté Splunk

* Universal Forwarder installé
* index créé (ex : `linux_file_integrity`)
* accès admin Splunk

---

## 4. Installation du TA-linux_auditd

### 4.1 Installation

Déployer le TA sur :

* Search Head
* Indexer (recommandé)

```bash id="7a0c7f"
tar -xvzf linux-auditd-technology-add-on_312.tgz
sudo mv TA-linux_auditd /opt/splunk/etc/apps/
sudo chown -R splunk:splunk /opt/splunk/etc/apps/TA-linux_auditd
```

### 4.2 Redémarrage Splunk

```bash id="1p6x5y"
sudo systemctl restart splunk
```

---

## 5. Configuration du Forwarder

### 5.1 inputs.conf

```ini id="0kq6gh"
[monitor:///var/log/audit/audit.log]
disabled = false
sourcetype = linux:auditd
index = linux_file_integrity
```

---

### 5.2 Redémarrage Forwarder

```bash id="x7m2aa"
sudo /opt/splunkforwarder/bin/splunk restart
```

---

## 6. Index Splunk

Créer un index dédié :

```text id="8z1v2c"
linux_file_integrity
```

Utilisation :

* logs d’intégrité système
* audit sécurité Linux

---

## 7. Vérification de l’ingestion

### Recherche de base

```spl id="k9d1qz"
index=linux_file_integrity sourcetype=linux:auditd
```

---

### Résultat attendu

Événements structurés :

* `type=SYSCALL`
* `type=EXECVE`
* `type=PATH`
* `exe`
* `cmdline`
* `uid`, `auid`
* `success`

---

## 8. Requêtes SPL utiles

### Process execution

```spl id="q2v8tt"
index=linux_file_integrity sourcetype=linux:auditd type=EXECVE
```

---

### Activité utilisateur

```spl id="m1x9pp"
index=linux_file_integrity sourcetype=linux:auditd
| stats count by auid, uid, exe
```

---

### Audit d’intégrité fichiers

```spl id="c4n2aa"
index=linux_file_integrity sourcetype=linux:auditd key=*
```

---

## 9. Champs attendus (parsing TA)

Le TA-linux_auditd doit extraire automatiquement :

* `exe`
* `cmdline`
* `type`
* `auid`
* `uid`
* `pid`
* `success`
* `syscall`

---

## 10. Bonnes pratiques

* Toujours définir `sourcetype=linux:auditd` côté forwarder
* Utiliser un index dédié (`linux_file_integrity`)
* Vérifier `/var/log/audit/audit.log` (chemin correct)
* Éviter ingestion via syslog pour auditd
* Déployer le TA sur Search Head + Indexer

---

## 11. Dépannage standard

### Cas 1 : pas de logs

* vérifier forwarder
* vérifier fichier audit.log
* vérifier inputs.conf

---

### Cas 2 : sourcetype incorrect

* corriger dans inputs.conf
* éviter syslog par défaut

---

### Cas 3 : index absent

* créer `linux_file_integrity`

---

## 12. Conclusion

L’intégration Auditd → Splunk permet :

* visibilité complète sur les actions système Linux
* support SOC et forensic
* base pour corrélation avec Sysmon et Suricata

---

## 13. Suite logique

* Guide Sysmon Linux
* Corrélation Auditd + Sysmon
* Intégration Suricata
* Détection MITRE ATT&CK

---
