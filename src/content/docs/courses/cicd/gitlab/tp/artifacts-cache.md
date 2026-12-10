---
license: © 2026 Tom Avenel under 󰵫  BY-SA 4.0
title: TP Optimiser les pipelines GitLab avec les Artifacts et le Cache
type: cours
sidebar:
  order: 12
---

## Contexte professionnel

Dans les environnements de développement modernes, les pipelines CI/CD sont exécutés plusieurs dizaines, voire plusieurs centaines de fois par jour. Chaque exécution implique souvent le téléchargement de dépendances, la compilation d'applications, l'exécution de tests et la génération d'artefacts de déploiement.

Sans mécanisme d'optimisation, ces opérations augmentent significativement les temps d'exécution et la consommation de ressources de l'infrastructure CI/CD.

GitLab met à disposition deux mécanismes complémentaires permettant d'améliorer les performances et le partage de données :

* **Les artifacts**, utilisés pour transmettre des fichiers entre les jobs d'un même pipeline.
* **Le cache**, utilisé pour accélérer les exécutions futures en réutilisant des données déjà téléchargées ou générées.

La maîtrise de ces mécanismes est essentielle pour concevoir des pipelines performants, économiques et maintenables.

## Objectifs pédagogiques

À l'issue de cet exercice, vous serez capable de :

* Comprendre les différences entre cache et artifacts.
* Configurer un cache GitLab CI/CD.
* Configurer des artifacts entre plusieurs jobs.
* Optimiser le téléchargement des dépendances Node.js.
* Mettre en place une stratégie d'invalidation automatique du cache.
* Identifier les cas d'usage adaptés à chaque mécanisme.
* Concevoir des pipelines plus rapides et plus efficaces.

## Compétences visées

* GitLab CI/CD
* Optimisation des pipelines
* Gestion des dépendances
* Analyse des performances CI/CD
* Bonnes pratiques DevOps
* Gestion des artifacts et du cache

## Contexte de l'exercice

Votre équipe développe une application Node.js dont les dépendances sont téléchargées à chaque exécution du pipeline.

Les développeurs constatent que :

* les pipelines deviennent de plus en plus longs ;
* les runners consomment davantage de ressources ;
* certaines dépendances sont téléchargées inutilement à chaque exécution.

Votre mission consiste à mettre en place une stratégie combinant cache et artifacts afin d'améliorer les performances du pipeline tout en garantissant sa fiabilité.

## Prérequis

Avant de commencer, assurez-vous de disposer :

* d'un projet GitLab ;
* d'un GitLab Runner fonctionnel ;
* d'une connaissance de base de GitLab CI/CD ;
* de notions élémentaires sur npm et Node.js.

## Partie 1 – Mise en place du cache npm

### Objectif

Configurer un cache afin d'éviter le téléchargement systématique des dépendances lors de chaque exécution du pipeline.

Créez le fichier `.gitlab-ci.yml` suivant :

```yaml
stages: [build, test]

cache:
  key: npm-cache
  paths:
    - .npm/

before_script:
  - npm config set cache .npm

build:
  stage: build
  image: node:22-alpine
  script:
    - npm init -y
    - npm install express
  artifacts:
    paths:
      - node_modules/
    expire_in: 30 min

test:
  stage: test
  image: node:22-alpine
  dependencies: [build]
  script:
    - node -e "require('express')"
    - echo "✓ Tests OK"
```

### Actions à réaliser

1. Ajoutez le pipeline au dépôt.
2. Effectuez un commit.
3. Lancez un premier pipeline.
4. Observez les journaux d'exécution.
5. Relancez le pipeline une seconde fois.
6. Comparez les temps d'exécution.

## Partie 2 – Comprendre les rôles du cache et des artifacts

Analysons le pipeline précédent :

### Cache

Le cache est utilisé pour :

* conserver les fichiers téléchargés par npm ;
* éviter les téléchargements inutiles ;
* accélérer les pipelines futurs.

Le cache est stocké par GitLab et peut être réutilisé par plusieurs pipelines successifs.

### Artifacts

Les artifacts sont utilisés pour :

* transmettre le répertoire `node_modules` ;
* partager les résultats du job `build` avec le job `test`.

Les artifacts ne sont utilisés qu'à l'intérieur du pipeline courant.

## Partie 3 – Mise en place d'une clé de cache dynamique

### Pourquoi une clé dynamique ?

Dans l'exemple précédent, la clé est statique (`npm-cache`) : si vous ajoutez ou mettez à jour une dépendance dans `package.json`, le cache existant peut être réutilisé malgré le changement, ce qui peut provoquer des incohérences ou empêcher l'installation correcte des nouvelles versions.

En effet, une clé statique comme :

```yaml
cache:
  key: npm-cache
```

fonctionne correctement tant que les dépendances ne changent pas.

Cependant, lorsqu'un développeur ajoute ou met à jour une dépendance, GitLab risque de réutiliser un cache devenu obsolète.

Cette situation peut provoquer :

* des incohérences ;
* des erreurs difficiles à diagnostiquer ;
* des différences entre l'environnement local et l'environnement CI/CD.

