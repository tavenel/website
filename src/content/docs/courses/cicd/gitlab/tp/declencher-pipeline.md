---
license: © 2026 Tom Avenel under 󰵫  BY-SA 4.0
title: TP – Déclencher un pipeline GitLab CI/CD
type: cours
sidebar:
  order: 23
---

## Contexte professionnel

Dans une chaîne CI/CD moderne, tous les pipelines ne sont pas déclenchés de la même manière.

Selon les besoins métier, un pipeline peut être lancé :

* automatiquement après un commit ;
* manuellement par un opérateur ;
* par une application externe via API ;
* à une date planifiée ;
* depuis un autre projet GitLab.

La maîtrise de ces différents modes de déclenchement est essentielle pour construire des processus d'intégration et de déploiement adaptés aux contraintes opérationnelles.

Quelques exemples courants :

* déclenchement manuel d'une mise en production ;
* exécution nocturne de tests de régression ;
* lancement d'un pipeline depuis un portail de self-service ;
* orchestration de plusieurs projets dans une même chaîne de livraison.

Cet exercice présente les principaux mécanismes de déclenchement proposés par GitLab.

## Objectifs pédagogiques

À l'issue de cet exercice, vous serez capable de :

* Déclencher un pipeline manuellement.
* Utiliser l'API GitLab pour lancer un pipeline.
* Planifier des exécutions récurrentes.
* Comprendre le principe des pipelines multi-projets.
* Passer des variables lors du déclenchement.
* Choisir le mode de déclenchement adapté à un besoin métier.

## Compétences visées

* GitLab CI/CD
* Automatisation DevOps
* Déploiement applicatif
* Orchestration de pipelines
* Exploitation et production

## Partie 1 – Déclenchement manuel

### Objectif

Permettre à un utilisateur de décider du moment exact d'exécution d'un job.

### Configuration

Ajoutez le job suivant :

```yaml
stages:
  - deploy

deploy-prod:
  stage: deploy
  image: alpine:3.20

  script:
    - echo "Déploiement manuel en production"

  when: manual

  rules:
    - if: '$CI_COMMIT_BRANCH == "main"'
```

Lorsqu'un pipeline est exécuté sur la branche `main` le job n'est pas exécuté automatiquement mais apparaît dans GitLab avec un bouton :

```text
▶ Play
```

### Cas d'usage professionnel

:::tip

Cette approche est fréquemment utilisée pour :

* les déploiements en production ;
* les opérations de maintenance ;
* les mises à jour applicatives critiques ;
* les opérations nécessitant une validation humaine.

:::

## Partie 2 – Déclenchement via l'API GitLab

### Objectif

Permettre à une application externe de lancer un pipeline.

### Déclenchement du pipeline via l'API

1. Créer un token de déclenchement de piipeline : aller dans **Paramètres > CI/CD > Jetons de déclenchement de pipeline**
2. Récupérer l'ID du projet dans **Paramètres > Général**
3. Exécutez le pipeline via l'API :

```bash
curl -X POST \
  -F token=VOTRE_TOKEN \
  -F "ref=main" \
  https://gitlab.com/api/v4/projects/VOTRE_PROJECT_ID/trigger/pipeline
```

:::tip

Il est possible d'injecter des variables au pipeline (par exemple `DEPLOY_ENV=staging`) par le paramètre supplémentaire : `-F "variables[DEPLOY_ENV]=staging"`

:::

### Cas d'usage professionnel

Cette méthode est utilisée pour :

* des portails de déploiement ;
* des outils ITSM ;
* des plateformes de self-service ;
* des orchestrateurs externes ;
* des systèmes de gestion des releases.

## Partie 3 – Planifier des pipelines

### Objectif

Exécuter automatiquement des pipelines selon un calendrier défini.

### Création d'un schedule

Dans GitLab, aller dans **Compilation → Planifications de pipeline** et créer un nouveau schedule.

:::tip

Gitlab utilise la notation _cron_ pour définir la récurrence des exécutions, par exemple `0 6 * * 1-5` :

