---
license: © 2026 Tom Avenel under 󰵫  BY-SA 4.0
title: Théorie — Tests, Qualité de code et SonarQube
type: cours
sidebar:
  order: 17
---

## Objectifs pédagogiques

À l'issue de cette séquence, vous serez capable de :

* Structurer une stratégie de tests dans un pipeline GitLab CI/CD.
* Utiliser des services Docker (PostgreSQL, MySQL, Redis, MongoDB, etc.) pour exécuter des tests d'intégration.
* Produire des rapports exploitables par GitLab (JUnit, couverture de code, qualité de code).
* Intégrer des contrôles de sécurité automatisés (SAST, DAST, Dependency Scanning, Container Scanning).
* Mettre en œuvre une analyse continue de la qualité logicielle avec SonarQube.
* Interpréter un rapport SonarQube et configurer des règles de qualité adaptées.
* Optimiser les temps d'exécution grâce à la parallélisation et aux matrices de tests.

## Pourquoi automatiser les tests dans la CI/CD ?

Dans une démarche DevOps ou DevSecOps, chaque modification du code doit être vérifiée rapidement afin de détecter les régressions le plus tôt possible.

Un pipeline de qualité permet de :

* détecter les erreurs avant la mise en production ;
* garantir un niveau minimal de qualité ;
* mesurer l'évolution de la dette technique ;
* sécuriser les déploiements ;
* fournir un retour rapide aux développeurs.

Une équipe qui attend plusieurs heures pour connaître le résultat d'un test perd en efficacité. L'objectif est de disposer d'une boucle de feedback courte et fiable.

## La pyramide des tests

Tous les tests n'ont pas le même coût d'exécution ni le même objectif.

```text
        ┌───────────┐
        │    E2E    │
        │ End-to-End│
        ├───────────┤
        │ Intégration│
        ├───────────┤
        │ Unitaires │
        └───────────┘
```

### Tests unitaires

Les tests unitaires vérifient le comportement d'une fonction, d'une méthode ou d'un composant isolé.

Caractéristiques :

* très rapides ;
* nombreux ;
* exécutés à chaque commit ;
* peu dépendants de l'environnement.

Exemples :

* PHPUnit
* PyTest
* JUnit
* Go Test

### Tests d'intégration

Les tests d'intégration vérifient les interactions entre plusieurs composants :

* application ↔ base de données ;
* API ↔ système de cache ;
* microservices entre eux.

Ils nécessitent généralement des dépendances externes.

### Tests End-to-End (E2E)

Les tests E2E reproduisent un parcours utilisateur complet :

* authentification ;
* ajout d'un produit ;
* validation d'une commande ;
* génération d'un document.

Ils sont :

* plus lents ;
* plus coûteux ;
* exécutés moins fréquemment.

## Organisation d'un pipeline de qualité

Une structure fréquemment utilisée est :

```yaml
stages:
  - lint
  - test
  - quality
  - security
  - e2e
```

### Stage lint

Contrôles rapides :

* formatage ;
* conventions de code ;
* analyse syntaxique ;
* vérifications simples.

Exemples :

* ESLint
* PHP-CS-Fixer
* Ruff
* Checkstyle

### Stage test

Exécution des :

* tests unitaires ;
* tests d'intégration.

Ce stage est généralement parallélisé.

### Stage quality

Analyse approfondie :

* couverture ;
* duplication ;
* qualité du code ;
* dette technique ;
* SonarQube.

### Stage security

Contrôles de sécurité :

* SAST ;
* Dependency Scanning ;
* Container Scanning ;
* Secret Detection ;
* DAST.

### Stage E2E

Validation fonctionnelle complète de l'application.

## Utiliser des services Docker dans GitLab CI/CD

### Principe

Le mot-clé `services:` permet de démarrer un ou plusieurs conteneurs accessibles pendant l'exécution d'un job.

L'application peut alors dialoguer avec :

* une base PostgreSQL ;
* une base MySQL ;
* un serveur Redis ;
* Elasticsearch ;
* MongoDB ;
* LocalStack ;
* etc.

Chaque service dispose d'un nom réseau (hostname) défini par son alias.

### Exemple : PostgreSQL

```yaml
integration-tests:
  image: python:3.12

  services:
    - name: postgres:16-alpine
      alias: db

  variables:
    POSTGRES_USER: app
    POSTGRES_PASSWORD: $PG_PASSWORD
    POSTGRES_DB: test_db
```

