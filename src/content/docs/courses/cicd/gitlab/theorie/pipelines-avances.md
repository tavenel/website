---
license: © 2026 Tom Avenel under 󰵫  BY-SA 4.0
title: Pipelines avancés
type: cours
sidebar:
  order: 8
---

## Objectifs

- Chaîner des jobs complexes avec stages, needs et DAG.
- Optimiser avec artifacts, cache, retry, interruptible.
- Réutiliser la configuration : extends, includes, templates, components.
- Gérer les pipelines enfants et multi-projets.
- Superviser et déboguer les pipelines complexes.

## Parallélisme et DAG (needs)

Par défaut, les jobs d'un même stage tournent en parallèle, et les stages sont séquentiels.
Avec `needs:`, on crée un graphe de dépendances qui contourne l'ordre des stages.

```yaml
stages: [build, test, package, deploy]

build-app:
  stage: build
  script: make build
  artifacts:
    paths: [bin/]

test-unit:
  stage: test
  needs: [build-app]
  script: make test-unit

test-integration:
  stage: test
  needs: [build-app]
  script: make test-integration

package:
  stage: package
  needs: [test-unit, test-integration]
  script: make package
  artifacts:
    paths: [release.tgz]

deploy-staging:
  stage: deploy
  needs: [package]
  script: make deploy-staging
```

Résultat visuel dans l'interface GitLab : graphe orienté au lieu de colonnes de stages.

### needs avec artifacts

```yaml
job-a:
  artifacts:
    paths: [output/a/]

job-b:
  artifacts:
    paths: [output/b/]

job-c:
  needs:
    - job: job-a
      artifacts: true   # reçoit output/a
    - job: job-b
      artifacts: true   # reçoit output/b
```

### needs avec variables de job en aval

```yaml
job-a:
  variables:
    DEPLOY_VERSION: "2.0"

job-b:
  needs:
    - job: job-a
      artifacts: false
  script:
    - echo "Version from job-a: $DEPLOY_VERSION"   # hérite les variables
```

## Matrices de jobs (parallel:matrix)

```yaml
test-matrix:
  image: $IMAGE
  stage: test
  parallel:
    matrix:
      - IMAGE: [node:18-alpine, node:20-alpine, node:22-alpine]
        DB: [postgres:16, mysql:8.0]
  services:
    - name: $DB
      alias: db
  script:
    - npm ci
    - npm test
```

Génère 6 jobs (3 x 2). Les variables `$IMAGE` et `$DB` sont disponibles à l'intérieur du job.

### Exclusion de combinaisons

```yaml
parallel:
  matrix:
    - IMAGE: [node:18-alpine, node:20-alpine, node:22-alpine]
  exclude:
    - IMAGE: node:18-alpine   # ne pas tester cette version
```

## Réutilisation de la configuration

### `extends` — Héritage de job

```yaml
.node-base:
  image: node:22-alpine
  cache:
    key:
      files: [package-lock.json]
    paths: [.npm/, node_modules/]
  before_script:
    - npm ci --cache .npm --prefer-offline

unit-tests:
  extends: .node-base
  script: npm run test:unit

lint:
  extends: .node-base
  script: npm run lint
```

L'héritage fusionne les clés (merge de hash, remplacement pour les scalaires).

### Surcharge et `extends` multiples

```yaml
.common:
  image: alpine:3.20
  before_script: ["echo common"]

.with-curl:
  before_script: ["apk add curl"]

job:
  extends: [.common, .with-curl]
  script: curl --version
```

Ordre : le dernier `extends` écrase les clés du précédent (`.with-curl` écrase `before_script` de `.common`).

### `!reference` — Référence précise

```yaml
.setup-steps:
  prepare:
    - apt-get update
    - apt-get install -y cmake
  cleanup:
    - rm -rf build/

build:
  before_script: !reference [.setup-steps, prepare]
  after_script: !reference [.setup-steps, cleanup]
  script: cmake --build build/
```

## Includes : importer depuis d'autres fichiers

### Inclure un fichier local

```yaml
include:
  - local: .gitlab/ci/build.yml
  - local: .gitlab/ci/test.yml
  - local: .gitlab/ci/deploy.yml
```

### Inclure depuis un autre projet

```yaml
include:
  - project: mygroup/shared-ci
    ref: v2.0.0
    file: /templates/node.yml
```

