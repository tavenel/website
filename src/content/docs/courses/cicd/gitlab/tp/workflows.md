---
license: © 2026 Tom Avenel under 󰵫  BY-SA 4.0
title: TP – Workflows CI/CD avancés avec `workflow:rules` et `rules:variables`
type: cours
sidebar:
  order: 18
---

## Contexte professionnel

Dans les projets DevOps modernes, tous les événements Git ne doivent pas nécessairement déclencher un pipeline.

Par exemple :

* un commit sur une branche de fonctionnalité peut nécessiter uniquement des tests ;
* une Merge Request doit déclencher des validations de qualité ;
* une branche principale doit permettre un déploiement ;
* un tag de version doit déclencher un processus de release.

Sans contrôle précis, chaque push peut lancer inutilement des pipelines coûteux, augmenter la consommation des runners et ralentir les équipes.

GitLab fournit deux mécanismes complémentaires permettant de contrôler finement l'exécution des pipelines :

* **`workflow:rules`** : décide si un pipeline doit être créé ;
* **`rules:`** : décide quels jobs doivent être exécutés dans ce pipeline.

Cet exercice présente les mécanismes recommandés par GitLab pour construire des workflows CI/CD robustes, maintenables et adaptés aux différents cycles de développement.

## Objectifs pédagogiques

À l'issue de cet exercice, vous serez capable de :

* Contrôler la création des pipelines avec `workflow:rules`.
* Adapter dynamiquement le comportement d'un job avec `rules:variables`.
* Modifier les variables d'exécution selon le contexte Git.
* Construire des workflows différents pour les branches, les Merge Requests et les tags.
* Comprendre les différences entre les règles de pipeline et les règles de job.
* Remplacer les mécanismes historiques `only` et `except`.

## Compétences visées

* GitLab CI/CD avancé
* Gestion des workflows DevOps
* Industrialisation des déploiements
* Automatisation des releases
* Gouvernance des pipelines

:::caution

## Pourquoi éviter `only` et `except` ?

Pendant de nombreuses années, GitLab utilisait :

```yaml
only:
  - main
```

ou

```yaml
except:
  - tags
```

Bien que toujours supportées, ces directives sont aujourd'hui considérées comme des mécanismes historiques.

GitLab recommande désormais l'utilisation de :

```yaml
rules:
```

qui offrent davantage de flexibilité et de lisibilité avec : des expressions conditionnelles, la gestion des variables, et une compatibilité avec les workflows modernes.

:::

## Partie 1 – Contrôler la création des pipelines avec `workflow:rules`

### Objectif

Créer uniquement les pipelines réellement nécessaires.

### Analyse

Ajoutez la configuration suivante :

```yaml
workflow:
  rules:
    - if: '$CI_PIPELINE_SOURCE == "merge_request_event"'
    - if: '$CI_COMMIT_BRANCH == "main"'
    - if: '$CI_COMMIT_TAG'
    - when: never

stages:
  - test
  - deploy

test:
  stage: test
  image: alpine:3.20
  script:
    - echo "Tests"

deploy:
  stage: deploy
  image: alpine:3.20
  script:
    - echo "Déploiement"
  rules:
    - if: '$CI_COMMIT_BRANCH == "main"'
```

* Le pipeline sera créé uniquement en cas de merge request, push dans la `main`, ou création de tag Git.
* Le déploiement ne sera lancé que depuis la branche `main`
* La règle finale agit comme une règle de fermeture. Tout cas non explicitement autorisé est rejeté :

```yaml
- when: never
```

:::tip

Cette approche permet :

* de réduire le nombre de pipelines inutiles ;
* de diminuer la consommation des runners ;
* d'accélérer les cycles de développement ;
* de limiter les coûts d'infrastructure CI/CD.

:::

### Étapes

1. Réaliser un push dans la branche `main` et vérifier la bonne exécution du pipeline (tous les jobs).
2. Créer une merge-request et un git tag : vérifier que seul le job `test` se lance.
3. Ajouter un commit dans une nouvelle branche : vérifier que la CI n'est pas exécutée.

## Partie 2 – Adapter dynamiquement les variables avec `rules:variables`

### Objectif

Modifier automatiquement le comportement d'un job selon la branche utilisée.

### Exemple

Ajoutez :

```yaml
variables:
  DEPLOY_ENV: "development"

deploy:
  stage: deploy
  image: alpine:3.20

  rules:
    - if: '$CI_COMMIT_BRANCH == "main"'
      variables:
        DEPLOY_ENV: "production"

    - if: '$CI_COMMIT_BRANCH == "develop"'
      variables:
        DEPLOY_ENV: "staging"

  script:
    - echo "Déploiement vers $DEPLOY_ENV"
```

Réaliser un push dans `main`, un push dans `develop` et un push dans une autre branche et observer la valeur de la variable `$DEPLOY_ENV` dans chaque cas.

## Cas d'usage

:::tip

Cette technique peut être utilisée pour :

* choisir un cluster Kubernetes ;
* sélectionner une base de données ;
* définir un namespace ;
* adapter une configuration de déploiement.

:::

Elle évite de dupliquer plusieurs jobs presque identiques.

## Partie 3 – Adapter automatiquement le tag d'une image

### Objectif

Construire des images Docker avec un identifiant pertinent selon le contexte.

### Exemple

Ajoutez :

```yaml
variables:
  CI_IMAGE_TAG: $CI_COMMIT_SHORT_SHA

build:
  stage: test
  image: alpine:3.20

  rules:
    - if: '$CI_COMMIT_TAG'
      variables:
        CI_IMAGE_TAG: $CI_COMMIT_TAG

  script:
    - echo "Tag de l'image : $CI_IMAGE_TAG"
```

Cette pipeline permet de _tagger_ l'image Docker avec l'identifiant du commit courant. Cette pratique est très utile pour retrouver le commit à l'initiative de la création de l'image Docker, et ainsi identifier facilement ce qui tourne en production ou mettre à jour celle-ci de manière déterministe (depuis l'ID du commit directement).

## Questions de validation

1. Que fait `workflow: rules: - when: never` placé en fin de configuration ?
2. Les variables définies via `rules:variables` sont-elles visibles dans les autres jobs ?
3. Quelle est la différence entre `workflow:rules` et les `rules:` d'un job ?

:::correction

1. La règle `when: never` agit comme un règle par défaut pour supprimer le pipeline pour tous les cas non couverts par les règles précédentes. Sans cette règle, GitLab pourrait créer un pipeline dans des situations non prévues.
2. Non, elles sont limitées au scope au job qui les définit. Les autres jobs conservent leurs variables par défaut.
3. `workflow:rules` contrôle si un pipeline est créé ou non. Les `rules:` d'un job contrôlent si ce job spécifique est inclus dans le pipeline créé.

:::
