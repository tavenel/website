---
license: © 2026 Tom Avenel under 󰵫  BY-SA 4.0
title: Modularisation des pipelines GitLab CI/CD avec Templates et Includes
type: cours
sidebar:
  order: 12
---

## Introduction

À mesure que les projets grandissent, les pipelines CI/CD deviennent de plus en plus complexes.

Un simple pipeline composé initialement de quelques jobs peut rapidement évoluer vers plusieurs centaines de lignes de configuration :

* compilation multi-langages ;
* tests automatisés ;
* analyse qualité ;
* scans de sécurité ;
* construction d'images ;
* déploiements multi-environnements ;
* workflows spécifiques aux Merge Requests.

Dans de nombreuses organisations, il n'est pas rare de rencontrer des fichiers `.gitlab-ci.yml` dépassant plusieurs centaines, voire plusieurs milliers de lignes.

Cette situation entraîne plusieurs difficultés :

* maintenance complexe ;
* duplication de configuration ;
* risque accru d'erreurs ;
* difficulté d'industrialisation ;
* faible réutilisabilité entre projets.

Pour répondre à ces problématiques, GitLab propose plusieurs mécanismes permettant de modulariser et mutualiser les pipelines :

* `include`
* `extends`
* templates réutilisables
* CI/CD Components
* catalogues de pipelines

Ces mécanismes constituent aujourd'hui la base des plateformes DevOps industrielles.

## Objectifs pédagogiques

À l'issue de ce module, vous serez capable de :

* Décomposer un pipeline GitLab en plusieurs fichiers spécialisés.
* Utiliser les différents types d'inclusion disponibles dans GitLab.
* Mutualiser des configurations entre plusieurs projets.
* Créer des bibliothèques de pipelines réutilisables.
* Paramétrer des templates avec des variables et des inputs.
* Adapter dynamiquement la composition d'un pipeline.
* Appliquer les bonnes pratiques d'architecture CI/CD à grande échelle.

## Pourquoi modulariser un pipeline ?

### Fichier monolithique

Considérons un pipeline contenant :

* Lint
* Tests
* Build
* Docker
* Terraform
* Déploiement
* Sécurité
* Reporting

Tout est regroupé dans un seul fichier `.gitlab-ci.yml` : après plusieurs mois, celui-ci atteint 1500 lignes de code, créant plusieurs soucis :

* lecture difficile ;
* duplication de jobs ;
* conflits Git fréquents ;
* évolution risquée.

### Approche modulaire

Une architecture modulaire permet de séparer les responsabilités afin que chaque composant devienne plus simple à maintenir, par exemple :

```text
.gitlab-ci.yml
        ↓
Variables
        ↓
Templates
        ↓
Jobs
        ↓
Déploiements
```

### Organisation recommandée d'un projet

Une structure couramment utilisée en entreprise :

```text
.gitlab-ci.yml

.gitlab/
└── ci/
    ├── variables.yml
    ├── rules.yml
    ├── templates/
    │   ├── node.yml
    │   ├── docker.yml
    │   └── security.yml
    └── jobs/
        ├── build.yml
        ├── test.yml
        └── deploy.yml
```

## Le mécanisme Include

Le mot-clé :

```yaml
include:
```

permet d'importer d'autres fichiers YAML dans le pipeline courant.

GitLab fusionne ensuite l'ensemble des configurations.

Cette approche est comparable à :

```python
import module
```

en Python ou :

```java
import package
```

en Java.

### Include Local

Un include local permet d'importer un fichier présent dans le même dépôt Git.

Exemple simple :

```yaml
include:
  - local: .gitlab/ci/rules.yml
```

Exemple avec plusieurs fichiers :

```yaml
include:
  - local: .gitlab/ci/rules.yml
  - local: .gitlab/ci/templates/node.yml
  - local: .gitlab/ci/jobs/*.yml
```

Très adapté pour :

* petits projets ;
* projets mono-équipe ;
* organisation modulaire locale.

