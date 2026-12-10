---
license: © 2026 Tom Avenel under 󰵫  BY-SA 4.0
title: Pipelines parent/enfant et pipelines dynamiques
type: cours
sidebar:
  order: 20
---

## Objectifs

À l'issue de ce chapitre, vous serez capable de :

* Comprendre l'intérêt des pipelines parent/enfant dans GitLab CI/CD.
* Décomposer un pipeline complexe en plusieurs pipelines spécialisés.
* Générer dynamiquement des pipelines à partir d'un job.
* Déclencher des pipelines dans d'autres projets GitLab.
* Maîtriser le mot-clé `trigger:` et ses variantes.

## Pourquoi utiliser des pipelines parent/enfant ?

Lorsque les projets grandissent, un unique fichier `.gitlab-ci.yml` devient difficile à maintenir :

* centaines de jobs ;
* monorepos contenant plusieurs applications ;
* équipes travaillant sur des composants indépendants ;
* pipelines très longs à exécuter.

Les pipelines parent/enfant permettent de découper la logique CI/CD en unités plus petites et plus faciles à maintenir (séparation des responsabilités) : chaque équipe gère sa propre chaîne CI/CD sans modifier un pipeline central.

### Modularité

Chaque composant possède son propre pipeline.

```
Projet
├── frontend
│   └── .gitlab-ci.yml
├── backend
│   └── .gitlab-ci.yml
└── infrastructure
    └── .gitlab-ci.yml
```

## Architecture parent/enfant

Un pipeline parent peut déclencher plusieurs pipelines enfants.

```text
Pipeline parent
│
├── Pipeline Frontend
├── Pipeline Backend
├── Pipeline Infrastructure
└── Pipeline Documentation
```

Le pipeline parent agit comme un orchestrateur.

## Le mot-clé `trigger`

Le déclenchement d'un pipeline enfant repose sur le mot-clé :

```yaml
job:
  trigger:
    include: chemin/fichier.yml
```

Le job ne contient pas de `script:`.

Son rôle est uniquement de lancer un pipeline descendant.

## Exemple simple

### Pipeline parent

```yaml
stages:
  - trigger

frontend:
  stage: trigger
  trigger:
    include:
      - local: frontend/.gitlab-ci.yml
```

### Pipeline enfant

```yaml
# frontend/.gitlab-ci.yml

stages:
  - test

frontend-tests:
  stage: test
  script:
    - echo "Tests Frontend"
```

Lors de l'exécution :

1. le pipeline parent démarre ;
2. le job `frontend` est exécuté ;
3. GitLab crée un pipeline enfant ;
4. le pipeline enfant exécute ses propres jobs.

## Contrôler le statut avec `strategy: depend`

Par défaut, le job de déclenchement est considéré comme réussi dès que GitLab crée le pipeline enfant.
Cela peut masquer un échec du pipeline descendant.

