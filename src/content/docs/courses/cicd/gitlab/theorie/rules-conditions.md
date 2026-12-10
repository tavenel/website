---
license: © 2026 Tom Avenel under 󰵫  BY-SA 4.0
title: Contrôler l'exécution des pipelines avec Rules et Workflow Rules
type: cours
sidebar:
  order: 10
---

## Introduction

Dans une organisation moderne, les pipelines CI/CD constituent le moteur d'automatisation du cycle de vie logiciel.

Cependant, exécuter systématiquement l'ensemble des tests, analyses et déploiements à chaque modification du code n'est ni efficace ni économiquement viable :

* augmentation du temps de feedback ;
* consommation excessive de ressources runners ;
* saturation des infrastructures CI/CD ;
* ralentissement des équipes de développement.

Pour répondre à ces problématiques, GitLab fournit un mécanisme puissant de contrôle conditionnel basé sur :

* `rules:`
* `workflow:rules`

Ces fonctionnalités permettent d'adapter dynamiquement le comportement des pipelines selon :

* la branche concernée ;
* le type d'événement Git ;
* les fichiers modifiés ;
* la présence de certains composants ;
* le contexte métier ou technique.

La maîtrise de ces mécanismes constitue aujourd'hui une compétence essentielle pour la conception de pipelines CI/CD professionnels.

## Objectifs pédagogiques

À l'issue de ce module, vous serez capable de :

* Contrôler précisément l'exécution des jobs GitLab.
* Déclencher des traitements uniquement lorsque cela est pertinent.
* Réduire la consommation des runners.
* Accélérer les pipelines.
* Implémenter des workflows adaptés aux environnements d'entreprise.
* Remplacer les mécanismes historiques `only` et `except`.
* Construire des pipelines intelligents et maintenables.

## Pourquoi contrôler l'exécution des pipelines ?

Considérons un projet comportant :

* Frontend React ;
* Backend Java ;
* Infrastructure Terraform ;
* Documentation.

Si un développeur modifie uniquement le README.md, est-il nécessaire de :

* lancer les tests Java ?
* reconstruire les images Docker ?
* exécuter Terraform ?

Probablement non.

Un pipeline correctement configuré doit être capable de comprendre le contexte du changement et d'adapter son comportement.

C'est précisément le rôle des règles GitLab.

## De only/except vers rules

Historiquement, GitLab utilisait :

```yaml
only:
  - main

except:
  - tags
```

Cette syntaxe reste fonctionnelle mais est désormais considérée comme obsolète.

GitLab recommande l'utilisation de :

```yaml
rules:
```

qui offre davantage de souplesse et de lisibilité.

## Fonctionnement général de rules

Une règle est un mécanisme de décision appliqué à un job.

GitLab évalue les règles de haut en bas.

La première règle valide est appliquée.

Les règles suivantes sont ignorées.

Exemple :

```yaml
job:
  rules:
    - if: $CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH
      when: always

    - if: $CI_PIPELINE_SOURCE == "merge_request_event"

    - when: manual
```

## Les clauses disponibles dans Rules

### if

La clause la plus utilisée.

Elle permet de construire des expressions conditionnelles.

Exemple :

```yaml
rules:
  - if: '$CI_COMMIT_BRANCH == "main"'
```

### changes - Déclenchement basé sur les fichiers modifiés

Dans les grands projets, exécuter tous les jobs à chaque commit est coûteux.

`changes` déclenche un job uniquement lorsque certains fichiers sont modifiés.

Exemple :

```yaml
frontend-tests:
  script: npm test

  rules:
    - changes:
        - frontend/**/*
        - package.json
```

Le job ne s'exécute que si le frontend a été modifié.

#### fonctionnement

* Dans un Push, GitLab compare le commit précédent VS commit courant
* Dans une Merge Request, GitLab compare la branche source VS la Branche cible

Ce comportement permet de cibler précisément les impacts d'une modification.

#### motifs de recherche (glob patterns)

GitLab utilise des expressions de type glob.

Exemples :

```yaml
src/**/*
```

Tous les fichiers sous `src`.

```yaml
*.md
```

Tous les fichiers Markdown à la racine.

```yaml
**/*.yml
```

Tous les fichiers YAML du dépôt.

```yaml
{frontend,backend}/**/*
```

Les deux répertoires.

### exists - vérifier l'existence de composants

`exists` vérifie la présence d'un ou plusieurs fichiers afin d'activer uniquement les jobs pertinents.

Par exemple dans un monorepo, certains projets peuvent ne pas contenir de Dockerfile :

```yaml
docker-build:
  rules:
    - exists:
        - Dockerfile
```

Le job est créé uniquement si le fichier existe.

### when

Détermine le comportement du job lorsque la règle correspond.

#### Exécution automatique

```yaml
when: on_success
```

ou

```yaml
when: always
```

Le job s'exécute automatiquement.

#### Exécution manuelle

```yaml
when: manual
```

Un bouton apparaît dans GitLab.

L'utilisateur décide du lancement.

Utilisé fréquemment pour :

* les déploiements ;
* les rollbacks ;
* les opérations sensibles.

#### Exécution différée

```yaml
when: delayed
start_in: 30 minutes
```

Le job démarre automatiquement après un délai.

Exemple :

