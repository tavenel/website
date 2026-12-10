---
license: © 2026 Tom Avenel under 󰵫  BY-SA 4.0
title: Extends et ancres YAML
type: cours
sidebar:
  order: 11
---

## Objectifs

- Réutiliser la configuration CI/CD avec `extends`.
- Utiliser les ancres YAML (`&anchor` / `*alias`).
- Combiner `extends` multiples et surcharge.
- Maîtriser `!reference` pour des références précises.

## Pourquoi réutiliser ?

Sans réutilisation :

```yaml
build-backend:
  image: node:22-alpine
  cache: { key: { files: [package-lock.json] }, paths: [.npm/, node_modules/] }
  before_script: [npm ci --cache .npm --prefer-offline]
  script: npm run build

test-backend:
  image: node:22-alpine
  cache: { key: { files: [package-lock.json] }, paths: [.npm/, node_modules/] }
  before_script: [npm ci --cache .npm --prefer-offline]
  script: npm test
```

Chaque job duplique les mêmes 4 lignes. Avec `extends` :

```yaml
.node-base:
  image: node:22-alpine
  cache:
    key:
      files: [package-lock.json]
    paths: [.npm/, node_modules/]
  before_script:
    - npm ci --cache .npm --prefer-offline

build-backend:
  extends: .node-base
  script: npm run build

test-backend:
  extends: .node-base
  script: npm test
```

## `extends` — Héritage de job

### Fonctionnement

`extends` fusionne les clés du job parent dans le job enfant.

```yaml
.parent:
  image: alpine:3.20
  variables:
    FOO: bar
    BAZ: qux
  before_script:
    - echo "parent setup"

.child:
  extends: .parent
  variables:
    FOO: override     # écrase FOO
  # BAZ reste "qux"
  # image reste alpine:3.20
  # before_script est hérité
```

### `extends` multiples

```yaml
.node:
  image: node:22-alpine
  before_script: [npm ci]

.with-coverage:
  script: npm test -- --coverage
  artifacts:
    reports:
      coverage_report:
        coverage_format: cobertura
        path: coverage/cobertura-coverage.xml

test:
  extends: [.node, .with-coverage]
```

Ordre : le dernier dans la liste écrase le précédent pour les clés scalaires.

## Ancres et alias YAML

Syntaxe YAML native, pas spécifique à GitLab.

```yaml
.docker-config: &docker-config
  image: docker:27
  services:
    - docker:27-dind
  variables:
    DOCKER_TLS_CERTDIR: ""
  before_script: &login
    - docker login -u "$CI_REGISTRY_USER" -p "$CI_REGISTRY_PASSWORD" "$CI_REGISTRY"

build:
  <<: *docker-config
  script: docker build -t "$CI_REGISTRY_IMAGE:$CI_COMMIT_SHORT_SHA" .

push:
  <<: *docker-config
  script: docker push "$CI_REGISTRY_IMAGE:$CI_COMMIT_SHORT_SHA"
```

L'ancre `&docker-config` est définie sur le job caché `.docker-config`. L'alias `*docker-config` la référence. `<<:` fusionne la map.

### Limites des ancres

- Ne traversent pas les `include` (fichiers séparés).
- Pas de surcharge sélective (tout ou rien avec `<<:`).
- Pas de fusion profonde automatique (les listes sont remplacées, pas concaténées).
- Syntaxe complexe

## `!reference` — Référence précise (GitLab 14.3+)

```yaml
.setup-tools:
  install:
    - apt-get update
    - apt-get install -y curl jq
  cleanup:
    - rm -rf /tmp/build

job-a:
  before_script: !reference [.setup-tools, install]
  script: curl https://api.example.com

job-b:
  before_script: !reference [.setup-tools, install]
  after_script: !reference [.setup-tools, cleanup]
  script: jq '.' config.json
```

Avantages de `!reference` :

- Référence une clé précise d'un job, pas tout le job.
- Fonctionne à travers les `include`.
- Concaténation de listes possible.

## Comparatif

| Technique | Portée | Fusion | Usage recommandé |
| ----------- | -------- | -------- | ------------------ |
| `extends` | Intra/inter-fichier | Profonde (hash), remplacement (scalaire) | Héritage de job complet |
| `&anchor` / `*alias` | Intra-fichier uniquement | `<<:` fusionne la map | Blocs réutilisables dans le même fichier |
| `!reference` | Intra/inter-fichier | Précise (clé spécifique) | Référence à une section précise |

## Patterns courants

### Base + variantes

```yaml
.test-base:
  stage: test
  image: $TEST_IMAGE
  before_script:
    - pip install -r requirements.txt
    - pip install pytest pytest-cov

test-py312:
  extends: .test-base
  variables:
    TEST_IMAGE: python:3.12-alpine
  script: pytest

test-py311:
  extends: .test-base
  variables:
    TEST_IMAGE: python:3.11-alpine
  script: pytest
```

### Service commun

```yaml
.with-postgres: &postgres
  services:
    - name: postgres:16-alpine
      alias: db
  variables:
    POSTGRES_USER: app
    POSTGRES_PASSWORD: $PG_PASSWORD
    POSTGRES_DB: test

integration-tests:
  extends: .python-test
  <<: *postgres
  script: pytest integration/

e2e-tests:
  extends: .python-test
  <<: *postgres
  services:          # ⚠️ écrase le service précédent !
    - name: redis:7-alpine
      alias: cache
```

:::caution

Avec `<<: *alias`, les listes sont remplacées, pas fusionnées. Pour ajouter un service, utiliser `extends` plutôt qu'une ancre.

:::

## Bonnes pratiques

1. **Nommer les jobs cachés avec un `.` préfixe** : `.node-base`, `.docker-config`.
2. **Un job caché = une responsabilité** : ne pas faire un `.everything`.
3. **`extends` pour l'héritage, `!reference` pour les greffes**.
4. **Limiter à 2-3 niveaux de `extends`** maximum (lisibilité).
5. **Documenter les jobs de base** avec des commentaires.

## Quiz de rappel

1. Quelle est la différence entre `extends` et une ancre YAML (`<<: *alias`) ?
2. Que permet `!reference` que `extends` ne permet pas ?
3. Comment fusionner des listes avec `extends` ?
4. Un job caché `.job` est-il exécuté ?

:::correction

1. `extends` fusionne profondément (hash), fonctionne entre fichiers. Les ancres sont limitées au fichier courant et fusionnent via `<<:`.
2. Référencer une clé spécifique d'un job (ex: uniquement `before_script`), pas tout le job.
3. Impossible directement — utiliser `!reference` ou redéfinir la liste complète.
4. Non, les jobs dont le nom commence par `.` sont ignorés par le pipeline.

:::
