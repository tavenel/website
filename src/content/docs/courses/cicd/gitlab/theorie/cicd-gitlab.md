---
license: © 2026 Tom Avenel under 󰵫  BY-SA 4.0
title: Introduction à GitLab CI/CD
type: cours
sidebar:
  order: 6
---

## Objectifs

- Comprendre l'architecture pipeline, stage, job et runner.
- Maîtriser les mots-clés essentiels : `image`, `script`, `variables`, `rules`, `artifacts`, `cache`, `needs`.
- Diagnostiquer les échecs de pipeline.

## Le fichier `.gitlab-ci.yml`

Situé à la racine du projet, c'est le **manifeste** du pipeline. Il est versionné avec le code.

```yaml
# Exemple minimal
stages:                    # Définition des étapes
  - build
  - test
  - deploy

compile:                   # Nom du job (arbitraire)
  stage: build             # À quel stage il appartient
  image: golang:1.22       # Image Docker utilisée
  script:                  # Commandes à exécuter
    - go build -o app .

unit-tests:
  stage: test
  image: golang:1.22
  script:
    - go test ./...
  needs: [compile]         # Dépendance : attendre compile

deploy-staging:
  stage: deploy
  script: echo "Deploying..."
  environment:
    name: staging
  when: manual             # Exécution manuelle
```

## Comment GitLab exécute un pipeline

1. **Trigger** : push, merge request, schedule, API, web...
2. **Création** : GitLab lit `.gitlab-ci.yml` et construit le graphe de jobs.
3. **Ordonnancement** : les jobs sont groupés par stage. Les stages s'exécutent dans l'ordre.
4. **Attribution** : chaque job est assigné à un runner disponible avec les bons tags.
5. **Exécution** : le runner clone le dépôt, télécharge les artifacts, exécute les commandes.
6. **Résultat** : succès (vert) ou échec (rouge). Les logs et artifacts sont remontés.

## Architecture CI/CD

```
┌────────────────────────────────────────┐
│            .gitlab-ci.yml              │
│  Définit les jobs, stages, règles.     │
│  Versionné à la racine du projet.      │
└───────────────┬────────────────────────┘
                │ push / MR / schedule
                ▼
┌────────────────────────────────────────┐
│               Pipeline                 │
│  Ensemble ordonné de stages et jobs.   │
│  Déclenché par un événement.           │
│  ┌──────────┐ ┌──────────┐ ┌───────┐  │
│  │  Stage 1 │→│  Stage 2 │→│Stage 3│  │
│  │ ┌──────┐ │ │ ┌──────┐ │ │       │  │
│  │ │ Job A│ │ │ │ Job B│ │ │       │  │
│  │ │ Job B│ │ │ │ Job C│ │ │       │  │
│  │ └──────┘ │ │ └──────┘ │ │       │  │
│  └──────────┘ └──────────┘ └───────┘  │
└───────────────┬────────────────────────┘
                │ récupérés par
                ▼
┌────────────────────────────────────────┐
│               Runner                   │
│  Agent qui exécute les jobs.           │
│  Poll GitLab, clone le dépôt, exécute  │
│  les commandes, renvoie logs/artifacts.│
└────────────────────────────────────────┘
```

## Ordre d'exécution détaillé

```yaml
stages: [build, test, deploy]

# Stage 1 : build — tous les jobs build en parallèle
build-backend:
  stage: build
  script: make backend

build-frontend:
  stage: build
  script: make frontend

# Stage 2 : test — attend que TOUS les jobs build soient terminés
unit-tests:
  stage: test
  script: make test

# Contournement avec needs:
integration-tests:
  stage: test
  needs: [build-backend]      # Démarre dès que build-backend est fini
  script: make integration
```

Sans `needs`, les stages sont **séquentiels**. Avec `needs`, on crée un **DAG** (graphe acyclique dirigé).

## Variables prédéfinies essentielles

```yaml
debug-info:
  stage: test
  script:
    - echo "Projet : $CI_PROJECT_NAME"
    - echo "Branche : $CI_COMMIT_REF_NAME"
    - echo "Commit : $CI_COMMIT_SHORT_SHA"
    - echo "Pipeline : $CI_PIPELINE_ID"
    - echo "Job : $CI_JOB_ID"
    - echo "Auteur : $GITLAB_USER_LOGIN"
```

Autres variables utiles : <!-- interface -->