### Inclure depuis une URL distante

```yaml
include:
  - remote: 'https://raw.githubusercontent.com/org/shared/main/ci.yml'
```

### Inclure un template officiel GitLab

```yaml
include:
  - template: Security/SAST.gitlab-ci.yml
  - template: Security/Dependency-Scanning.gitlab-ci.yml
  - template: Jobs/Code-Quality.gitlab-ci.yml
```

### Inclure un composant CI/CD Catalog

```yaml
include:
  - component: gitlab.com/my-org/ci-components/go-build@v1.2.0
    inputs:
      go-version: "1.22"
      build-flags: "-ldflags='-s -w'"
```

### `include:rules` — Inclusion conditionnelle

```yaml
include:
  - local: .gitlab/ci/deploy-prod.yml
    rules:
      - if: $CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH
```

### Overriding avec `include`

```yaml
include:
  - local: .gitlab/ci/base.yml

# Surcharger un job défini dans base.yml
unit-tests:
  image: node:22-alpine   # surcharge l'image définie dans base.yml
```

## Inputs : paramétrer les includes

```yaml
# .gitlab/ci/build.yml
spec:
  inputs:
    image:
      default: alpine:3.20
    build-target:
      type: string
      default: release
      options: [debug, release]
---
build:
  image: $[[ inputs.image ]]
  script:
    - make BUILD_TYPE=$[[ inputs.build-target ]]
```

Utilisation :

```yaml
include:
  - local: .gitlab/ci/build.yml
    inputs:
      image: golang:1.22
      build-target: release
```

## CI/CD Components (Catalog)

Les composants sont des unités de pipeline réutilisables et versionnées, publiées dans le **CI/CD Catalog**.

Structure d'un projet composant :

```
my-component/
├── .gitlab-ci.yml
├── template.yml          # la logique du composant
├── README.md
├── LICENSE
└── .gitlab/ci/release.yml
```

```yaml
# template.yml
spec:
  inputs:
    stage:
      default: build
    image:
      default: node:22-alpine
---
"$[[ inputs.stage ]]-job":
  stage: $[[ inputs.stage ]]
  image: $[[ inputs.image ]]
  script: echo "Hello from component"
```

Le composant est publié automatiquement quand un tag est poussé sur le projet.

Consommation :

```yaml
include:
  - component: $CI_SERVER_FQDN/myorg/my-component@~latest
    inputs:
      stage: test
```

Avantages : versionnement sémantique, catalogue central, inputs typés, découvrabilité.

## Pipelines enfants (child pipelines)

Pour les gros monorepos, diviser le pipeline principal :

```yaml
# .gitlab-ci.yml parent
stages:
  - triggers

frontend-pipeline:
  stage: triggers
  trigger:
    include: frontend/.gitlab-ci.yml
    strategy: depend    # attendre la fin du pipeline enfant
  rules:
    - changes:
        - frontend/**/*

backend-pipeline:
  stage: triggers
  trigger:
    include: backend/.gitlab-ci.yml
    strategy: depend
  rules:
    - changes:
        - backend/**/*
```

Les pipelines enfants s'exécutent en parallèle, indépendamment.

### Génération dynamique de pipeline enfant

```yaml
generate-config:
  stage: build
  script:
    - ./generate-ci-config.sh > child-config.yml
  artifacts:
    paths: [child-config.yml]

child-pipeline:
  stage: test
  trigger:
    include:
      - artifact: child-config.yml
        job: generate-config
    strategy: depend
```

## Pipelines multi-projets (cross-project)

Déclencher un pipeline dans un autre projet :

```yaml
trigger-downstream:
  stage: deploy
  trigger:
    project: mygroup/infra-deploy
    branch: main
    strategy: depend
  variables:
    UPSTREAM_COMMIT: $CI_COMMIT_SHA
    ENVIRONMENT: production
```

Le pipeline en aval peut accéder aux variables transmises.

## Retry et résilience

```yaml
flaky-integration-tests:
  script: ./run-tests.sh
  retry:
    max: 2
    when:
      - runner_system_failure  # échec infrastructure runner
      - stuck_or_timeout_failure
      - script_failure         # échec du script
```

Options de `retry:when` :

