# n8n – Automatisation des processus de cybersécurité

Simuler l'envoi d'une alerte JSON avec Postman ou `curl`. Assimiler les notions :  les Webhooks, les API, le JSON, les conditions et les notifications avant de connecter Wazuh ou Splunk.

## 1. Présentation de n8n

n8n est une plateforme d'automatisation qui permet de connecter différentes applications, API et services afin de réaliser automatiquement des tâches.

Dans un environnement informatique, n8n peut notamment être utilisé pour :

- Automatiser des opérations répétitives.
- Collecter et transmettre des informations.
- Connecter des outils de sécurité.
- Déclencher des actions à partir d'événements.
- Faciliter le traitement des alertes de sécurité.
- Réduire les interventions manuelles des équipes techniques.

n8n repose sur la création de workflows, c'est-à-dire des enchaînements d'opérations.

Site officiel : [https://n8n.io](https://n8n.io)

Documentation : [https://docs.n8n.io/](https://docs.n8n.io/)

## 2. Comprendre le fonctionnement de n8n

Un workflow est constitué de plusieurs éléments appelés *nodes* (nœuds).

Chaque nœud réalise une opération précise.

### Les principaux types de nœuds

| Type         | Fonction                                             |
| ------------ | ---------------------------------------------------- |
| Trigger      | Déclenche le workflow                                |
| Webhook      | Reçoit une requête HTTP provenant d'un autre système |
| HTTP Request | Interroge une API                                    |
| Code         | Exécute du JavaScript ou du Python selon le nœud     |
| IF           | Vérifie une condition                                |
| Edit Fields  | Modifie ou organise les données                      |
| Send Email   | Envoie un courrier électronique                      |

Les nœuds sont reliés entre eux pour former un processus automatisé.

### Exemple de fonctionnement

Un SIEM détecte une activité suspecte et génère une alerte.

n8n reçoit cette alerte, examine son niveau de gravité et transmet une notification à l'équipe SOC si elle est considérée comme importante.

## 3. Qu'est-ce qu'un SIEM ?

Un SIEM (*Security Information and Event Management*) est une solution permettant de collecter, centraliser et analyser les événements de sécurité provenant de différentes sources.

Exemples :

- Connexions aux systèmes.
- Échecs d'authentification.
- Alertes antivirus ou EDR.
- Activités réseau suspectes.
- Événements provenant des serveurs.
- Détections de comportements anormaux.

Exemples de solutions SIEM :

- Splunk
- Microsoft Sentinel
- Wazuh
- IBM QRadar
- Elastic Security

Le SIEM détecte les événements et génère des alertes. n8n peut ensuite automatiser certaines opérations associées à ces alertes.

**Différence essentielle :**

Le SIEM assure principalement la collecte, la corrélation et la détection des événements de sécurité.

n8n permet d'automatiser les traitements qui peuvent suivre la détection.

## 4. Exemple de projet : automatisation du traitement d'une alerte SIEM

### Objectif

Créer un workflow n8n qui reçoit une alerte de sécurité provenant d'un SIEM, vérifie sa gravité et transmet une notification à l'analyste SOC.

### Scénario

Le SIEM détecte plusieurs tentatives de connexion échouées sur un serveur.

Il génère une alerte de niveau critique.

Le SIEM transmet automatiquement cette alerte à n8n.

n8n :

1. Reçoit l'alerte.
2. Récupère les informations importantes.
3. Vérifie le niveau de gravité.
4. Déclenche une notification si le niveau est élevé ou critique.
5. Transmet les informations à l'analyste SOC.

### Architecture du workflow

```
       SIEM
        |
        | Alerte de sécurité
        v
   Webhook n8n
        |
        v
   Edit Fields
        |
        v
   IF : Gravité ?
       / \
      /   \
   Élevée  Faible
      |      |
      v      v
 Notification Fin
 SOC
      |
      v
   Analyste SOC
```

## 5. Réalisation pratique du workflow

### Étape 1 – Réception de l'alerte

Ajouter un nœud **Webhook**.

Le Webhook permet à un système externe d'envoyer des données à n8n par une requête HTTP.

Configuration indicative :

- HTTP Method : POST
- Path : `siem-alert`
- Response : réponse automatique ou réponse configurée selon le scénario.

Le SIEM devra envoyer une requête HTTP POST vers l'URL du Webhook.

### Étape 2 – Exemple de données reçues

Pour simuler une alerte SIEM, on peut utiliser le JSON suivant :

```
{
  "alert_id": "SOC-2026-001",
  "timestamp": "2026-11-27T09:30:00Z",
  "source": "Wazuh",
  "severity": "critical",
  "event_type": "multiple_failed_logins",
  "source_ip": "192.0.2.45",
  "destination": "SRV-AD01",
  "description": "Nombreuses tentatives de connexion échouées"
}
```

Ces données sont fictives et servent uniquement à réaliser le TP.

### Étape 3 – Organiser les informations

Ajouter un nœud **Edit Fields**.

Ce nœud permet de sélectionner, renommer ou organiser les champs transmis par le SIEM.

Informations à conserver :

- Identifiant de l'alerte.
- Date et heure.
- Source de l'alerte.
- Gravité.
- Type d'événement.
- Adresse IP source.
- Serveur concerné.
- Description.

### Étape 4 – Vérifier la gravité

Ajouter un nœud **IF**.

Créer une condition sur le champ `severity`.

Exemple :

```
severity = critical
```

Deux branches sont possibles :

- True : l'alerte est critique.
- False : l'alerte n'est pas critique.

Pour aller plus loin, l'étudiant peut également intégrer les alertes de niveau `high`.

### Étape 5 – Envoyer une notification

Sur la branche True, ajouter un nœud **Send Email**.

Exemple de notification :

**Objet :** [ALERTE SOC] Détection critique – SOC-2026-001

Contenu :

```
Une alerte de sécurité critique a été détectée.

Identifiant : SOC-2026-001
Source : Wazuh
Événement : multiple_failed_logins
Adresse IP source : 192.0.2.45
Serveur concerné : SRV-AD01

Description :
Nombreuses tentatives de connexion échouées.

Une analyse par un analyste SOC est nécessaire.
```

La connexion à un serveur SMTP nécessite des credentials configurés dans n8n.

### Étape 6 – Tester le workflow

Pour tester le workflow :

1. Activer le mode d'écoute du Webhook avec **Listen for test event**.
2. Envoyer un événement JSON de test vers l'URL de test du Webhook.
3. Vérifier que les données sont correctement reçues.
4. Vérifier le résultat du nœud IF.
5. Contrôler l'envoi de la notification.

Pour un premier TP, utiliser une requête HTTP depuis l'AttackBox ou un outil comme Postman, sans avoir besoin d'un véritable SIEM.

## 6. Les notions techniques à connaître

### API REST

Une API permet à deux applications de communiquer entre elles.

Elle peut utiliser différentes méthodes HTTP :

| Méthode | Utilisation              |
| ------- | ------------------------ |
| GET     | Lire des informations    |
| POST    | Envoyer des informations |
| PUT     | Modifier une ressource   |
| DELETE  | Supprimer une ressource  |

Dans notre exemple, le SIEM utilise une requête POST pour transmettre une alerte au Webhook n8n.

### JSON

JSON (*JavaScript Object Notation*) est un format d'échange de données utilisé par de nombreuses API.

Exemple :

```
{
  "severity": "critical",
  "source_ip": "192.0.2.45"
}
```

n8n peut lire ces informations et les transmettre aux nœuds suivants.

### Expressions n8n

Les expressions permettent de récupérer dynamiquement les valeurs des données reçues.

Exemple :

```
{{ $json.severity }}
```

Cette expression récupère le contenu du champ `severity`.

### Credentials

Les credentials sont les informations d'authentification utilisées pour accéder aux services externes.

Exemples :

- Identifiants SMTP.
- Clés API.
- Jetons d'accès.
- Identifiants OAuth.

Ils doivent être protégés et ne doivent jamais être inscrits directement dans le code d'un workflow.

## 7. Sécurité de l'automatisation

L'automatisation apporte un gain de temps, mais elle peut également créer de nouveaux risques.

Points de vigilance :

**Protection des Webhooks**

- Ne pas laisser un Webhook sensible accessible sans authentification.
- Utiliser HTTPS.
- Vérifier les données reçues.
- Limiter les sources autorisées.

**Protection des credentials**

- Ne pas inscrire les mots de passe dans le code.
- Limiter les droits des comptes utilisés.
- Protéger les clés API.

**Contrôle des actions**

- Ne pas exécuter automatiquement une action destructive sur la seule base d'une alerte.
- Prévoir une validation humaine pour les opérations sensibles.
- Conserver les journaux d'exécution.

**Séparation des environnements**

- Tester les workflows avant leur mise en production.
- Séparer les environnements de test et de production.
- Limiter les droits des utilisateurs.

## 8. Évolutions possibles du projet

Une fois le workflow de base fonctionnel, plusieurs améliorations peuvent être proposées :

| Évolution                   | Objectif                                            |
| --------------------------- | --------------------------------------------------- |
| Ajout d'un niveau High      | Traiter plusieurs niveaux de gravité                |
| Enrichissement IP           | Interroger une API de renseignement sur les menaces |
| Notification Teams ou Slack | Informer directement l'équipe SOC                   |
| Création d'un ticket        | Enregistrer l'incident dans un outil de suivi       |
| Journalisation              | Conserver les alertes traitées                      |
| Validation humaine          | Faire approuver une action par un analyste          |
| Blocage IP                  | Déclencher une action après validation              |

## 9. Travail demandé

Réaliser un workflow n8n capable de recevoir une alerte SIEM et de transmettre une notification lorsque sa gravité est critique.

**Livrables attendus :**

1. Schéma du workflow.
2. Capture d'écran du workflow terminé.
3. Exemple du JSON reçu.
4. Résultat d'une exécution réussie.
5. Exemple de notification générée.
6. Explication des principaux nœuds utilisés.
7. Identification des risques de sécurité et des mesures de protection.

## 10. Conclusion

n8n permet de mettre en œuvre des automatisations entre les outils d'un système d'information.

Dans un SOC, il peut compléter un SIEM en automatisant certaines tâches répétitives : transmission des alertes, enrichissement des événements, création de tickets ou notification des analystes.

Il ne remplace pas le SIEM et ne se substitue pas à l'analyse humaine. Il constitue un outil d'orchestration et d'automatisation qui facilite le traitement des incidents de sécurité.

**À retenir :**

SIEM = détecter et générer des alertes.

n8n = automatiser les traitements associés.

Analyste SOC = qualifier, décider et piloter la réponse à incident.