- `$CI_DEFAULT_BRANCH` : Nom de la branche par défaut (ex: main)
- `$CI_MERGE_REQUEST_IID` : ID de la MR (disponible uniquement en contexte MR)
- `$CI_PIPELINE_SOURCE` : push, web, schedule, merge_request_event…

Liste complète : <https://docs.gitlab.com/ee/ci/variables/predefined_variables.html>

## Types de pipelines

| Type | Déclencheur | Usage typique |
| ------ | ------------ | --------------- |
| **Branch pipeline** | Push sur une branche | CI standard |
| **Merge request pipeline** | MR ouverte/mise à jour | Validation avant merge |
| **Tag pipeline** | Push d'un tag | Release |
| **Scheduled pipeline** | Cron planifié | Nettoyage, nightly build |
| **API pipeline** | Appel API REST | Intégration externe |
| **Child pipeline** | Déclenché par un job parent | Monorepos |
| **Multi-project pipeline** | Déclenché depuis un autre projet | Chaînage inter-projets |

## État d'un job

| Icône | État | Signification |
| ------- | ------ | --------------- |
| 🔵 | Pending | En attente d'un runner |
| 🟠 | Running | En cours d'exécution |
| 🟢 | Success | Terminé avec succès |
| 🔴 | Failed | Échec (code retour ≠ 0) |
| ⚪ | Skipped | Non exécuté (rules non matchées) |
| 🟡 | Manual | En attente d'action humaine (bouton ▶️) |
| ⚠️ | Failed (allowed) | Échec mais allow_failure: true |
| 🚫 | Canceled | Annulé |

## Erreurs fréquentes

| Erreur | Cause | Solution |
| -------- | ------- | ---------- |
| "YAML invalid" | Indentation incorrecte | Utiliser 2 espaces, pas de tabulations |
| "Job stuck" / pending infini | Pas de runner avec les tags | Vérifier tags + runners disponibles |
| "Cannot connect to docker" | Besoin de DinD pour docker | `services: [docker:dind]` |
| "command not found" | Outil absent de l'image | Vérifier l'image, installer dans `before_script` |
| "Artifact not found" | Mauvais chemin | Chemins relatifs à `$CI_PROJECT_DIR` |
| "Permission denied" | Script non exécutable | `chmod +x` ou utiliser `bash script.sh` |

## Bonnes pratiques

1. **Un job = une responsabilité** : ne pas tout mettre dans un seul job.
2. **Images légères** : `alpine` plutôt que `ubuntu` pour des jobs simples.
3. **Artifacts avec expiration** : ne pas conserver inutilement les fichiers produits.
4. **Variables masquées** pour tout secret.
5. **workflow:rules** pour éviter les pipelines inutiles.
6. **interruptible: true** pour les jobs longs sur branches de travail.

## Mots-clés essentiels

### `image` — Environnement d'exécution

```yaml
job:
  image: python:3.12-alpine     # image publique Docker Hub
  # ou
  image: registry.gitlab.com/team/my-image:2.0  # image privée
```

### `before_script` / `after_script`

```yaml
job:
  before_script:
    - apt-get update && apt-get install -y curl
  script:
    - curl https://api.example.com/health
  after_script:
    - echo "Job terminé, succès ou échec"
```

`before_script` s'exécute avant le `script` du job ET avant chaque `script` hérité via `extends`.
`after_script` s'exécute toujours, même si `script` échoue.

### `variables` — Variables locales ou héritées

```yaml
variables:
  GLOBAL_VAR: "valeur pour tous les jobs"

job1:
  variables:
    JOB_VAR: "spécifique à ce job"
  script:
    - echo "$GLOBAL_VAR $JOB_VAR"
```

### `rules` — Conditions d'exécution (remplace `only`/`except`)

```yaml
production-deploy:
  script: ./deploy.sh
  rules:
    - if: $CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH
      when: manual
    - if: $CI_COMMIT_TAG =~ /^v\d+\.\d+\.\d+$/
    - when: never
```

Logique d'évaluation : première règle qui match = appliquée. Sinon passe à la suivante.

Clauses disponibles :

```yaml
rules:
  - if: $VAR == "valeur"           # condition
    when: always | manual | delayed | never | on_success | on_failure
    allow_failure: true | false
    exists: ["Dockerfile"]         # fichier doit exister
    changes: ["src/**/*"]          # fichier modifié dans cette MR/push
    variables: { FOO: "bar" }      # surcharger des variables
```