### Include Project

Un include project permet de mutualiser un workflow à l'échelle d'une organisation. De nombreuses entreprises maintiennent une bibliothèque centralisée de pipelines dans un dépôt Git dédié, par exemple `platform/shared-ci` contenant des briques réutilisables par chaque projet applicatif :

```text
docker.yml
terraform.yml
security.yml
```

#### Exemple

```yaml
include:
  - project: mygroup/shared-ci
    ref: v2.0.0
    file: /templates/node.yml
```

:::tip

Pourquoi utiliser un tag ? On préférera utiliser :

```yaml
ref: v2.0.0
```

plutôt que :

```yaml
ref: main
```

afin de garantir la stabilité du pipeline importé et donc la reproductibilité de notre pipeline applicatif.

:::

### Include Template

GitLab fournit des templates maintenus officiellement qui peuvent être importés directement dans vos projets.
Ceux-ci offrent une configuration validée, des mises à jour régulières et une intégration native avec GitLab :iIls constituent souvent un excellent point de départ.

Un exemple très courant est le SAST (analyse statique) :

```yaml
include:
  - template: Security/SAST.gitlab-ci.yml
```

 <!-- interface -->

Quelques templates populaires :

* **Analyse SAST** : `Security/SAST.gitlab-ci.yml`
* **Détection de secrets** : `Security/Secret-Detection.gitlab-ci.yml`
* **Analyse des dépendances** : `Security/Dependency-Scanning.gitlab-ci.yml`
* **Qualité de code** : `Jobs/Code-Quality.gitlab-ci.yml`
* **Terraform** : `Terraform/Base.gitlab-ci.ym``
* **Auto DevOps** : `Auto-DevOps.gitlab-ci.yml`

### Include Remote

Un include remote permet d'importer un pipeline depuis une URL externe, par exemple :

```yaml
include:
  - remote: https://example.com/shared-ci.yml
```

Cet include est très utile pour les organisations possédant leur forge logicielle (dépôt Git) en dehors de Gitlab (et donc le fichier YAML du pipeline principal en dehors de Gitlab).
Cependant, une modification distante pouvant impacter tous les projets consommateurs, cette approche est rarement privilégiée dans les environnements critiques.

### Include Component

Il s'agit d'une évolution récente de GitLab qui introduit progressivement une logique de composants réutilisables.
L'objectif est de consommer un pipeline comme un composant logiciel sans réécrire la configuration :

* Build Go
* Tests Node
* Scan Docker
* Déploiement Kubernetes

Exemple :

```yaml
include:
  - component: gitlab.com/my-org/ci-components/go-build@~latest
```

## Inclusion conditionnelle avec Include Rules

GitLab permet d'inclure des fichiers uniquement lorsqu'ils sont nécessaires.

Par exemple, cela permet de ne charger les déploiements que sur main et non sur les branches de développement :

```yaml
include:
  - local: .gitlab/ci/deploy-prod.yml

    rules:
      - if: $CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH
```

## Héritage avec Extends

L'héritage permet d'éviter la duplication de configuration en utilisant un template réutilisable (en général commençant par `.job-name: …`), dans un objectif DRY (Don't Repeat Yourself) et de cohérence entre les projets.

Voici un exemple :

Le fichier de template :

```yaml
.build-template:
  image: alpine:3.20

  before_script:
    - echo "Préparation"
```

Utilisation du template dans le fichier de pipeline applicatif :

```yaml
build-app:
  extends: .build-template

  script:
    - make build
```

### Surcharge de jobs importés

GitLab fusionne automatiquement les configurations lors de l'import : le pipeline réalisant l'import (i.e. celui qui lance le pipeline) est prioritaire sur le template importé.

Exemple :

Template importé :

```yaml
sast:
  stage: test

  variables:
    VARIABLE_DU_TEMPLATE: "test"
```

Personnalisation locale :

```yaml
sast:
  stage: security

  variables:
    SAST_EXCLUDED_PATHS: "tests,tmp"
