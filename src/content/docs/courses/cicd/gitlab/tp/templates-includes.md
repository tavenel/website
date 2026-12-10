---
license: © 2026 Tom Avenel under 󰵫  BY-SA 4.0
title: TP Industrialiser ses pipelines avec les templates GitLab CI/CD
type: cours
sidebar:
  order: 16
---

## Contexte professionnel

Dans les organisations qui gèrent plusieurs projets, l'un des principaux défis consiste à maintenir des pipelines CI/CD cohérents.

Sans mécanisme de mutualisation, chaque équipe finit par :

* dupliquer ses fichiers `.gitlab-ci.yml` ;
* réécrire les mêmes jobs ;
* maintenir plusieurs versions d'une même logique ;
* corriger les mêmes erreurs dans plusieurs dépôts.

Cette situation engendre rapidement :

* une dette technique importante ;
* des incohérences entre projets ;
* des difficultés de maintenance ;
* des risques de sécurité.

Pour répondre à ces problématiques, GitLab propose plusieurs mécanismes de réutilisation :

* `include` pour importer des configurations ;
* `extends` pour hériter de modèles de jobs ;
* les templates partagés entre projets ;
* les dépôts dédiés aux standards CI/CD de l'entreprise.

Dans cet exercice, vous allez mettre en œuvre ces fonctionnalités afin de construire des pipelines plus maintenables, réutilisables et industrialisés.

## Objectifs pédagogiques

À l'issue de cet exercice, vous serez capable de :

* Réutiliser des définitions de jobs.
* Créer des templates GitLab CI/CD.
* Utiliser le mot-clé `include`.
* Utiliser le mécanisme d'héritage `extends`.
* Mutualiser des pipelines entre plusieurs projets.
* Mettre en place une gouvernance CI/CD centralisée.
* Comprendre les bonnes pratiques d'industrialisation GitLab.

## Compétences visées

* GitLab CI/CD avancé
* Industrialisation DevOps
* Gouvernance des pipelines
* Réutilisation de configurations
* Maintenance de plateformes CI/CD

## Contexte de l'exercice

Votre entreprise possède plusieurs dizaines de projets applicatifs.

Chaque équipe utilise :

* les mêmes étapes de build ;
* les mêmes contrôles qualité ;
* les mêmes scans de sécurité ;
* les mêmes règles de déploiement.

Le responsable DevOps souhaite centraliser ces bonnes pratiques afin d'éviter la duplication des configurations CI/CD.

Votre mission consiste à construire une architecture de templates réutilisables.

## Partie 1 – Créer un template local

### Objectif

Factoriser un job réutilisable dans un fichier séparé.

### Création du template

Créez l'arborescence suivante :

```text
.
├── .gitlab-ci.yml
└── templates
    └── build.yml
```

Fichier `templates/build.yml` :

```yaml
#templates/build.yml

.build-template:
  image: alpine:3.20

  before_script:
    - echo "Préparation du build"

  script:
    - echo "Build standard"
```

### Analyse

Le préfixe `.build-template` désigne un job caché. GitLab le considère comme un modèle et ne l'exécute pas directement, mais permet à d'autres jobs d'en hériter.

Cette pratique est largement utilisée pour mutualiser :

* les images Docker ;
* les scripts de préparation ;
* les politiques de cache ;
* les règles d'exécution.

## Partie 2 – Importer le template

### Objectif

Réutiliser la définition précédemment créée.

### Comprendre include

Modifiez votre fichier principal :

```yaml
stages:
  - build

include:
  - local: templates/build.yml

build-app:
  extends: .build-template
  stage: build
```

* Le mot-clé : `include:` permet d'importer dynamiquement du YAML externe.
* Dans notre cas, `local: templates/build.yml` indique que le fichier se trouve dans le même dépôt.
* Le mot-clé : `extends:` permet à un job de récupérer les propriétés d'un autre job mais sans duplication de code.

Lors de l'exécution, le job `build-app` hérite automatiquement du contenu du template. On doit donc voit apparaître :

