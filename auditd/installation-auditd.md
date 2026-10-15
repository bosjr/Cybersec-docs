# Installation et configuration d’Auditd (Linux)

## 1. Présentation

Auditd est le framework d’audit natif du noyau Linux. Il permet de tracer les événements système à bas niveau via des règles définies par l’administrateur.

Il s’appuie sur plusieurs composants :

* **auditd** : service principal (daemon)
* **auditctl** : gestion des règles en temps réel
* **augenrules** : gestion des règles persistantes
* **ausearch** : recherche dans les logs
* **aureport** : génération de rapports

Les logs sont stockés dans :

```log
/var/log/audit/audit.log
```

---

## 2. Prérequis

* Linux Debian/Ubuntu ou RHEL-like
* Accès root ou sudo
* Kernel avec support audit (standard sur la plupart des distributions modernes)

---

## 3. Installation

### Debian / Ubuntu

```bash
sudo apt update
sudo apt install auditd audispd-plugins
```

### Vérification

```bash
systemctl status auditd
```

---

## 4. Gestion du service

### Démarrer / activer

```bash
sudo systemctl enable auditd
sudo systemctl start auditd
```

### Vérifier l’état

```bash
sudo systemctl status auditd
```

---

## 5. Gestion des règles

Auditd fonctionne avec deux types de règles :

### 5.1 Règles temporaires (auditctl)

Ces règles disparaissent au redémarrage :

```bash
sudo auditctl -w /etc/passwd -p wa -k passwd_watch
```

Vérification :

```bash
sudo auditctl -l
```

---

### 5.2 Règles persistantes (augenrules)

Les règles sont stockées ici :

```
/etc/audit/rules.d/
```

Exemple :

```bash
sudo nano /etc/audit/rules.d/audit.rules
```

Contenu :

```bash
-w /etc -p wa -k file_integrity
```

Chargement :

```bash
sudo augenrules --load
```

---

## 6. Vérification du chargement des règles

```bash
sudo auditctl -l
```

---

## 7. Exemple de règles utiles

### Surveillance des fichiers critiques

```bash
-w /etc/passwd -p wa -k passwd_change
-w /etc/shadow -p wa -k shadow_change
```

### Surveillance des commandes sudo

```bash
-w /etc/sudoers -p wa -k sudoers_change
```

### Surveillance de répertoires sensibles

```bash
-w /etc/ssh/sshd_config -p wa -k ssh_config
```

---

## 8. Recherche d’événements

### Recherche par clé

```bash
sudo ausearch -k passwd_change
```

### Rapport synthétique

```bash
sudo aureport -x
```

---

## 9. Configuration principale

Fichier :

```
/etc/audit/auditd.conf
```

Paramètres importants :

```ini
log_file = /var/log/audit/audit.log
max_log_file = 8
num_logs = 5
```

---

## 10. Dépannage

### Problème : aucune règle affichée

```bash
auditctl -l
```

→ vérifier `augenrules --load`

---

### Problème : règles non persistantes

→ vérifier `/etc/audit/rules.d/`

---

### Problème : logs absents

→ vérifier service :

```bash
systemctl status auditd
```

---

### Problème fréquent observé

* doublons dans les fichiers rules
* mauvais chemin `/var/log/audit.log` au lieu de `/var/log/audit/audit.log`
* conflit entre syslog et auditd forwarding

---

## 11. Bonnes pratiques

* privilégier `augenrules` pour la persistance
* limiter les règles pour éviter surcharge kernel
* centraliser les logs vers SIEM (Splunk, Wazuh)
* utiliser des clés (`-k`) pour faciliter les recherches
* éviter les règles trop larges (`-w /`)

---

## 12. Conclusion

Auditd constitue la base du monitoring de sécurité Linux. Correctement configuré, il permet :

* audit des accès système
* traçabilité des modifications critiques
* support forensic
* intégration SIEM (Splunk, Wazuh)

---

## Prochaine étape

* Intégration dans Splunk (TA-linux_auditd)
* Création d’un index dédié (`linux_file_integrity`)
* Mise en place de dashboards SOC

---
