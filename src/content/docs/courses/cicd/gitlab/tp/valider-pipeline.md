---
license: © 2026 Tom Avenel under 󰵫  BY-SA 4.0
title: TP Valider et fiabiliser ses pipelines GitLab CI/CD
type: cours
sidebar:
  order: 7
---

## Contexte professionnel

Dans un environnement CI/CD mature, un pipeline ne doit jamais être considéré comme "valide" uniquement parce qu’il est exécuté avec succès.

Les erreurs de configuration sont fréquentes et peuvent entraîner :

* des jobs non exécutés (mauvais `stage`) ;
* des déploiements involontaires ;
* des incohérences entre environnements ;
* des pipelines incomplets ou silencieusement dégradés.

Dans les équipes DevOps structurées, la validation d’un pipeline fait partie intégrante du processus de livraison.

GitLab propose plusieurs mécanismes pour fiabiliser cette étape :

* le **CI Lint** (validation syntaxique et sémantique) ;
* la simulation de pipeline ;
* les outils CLI comme `glab`.

Cet exercice introduit ces mécanismes pour permettre une validation préventive des pipelines avant leur exécution.

## Objectifs pédagogiques

À l’issue de cet exercice, vous serez capable de :

* Valider un pipeline via GitLab CI Lint.
* Identifier les erreurs de configuration avant exécution.
* Comprendre la différence entre validation syntaxique et sémantique.
* Utiliser un linter en local via CLI.
* Diagnostiquer un pipeline invalide.

## Compétences visées

* CI/CD GitLab avancé
* Qualité et fiabilisation des pipelines
* Debug de configuration CI
* Structuration de pipelines
* Outillage DevOps

## Partie 1 — Valider un pipeline avec GitLab CI Lint

### Objectif

Utiliser l’outil CI Lint pour valider la structure et la logique d’un pipeline avant exécution.

### Accès à l’outil

* Gitlab fournit un _linter_ pour vérifier directement la validité d'un pipeline via l'URL : `https://PROJECT_URL/-/ci/lint`
* Depuis l'interface Web, la validation est accessible depuis l'éditeur web de pipelines : `Compilation → Éditeur de Pipeline → Valider`

### Test d'un pipeline valide

Collez le YAML suivant :

```yaml
stages: [build, test, deploy]

variables:
  IMAGE_TAG: $CI_COMMIT_SHORT_SHA

build:
  stage: build
  image: alpine:3.20
  script:
    - echo "Build ${IMAGE_TAG}"

test:
  stage: test
  image: alpine:3.20
  script:
    - echo "Tests"

deploy:
  stage: deploy
  image: alpine:3.20
  rules:
    - if: $CI_COMMIT_BRANCH == "main"
  script:
    - echo "Deploy ${IMAGE_TAG}"
```

Le CI Lint doit indiquer :

* YAML valide ;
* 3 jobs détectés ;
* pipeline simulé cohérent ;
* règles `rules:` prises en compte.

### Enjeu professionnel

Ce type de validation permet de :

* détecter les erreurs avant merge ;
* éviter les pipelines cassés en production ;
* standardiser les pratiques CI/CD.

## Partie 2 — Détecter un pipeline invalide

### Objectif

Comprendre les erreurs de configuration fréquentes.

### Étapes

Collez le pipeline suivant :

```yaml
stages: [build]

build:
  stage: build
  image: alpine:3.20
  script: echo "Build"

test:
  stage: test
  image: alpine:3.20
  script: echo "Test : invalide"
```

### Problèmes à identifier

1. Le fichier YAML est invalide : le caractère "`:`" indique une nouvelle section "clé:valeur". La solution est d'échapper toute la commande : `script: "echo … "`
2. Le job `test` est déclaré avec : `stage: test` alors que seul le stage `build` est attendu : il faut ajouter ce stage à la liste.

## Partie 3 — Validation locale avec CLI

Il est possible de valider un pipeline sans passer par GitLab UI en utilisant la CLI `glab` :

```bash
glab ci lint
```

Passer par la CLI est utile pour vérifier rapidement un changement, notamment pour une pré-validation avant push afin d'éviter de casser la CI/CD au moment de l'intégraiton.

## Bonnes pratiques professionnelles

* **Valider avant merge** : la CI/CD est un process critique qui peut impacter le travail de toute l'équipe de développement. Toujours valider un pipeline avant son intégration dans le dépôt de code.
* **Structurer les pipelines** pour minimiser l'impact des changements (utiliser `include`, templates réutilisables, séparation logique des responsabilités). Voir le TP sur les templates CI/CD.
* **Coupler CI Lint et review MR** : utiliser la CI/CD pour valider sa propre configuration avec un pipeline dédié à l'intégration (lint du fichier, détection de leak de secrets, …). Voir le TP sur la sécurité CI/CD.