### job:when — Comportement du job

```yaml
lint:
  script: npm run lint
  when: always          # toujours (après chaque stage)

security-scan:
  script: scan.sh
  when: manual          # déclenché manuellement (bouton dans l'UI)
  allow_failure: true   # échec non bloquant

scheduled-cleanup:
  script: cleanup.sh
  only:
    - schedules         # uniquement via pipeline planifié
```

### `artifacts` — Fichiers conservés pour les jobs suivants

```yaml
build-app:
  script: npm run build
  artifacts:
    name: "build-$CI_COMMIT_SHORT_SHA"    # nom personnalisé
    paths:                                # fichiers/dossiers à conserver
      - dist/
      - build-report.txt
    exclude:
      - dist/cache/
    expire_in: 7 days                     # durée de rétention (défaut 30j)
    when: on_success                      # on_success | on_failure | always
```

Job suivant :

```yaml
test:
  needs: [build-app]     # reçoit automatiquement les artifacts de build-app
  script:
    - ls dist/
```

### `cache` — Accélération par réutilisation

```yaml
.frontend-cache:
  cache:
    key:
      files:
        - package-lock.json       # invalider si lockfile change
    paths:
      - node_modules/
      - .npm/

build:
  extends: .frontend-cache
  script: npm ci --cache .npm --prefer-offline
```

**Différence cache vs artifacts** :

| | Cache | Artifacts |
| --- | ------- | ----------- |
| Objectif | Performance | Transmission de livrables |
| Persistance | Non garanti (best-effort) | Conservé entre jobs du pipeline |
| Entre pipelines | Oui (branche, tag, MR) | Non (limité au pipeline courant) |
| Téléchargeable UI | Non | Oui |
| Transmission inter-job | Non | Oui |
| Utilisation | Dépendances npm/gems/maven | Binaires compilés, rapports |

:::caution

**Ne jamais utiliser le cache comme artifact !**

:::

## `workflow` — Contrôle global du pipeline

```yaml
workflow:
  name: '$CI_COMMIT_BRANCH'
  rules:
    - if: $CI_PIPELINE_SOURCE == "merge_request_event"
    - if: $CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH
    - if: $CI_COMMIT_TAG
    - when: never    # ignorer les autres cas (ex: push sur branche feature)
```

Évite de lancer des pipelines sur chaque push de branche non MR.

### `workflow:name` — Nom explicite du pipeline

```yaml
workflow:
  name: '$CI_PIPELINE_SOURCE: $CI_COMMIT_BRANCH'
```

Affiche "merge_request_event: feature/oauth" dans l'interface.

## Bonnes pratiques YAML pour `.gitlab-ci.yml`

### Ancres et alias YAML (avant `!reference`)

```yaml
.docker-config: &docker-config
  image: docker:27
  services:
    - docker:27-dind

build-image:
  <<: *docker-config
  script:
    - docker build -t app .

push-image:
  <<: *docker-config
  script:
    - docker push app
```

### `!reference` tags (GitLab 14.3+)

```yaml
.setup:
  before_script:
    - echo "Common setup"

.cleanup:
  after_script:
    - echo "Common cleanup"

job1:
  before_script: !reference [.setup, before_script]
  after_script: !reference [.cleanup, after_script]
  script: echo "Job 1"
```

### Validation

```bash
# Valider le .gitlab-ci.yml avant de commiter
glab ci lint

# Via l'API
curl --header "Content-Type: application/json" \
  "https://gitlab.com/api/v4/ci/lint" \
  --data '{"content": "..."}'
```

## Diagnostic des échecs

### Arbre de diagnostic

1. Pipeline échoue
   1. Échec avant execution job ?
│      a. YAML invalide → glab ci lint
│      b. Aucun runner avec les tags demandés → vérifier Paramètres > CI/CD > Runners
│      c. Pipeline bloqué (quota CI/CD dépassé sur SaaS)
   2. Échec du job ?
│      a. Image pull error → existe-t-elle ? accessible depuis le runner ?
│      b. Script error → lire les logs du job ligne par ligne
│      c. Variable manquante → `echo $VAR` (attention : masquée si sensible)
│      d. Timeout → augmenter `timeout:` ou optimiser le job
│      e. Dépendance non installée → l'image contient-elle les bons paquets ?
   3. Succès mais résultat inattendu ?
       a. Artifact manquant → vérifier `paths:` (chemins relatifs au projet)
       b. Cache non utilisé → vérifier `key:` et `paths:`
       c. Mauvaise branche/condition → `rules:` incorrecte