Connexion de l'application :

```text
db:5432
```

Le hostname correspond à l'alias défini dans le service.

### Exemple : MySQL

```yaml
services:
  - name: mysql:8.0
    alias: mysql
```

Connexion :

```text
mysql:3306
```

### Exemple : Redis

```yaml
services:
  - name: redis:7-alpine
    alias: redis
variables:
  REDIS_HOST: redis
```

Connexion :

```text
redis:6379
```

### Exemple : MongoDB

```yaml
services:
  - name: mongo:7
    alias: mongo
```

### Plusieurs services simultanément

Un job peut lancer plusieurs dépendances :

```yaml
services:
  - name: postgres:16-alpine
    alias: db

  - name: redis:7-alpine
    alias: cache

  - name: localstack/localstack:3
    alias: s3
    command: ["-e", "S3"]
```

Cette approche est particulièrement utile pour les architectures microservices.

## Les rapports de tests GitLab

GitLab sait interpréter plusieurs formats standardisés et les afficher directement dans l'interface.

### Rapport JUnit

Le format JUnit est devenu un standard de facto pour les résultats de tests.

Gitlab utilise l'instruction `reports.junit` :

```yaml
artifacts:
  reports:
    junit: report.xml
```

```yaml
unit-tests:
  script:
    - npm test -- --reporter=junit --reporter-options output=junit.xml
  artifacts:
    reports:
      junit: junit.xml
```

```yaml
phpunit:
  script:
    - php artisan test --log-junit report.xml
  artifacts:
    reports:
      junit: report.xml
```

GitLab affiche alors :

* le nombre de tests exécutés ;
* les succès ;
* les échecs ;
* les tests ignorés ;
* l'historique d'exécution.

#### Bénéfices du format JUnit

* compatible avec la plupart des frameworks ;
* visualisation native dans GitLab ;
* intégration dans les Merge Requests ;
* suivi historique des résultats.

### Couverture de code

La couverture mesure quelle proportion du code est exécutée par les tests.

Gitlab utilise l'instruction `coverage_report` :

```yaml
artifacts:
  reports:
    coverage_report:
      coverage_format: cobertura
      path: coverage.xml
```

```yaml
coverage:
  script:
    - npm test -- --coverage --coverageReporters=cobertura
  artifacts:
    reports:
      coverage_report:
        coverage_format: cobertura
        path: coverage/cobertura-coverage.xml
```

```yaml
phpunit:
  script:
    - php artisan test --coverage-clover=coverage.xml
  artifacts:
    paths:
      - coverage.xml
  coverage: '/^\s*Lines:\s*(\d+(?:\.\d+)?)%/'
```

La regex extrait le % de couverture depuis la sortie du framework de test.

GitLab peut :

* afficher la couverture dans les Merge Requests ;
* comparer deux branches ;
* produire des badges de couverture.

#### Interpréter la couverture

Une couverture élevée ne garantit pas l'absence de bugs.

Exemple :

| Couverture | Interprétation      |
| ---------- | ------------------- |
| 40 %       | Risque important    |
| 70 %       | Correct             |
| 80 %+      | Bon niveau          |
| 100 %      | Rarement nécessaire |

L'objectif est de tester les comportements critiques plutôt que de maximiser artificiellement le pourcentage.

## Tests de performance

### k6 (Grafana)

```yaml
load-test:
  image: grafana/k6:latest
  script:
    - k6 run --summary-export=summary.json load-test.js
  artifacts:
    paths:
      - summary.json
```

### Sitespeed.io

```yaml
sitespeed:
  image: sitespeedio/sitespeed.io:latest
  script:
    - sitespeed.io --outputFolder sitespeed-results https://$CI_ENVIRONMENT_URL
  artifacts:
    paths:
      - sitespeed-results/
```

## Matrices de tests - parallélisation des environnements de tests

Une matrice permet de tester plusieurs environnements simultanément.

Exemple conceptuel :

```text
Node.js 18
Node.js 20
Node.js 22
```

Chaque version est exécutée dans un job distinct.

Cas d'usage :

* compatibilité multi-version ;
* validation multi-OS ;
* tests multi-base de données.