- `script_failure`, `runner_system_failure`, `stuck_or_timeout_failure`, `runner_unsupported`, `scheduler_failure`, `api_failure`, `data_integrity_failure`

## Timeout et interruptible

```yaml
# Timeout par job (défaut 60 min)
job:
  timeout: 20 minutes

# Timeout global du projet (Paramètres > CI/CD > Pipelines généraux > Délai d'attente)

# Interruptible
job:
  interruptible: true   # le runner arrête ce job si un nouveau pipeline démarre sur la même branche
```

## Variable precedence (ordre de résolution)

GitLab résout les variables dans cet ordre (dernier = prioritaire) :

1. Variables de projet (Paramètres > CI/CD > Variables)
2. Variables de groupe (héritage descendant)
3. Variables d'instance (self-managed)
4. Variables dans `variables:` du `.gitlab-ci.yml` (global)
5. Variables dans `variables:` du job
6. Variables définies dans `rules:variables:`
7. Variables prédéfinies (override possible ? Non, les custom écrasent par défaut)

## Gestion des environnements dans les pipelines avancés

### `environment:auto_stop_in`

```yaml
deploy-review:
  environment:
    name: review/$CI_COMMIT_REF_SLUG
    auto_stop_in: 2 days           # arrêt automatique
    on_stop: stop-review           # job de nettoyage
```

### `environment:action`

```yaml
prepare-production:
  environment:
    name: production
    action: prepare
    url: https://app.example.com

stop-review:
  environment:
    name: review/$CI_COMMIT_REF_SLUG
    action: stop
```

### `environment:deployment_tier`

```yaml
deploy:
  environment:
    name: production
    deployment_tier: production    # production, staging, testing, development, other
```

## Tags et releases automatiques

```yaml
create-release:
  stage: deploy
  image: registry.gitlab.com/gitlab-org/release-cli:latest
  script:
    - echo "Release..."
  release:
    name: 'Release $CI_COMMIT_TAG'
    description: 'Release notes for $CI_COMMIT_TAG'
    tag_name: '$CI_COMMIT_TAG'
    ref: '$CI_COMMIT_SHA'
  rules:
    - if: $CI_COMMIT_TAG =~ /^v\d+\.\d+\.\d+$/
```

## Erreurs fréquentes et solutions

| Erreur | Cause | Solution |
| -------- | ------- | ---------- |
| Cache utilisé comme artifact | Le cache n'est pas garanti | Utiliser `artifacts` pour transmettre des livrables |
| Variables non protégées en production | Secret accessible sur n'importe quelle branche | Marquer les variables comme `Protected` |
| DinD échoue (Cannot connect to docker daemon) | Runner non configuré pour DinD | Ajouter `services: [docker:dind]`, `variables: DOCKER_TLS_CERTDIR: ""` |
| jobs "stuck" en pending | Aucun runner avec les tags requis | Vérifier les tags et la disponibilité des runners |
| MR bloquée sans pipeline | `rules:` trop restrictives | Ajouter une règle pour `merge_request_event` |
| Artifact trop volumineux | Limite 1 Go par job | Compresser, exclure des fichiers, utiliser le registry pour les images |
| `$CI_MERGE_REQUEST_IID` vide | La variable n'existe qu'en contexte MR | Vérifier que le pipeline est bien un `merge_request_event` |

## Bonnes pratiques de nommage

✅ Quelques bons exemples :

- unit-tests-node-20
- integration-tests-postgresql
- deploy-staging
- deploy-production-manual

❌ Quelques mauvais exemples :

- test1
- job
- ci-build
- deploy_super_long_name_that_breaks_ui_display

## Structuration recommandée pour gros `.gitlab-ci.yml`

```
.gitlab/
├── ci/
│   ├── templates/
│   │   ├── node.yml
│   │   ├── docker.yml
│   │   └── deploy.yml
│   ├── rules.yml
│   └── variables.yml
.gitlab-ci.yml     # includes les fichiers ci-dessus
```

```yaml
# .gitlab-ci.yml
include:
  - local: .gitlab/ci/rules.yml
  - local: .gitlab/ci/variables.yml
  - local: .gitlab/ci/templates/*.yml

stages:
  - lint
  - test
  - build
  - deploy

# Surcharger si nécessaire
unit-tests:
  extends: .node-template
  script: npm run coverage
```
