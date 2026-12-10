---
license: © 2026 Tom Avenel under 󰵫  BY-SA 4.0
title: TP Optimisation et accélération des pipelines GitLab CI/CD
type: cours
sidebar:
  order: 15
---

## Contexte professionnel

À mesure que les projets grandissent, les pipelines CI/CD deviennent plus complexes :

* davantage de tests ;
* davantage de composants à construire ;
* davantage d'analyses de qualité ;
* davantage de validations de sécurité.

Un pipeline qui dure quelques minutes au début d'un projet peut rapidement atteindre plusieurs dizaines de minutes - voir des heures. Cette situation impacte directement :

* la productivité des équipes ;
* la fréquence des livraisons ;
* la rapidité des retours aux développeurs ;
* les coûts d'infrastructure CI/CD.

L'un des rôles essentiels d'un ingénieur CI/CD consiste à optimiser les pipelines afin de réduire leur durée d'exécution sans compromettre leur fiabilité.

GitLab propose plusieurs mécanismes permettant d'améliorer significativement les performances :

* l'exécution parallèle des jobs ;
* l'utilisation intelligente du cache ;
* l'orchestration avancée grâce à `needs`;
* la réduction des transferts inutiles d'artifacts.

Dans cet exercice, vous allez mettre en œuvre ces mécanismes et mesurer leur impact sur les temps d'exécution.

## Objectifs pédagogiques

À l'issue de cet exercice, vous serez capable de :

* Exécuter plusieurs jobs en parallèle.
* Comprendre le fonctionnement de `parallel`.
* Optimiser le téléchargement des dépendances avec le cache.
* Réduire les temps d'attente entre les stages grâce à `needs`.
* Choisir entre cache et artifacts selon le besoin.
* Identifier les principaux facteurs ralentissant un pipeline.

## Compétences visées

* GitLab CI/CD avancé
* Optimisation des pipelines
* Performance DevOps
* Gestion des dépendances
* Industrialisation logicielle

## Contexte de l'exercice

Votre entreprise dispose d'une plateforme de développement composée de plusieurs microservices.

Le pipeline actuel comporte :

* une phase de build ;
* plusieurs suites de tests ;
* des contrôles de qualité ;
* un déploiement automatisé.

Avec l'augmentation du nombre de développeurs, le temps moyen d'exécution des pipelines devient problématique.

Votre mission consiste à appliquer plusieurs techniques d'optimisation afin de réduire la durée totale des pipelines.

## Partie 1 – Exécuter des jobs en parallèle

### Objectif

Distribuer une charge de travail sur plusieurs exécutions simultanées.

### Comprendre `parallel`

Ajoutez le job suivant et analysez le pipeline généré par Gitlab :

```yaml
stages:
  - test

test:
  stage: test
  image: alpine:3.20
  parallel: 4
  script:
    - echo "Job $CI_NODE_INDEX / $CI_NODE_TOTAL"
```

Le paramètre `parallel: 4` demande à GitLab de créer automatiquement quatre exécutions indépendantes du même job. GitLab génère alors :

```text
test 1/4
test 2/4
test 3/4
test 4/4
```

Chaque instance reçoit les variables `$CI_NODE_INDEX` (Numéro de l'instance) et `$CI_NODE_TOTAL` (Nombre total d'instances).

### Cas d'usage réel

Cette fonctionnalité est particulièrement utile pour :

* répartir des tests automatisés ;
* paralléliser des campagnes de validation ;
* accélérer des analyses de qualité ;
* exécuter plusieurs suites fonctionnelles simultanément.

Le gain de temps peut être considérable lorsque les tests sont nombreux.

## Partie 2 – Optimiser le cache des dépendances

### Objectif

Éviter le téléchargement systématique des dépendances à chaque pipeline.

### Étapes

Créer un fichier de dépendances vers des bibliothèques Ruby pour le projet :

```Gemfile
# Very simple Gemfile for testing CICD

source 'http://rubygems.org'

gem 'rails'
gem 'sqlite3'
```

Créer un pipeline CI/CD avec un cache de dépendances :