Pour éviter cela, GitLab peut générer automatiquement une clé basée sur le contenu d'un fichier.

### Invalidation automatique du cache

Remplacez la clé statique par :

```yaml
cache:
  key:
    files:
      - package-lock.json
```

GitLab calcule alors automatiquement une empreinte (hash) unique à partir du contenu du fichier `package-lock.json`. Ce fichier étant modifié à chaque changement de dépendance, le cache devient alors automatiquement invalide (nouvelle clé de cache) :

### Comportement détaillé

#### Première exécution

Contenu du fichier `package-lock.json` :

```json
{
  "dependencies": {
    "express": "^5.0.0"
  }
}
```

GitLab génère une clé similaire à :

```text
cache-a8f43c...
```

Aucun cache n'existe encore : GitLab crée donc un nouveau cache.

#### Exécution suivante sans changement

Le fichier `package-lock.json` est identique. GitLab retrouve la même clé :

```text
cache-a8f43c...
```

Le cache existant est réutilisé : les téléchargements sont évités.

#### Ajout d'une nouvelle dépendance

Exécutez la commande suivante pour installer `axios` :

```bash
npm install axios
```

Le fichier `package-lock.json` est modifié : GitLab génère alors une nouvelle empreinte :

```text
cache-f2b91d...
```

Le cache précédent n'est plus utilisé : un nouveau cache est créé avec les nouvelles dépendances.

## Partie 4 – Pipeline complet optimisé

Voici donc le pipeline complet optimisé à déployer :

```yaml
stages:
  - build
  - test

default:
  image: node:22-alpine

cache:
  key:
    files:
      - package-lock.json
  paths:
    - .npm/
    - node_modules/

before_script:
  - npm config set cache .npm

build:
  stage: build
  script:
    - npm init -y
    - npm install express
  artifacts:
    paths:
      - node_modules/
      - package.json
      - package-lock.json
    expire_in: 30 min

test:
  stage: test
  dependencies:
    - build
  script:
    - node -e "require('express')"
    - echo "✓ Tests OK"
```

## Bonnes pratiques professionnelles

### Utiliser les artifacts pour

* les binaires compilés ;
* les packages de déploiement ;
* les rapports de tests ;
* les rapports de sécurité ;
* les fichiers nécessaires à un job suivant.

### Utiliser le cache pour

* les dépendances npm ;
* les dépendances Maven ;
* les dépendances Python ;
* les dépendances Composer ;
* les dépendances Gradle.

### Éviter

* de stocker des livrables critiques uniquement dans le cache ;
* d'utiliser une clé statique lorsque les dépendances évoluent régulièrement ;
* de conserver des artifacts trop volumineux ou trop longtemps.

## Questions de validation

1. Quelle est la différence de durée de vie entre cache et artifacts ?
2. Que se passe-t-il si `expire_in` est dépassé sur un artifact ?
3. Quand utiliser `cache:` vs `artifacts:` ?

:::correction

1. Le **cache** persiste entre pipelines (partagé entre runs). Les **artifacts** sont liés à un pipeline spécifique et expirent après `expire_in` (30 min par défaut).
2. **Cache** → dépendances réutilisables (npm, maven, pip). **Artifacts** → output spécifique d'un job à transmettre au suivant (binaires, rapports, packages).

:::

1. Le **cache** est conçu pour être réutilisé entre plusieurs pipelines. Il peut être conservé pendant une longue période et être partagé entre plusieurs exécutions tant que sa clé reste valide. Les **artifacts** sont associés à un pipeline spécifique. Ils sont conservés uniquement pendant la durée définie par le paramètre `expire_in` puis supprimés automatiquement.
2. GitLab supprime automatiquement les artifacts expirés. Ils ne sont plus téléchargeables.
3. Quand utiliser cache ou artifacts ?

Utiliser `cache` lorsque les fichiers doivent être réutilisés dans plusieurs pipelines afin d'améliorer les performances :

* dépendances npm (`package-lock.json`) ou yarn (`yarn.lock`) ou pnpm (`pnpm-lock.yaml`);
* dépendances Maven (`pom.xml`) ou Gradle (`build.gradle`);
* dépendances Python pip (`requirements.txt`);
* dépendances PHP Composer (`composer.lock`) ;
* bibliothèques téléchargées ;
* ressources fréquemment réutilisées.

Utiliser `artifacts` lorsque les fichiers doivent être transmis de manière fiable entre plusieurs jobs du même pipeline :

* résultats de compilation ;
* binaires générés ;
* packages de déploiement ;
* rapports de tests ;
* rapports d'analyse de sécurité.

| Utilisation                      | Cache | Artifact |
| -------------------------------- | ----- | -------- |
| Accélérer les pipelines          | ✓     | ✗        |
| Partager des fichiers entre jobs | ✗     | ✓        |
| Dépendances réutilisables        | ✓     | ✗        |
| Résultats de build               | ✗     | ✓        |
| Rapports de tests                | ✗     | ✓        |

Dans cet exercice :

* le répertoire `.npm/` est un excellent candidat pour le cache ;
* le répertoire `node_modules/` est transmis au job suivant via les artifacts afin de garantir la disponibilité exacte des dépendances utilisées pendant le build.
