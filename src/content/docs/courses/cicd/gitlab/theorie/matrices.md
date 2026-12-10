---
license: © 2026 Tom Avenel under 󰵫  BY-SA 4.0
title: Matrices de jobs (parallel:matrix)
type: cours
sidebar:
  order: 14
---

## Objectifs

- Exécuter un job avec plusieurs combinaisons de variables.
- Utiliser `parallel:matrix` pour tests multi-versions.
- Exclure des combinaisons avec `exclude`.

## Principe

Une matrice génère N jobs à partir d'un seul template, en combinant des variables.

```yaml
test-matrix:
  stage: test
  image: $IMAGE
  parallel:
    matrix:
      - IMAGE: [node:18-alpine, node:20-alpine, node:22-alpine]
        DB: [postgres:16-alpine, mysql:8.0]
  services:
    - name: $DB
      alias: db
  script:
    - node --version
    - npm ci && npm test
```

Génère 6 jobs : 3 versions Node × 2 bases de données.

## Syntaxe complète

```yaml
parallel:
  matrix:
    - VAR1: [val1, val2]
      VAR2: [valA, valB, valC]
  # Résultat : 6 jobs (2 × 3)
```

Les variables sont disponibles dans le job : `$VAR1`, `$VAR2`, `$IMAGE`, `$DB`…

## Exclusion de combinaisons

```yaml
test:
  parallel:
    matrix:
      - PYTHON: ["3.10", "3.11", "3.12"]
        DJANGO: ["4.1", "4.2", "5.0"]
    exclude:
      - PYTHON: "3.10"
        DJANGO: "5.0"       # Django 5.0 ne supporte pas Python 3.10
      - PYTHON: "3.12"
        DJANGO: "4.1"       # Django 4.1 ne connaît pas Python 3.12
```

## Cas d'usage

### Tests multi-plateformes

```yaml
cross-platform:
  image: $OS
  parallel:
    matrix:
      - OS: [ubuntu:22.04, debian:12, almalinux:9]
  script:
    - cat /etc/os-release
    - ./test.sh
```

### Build multi-architectures

```yaml
build-multiarch:
  image: docker:27
  services: [docker:27-dind]
  parallel:
    matrix:
      - ARCH: [amd64, arm64]
  script:
    - docker build --platform linux/$ARCH -t app:$ARCH .
```

### Tests avec différents paramètres

```yaml
benchmark:
  parallel:
    matrix:
      - THREADS: [1, 2, 4, 8]
        CONCURRENCY: [10, 100, 1000]
  script:
    - ./run-benchmark --threads=$THREADS --concurrency=$CONCURRENCY
```

## `CI_JOB_NAME` — Nom unique

GitLab génère un nom unique pour chaque job de la matrice :

```
test-matrix: [node:18-alpine, postgres:16-alpine]
test-matrix: [node:18-alpine, mysql:8.0]
test-matrix: [node:20-alpine, postgres:16-alpine]
...
```

## Variables disponibles

Dans chaque job de la matrice :

- `$IMAGE`, `$DB`… : les valeurs de la matrice.
- `$CI_NODE_INDEX` : index du job (1-based).
- `$CI_NODE_TOTAL` : nombre total de jobs dans la matrice.

## Embarquer la matrice dans une variable

```yaml
.matrix-definition:
  parallel:
    matrix:
      - VERSION: [18, 20, 22]

test:
  extends: .matrix-definition
  image: node:$VERSION-alpine
  script: node test.js
```

## Limites

- Maximum 200 jobs par pipeline (GitLab.com).
- `needs:` ne peut pas référencer un job de matrice individuellement.
- Les combinaisons de grande taille (> 50 jobs) ralentissent le démarrage du pipeline.

## Quiz de rappel

1. Combien de jobs génère `matrix: [{A: [1,2,3], B: [x,y]}]` ?
2. Comment exclure une combinaison spécifique ?
3. Comment accéder aux valeurs de la matrice dans le script ?

:::correction

1. 6 (3 × 2).
2. `exclude: [{A: 1, B: x}]`.
3. Via les variables définies dans la matrice : `$A`, `$B`.

:::
