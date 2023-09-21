# **CI\CD à l'aide de Jenkins** 

# Introduction  

La mise en place d'un pipeline CI/CD (Continuous Integration/Continuous Deployment) à l'aide de Jenkins est une pratique essentielle dans le développement logiciel moderne. CI/CD vise à automatiser le processus de développement, de tests et de déploiement de logiciels, ce qui permet une livraison plus rapide, plus fiable et plus efficace des applications.

# Concepts clés du CI/CD à l'aide de Jenkins

* `1. Continuous Integration (CI)` : La CI est la première étape du pipeline. Elle consiste à intégrer fréquemment le code source dans un référentiel partagé (comme Git).
* `2. Continuous Deployment (CD) `: La CD fait référence à la livraison continue du logiciel aux environnements de production. Cela signifie que dès qu'une nouvelle version du logiciel passe avec succès les tests automatisés, elle peut être déployée en production sans intervention humaine.
* `3. Jenkins `: Jenkins est un outil open source populaire utilisé pour automatiser les tâches de CI/CD. Il offre une interface web conviviale pour configurer et gérer des pipelines de construction, de test et de déploiement.
* `4. Pipeline Jenkins `: Un pipeline Jenkins est une série d'étapes et de tâches automatisées qui représentent le flux de travail complet de la CI/CD. Les pipelines Jenkins peuvent être définis en utilisant le code (généralement en utilisant la syntaxe Groovy) pour une gestion plus reproductible et une collaboration simplifiée
* `5. Déclencheurs `: Les déclencheurs sont des événements qui déclenchent l'exécution d'un pipeline Jenkins.
* `6. Environnements `: Les pipelines Jenkins sont souvent configurés pour déployer des applications dans différents environnements, tels que le développement, la préproduction et la production.

# Outils et Technologies