```text
Préparation du build
Build standard
```

### Héritage multiple

GitLab autorise l'héritage de plusieurs templates, par exemple :

```yaml
extends:
  - .docker-template
  - .security-template
```

Le job hérite alors des paramètres Docker et des paramètres de sécurité : en cas de conflit, le dernier template a la priorité.
Cette technique est très utilisée pour construire des pipelines modulaires.

## Partie 3 – Mutualiser les pipelines entre projets

### Objectif

Partager des templates entre plusieurs équipes.

Dans les grandes entreprises, les templates sont généralement stockés dans un dépôt dédié. Il est possible d'y faire référence dans un `include`, par exemple :

```yaml
include:
  - project: mon-groupe/ci-templates
    file: security-scan.yml
    ref: v1.0
```

### Cas d'usage réel

Les entreprises mutualisent souvent :

* les scans SAST ;
* les scans de dépendances ;
* les contrôles qualité ;
* les templates Kubernetes ;
* les pipelines de déploiement.

Ainsi, lorsqu'un standard évolue, une seule mise à jour est nécessaire.

### Exercice

Gitlab fournit un catalogue assez riche de pipelines CI/CD déjà définis à intégrer dans un projet. En utilisant <https://gitlab.com/explore/catalog/>, ajouter un `include` vers le pipeline SAST officiel de Gitlab et analyser l'execution du pipeline dans votre projet :

```yaml
include:
  - component: gitlab.com/components/sast/iac-sast@3.4.0
```

## Partie 4 – Utiliser des variables dans les templates

### Objectif

Construire des templates réutilisables dans différents contextes.

### Analyse

Créez un nouveau fichier `templates/deploy.yml` :

```yaml
#templates/deploy.yml

.deploy:
  image: alpine:3.20

  variables:
    DEPLOY_ENV: production

  script:
    - echo "Déploiement vers $DEPLOY_ENV"
```

Ce template fournit un variable avec une valeur par défaut : `DEPLOY_ENV: production`.
Le job qui hérite du template peut modifier cette valeur, par exemple :

```yaml
deploy-staging:
  extends: .deploy

  variables:
    DEPLOY_ENV: staging
```

### Exemple complet de réutilisation

```yaml
include:
  - local: templates/deploy.yml

deploy-staging:
  extends: .deploy

  variables:
    DEPLOY_ENV: staging

deploy-production:
  extends: .deploy
```

Ce mécanisme permet d'utiliser une seule définition pour plusieurs environnements.

## Bonnes pratiques professionnelles

* **Versionner les templates** : privilégier `ref: v2.3` à `ref: main` afin de garantir la reproductibilité des pipelines.
* **Centraliser les standards** : créer un dépôt dédié aux templates contenant les jobs de build, les contrôles qualité, les analyses de sécurité et les modèles de déploiement.
* **Limiter la duplication** : un template doit être utilisé lorsqu'une logique apparaît dans plusieurs projets. La duplication systématique augmente le coût de maintenance.
* **Documenter les templates** : chaque template partagé doit préciser son objectif, ses variables, ses prérequis et ses dépendances.

## Questions de validation

1. Peut-on surcharger une variable définie dans un template ?
2. Que fait `ref:` dans un include multi-projet ?
3. Quel est l’avantage de `include: local` par rapport à `include: remote` ?
4. `extends:` peut-il hériter de plusieurs templates ?

:::correction

## Correction

1. Oui, les variables définies dans le fichier principal (`.gitlab-ci.yml`) ou dans l'interface UI surchargent celles des templates.
2. `ref:` spécifie la branche ou le tag à utiliser. Exemple : `ref: v1.0` utilise une version figée du template. Il peut pointer vers une branche, un tag ou un commit spécifique.
3. `include: local` pointe vers un fichier dans le même dépôt, versionné avec le code. `include: remote` pointe vers une URL externe qui peut évoluer indépendamment, ce qui crée un risque d'incompatibilité.
4. Oui, avec une liste : `extends: [.template1, .template2]`. En cas de conflit, le dernier template a priorité.

:::
