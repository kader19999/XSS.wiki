# **CI\CD à l'aide de Jenkins**       by  `Kader Bagtache`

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

* **Ajout du Composant tMap**: Faites glisser et déposez le composant `tMap` depuis la palette de composants vers la zone de travail du job.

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

![Interface Jenkins](https://github.com/kader19999/XSS/assets/144103372/9bd420b6-f63e-4cc0-a7c6-3820d0175f48)

Pour se connecter tapez votre `user Name` et `mot de passe `créer lors de l'installation  


## Configuration globale des outils

Ensuite, accédez à `Gérer Jenkins` > `Configuration globale des outils`. Faites défiler les avertissements sur la page et cliquez sur `Configuration globale des outils`
Mais avant de commencer assurer d'avoir les plugins nécessaire afin que le déploiement et le build ce passe sans erreurs
* **Plugins nécessaires**:   
*  Blue Ocean 
*  Config file provider
*  Docker
*  Maven Integration
*  Pipeline Maven Intégration

![Jenkins Config](https://github.com/kader19999/XSS/assets/144103372/34d24d5a-9250-4457-b565-d3a12a780d44)

Dans la section `Git`, cliquez sur Ajouter Git et choisissez `JGit` dans le menu déroulant.

![JGit](https://github.com/kader19999/XSS/assets/144103372/05183490-7bae-48f9-948e-4731acaf1094)

Cliquez sur Ajouter Maven. Entrez M3 dans la zone Nom. Cliquez sur Enregistrer

![Maven 3](https://github.com/kader19999/XSS/assets/144103372/2402c9c7-4eee-48a5-a15b-c3d330bd1965)


## Gérer les informations d'identification GIT

Accédez à `Gérer Jenkins` > `Gérer les informations d’identification`

![Mange](https://github.com/kader19999/XSS/assets/144103372/0ada7d90-e0b4-4ca1-b91d-84f0a844257e)

Pour définir un identifiant, cliquez sur **(global)**.

![Global ](https://github.com/kader19999/XSS/assets/144103372/2eceff88-917f-4d5b-84a5-a43c43ddde31)

![config git](https://github.com/kader19999/XSS/assets/144103372/47adc81f-100e-40f0-ab2a-c13e30dc6ec2)

## Including the Jenkins files
Jenkins stocke les fichiers de configuration suivants :
* maven_settings.xml
* jenkins_talend_helper.groovy
* license

Pour le téléchargement je vous invite à consulter le lien suivant : _https://help.talend.com/r/en-US/8.0/software-dev-lifecycle-best-practices-guide_

![image](https://github.com/kader19999/XSS/assets/144103372/74c7f474-a84d-46e0-b199-16075a53ebcd)


Ces fichiers contiennent les informations de connexion pour vos référentiels d'artefacts, les définitions des étapes du pipeline et les informations de licence. Ces fichiers sont référencés dans la configuration de votre pipeline Jenkins. Vous téléchargez chaque fichier sur le serveur Jenkins dans les sections suivantes.
 
## Uploading the maven_settings.xml file
1) Download the maven_settings.xml file from the Downloads tab of the Talend Software Development Life Cycle for Cloud - Best Practices Guide in Talend Help Center.
2) Click Dashboard
3) Navigate to Manage Jenkins > Managed Files.

![image](https://github.com/kader19999/XSS/assets/144103372/6e5f7447-c77f-464e-a5f7-b2d53b40e9da)

4) Click Add a new Config.Select Maven settings.xml.

![image](https://github.com/kader19999/XSS/assets/144103372/ec1f79ad-eb4f-4786-98d6-493ec1bccd9f)

5) At the bottom of the page, enter **maven_settings** for the ID. Click **Next**

![image](https://github.com/kader19999/XSS/assets/144103372/ab98a84e-b94a-4fc4-b7b3-a99e37d7dde6)

6) Copy the content of the `maven_settings.xml` file and replace the default content. Click `Submit`.
<?xml version="1.0" encoding="UTF-8"?>
<settings xmlns="http://maven.apache.org/SETTINGS/1.0.0"
          xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
          xsi:schemaLocation="http://maven.apache.org/SETTINGS/1.0.0 http://maven.apache.org/xsd/settings-1.0.0.xsd">

    <servers>
        <!-- credentials to access the default Nexus releases/snapshots repositories -->
      	<!-- to be used in -DaltdeploymentRepository <id> parameter -->
        <server>
            <id>maven-releases</id>
            <username>admin</username>
            <password>Talend123</password>
        </server>
        <server>
            <id>maven-snapshots</id>
            <username>admin</username>
            <password>Talend123</password>
        </server>
        <server>
            <id>talend-custom-libs-release</id>
            <username>admin</username>
            <password>Talend123</password>
        </server>
        <server>
            <id>talend-custom-libs-snapshot</id>
            <username>admin</username>
            <password>Talend123</password>
        </server>
        <server>
            <id>maven-public</id>
            <username>admin</username>
            <password>Talend123</password>
        </server>
    </servers>
    <profiles>
        <profile>
            <id>talend-ci</id>
<!-- Nexus Settings / Credentials --> 
          	<properties>
              <nexus_host>http://localhost:8081</nexus_host>
          	</properties>
<!-- Nexus Settings / Credentials --> 
            <repositories>
                <repository>
                    <id>central-talend</id>
                    <name>central-talend</name>
                    <url>https://talend-update.talend.com/nexus/content/repositories/libraries/</url>
                    <layout>default</layout>
                </repository>
                <repository>
                    <id>talend.oss.releases</id>
                    <name>central-talend-oss</name>
                    <url>https://artifacts-oss.talend.com/nexus/content/repositories/TalendOpenSourceRelease/</url>
                    <layout>default</layout>
                </repository>
                <repository>
                    <id>central-maven</id>
                    <name>central-maven</name>
                    <url>https://repo1.maven.org/maven2/</url>
                    <layout>default</layout>
                </repository>
<!-- For Nexus / JFrog -->
                <repository>
                    <id>talend-custom-libs-release</id>
                    <name>talend-custom-libs-release</name>
                    <url>${nexus_host}/repository/talend-custom-libs-release/</url>
                    <layout>default</layout>
                </repository>
                <repository>
                    <id>talend-custom-libs-snapshot</id>
                    <name>talend-custom-libs-snapshot</name>
                    <url>${nexus_host}/repository/talend-custom-libs-snapshot/</url>
                    <layout>default</layout>
                </repository>
                <repository>
                    <id>maven-public</id>
                    <name>maven-public</name>
                    <url>${nexus_host}/repository/maven-public/</url>
                    <layout>default</layout>
                </repository>
<!-- For Nexus / JFrog -->
            </repositories>
            <pluginRepositories>
                <pluginRepository>
                    <id>central-maven</id>
                    <name>central-maven</name>
                    <url>https://repo1.maven.org/maven2/</url>
                    <layout>default</layout>
                </pluginRepository>
                <pluginRepository>
                    <id>talend.oss.releases</id>
                    <name>central-talend-oss</name>
                    <url>https://artifacts-oss.talend.com/nexus/content/repositories/TalendOpenSourceRelease/</url>
                    <layout>default</layout>
                </pluginRepository>
                <pluginRepository>
                    <id>central-talend</id>
                    <name>central-talend</name>
                    <url>https://talend-update.talend.com/nexus/content/repositories/libraries/</url>
                    <layout>default</layout>
                </pluginRepository>
<!-- For Nexus / JFrog -->
                 <pluginRepository>
                    <id>talend-custom-libs-release</id>
                    <name>talend-custom-libs-release</name>
                    <url>${nexus_host}/repository/talend-custom-libs-release/</url>
                    <layout>default</layout>
                </pluginRepository>
                <pluginRepository>
                    <id>maven-public</id>
                    <name>maven-public</name>
                    <url>${nexus_host}/repository/maven-public/</url>
                    <layout>default</layout>
              </pluginRepository>
<!-- For Nexus / JFrog -->
            </pluginRepositories>
        </profile>
    </profiles>
    <activeProfiles>
        <activeProfile>talend-ci</activeProfile>
    </activeProfiles>
</settings>



![image](https://github.com/kader19999/XSS/assets/144103372/09046238-1df8-492a-99aa-9deba1dda55c)

## Uploading the jenkins_talend_helper.groovy file
1) Click `Add a new Config`.
2) Select `Groovy file` from the list

![Groovy](https://github.com/kader19999/XSS/assets/144103372/7b924800-be5a-4d3e-ad30-9a0e9d19124a)

3) Enter `jenkins_talend_helper` for the ID. Click `Next`.
4) Replace the default content with the `jenkins_talend_helper.groovy `file content. You can also download the file from the Downloads tab of the Talend Software Development Life Cycle for Cloud - Best Practices Guide in Talend Help Center.

![groovy file](https://github.com/kader19999/XSS/assets/144103372/7f46247c-3285-4936-b4f7-05f992b38462)

## Uploading the license file
1) Click `Add a new Config`.
2) Select `Custom fil`e. Enter license for the ID

![image](https://github.com/kader19999/XSS/assets/144103372/9fc346ba-54ff-41ed-bd49-235e15b07923)

3) Replace the default content with the license file content, located at _C:\Talend\8.0.1\license_.

![image](https://github.com/kader19999/XSS/assets/144103372/898d612b-a2df-4ae5-81f7-f590da64f999)


4) Click `Submit`.
5) You have successfully completed the process of uploading the configuration files required for pipeline set up. After completion, you should see the `Config File Management` screen, as shown below.

![File Manangement](https://github.com/kader19999/XSS/assets/144103372/3678650d-eb34-4f70-96c8-81d9410c840d)

## Creating your first pipeline

1) En exécutant ce script, vous envoyez une requête HTTP à Jenkins pour créer un nouveau pipeline en utilisant la configuration définie dans le fichier jenkins_pipeline_simple.xml. Assurez-vous que le fichier XML est correctement formaté et contient la configuration souhaitée pour votre pipeline Jenkins
Exécuter ce script pour créer votre premier pipeline 

![image](https://github.com/kader19999/XSS/assets/144103372/68251f83-e076-4252-af69-9b373abe2f31)

`curl --location -g --request POST --header "Content-Type: application/xml" --data-binary @jenkins_pipeline_simple.xml -O http://jAdmin:116e57f675cb203af0c503243f74eb75d4@localhost:8080/createItem?name=DeployjobQA`

![image](https://github.com/kader19999/XSS/assets/144103372/5ae75121-e096-485a-afe5-710edf51b5a0)
 
![image](https://github.com/kader19999/XSS/assets/144103372/c733f473-a873-4fdd-9e84-ebec2d9cd146)

2) Return to the Jenkins page. To generate a Jenkins authentication token, click jAdmin in the top right corner of the page, then click Configure. In the API Token section, click Add new Token, enter a name, and click Generate.

![image](https://github.com/kader19999/XSS/assets/144103372/c2474cfa-d0bf-4b7c-b90c-b56c6c01be95)

3) Copy the generated token and save it for later use.

## Customizing the pipeline
1) Click t`he DeployjobQA` pipeline on the Jenkins home page.
2) Next, select Build with Parameters from the menu on the left side of the page. Configure the parameters either by selecting them from the drop-down list or by entering the values as required.

![image](https://github.com/kader19999/XSS/assets/144103372/3b2d49d3-ca7e-4f5d-9ba3-486bc2547368)

The parameters you need to configure are listed below:

`* CI_BUILDER_VERSION: 8.0.4`
`* PROJECT_TO_BUILD: CICD_DEMO`
`* JOBS_TO_BUILD: jobs/process/j01_0.1`
`* GIT_PROJECT_LIST: CICD_DEMO;https://github.com/kader19999/CICD_DEMO;main`
`* GIT_CREDENTIALS_ID: git_talend`
`* TALEND_CI_INSTALL_CONFIG: `
`* TALEND_CI_RUN_CONFIG:  -Dlicense.path=license`
`*  -Dtalend.studio.p2.base=https://update.talend.com/Studio/8/base`
`*  -Dtalend.studio.p2.update=https://update.talend.com/Studio/8/updates/latest`
`*  -Dorg.slf4j.simpleLogger.showDateTime=true`
`*  -Dorg.slf4j.simpleLogger.dateTimeFormat=HH:mm:ss,SSS`
`* TALEND_CI_BUILD_OPTIONS: -Dservice.url=https://tmc.eu.cloud.talend.com/inventory`
`* -Dcloud.token=ab-LuSh_RwitaAiY_HPU6XAtjsC_cx2eo1E7o4iV7qh5UJThy_X1X1Yrwd30CVnO`
`* -Dcloud.publisher.screenshot=true`
`* -Dcloud.publisher.environment=default`
`* -Dcloud.publisher.workspace=Personal`
`* MVN_GOALS: clean deploy -Dmaven.test.skip=true -Pcloud-publisher`
`* MVN_EXTRA_PARAMS: `
`* M2_HOME: null`
`* mavenToUse: M3`
`* maven_settings: maven_settings`

* **Important**
* CI_BUILDER_VERSION: enter 8.0.4
* GIT_CREDENTIALS_ID: enter git_talend
* MAVEN_SETTINGS_ID: enter maven_settings

## Blue Ocean
Blue Ocean offre une expérience utilisateur améliorée pour Jenkins, avec une visualisation visuelle des pipelines CI/CD et la possibilité de voir les builds en direct. Cela facilite la surveillance et le dépannage des builds en cours, contribuant ainsi à une gestion plus efficace des projets CI/CD.

* Sur Jenkins consulter `Blue Ocean ` pour voir et suivre les log de build en live en cas d'erreur le build arrête directement en indiquant le problème avec les détails nécessaires. 

![image](https://github.com/kader19999/XSS/assets/144103372/4491c120-95b3-41b7-a2cf-bad4488badba)

* Pour la log voici a quoi ça ressemble 

![image](https://github.com/kader19999/XSS/assets/144103372/fb16211c-8fd1-447b-9848-4dfc21e1dcbe)


# Contact 
Email:`bagtache99@gmail.com`