* Les trois premières lettres des noms des mois et des jours de la semaine correspondent aux termes anglais, quelle que soit la casse.
* On peut écrire des plages de valeurs (inclusif) : `8-11`
* On peut écrire des listes de plages : `1,2,5,9` ou `0-4,8-12`
* Une valeur suivie de `/<nombre>` correspond à une cadence : `0-23/2` est équivalent à `0,2,4,6,8,10,12,14,16,18,20,22`
  * `*/2` : "tous les deux temps"

```text
# Planification Cron
# .---------------- minute (0 - 59)
# |  .------------- hour (0 - 23)
# |  |  .---------- day of month (1 - 31)
# |  |  |  .------- month (1 - 12) OR jan,feb,mar,apr ...
# |  |  |  |  .---- day of week (0 - 6) (Sunday=0 or 7)
# |  |  |  |  |     OR sun,mon,tue,wed,thu,fri,sat
# *  *  *  *  *
```

:::

:::link
Pour s'aider à écrire les `crontab` et les vérifier, on pourra utiliser l'excellent site : <https://crontab.guru/>
:::

### Job associé

Il est possible de n'exécuter un Job que sur planification avec `$CI_PIPELINE_SOURCE == "schedule"` :

```yaml
nightly-build:
  stage: build
  image: alpine:3.20

  script:
    - echo "Build planifié : $ENV"
    - date

  rules:
    - if: '$CI_PIPELINE_SOURCE == "schedule"'
```

### Cas d'usage professionnel

Les schedules sont utilisés pour :

* les builds nocturnes ;
* les tests de charge ;
* les scans de sécurité ;
* les mises à jour de dépendances ;
* les sauvegardes automatisées.

## Partie 4 – Déclenchement multi-projets

### Objectif

Orchestrer plusieurs projets GitLab dans une même chaîne CI/CD.

### Exemple

Dans le projet B :

```yaml
trigger-prod:
  stage: deploy

  trigger:
    project: mon-groupe/projet-a
```

## Fonctionnement

Le pipeline du projet B déclenche automatiquement :

```text
projet-a
```

Cette approche permet de séparer :

* le code applicatif ;
* l'infrastructure ;
* les déploiements ;
* les opérations de sécurité.

### Cas d'usage professionnel

Voici un exemples courant de pipeline multi-projets où chaque pipeline déclenche le suivant :

1. Projet applicatif (ex: application-web)
2. Projet infrastructure (ex: terraform-platform)
3. Projet déploiement (ex: kubernetes-deployment)

## Comparaison des modes de déclenchement

| Mode         | Déclencheur         | Cas d'usage          |
| ------------ | ------------------- | -------------------- |
| Push Git     | Commit              | Intégration continue |
| Manual       | Utilisateur         | Production           |
| API          | Application externe | Automatisation       |
| Schedule     | Cron                | Tâches périodiques   |
| Multi-projet | Pipeline GitLab     | Orchestration        |

## Bonnes pratiques professionnelles

* **Sécuriser les déclenchements API**. Les tokens doivent être stockés dans les variables GitLab, masqués, protégés et disposer du minimum de privilèges.
* **Limiter les déploiements manuels** et les réserver aux opérations nécessitant une validation humaine.
* **Documenter les schedules** : chaque planification doit préciser son objectif, sa fréquence, son propriétaire et son impact sur l'infrastructure.
* **Utiliser les pipelines multi-projets avec parcimonie**. Une chaîne trop complexe devient difficile à diagnostiquer, à maintenir et à sécuriser.

## Questions de validation

1. Quelle est la différence entre `when: manual` et l'absence de condition ?
2. Comment transmettre des variables lors d'un déclenchement API ?
3. À quoi sert un pipeline schedule ?

:::correction

1. Un job `when: manual` ne s'exécute pas automatiquement. Il affiche un bouton ▶ dans l'interface. Sans `when: manual`, le job s'exécute automatiquement dès que ses conditions (`rules`) sont remplies.
2. Via le paramètre `-F variables[MA_VAR]=valeur` dans l'API curl, ou via le champ **Variables** dans l'interface de déclenchement. Les variables de déclenchement ont la priorité la plus haute.
3. Un pipeline schedule exécute le pipeline à intervalles réguliers (cron). Utile pour des builds de nuit, des tests de régression automatiques, ou la mise à jour de cache.

:::