```

Résultat :

```yaml
sast:
  stage: security

  variables:
    VARIABLE_DU_TEMPLATE: "test"
    SAST_EXCLUDED_PATHS: "tests,tmp"
```

## Paramétrage avec Inputs

Un même template doit parfois fonctionner dans plusieurs contextes, par exemple :

* Build Debug
* Build Release
* Build ARM
* Build x86

Gitlab fournit une approche similaire à une fonction, un module Terraform ou un composant logiciel en spécifiant des `inputs` avec un typage et des valeurs par défaut, réutilisables dans les jobs. Voici un exemple :

Déclaration de l'input :

Paramétrer un include avec des inputs :

```yaml
# .gitlab/ci/build.yml
spec:
  inputs:

    image:
      default: alpine:3.20

    build-target:
      type: string
      options: [debug, release]
---
build:
  image: $[[ inputs.image ]]
  script:
    - make BUILD_TYPE=$[[ inputs.build-target ]]
```

Consommation de l'input dans le pipeline :

```yaml
include:
  - local: .gitlab/ci/build.yml

    inputs:
      image: golang:1.22
      build-target: release
```

## Architecture CI/CD d'entreprise

Dans les grandes organisations, on retrouve souvent :

```text
Projet A
Projet B
Projet C
Projet D
```

qui consomment un projet centralisé dédié uniquement à la CI/CD :

```text
shared-ci
```

Le dépôt partagé contient des templates :

```text
build.yml
docker.yml
terraform.yml
security.yml
deploy.yml
```

Ainsi, tous les projets appliquent les mêmes règles (standardisation), les scans de sécurité sont centralisés, et la maintenance simplifiée : une seule modification bénéficie à tous les projets.

Au niveau de la gouvernance, les équipes plateforme gardent le contrôle des pipelines. À l'inverse, une organisation purement agile voudra privilégier la gouvernance partagée des pipelines par les développeurs, et donc ira en faveur d'une intégration totale de la CI/CD dans le dépôt applicatif.

## Bonnes pratiques professionnelles

* **Une responsabilité par fichier** : découper en sous-fichier de build à inclure.
* **Versionner les templates** par numéro de version (v2.0.0) ou par ID de commit (4f2c1e7).
* **Éviter les chaînes d'include** : A inclut B, B inclut C, C inclut D => le débogage devient vite très complexe en cas de problème ou de modificaiton.
* **Documenter les inputs** : chaque template partagé doit préciser ses paramètres disponibles, les valeurs par défaut et les contraintes d'intégration.
* **Mutualiser les standards** en utilisant des templates communs pour la sécurité, la qualité, le déploiement et l'observabilité.

## Questions de validation

1. Quelle directive permet d'inclure un template officiel GitLab ?
2. Comment partager une configuration CI/CD entre plusieurs projets ?
3. Que permet `include:rules` ?
4. Comment passer des paramètres à un include local ?

:::correction

1. `include: project: group/shared-ci ref: v1.0 file: /templates/ci.yml`
2. `include: local: .gitlab/ci/build.yml inputs: image: golang:1.22`

3. Cette directive importe un template maintenu officiellement par GitLab :

   ```yaml
   include:
     - template: Security/SAST.gitlab-ci.yml
   ```

4. Créer un dépôt dédié contenant les templates puis utiliser :

   ```yaml
   include:
     - project: mygroup/shared-ci
       ref: v1.0.0
       file: /templates/build.yml
   ```

5. `include:rules` permet d'inclure un fichier uniquement si une condition est vraie (ex: seulement sur main).
4.Grâce à :

   ```yaml
   include:
     - local: .gitlab/ci/build.yml
   
       inputs:
         image: golang:1.22
         build-target: release
   ```

Les valeurs sont ensuite consommées dans le template via :

```yaml
$[[ inputs.image ]]
```

et

```yaml
$[[ inputs.build-target ]]
```

:::
