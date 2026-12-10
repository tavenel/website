---
license: © 2026 Tom Avenel under 󰵫  BY-SA 4.0
title: TP GitLab Runners - ciblage, diagnostic et création d'un runner dédié
type: cours
sidebar:
  order: 25
---

## Contexte professionnel

Dans une architecture GitLab CI/CD, les **runners** constituent les agents d’exécution des pipelines. Ils sont responsables de l’exécution concrète des jobs (build, test, deploy) et représentent un composant critique de l’infrastructure DevOps.

La mauvaise gestion des runners peut entraîner :

* des pipelines bloqués en état *pending* ;
* des exécutions sur des environnements non adaptés ;
* des problèmes de sécurité (exposition de secrets, accès réseau non contrôlé) ;
* des performances incohérentes entre environnements CI/CD.

Pour éviter ces problèmes, les organisations mettent en place :

* des runners partagés (niveau instance ou groupe) ;
* des runners dédiés par projet ou par environnement ;
* un système de **tags** pour contrôler précisément l’exécution des jobs.

Cet exercice vise à comprendre le fonctionnement interne des runners, leur sélection via tags, ainsi que les mécanismes de diagnostic et de création d’un runner dédié.

## Objectifs pédagogiques

À l’issue de ce TP, vous serez capable de :

* Identifier le runner utilisé par un job CI/CD.
* Comprendre le fonctionnement des executors GitLab Runner.
* Diagnostiquer un job bloqué en état *pending*.
* Comprendre et utiliser les tags de runners.
* Configurer le ciblage explicite d’un runner.
* Interpréter les variables système liées aux runners.
* (Optionnel) Installer et enregistrer un runner dédié.
* Appliquer des bonnes pratiques de sécurité autour des runners.

## Compétences visées

* GitLab CI/CD avancé
* Infrastructure CI/CD
* GitLab Runner
* Isolation d’exécution
* Debugging de pipelines
* Sécurité des environnements DevOps
* Gestion des agents d’exécution

## Prérequis

* Projet GitLab fonctionnel avec pipeline existant.
* Accès à l’interface GitLab du projet.
* Connaissances de base sur `.gitlab-ci.yml`.
* (Optionnel) Accès à une machine Linux avec Docker pour la partie avancée.

## Analyse des runners existants

### Objectif

Comprendre quel runner exécute un job et comment GitLab sélectionne l’agent d’exécution.

### Identifier le runner utilisé par un job

1. Lancez un pipeline existant.
2. Ouvrez un job terminé.
3. Analysez les logs.

Dans les logs, identifiez :

* le runner utilisé :

  ```
  Running on runner-XXXXXX
  ```

* le type d’executor :

  ```
  Using Docker executor with image alpine:3.20
  ```

* la phase d’initialisation :

  ```
  Preparing the "docker" executor
  ```

Ces informations permettent de déterminer :

* quel agent a exécuté le job ;
* dans quel environnement il s’est exécuté ;
* quel mode d’isolation est utilisé.

### Explorer les runners du projet

![GitLab.com — runners](@assets/gitlab/runners.png)

Accédez à : **Paramètres > CI/CD > Runners** <!-- interface -->

Analysez :

* runners disponibles (shared / group / project) ;
* statut (online / offline) ;
* tags associés ;
* capacité d’exécution.

## Simulation d’un job bloqué (pending)

### Objectif

Comprendre le rôle des tags dans la sélection des runners.

### Étapes

Créez un job avec un tag qui n'existe pas :

```yaml
job-impossible:
  stage: test
  image: alpine:3.20
  tags: [runner-qui-nexiste-pas]
  script:
    - echo "Ce job ne sera jamais exécuté"
```

### Résultat attendu

* Le job reste en état **pending**.
* GitLab affiche un message indiquant :

  > This job is stuck because there are no active runners with the specified tags.

### Analyse

Ce comportement est normal :

* GitLab recherche un runner correspondant aux tags.
* Aucun runner ne correspond.
* Le job est mis en attente indéfiniment.

### Correction

Deux solutions :

* supprimer le champ `tags` ;
* utiliser un tag existant dans l’infrastructure.

## Ciblage précis d’un runner

Examinez les `tags` des runners dans **Paramètres → CI/CD → Runners**. <!-- interface -->