### Commandes de debugging

```yaml
debug-job:
  image: alpine:3.20
  script:
    - echo "=== Environnement ==="
    - env | sort
    - echo "=== Arborescence ==="
    - ls -la
    - echo "=== Pipeline ==="
    - echo "Branch: $CI_COMMIT_REF_NAME"
    - echo "Source: $CI_PIPELINE_SOURCE"
```

### Job `interruptible` et `timeout`

```yaml
long-test:
  script: sleep 3600
  interruptible: true      # annulé si un nouveau commit est poussé sur la branche
  timeout: 30 minutes      # timeout du job (défaut : 1h sur SaaS, configurable)
```

## Anatomie professionnelle d'un pipeline

Un pipeline d'entreprise répond à quatre questions :

1. **Quand ?** `workflow: rules` et `rules:`.
2. **Où ?** runner, tags, executor, image.
3. **Quoi ?** scripts de build/test/deploy.
4. **Avec quelles preuves ?** rapports, artifacts, logs, statut MR.

Exemple complet :

```yaml
workflow:
  rules:
    - if: $CI_PIPELINE_SOURCE == "merge_request_event"
    - if: $CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH
    - if: $CI_COMMIT_TAG =~ /^v\d+\.\d+\.\d+$/

stages:
  - lint
  - test
  - build
  - deploy

# ── Lint rapide ──
lint:
  stage: lint
  image: alpine:3.20
  script: ["echo lint"]
  rules:
    - changes: ["**/*.md", "**/*.yml", "**/*.json"]

# ── Tests parallélisés ──
unit-node:
  stage: test
  image: node:22-alpine
  before_script:
    - npm ci --cache .npm --prefer-offline
  script:
    - npm test -- --reporter=junit --reporter-options output=junit.xml
  cache:
    key:
      files: [package-lock.json]
    paths: [.npm/, node_modules/]
  artifacts:
    reports:
      junit: junit.xml

unit-python:
  stage: test
  image: python:3.12-alpine
  before_script:
    - pip install -r requirements.txt
  script:
    - pytest --junitxml=pytest.xml
  artifacts:
    reports:
      junit: pytest.xml

# ── Build ──
build:
  stage: build
  image: docker:27
  services: [docker:27-dind]
  before_script:
    - docker login -u "$CI_REGISTRY_USER" -p "$CI_REGISTRY_PASSWORD" "$CI_REGISTRY"
  script:
    - docker build -t "$CI_REGISTRY_IMAGE:$CI_COMMIT_SHORT_SHA" .
    - docker push "$CI_REGISTRY_IMAGE:$CI_COMMIT_SHORT_SHA"
  needs: [unit-node, unit-python]

# ── Déploiement ──
deploy-staging:
  stage: deploy
  script: ./deploy.sh staging
  environment:
    name: staging
  needs: [build]
  rules:
    - if: $CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH

deploy-production:
  stage: deploy
  script: ./deploy.sh production
  environment:
    name: production
  needs: [deploy-staging]
  when: manual
  rules:
    - if: $CI_COMMIT_TAG =~ /^v\d+\.\d+\.\d+$/
```

## Références essentielles

- Documentation officielle YAML : <https://docs.gitlab.com/ee/ci/yaml/>
- Variables prédéfinies : <https://docs.gitlab.com/ee/ci/variables/predefined_variables.html>
- Pipeline Editor intégré dans GitLab (Web IDE).
- `glab ci lint` pour validation en local.

## Quizz de rappel

1. Quelle est la différence entre un stage et un job ?
2. À quoi sert le mot-clé `needs` ?
3. Dans quel ordre les stages sont-ils exécutés ?
4. Comment un runner sait-il quel job exécuter ?
5. Où trouver la liste de toutes les variables prédéfinies ?

:::correction

1. Un stage est un groupe de jobs exécutés séquentiellement ; un job est une unité d'exécution.
2. `needs` crée des dépendances entre jobs, permettant de démarrer un job dès que ses dépendances sont satisfaites, sans attendre la fin du stage complet.
3. Dans l'ordre défini par `stages:`, sauf contournement par `needs`.
4. Le runner poll l'API GitLab et récupère les jobs correspondant à ses tags.
5. <https://docs.gitlab.com/ee/ci/variables/predefined_variables.html>

:::