Avec `strategy: depend`, le parent attend la fin du pipeline enfant et reprend son statut (adapté à la majorité des cas d'usage).

## Déclencher plusieurs pipelines enfants

Un pipeline parent peut lancer plusieurs pipelines spécialisés.

```yaml
stages:
  - trigger

frontend:
  stage: trigger
  trigger:
    include: frontend/.gitlab-ci.yml
    strategy: depend

backend:
  stage: trigger
  trigger:
    include: backend/.gitlab-ci.yml
    strategy: depend

docs:
  stage: trigger
  trigger:
    include: docs/.gitlab-ci.yml
    strategy: depend
```

Chaque pipeline enfant possède sa propre vue d'exécution.

## Déclenchement conditionnel avec `rules`

Dans un monorepo, il est inutile de lancer tous les pipelines à chaque modification.

### Exemple

```yaml
frontend:
  trigger:
    include: frontend/.gitlab-ci.yml
    strategy: depend
  rules:
    - changes:
        - frontend/**/*
```

Le pipeline Frontend ne sera lancé que si des fichiers du répertoire `frontend/` ont été modifiés.

## Transmission de variables

Le parent peut transmettre des variables au pipeline enfant.

```yaml
frontend:
  trigger:
    include: frontend/.gitlab-ci.yml
    strategy: depend
  variables:
    BUILD_ENV: production
    VERSION: $CI_COMMIT_SHORT_SHA
```

Dans le pipeline enfant :

```yaml
show-vars:
  script:
    - echo "$BUILD_ENV"
    - echo "$VERSION"
```

Si une variable existe dans le parent et dans l'enfant, **la valeur transmise par le parent prend la priorité**.

:::caution

**Attention : les variables masquées/protégées ne sont PAS transmises aux pipelines enfants par défaut.**

:::

Solution : utiliser `inherit:variables` côté enfant ou des variables de projet.

```yaml
# Dans le pipeline enfant
variables:
  PARENT_VAR: "valeur locale"    # sera écrasée par le parent
  INHERIT: "true"
```

## Génération dynamique d'un pipeline

Dans certains projets, la structure varie continuellement :

* nombre de microservices variable ;
* modules générés automatiquement ;
* monorepos très volumineux.

Dans ce cas, le pipeline enfant peut être généré à la volée.

### Étape 1 : générer un fichier YAML

```yaml
generate-config:
  stage: generate
  image: alpine:3.20
  script:
    - "echo stages: [test] > child.yml"
    - "echo test-job: >> child.yml"
    - "echo stage: test >> child.yml"
    - "echo script: echo Test dynamique >> child.yml"
  artifacts:
    paths:
      - child.yml
```

Le job produit un fichier YAML valide.

### Étape 2 : déclencher le pipeline généré

```yaml
dynamic-pipeline:
  stage: trigger
  trigger:
    include:
      - artifact: child.yml
        job: generate-config
    strategy: depend
```

GitLab récupère le fichier produit puis l'utilise comme configuration du pipeline enfant.

### Cas d'usage : monorepo de microservices

Structure :

```text
services/
├── auth
├── catalog
├── payment
├── notification
└── shipping
```

Le job de génération parcourt automatiquement les répertoires :

```bash
for dir in services/*/
do
  ...
done
```

et génère un job par service.

Avantages :

* aucun YAML à maintenir manuellement ;
* ajout automatique des nouveaux services ;
* pipeline toujours synchronisé avec le dépôt.

## Pipelines multi-projets

GitLab permet également de déclencher un pipeline dans un autre projet :

```yaml
deploy-production:
  stage: deploy
  trigger:
    project: mygroup/infra-deploy
    branch: main
    strategy: depend
```

### Transmission de variables inter-projets

```yaml
trigger-infra:
  trigger:
    project: mygroup/infra
    strategy: depend
  variables:
    VERSION: $CI_COMMIT_SHORT_SHA
    ENVIRONMENT: production
```

Le pipeline cible récupère ces variables automatiquement.

### Récupération d'artifacts d'un autre projet

Les pipelines descendants **ne partagent pas directement leurs artifacts**.

Pour récupérer des artifacts externes :

```yaml
test:
  needs:
    - project: mygroup/build-project
      job: build
      ref: main
      artifacts: true
```

Le job télécharge les artifacts du projet amont.

## Limitations importantes et bonnes pratiques

* **Profondeur des pipelines** : gitLab limite la hiérarchie à 3 niveaux (parent, enfant, petit-enfant).
* Les artifacts ne **traversent pas automatiquement les frontières de pipeline** : nécessitent des mécanismes dédiés (`needs:project`, Package Registry, Registry OCI, stockage externe).
* **Débogage** : plus les pipelines sont fragmentés, plus il devient important de documenter les variables transmises, les artifacts attendus et de standardiser les conventions de nommage.
* **Utiliser `strategy: depend`** : évite les faux positifs.
* **Déclencher avec `rules:changes`** pour ne construire que ce qui a été modifié.
* **Limiter les pipelines dynamiques** : la configuration générée est plus difficile à déboguer.
* **Séparer CI et CD** : un pipeline peut construire un artefact tandis qu'un autre projet est responsable du déploiement. Cette approche est particulièrement adaptée aux environnements GitOps.
* Maximum 200 jobs par pipeline (tous niveaux confondus par pipeline).

## Quiz de rappel

1. Quel mot-clé GitLab permet de déclencher un pipeline enfant ?
2. Quel est le rôle de `strategy: depend` ?
3. Comment transmettre des variables à un pipeline enfant ?
4. Dans quels cas un pipeline dynamique est-il pertinent ?
5. Combien de niveaux de pipelines enfants maximum ?

:::correction

1. Le mot clé `trigger:`.
2. Sans : le job parent réussit dès que l'enfant est créé. Avec : il attend la fin et reflète le statut.
3. `variables:` dans le job trigger.
4. Pour générer une CI/CD dynamiquement, par exemple dans le cas de microservices
5. 2 niveaux (parent → enfant → petit-enfant).

:::