Si plusieurs runners sont disponibles, testez le ciblage en utilisant des `tags`, par exemple :

```yaml
verify-runner:
  stage: test
  image: alpine:3.20
  script:
    - "echo Runner: $CI_RUNNER_ID - $CI_RUNNER_DESCRIPTION"
    - "echo Tags: $CI_RUNNER_TAGS"
    - "echo Executor: $CI_RUNNER_EXECUTABLE_ARCH"
    - uname -a
    - cat /etc/os-release 2>/dev/null || echo "Pas de os-release"
  tags: [saas-linux-small-amd64]
```

### Variables importantes

| Variable                 | Description                  |
| ------------------------ | ---------------------------- |
| `$CI_RUNNER_ID`          | Identifiant unique du runner |
| `$CI_RUNNER_DESCRIPTION` | Nom/description              |
| `$CI_RUNNER_TAGS`        | Tags associés                |
| `$CI_RUNNER_VERSION`     | Version du runner            |

### Enjeux

Le tagging permet de :

* séparer les environnements (linux, windows, gpu, docker) ;
* isoler les workloads sensibles ;
* contrôler l’exécution des pipelines ;
* optimiser les performances.

## Runner dédié

### Objectif

Créer un runner spécifique à un projet pour isoler les exécutions.

### Prérequis

:::caution
Cette partie nécessite Docker et l'installation de `gitlab-runner` sur une machine Linux. Réalisez-la uniquement si l'infrastructure le permet.
:::

### Création d’un runner projet

Dans GitLab, choisir : **Paramètres → CI/CD → Runners → Créer un runner de projet**. <!-- interface -->

Configurer :

* tag : `docker-lab`
* option : autoriser les jobs non taggés (optionnel, pour récupérer les jobs sans tag spécifique vers ce runner).

### Installation du GitLab Runner

Nous allons déployer et enregistrer un nouveau runner GitLab utilisant Docker :

```bash
curl -L --output /usr/local/bin/gitlab-runner \
  "https://gitlab-runner-downloads.s3.amazonaws.com/latest/binaries/gitlab-runner-linux-amd64"

chmod +x /usr/local/bin/gitlab-runner
useradd --comment 'GitLab Runner' --create-home gitlab-runner
```

### Enregistrement

```bash
sudo gitlab-runner register \
  --url https://gitlab.com \
  --token <TOKEN> \
  --executor docker \
  --docker-image alpine:3.20 \
  --description "Runner lab Docker"
```

:::caution
Le token d'enregistrement s'affiche à l'enregistrement du runner.
:::

### Lancement

```bash
gitlab-runner run
```

### Vérification du runner

```yaml
runner-check:
  image: alpine:3.20
  tags: [docker-lab]
  script:
    - echo "Runner: $CI_RUNNER_DESCRIPTION"
    - echo "ID: $CI_RUNNER_ID"
    - uname -a
    - docker --version
```

### Résultat attendu

* le runner apparaît **online** ;
* le job s’exécute sur le runner dédié ;
* les logs confirment le bon ciblage.

### Nettoyage

```bash
gitlab-runner unregister --name "Runner lab Docker"
```

## Questions de réflexion

1. Pourquoi éviter les runners shell en production ?
2. Qu’est-ce qu’un runner protégé ?
3. À quoi servent les tags runner ? Pourquoi doivent-ils être strictement contrôlés ?
4. Quels risques si un runner a accès au réseau interne ?
5. Comment empêcher l’exécution de jobs non fiables sur un runner sensible ?
6. Comment un runner récupère-t-il les jobs ?
7. Comment lister les runners ?

:::correction

1. Les runners shell s'exécutent directement sur l’hôte, sans isolation forte → risques élevés de contamination et d’exposition des secrets.
2. Un runner protégé n’exécute que les branches/tags protégés (main, release/*).
3. Les tags runner permettre le ciblage précis des jobs vers des runners compatibles. Ils sont un mécanisme de routage critique pour la sécurité, la performance et
plus globalement la gouvernance CI/CD.

4. Un runner récupère les jobs par polling HTTPS : le runner contacte périodiquement l'API GitLab pour récupérer des jobs. Aucun port entrant nécessaire.
5. On peut lister les runners via l'interface GitLab ou par API REST `/projects/:id/runners` ou par la CLI : `glab api projects/:id/runners`.

:::