```yaml
restart-service:
  rules:
    - if: '$CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH'
      when: delayed
      start_in: 30 minutes
```

#### Désactivation

```yaml
when: never
```

Le job n'est jamais créé.

### variables

Permet de modifier dynamiquement des variables.

### allow_failure

Autorise un échec sans interrompre le pipeline.

## Workflow Rules : contrôler la création du pipeline

Jusqu'ici, nous avons contrôlé les jobs.

Mais parfois il est préférable de ne pas créer de pipeline du tout.

C'est le rôle de :

```yaml
workflow:
```

### Exemple

```yaml
workflow:
  rules:
    - if: $CI_PIPELINE_SOURCE == "merge_request_event"

    - if: $CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH

    - if: $CI_COMMIT_TAG

    - when: never
```

Cette règle de Workflow indique de créer un pipeline :

* pour les Merge Requests ;
* pour la branche principale ;
* pour les tags ;
* Mais d'ignorer les branches de développement isolées

Résultat :

* moins de charge ;
* moins de coûts ;
* feedback plus pertinent.

### Nommer explicitement les pipelines

GitLab permet de personnaliser le nom visible dans l'interface afin de faciliter le suivi des exécutions.

Exemple :

```yaml
workflow:
  name: '$CI_PIPELINE_SOURCE - $CI_COMMIT_REF_NAME'
```

Affichage :

```text
merge_request_event - feature/oauth
```

ou

```text
push - main
```

## Combiner plusieurs conditions

Exemple :

```yaml
deploy:
  rules:
    - if: $CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH
      changes:
        - src/**/*
        - terraform/**/*
      when: always

    - if: $CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH
      when: manual
```

Interprétation : Si branche principale ou modifications applicatives, alors déploiement automatique ; Sinon déploiement manuel.
Cette logique est fréquente en entreprise.

## Modifier des variables dynamiquement

GitLab permet d'adapter le comportement d'un job.

Exemple :

```yaml
test:
  rules:
    - if: $CI_PIPELINE_SOURCE == "merge_request_event"
      variables:
        REPORTER: junit

    - if: $CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH
      variables:
        REPORTER: tap
```

Le même job adopte un comportement différent selon le contexte.

## Expressions avancées

### Opérateur logique OU

```yaml
if: '$CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH || $CI_COMMIT_TAG'
```

### Opérateur logique ET

```yaml
if: '$CI_PIPELINE_SOURCE == "merge_request_event" && $CI_COMMIT_BRANCH != $CI_DEFAULT_BRANCH'
```

### Expressions régulières

```yaml
if: '$CI_COMMIT_TAG =~ /^v\d+\.\d+\.\d+$/'
```

Correspond à :

```text
v1.0.0
v2.3.1
v10.12.5
```

#### Cas d'usage : versionnement

Déploiement uniquement sur les tags de version :

```yaml
deploy-production:
  rules:
    - if: '$CI_COMMIT_TAG =~ /^v\d+\.\d+\.\d+$/'
```

Très utilisé dans les stratégies GitFlow.

## Exemple complet de workflow professionnel

```yaml
workflow:
  rules:
    - if: $CI_PIPELINE_SOURCE == "merge_request_event"

    - if: $CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH

    - if: $CI_COMMIT_TAG =~ /^v\d+\.\d+\.\d+$/

    - when: never
```

Ce workflow correspond à la majorité des projets professionnels modernes.

## Bonnes pratiques professionnelles et erreurs fréquentes

### Mauvais ordre des règles

Erreur :

```yaml
rules:
  - when: manual
  - if: '$CI_COMMIT_BRANCH == "main"'
```

La première règle correspond toujours.

La seconde ne sera jamais atteinte.

### Oublier les guillemets

Mauvais :

```yaml
if: $VAR == "prod" && $ENV == "main"
```

Préférer :

```yaml
if: '$VAR == "prod" && $ENV == "main"'
```

### Confondre exists et changes

`exists` vérifie que le fichier existe alors que `changes` vérifie si le fichier a été modifié. Ce sont deux problématiques différentes.

### Utiliser changes dans les monorepos

Permet d'économiser plusieurs dizaines de minutes par pipeline.

## Questions de validation

1. Quelle différence existe entre `only/except` et `rules` ?
2. Que fait `changes` dans une Merge Request ?
3. Comment empêcher la création de pipelines sur les branches de fonctionnalité ?
4. Quel est l'ordre d'évaluation des règles ?

:::correction

1. `rules` remplace progressivement `only/except` et offre davantage de possibilités :
   * gestion de l'ordre d'évaluation ;
   * support de `changes` ;
   * support de `exists` ;
   * variables conditionnelles ;
   * meilleure lisibilité.
2. GitLab compare les fichiers modifiés entre branche source VS branche cible. Le job est exécuté uniquement si les fichiers surveillés ont été modifiés.
3. Avec le code suivant, les branches feature ne déclenchent plus de pipeline tant qu'une Merge Request n'est pas ouverte :

   ```yaml
   workflow:
     rules:
       - if: $CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH
       - if: $CI_PIPELINE_SOURCE == "merge_request_event"
       - when: never
   ```

4. Les règles sont évaluées de haut en bas. La première règle dont la condition est vraie est appliquée et les suivantes sont ignorées.

:::