*  Talend Studio version 8(Assurer d'avoir de Java 11) 
*  Jenkins
*  GitHub 
*  TMC (Talend Management Cloud)

# Application Numérique

La mise d'un processus CICD passe par plusieurs étapes, dans cette partie je vais vous détailler chaque partie avec des démos pour bien comprendre 

# Étape 1 : Création d'un Référentiel Git & générer le Token 
* La mise en place d'un pipeline CI/CD (Continuous Integration/Continuous Deployment) à l'aide de Jenkins est une pratique essentielle dans le développement logiciel moderne. CI/CD vise à automatiser le processus de développement, de tests et de déploiement de logiciels, ce qui permet une livraison plus rapide, plus fiable et plus efficace des applications.
* La génération d'un token d'accès est souvent nécessaire lorsque vous souhaitez autoriser des applications ou des services tiers à accéder à votre référentiel Git en votre nom
* Voici une image qui résume l'opération de création de repository GitHub

![Création de référentiel](https://github.com/kader19999/XSS/assets/144103372/939c98f9-df08-4bb2-98be-ead4c7e2c3fd)

* Pour générer le Token(Jeton d'accès) voici une image démonstrative 

![Générer le token](https://github.com/kader19999/XSS/assets/144103372/847754c2-ab93-45fb-a6f3-6e8e42c65c8e)

# Étape 2 : Préparer l'environnement sur la TMC (Création de projet + Générer le jeton d'accès pour la TMC) 
* La création d'un projet sur la plateforme TMC (Talend Management Console) et l'association de ce projet à un référentiel Git sont des étapes importantes pour la gestion et le suivi des projets de développement Talend. Voici comment vous pouvez procéder, par exemple dans mon cas mon url est le suivant : `https://github.com/kader19999/CD_CI.git `

![Création de projet sur la TMC](https://github.com/kader19999/XSS/assets/144103372/e5cece6d-8f16-4e96-a04f-7f5229fb7e4d)

 **Token de la TMC**
* La génération d'un token d'accès dans la Talend Management Console (TMC) est une étape essentielle pour autoriser des applications, des services ou des scripts à interagir avec la TMC. Voici comment générer un token dans la TMC en résumé :

![Token de la TMC](https://github.com/kader19999/XSS/assets/144103372/e6701ee8-4923-4524-8bb6-bf872e6af84c)

# Étape 3 : Configuration de studio et création de job de test
* Pour configurer Talend Studio afin de se connecter à la Talend Management Console (TMC) et visualiser les projets créés sur la TMC, suivez ces étapes suivantes:

![Lancement de studio](https://github.com/kader19999/XSS/assets/144103372/fbc83e41-cdf9-4789-8297-3ab81cd82e09)

 
* Un job de test simple avec les composants `tRowGenerator`, `tMap`, et `tLogRow `est un exemple courant dans Talend pour effectuer des tests, des transformations de données et afficher les résultats. Voici comment vous pouvez créer un tel job :
* **Création d'un Job** : Ouvrez Talend Studio et créez un nouveau job en sélectionnant **"File" (Fichier)** > **"New" (Nouveau) **> **"Job" (Job)**.

* **Ajout du Composant tRowGenerator :** Faites glisser et déposez le composant `tRowGenerator` depuis la palette de composants vers la zone de travail du job.

* **Configurer le tRowGenerator** : Double-cliquez sur le composant `tRowGenerator` pour ouvrir ses paramètres. Vous pouvez spécifier les colonnes de données que vous souhaitez générer, les valeurs initiales, les expressions, etc.

* **Ajout du Composant tMap **: Faites glisser et déposez le composant `tMap` depuis la palette de composants vers la zone de travail du job.

* **Configurer le tMap :** Double-cliquez sur le composant tMap pour ouvrir son éditeur. Dans le tMap, vous pouvez effectuer des transformations de données, renommer des colonnes, filtrer des données, etc.

* **Connectez tRowGenerator à tMap :** Utilisez la fonction "**Drag and Connect**" (Faire glisser et connecter) pour connecter la sortie du tRowGenerator à l'entrée du tMap.

* **Ajout du Composant tLogRow :** Faites glisser et déposez le composant `tLogRow` depuis la palette de composants vers la zone de travail du job.

* **Connectez tMap à tLogRow :** Utilisez la fonction "Drag and Connect" pour connecter la sortie du `tMap` à l'entrée du `tLogRow`.

* **Configurer tLogRow :** Double-cliquez sur le composant `tLogRow` pour ouvrir ses paramètres. Vous pouvez sélectionner les colonnes que vous souhaitez afficher dans la console de sortie lors de l'exécution du job.

* **Enregistrez et Exécutez le Job :** Enregistrez votre job et exécutez-le pour voir les résultats dans la console de sortie. Vous devriez voir les données générées par `tRowGenerator`, les transformations effectuées par `tMap`, et les données affichées par `tLogRow.

Donc voici à quoi  se ressemble le job obtenu: 

![JOB CI_CD](https://github.com/kader19999/XSS/assets/144103372/5ed0f6c3-ad65-439d-b00c-0d90ad3af88d)

# Étape 4 : Commit et le push 
En résumé, le `"commit"` consiste à sauvegarder localement les modifications de votre code source, tandis que le `"push" `consiste à télécharger ces modifications vers un référentiel Git distant pour les partager avec d'autres développeurs. Cela garantit que votre code est toujours à jour et accessible à toute l'équipe, facilitant ainsi la collaboration et la gestion des versions dans Talend.
* Commit:
Un "commit" est l'action de sauvegarder les modifications apportées à un job ou à un projet dans un référentiel Git local.
Lorsque vous effectuez un commit, vous créez une nouvelle version (commit) de votre code source. Chaque commit est accompagné d'un message descriptif qui explique les modifications apportées.
Les commits servent à garder une trace de l'historique des modifications effectuées sur votre code source, ce qui facilite la collaboration et la gestion des versions.

* Push:
Un "push" est l'action de télécharger (pousser) les commits effectués localement vers un référentiel Git distant, tel que celui hébergé sur une plateforme comme GitHub, GitLab, ou Bitbucket.
Lorsque vous effectuez un push, vous mettez à jour le référentiel distant avec les derniers commits que vous avez effectués localement. Cela permet aux autres membres de l'équipe d'accéder aux modifications que vous avez apportées.
Le push est essentiel pour la collaboration en équipe, car il permet à tous les membres de travailler sur la même base de code partagée.

Voici ce qu'il faut faire pour effectuer cette opération: 

![Commit & Push](https://github.com/kader19999/XSS/assets/144103372/9225176f-45a0-4db3-b987-90b49776eaa5)

# Étape 5 : Jenkins

* **Jenkins** simplifie le processus de développement logiciel en automatisant des tâches essentielles telles que la construction, les tests et le déploiement, ce qui contribue à accélérer le développement, à améliorer la qualité du code et à faciliter la collaboration au sein des équipes de développement.

* Pour installation de Jenkins je mis a votre disposition l'url suivant : _https://www.jenkins.io/doc/book/installing/windows/_

## Configuration de Jenkins

Pour accéder au serveur Jenkins, lancez un navigateur et saisissez _http://localhost:8080_