```yaml
cache:
  key: $CI_COMMIT_REF_SLUG
  paths:
    - vendor/bundle/
    - node_modules/
  policy: pull-push

install:
  stage: build
  image: ruby:3.3
  cache:
    policy: push
  script:
    - bundle install --path vendor/bundle
```

Dans cet exemple, `vendor/bundle/` et `node_modules/` contiennent les dépendances téléchargées (qui seront donc mises en cache et ne seront pas téléchargées de nouveau à chaque exécution du pipeline).

1. Intégrez le pipeline
2. Lancez une 1e exécution du pipeline
3. Relancez l'étape `install` et comparez les temps d'exécution

### Politique de cache

La politique de cache est gérée par l'instruction `policy`, par exemple : `policy: pull-push`.

 | Politique | YAML | Comportement | Cas d'usage typique |
    |-----------|------|--------------|---------------------|
    | **pull-push** | `policy: pull-push` | Télécharge un cache existant, l'utilise, puis met à jour le cache à la fin du job | Jobs de build qui installent de nouvelles dépendances tout en bénéficiant du cache existant |
    | **push** | `policy: push` | Crée ou met à jour le cache, sans tenter de télécharger un cache existant | Jobs dédiés à l'installation des dépendances (ex. `npm install`, `pip install`) |
    | **pull** | `policy: pull` | Lit un cache existant sans jamais le modifier | Linting, tests, analyse statique — tout job qui consomme le cache sans y ajouter de nouvelles entrées |

## Partie 3 – Réduire les temps d'attente avec `needs`

### Objectif

Supprimer les blocages inutiles entre stages.

### Analyse

Ajoutez :

```yaml
stages:
  - build
  - test
  - lint
  - deploy

build:
  stage: build
  image: alpine:3.20
  script:
    - echo "Build"

unit-tests:
  stage: test
  image: alpine:3.20
  needs: [build]
  script:
    - echo "Tests unitaires"

lint:
  stage: lint
  image: alpine:3.20
  needs: [build]
  script:
    - echo "Linting"

deploy:
  stage: deploy
  image: alpine:3.20
  needs:
    - unit-tests
    - lint
  script:
    - echo "Deploy"
```

Sans `needs`, GitLab attend la fin complète de chaque stage :

```text
Build
 ↓
Tous les tests
 ↓
Tous les jobs lint
 ↓
Deploy
```

Avec `needs`, le pipeline est optimisé et les jobs démarrent dès que leurs dépendances sont satisfaites. Cette technique est aujourd'hui largement utilisée dans les pipelines de grande taille :

```text
        Build
       /     \
Unit Tests   Lint
       \     /
        Deploy
```

### Étapes

1. Créez une 1e version du pipeline sans `needs` et analysez l'exécution du pipeline.
2. Créez une 2nde version du pipeline en ajoutant les instructions `needs` et analysez l'exécution du pipeline.

## Optimisations courantes en entreprise

* **Fractionner les tests** : préférer 4 jobs de 5 minutes à 1 job de 20 minutes
* **Réduire les artifacts** en ne transmettant que les fichiers réellement nécessaires.
* **Utiliser des images légères** (`alpine`, `slim`)
* **Exploiter les caches conditionnels** basés sur les clés de cache : `package-lock.json`, `composer.lock`, `pom.xml`, … afin d'invalider automatiquement les caches lorsqu'une dépendance change.

## Questions de validation

1. Quelle différence entre `needs` et `dependencies` ?
2. Quand utiliser `cache: policy: pull` ?
3. Que se passe-t-il si un job `parallel: 4` a besoin d'artifacts ?

:::correction

1. `needs` déclenche un job dès que les jobs listés sont terminés (sans attendre la fin du stage). `dependencies` contrôle quels artifacts sont téléchargés mais attend la fin du stage.
2. `pull` sans push est utile pour les jobs qui lisent seulement le cache sans l'écrire (ex : linting). Évite la contention d'écriture.
3. Chaque instance parallèle exécute le même script avec `$CI_NODE_INDEX` variant de 1 à 4. Elles partagent artifacts entrants mais produisent des artifacts distincts en sortie.

:::