```yaml
unit-tests:
  stage: test
  image: node:$VERSION
  parallel:
    matrix:
      - VERSION: ["18", "20", "22"]
  script:
    - npm ci
    - npm test
```

```yaml
phpunit:
  stage: test
  image: php:$VERSION
  parallel:
    matrix:
      - VERSION: ["8.1", "8.2", "8.3"]
  script:
    - php artisan test
```

Génère 3 jobs parallèles, un par version.

## Analyse de qualité de code

GitLab peut afficher les résultats d'outils de qualité au format CodeClimate.

Gitlab utilise l'instruction `reports.codequality` :

```yaml
artifacts:
  reports:
    codequality: gl-code-quality-report.json
```

```yaml
code_quality:
  image: registry.gitlab.com/gitlab-org/ci-cd/codequality:latest
  script:
    - /codequality-runner .
  artifacts:
    reports:
      codequality: gl-code-quality-report.json
```

Les problèmes apparaissent directement dans la Merge Request.

Exemples :

* duplication ;
* complexité excessive ;
* variables inutilisées ;
* conventions de codage non respectées.

## Sécurité intégrée aux pipelines

### SAST

Le SAST (*Static Application Security Testing*) analyse le code source sans l'exécuter.

Objectif :

* détecter les vulnérabilités connues ;
* identifier des pratiques dangereuses ;
* réduire les risques avant déploiement.

Exemples :

* injections SQL ;
* exécution de code arbitraire ;
* désérialisation dangereuse.

```yaml
include:
  - template: Security/SAST.gitlab-ci.yml

sast:
  stage: test
```

### Dependency Scanning

Analyse les dépendances du projet :

* bibliothèques Java ;
* paquets npm ;
* modules Python ;
* composants PHP.

Le scanner vérifie les bases de vulnérabilités publiques (CVE).

```yaml
include:
  - template: Security/Dependency-Scanning.gitlab-ci.yml
```

### Container Scanning

Analyse les images Docker :

* paquets vulnérables ;
* bibliothèques obsolètes ;
* versions non corrigées.

Particulièrement utile pour les applications conteneurisées.

```yaml
include:
  - template: Security/Container-Scanning.gitlab-ci.yml

container_scanning:
  stage: test
  variables:
    CS_IMAGE: $CI_REGISTRY_IMAGE:$CI_COMMIT_SHORT_SHA
```

### DAST

DAST scanne une application **en cours d'exécution** pour détecter des vulnérabilités (XSS, injections, headers manquants, etc.). Contrairement au SAST qui analyse le code source, le DAST attaque l'application comme le ferait un hacker.

#### Intégration du template DAST

```yaml
include:
  - template: Security/DAST.gitlab-ci.yml

variables:
  DAST_WEBSITE: https://staging.example.com
  DAST_FULL_SCAN_ENABLED: "true"          # scan complet (pas seulement passif)
```

#### Configuration pour une app avec authentification

```yaml
variables:
  DAST_WEBSITE: https://staging.example.com
  DAST_AUTH_URL: https://staging.example.com/login
  DAST_USERNAME: $DAST_USER               # variable masquée
  DAST_PASSWORD: $DAST_PASS               # variable masquée
  DAST_USERNAME_FIELD: email
  DAST_PASSWORD_FIELD: password
  DAST_AUTH_EXCLUDE_URLS: https://staging.example.com/logout
```

#### Configuration complète pour une app Laravel on-premise

```yaml
include:
  - template: Security/DAST.gitlab-ci.yml

dast:
  stage: security
  variables:
    DAST_WEBSITE: $STAGING_URL            # http://laravel-staging.local
    DAST_FULL_SCAN_ENABLED: "true"
    DAST_AUTH_URL: $STAGING_URL/login
    DAST_USERNAME: $DAST_USER
    DAST_PASSWORD: $DAST_PASS
    DAST_USERNAME_FIELD: email
    DAST_PASSWORD_FIELD: password
    DAST_EXCLUDE_URLS: logout,register,password/*
  artifacts:
    when: always
```

#### Bonnes pratiques DAST

1. **Scanner l'environnement staging** (jamais la production directement sans précaution).
2. **Données de test** : le DAST va soumettre des payloads malveillants — utiliser une base de test.
3. **Exclure les URLs de déconnexion** pour ne pas perdre la session d'analyse.
4. **Full scan occasionnel** (hebdomadaire), scan passif à chaque MR.
5. **Corréler SAST + DAST** : SAST trouve les causes, DAST confirme l'exploitabilité.

