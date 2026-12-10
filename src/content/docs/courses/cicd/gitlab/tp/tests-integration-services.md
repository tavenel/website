---
license: © 2026 Tom Avenel under 󰵫  BY-SA 4.0
title: TP Exécuter des tests d'intégration avec des services conteneurisés et publier des rapports JUnit
type: cours
sidebar:
  order: 21
---

## Contexte professionnel

Dans une démarche DevOps moderne, la simple exécution de tests unitaires n'est généralement pas suffisante pour garantir la qualité d'une application.

Les équipes mettent en œuvre plusieurs niveaux de validation :

* tests unitaires ;
* tests d'intégration ;
* tests fonctionnels ;
* tests de performance ;
* tests de sécurité.

Les tests d'intégration permettent de vérifier que l'application interagit correctement avec ses dépendances techniques (base de données, cache, broker de messages, API externes, etc.).

Pour automatiser ces validations, GitLab CI/CD permet de démarrer des conteneurs auxiliaires appelés **services**, qui sont accessibles pendant l'exécution d'un job.

## Objectifs pédagogiques

À l'issue de cet exercice, vous serez capable de :

* Comprendre le rôle des services dans GitLab CI/CD.
* Exécuter des tests d'intégration dans un pipeline.
* Utiliser PostgreSQL comme service temporaire.

## Compétences visées

* GitLab CI/CD
* Tests automatisés
* Tests d'intégration
* Qualité logicielle
* Observabilité des pipelines

## Contexte de l'exercice

Votre équipe développe une application Python qui s'appuie sur une base de données PostgreSQL.

Avant chaque intégration de code, les tests doivent être exécutés automatiquement afin de détecter les régressions le plus tôt possible.

Votre mission consiste à mettre en place cette chaîne de validation dans GitLab CI/CD.

## Prérequis

Avant de commencer, assurez-vous de disposer :

* d'un projet GitLab ;
* d'un pipeline CI/CD opérationnel ;
* d'un GitLab Runner avec exécution Docker ;
* d'un dépôt contenant les fichiers de l'exercice.

## Partie 1 – Configurer un job de tests avec PostgreSQL

### Objectif

Démarrer automatiquement une base PostgreSQL pendant l'exécution des tests.

### Étapes

Ajoutez le job suivant dans votre pipeline :

```yaml
integration-tests:
  stage: test
  image: python:3.12-alpine

  services:
    - name: postgres:16-alpine
      alias: db

  variables:
    POSTGRES_USER: postgres
    POSTGRES_PASSWORD: example
    POSTGRES_DB: app

  before_script:
    - pip install pytest psycopg[binary]
  script:
    - pytest --junitxml=report.xml

  artifacts:
    when: always
    reports:
      junit: report.xml
    paths:
      - report.xml
```

## Comprendre le Service PostgreSQL

GitLab démarre automatiquement un conteneur PostgreSQL accessible depuis le job grâce au bloc de déclaration `services` :

```yaml
services:
  - name: postgres:16-alpine
    alias: db
```

L'hôte `db` devient alors résolvable par DNS à l'intérieur du conteneur principal du pipeline.

Dans une application réelle, la chaîne de connexion pourrait être :

```text
postgresql://postgres:example@db/app
```

### Variables PostgreSQL

Les variables PostgreSQL sont utilisées par l'image PostgreSQL pour initialiser la base :

```yaml
POSTGRES_PASSWORD: example
POSTGRES_DB: app
```

## Bonnes pratiques professionnelles

* **Isoler les dépendances** en utilisant les services GitLab plutôt qu'une base ou un serveur externe. Cela améliore la reproductibilité, la stabilité et la fiabilité des tests.

:::caution

Les tests d'intégration sont souvent beaucoup plus coûteux en ressources matérielles et en temps d'exécution que les tests unitaires : on ne les exécutera donc pas toujours sur tous les commits de code (là où cette contrainte est moindre pour les tests unitaires).

:::