## SonarQube : plateforme d'analyse continue

SonarQube centralise :

* la qualité de code ;
* les vulnérabilités ;
* la dette technique ;
* la couverture ;
* la duplication.

Il fournit une vision consolidée de l'état du projet.

### Architecture d'intégration

```text
Développeur
      │
      ▼
GitLab CI/CD
      │
      ▼
Analyse SonarQube
      │
      ▼
Rapport qualité
      │
      ▼
Décision de validation
```

### Configuration du projet

 <!-- interface -->

1. Dans SonarQube : créer un projet manuellement → générer un token d'analyse.
2. Dans GitLab : **Paramètres > CI/CD > Variables**, ajouter :
   * `SONAR_HOST_URL` = `http://<serveur>:9000`
   * `SONAR_TOKEN` = le token généré (masqué)

### Intégration dans le pipeline GitLab

```yaml
sonarqube:
  stage: quality
  image: sonarsource/sonar-scanner-cli:latest
  script:
    - sonar-scanner \
        -Dsonar.projectKey=$CI_PROJECT_NAME \
        -Dsonar.sources=. \
        -Dsonar.host.url=$SONAR_HOST_URL \
        -Dsonar.login=$SONAR_TOKEN \
        -Dsonar.php.coverage.reportPaths=coverage.xml \
        -Dsonar.exclusions=vendor/**,node_modules/**,public/build/**
  needs:
    - phpunit
  dependencies:
    - phpunit        # récupère l'artifact coverage.xml
```

### Métriques principales

* **Bugs** : défauts susceptibles de provoquer un comportement incorrect. Exemples : division par zéro, valeur non initialisée, condition impossible.
* **Vulnérabilités** : failles de sécurité potentielles : injection SQL, XSS, exécution de commandes, gestion incorrecte des secrets.
* **Code Smells** : le code fonctionne mais présente des défauts de conception : méthode trop longue, duplication, complexité excessive, mauvaise lisibilité.
* **Couverture** : Mesure la part du code exécutée par les tests automatisés.
| **Duplication** : Blocs de code répétés (>3% = warning)

### Les Quality Gates

Le Quality Gate représente la politique qualité du projet.

Exemples de règles :

| Condition                  | Résultat |
| -------------------------- | -------- |
| Nouveau bug > 0            | Échec    |
| Nouvelle vulnérabilité > 0 | Échec    |
| Couverture < 80 %          | Alerte   |
| Duplication > 3 %          | Alerte   |

GitLab peut bloquer le merge si le pipeline échoue :
**Paramètres > Requêtes de fusion > Les pipelines doivent réussir**.  <!-- interface -->

## Bonnes pratiques

* **Environnement reproductible** : utiliser les mêmes images Docker en développement, en intégration continue et en préproduction.
* **Tests déterministes** : éviter les tests aléatoires (*flaky tests*). Un pipeline doit produire le même résultat pour les mêmes entrées.
* **Isoler les dépendances** : chaque exécution doit disposer d'une base vierge, d'un cache contrôlé et d'un environnement prévisible.
* **Bloquer les régressions de qualité** : mettre en place un seuil minimal de couverture, un Quality Gate SonarQube, des scans de sécurité systématiques et une validation obligatoire des Merge Requests.
* **Conserver les rapports** : toujours publier les rapports même en cas d'échec. Sans rapport, l'analyse d'un incident devient beaucoup plus difficile :

```yaml
artifacts:
  when: always
```

## Synthèse

Une stratégie de qualité moderne repose sur plusieurs niveaux complémentaires :

* **tests unitaires** pour valider rapidement le code ;
* **tests d'intégration** pour vérifier les interactions ;
* **tests E2E** pour valider les parcours utilisateurs ;
* **analyses de qualité** pour maîtriser la dette technique ;
* **contrôles de sécurité** pour réduire les vulnérabilités ;
* **SonarQube** pour centraliser les indicateurs et appliquer une politique qualité cohérente.

L'objectif n'est pas seulement de détecter les erreurs, mais d'empêcher leur introduction dans les branches de référence et les environnements de production.

## Quiz de validation des acquis

1. Quel est le rôle du mot-clé `services:` dans GitLab CI/CD ?
2. Quel rapport permet d'afficher les résultats de tests dans GitLab MR ?
3. Quelle commande PHPUnit génère un rapport coverage XML ?
4. Qu'est-ce qu'un Quality Gate SonarQube ?
5. Comment transmettre le fichier `coverage.xml` entre le job phpunit et le job SonarQube ?

:::correction

1. Lancer un conteneur Docker supplémentaire accessible par hostname (ex: MySQL, Redis) pendant le job.
2. `artifacts:reports:junit` — GitLab affiche succès/échecs dans l'onglet Tests et la MR.
3. `php artisan test --coverage-clover=coverage.xml`
4. Un ensemble de conditions (bugs, vulnérabilités, couverture) qui bloquent ou avertissent si elles ne sont pas respectées.
5. Via un artifact : `artifacts:paths: [coverage.xml]` dans phpunit, `dependencies: [phpunit]` dans SonarQube.

:::

## Exemples complets

### Pipeline de test complet

```yaml
stages:
  - test
  - security

variables:
  POSTGRES_PASSWORD: $PG_PASSWORD

# Tests unitaires Go
unit-go:
  stage: test
  image: golang:1.22-alpine
  script:
    - go test -v -coverprofile=coverage.out ./... -json > report.json
  artifacts:
    reports:
      junit: report.json
      coverage_report:
        coverage_format: cobertura
        path: coverage.out

# Tests d'intégration Python + PostgreSQL
integration-python:
  stage: test
  image: python:3.12
  services:
    - name: postgres:16-alpine
      alias: db
  variables:
    DATABASE_URL: postgresql://app:$PG_PASSWORD@db:5432/testdb
  script:
    - pip install -r requirements.txt
    - pytest --junitxml=pytest.xml
  artifacts:
    reports:
      junit: pytest.xml

# SAST (tous langages détectés)
include:
  - template: Security/SAST.gitlab-ci.yml

sast:
  stage: security
  artifacts:
    when: always
```

### Pipeline PHP/Laravel avec tests et SonarQube

Exemple de configuration SonarQube pour un projet PHP/Laravel :

* Le scanner détecte automatiquement PHP.
* Pour la couverture : activer Xdebug ou PCOV dans le pipeline.
* Générer le rapport avec `php artisan test --coverage-clover=coverage.xml`.
* Ajouter `--coverage-html=coverage/` pour un rapport HTML (optionnel).
* Exclure les dossiers générés : `vendor/`, `node_modules/`, `storage/framework/`.

```yaml
stages:
  - test
  - quality

variables:
  MYSQL_ROOT_PASSWORD: $DB_PASSWORD
  MYSQL_DATABASE: laravel_test

# PHPUnit avec MySQL
phpunit:
  stage: test
  image: php:8.2
  services:
    - name: mysql:8.0
      alias: mysql
  variables:
    DB_HOST: mysql
    DB_DATABASE: laravel_test
    DB_USERNAME: root
    DB_PASSWORD: $DB_PASSWORD
  before_script:
    - apt-get update && apt-get install -y libzip-dev wait-for-it
    - docker-php-ext-install pdo pdo_mysql
    - cp .env.ci .env
    - composer install --no-interaction
    - php artisan key:generate
    - wait-for-it mysql:3306 -t 60
    - php artisan migrate --force
  script:
    - php artisan test --coverage-clover=coverage.xml --log-junit report.xml
  artifacts:
    reports:
      junit: report.xml
    paths:
      - coverage.xml
    when: always
  coverage: '/^\s*Lines:\s*(\d+(?:\.\d+)?)%/'

# Lint PHP
php-cs-fixer:
  stage: quality
  image: php:8.2
  before_script:
    - composer install
  script:
    - ./vendor/bin/php-cs-fixer fix --dry-run --diff
  allow_failure: true

# SonarQube
sonarqube:
  stage: quality
  image: sonarsource/sonar-scanner-cli:latest
  script:
    - sonar-scanner
        -Dsonar.projectKey=$CI_PROJECT_NAME
        -Dsonar.host.url=$SONAR_HOST_URL
        -Dsonar.login=$SONAR_TOKEN
        -Dsonar.php.coverage.reportPaths=coverage.xml
        -Dsonar.exclusions=vendor/**,node_modules/**
  needs:
    - phpunit
  dependencies:
    - phpunit
```
