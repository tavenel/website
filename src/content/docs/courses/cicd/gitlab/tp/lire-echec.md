---
license: © 2026 Tom Avenel under 󰵫  BY-SA 4.0
title: TP Analyser et corriger un pipeline CI/CD en échec
type: cours
sidebar:
  order: 9
---

## Contexte professionnel

Dans une démarche DevOps, les pipelines CI/CD constituent la première ligne de défense contre l'introduction de défauts dans une application. Chaque modification du code source déclenche automatiquement une série de vérifications destinées à garantir la qualité, la sécurité et la stabilité du produit logiciel.

L'une des compétences fondamentales d'un ingénieur DevOps, d'un développeur ou d'un administrateur de plateformes CI/CD consiste à savoir interpréter les résultats d'un pipeline en échec et à identifier rapidement la cause racine du problème.

Dans cet exercice, vous allez analyser un pipeline GitLab CI/CD volontairement défectueux afin de comprendre le fonctionnement de l'environnement d'exécution des jobs GitLab et les mécanismes de partage de données entre les différentes étapes d'un pipeline.

## Objectifs pédagogiques

À l'issue de cet exercice, vous serez capable de :

* Lire et interpréter les journaux d'exécution d'un pipeline GitLab CI/CD.
* Identifier la cause racine d'un échec de pipeline.
* Comprendre l'isolation entre les jobs GitLab CI/CD.
* Utiliser les artifacts pour transmettre des fichiers entre plusieurs jobs.
* Vérifier le bon fonctionnement d'un pipeline après correction.
* Adopter une démarche méthodique de diagnostic des incidents CI/CD.

## Compétences visées

* GitLab CI/CD
* Analyse de logs
* Diagnostic d'incidents
* Gestion des artifacts
* Compréhension du cycle de vie d'un pipeline
* Bonnes pratiques DevOps
* Résolution de problèmes

## Contexte de l'exercice

Une équipe de développement met en place un pipeline destiné à valider automatiquement une application Node.js.

Le pipeline comporte deux étapes :

1. Une étape de construction qui initialise le projet et installe ses dépendances.
2. Une étape de test qui vérifie que l'application peut charger correctement la bibliothèque Express.

Après déploiement du pipeline, l'équipe constate que le job de test échoue alors que l'installation d'Express semble s'être correctement déroulée lors de l'étape précédente.

Votre mission consiste à analyser cet incident, identifier sa cause et mettre en œuvre la correction appropriée.

## Prérequis

Avant de commencer, assurez-vous de disposer :

* D'un projet GitLab accessible en écriture.
* D'un GitLab Runner opérationnel.
* D'une connaissance de base des concepts suivants :

  * dépôt Git ;
  * commit et push ;
  * pipeline GitLab CI/CD ;
  * dépendances Node.js.

## Rappel : l'approche Shift Left

:::tip

L'approche *Shift Left* vise à détecter les défauts le plus tôt possible dans le cycle de développement logiciel.

:::

Plus une erreur est identifiée rapidement :

* moins son coût de correction est élevé ;
* moins elle impacte les équipes ;
* moins elle risque d'atteindre les environnements de production.

Un pipeline en échec n'est donc pas un problème en soi : il constitue un mécanisme de protection permettant de détecter un dysfonctionnement avant qu'il n'affecte les utilisateurs finaux.

## Partie 1 – Reproduire l'incident

### Objectif

Déployer un pipeline volontairement incorrect afin d'observer un échec réel et de pratiquer les techniques de diagnostic.

Créez le fichier `.gitlab-ci.yml` suivant :

```yaml
stages: [build, test]

build:
  stage: build
  image: node:22-alpine
  script:
    - npm init -y
    - npm install express

test:
  stage: test
  image: node:22-alpine
  script:
    - echo "Répertoire courant - $(pwd)"
    - ls -la
    - node -e "require('express')" && echo "✓ express fonctionnel" || (echo "✗ express manquant" && exit 1)
```

### Actions à réaliser

1. Ajoutez le fichier au dépôt Git.
2. Effectuez un commit.
3. Poussez les modifications vers GitLab.
4. Attendez le démarrage automatique du pipeline.
5. Observez le résultat obtenu.

### Résultat attendu

* Le job `build` est exécuté avec succès.
* Le job `test` échoue.

## Partie 2 – Diagnostiquer l'échec

### Objectif

Apprendre à exploiter les journaux d'exécution pour identifier précisément l'origine d'un incident CI/CD.

### Actions à réaliser

1. Ouvrez le pipeline dans GitLab.
2. Sélectionnez le job `test`.
3. Consultez les logs détaillés.
4. Analysez les différentes commandes exécutées.

Répondez aux questions suivantes :

### Analyse

* Quelle commande provoque l'échec du job ?
* Quel message d'erreur est affiché ?
* Quel code de sortie est retourné ?
* À quel moment l'erreur apparaît-elle ?
* Pourquoi le module Express n'est-il pas disponible ?

### Réflexion

L'installation d'Express a pourtant été réalisée dans le job précédent.

* Où les fichiers ont-ils été créés ?
* Pourquoi ne sont-ils plus présents lors de l'exécution du second job ?

## Partie 3 – Comprendre la cause racine - l'isolation des jobs GitLab

Dans GitLab CI/CD, chaque job s'exécute dans un environnement indépendant.

Selon la configuration du Runner, cet environnement peut être :

* un conteneur Docker ;
* une machine virtuelle ;
* un processus isolé.

Lorsqu'un job se termine :

* son système de fichiers est détruit ;
* les fichiers produits localement disparaissent ;
* le job suivant démarre dans un nouvel environnement vierge.

Cette isolation garantit :

* la reproductibilité des exécutions ;
* la sécurité des pipelines ;
* l'absence d'effets de bord entre jobs.

Par conséquent, le répertoire `node_modules` créé dans le job `build` n'existe plus lorsque le job `test` démarre.

## Partie 4 – Corriger le pipeline

### Objectif

Mettre en œuvre le mécanisme GitLab permettant de transmettre des fichiers entre plusieurs jobs.

Remplacez votre configuration par :

```yaml
stages: [build, test]

build:
  stage: build
  image: node:22-alpine
  script:
    - npm init -y
    - npm install express
  artifacts:
    paths:
      - node_modules/
      - package.json

test:
  stage: test
  image: node:22-alpine
  dependencies: [build]
  script:
    - echo "Répertoire courant - $(pwd)"
    - ls -la
    - node -e "require('express')" && echo "✓ express OK"
```

### Explications

#### Artifacts

La section `artifacts` permet de sauvegarder des fichiers produits par un job afin qu'ils puissent être récupérés ultérieurement.

Dans cet exemple :

```yaml
artifacts:
  paths:
    - node_modules/
    - package.json
```

GitLab archive :

* le répertoire `node_modules` ;
* le fichier `package.json`.

Ces éléments sont ensuite stockés temporairement par GitLab.

#### Dependencies

La directive :

```yaml
dependencies:
  - build
```

indique au job `test` de récupérer les artifacts produits par le job `build`.

Les fichiers sont automatiquement restaurés avant l'exécution du script.

## Partie 5 – Vérification

### Actions à réaliser

1. Committez les modifications.
2. Effectuez un nouveau push.
3. Attendez l'exécution du pipeline.
4. Consultez les résultats.

### Résultat attendu

* Les deux jobs `build` et `test` doivent être exécutés avec succès.
* Le pipeline doit apparaître dans l'état `Passed`.

## Bonnes pratiques professionnelles

Lorsqu'un pipeline échoue :

1. Lire le premier message d'erreur significatif.
2. Identifier la commande exacte qui a échoué.
3. Rechercher la cause racine plutôt que le symptôme.
4. Vérifier les dépendances entre jobs.
5. Vérifier les artifacts et caches utilisés.
6. Reproduire localement lorsque cela est possible.
7. Corriger puis relancer le pipeline.

Dans un contexte industriel, cette méthodologie permet de réduire significativement le temps moyen de résolution des incidents (MTTR).

## Questions de validation

1. Pourquoi le job `test` n'a-t-il pas accès aux fichiers installés par `build` ?
2. Quel mot-clé GitLab transmet des fichiers entre jobs ?
3. Quelle est la différence entre `dependencies` et `needs` ?

:::correction

1. Chaque job GitLab CI/CD s'exécute dans un conteneur Docker indépendant. Les fichiers créés dans un job ne sont pas visibles par défaut dans un autre job : le job `test` ne voit pas les `node_modules` installés par `build` car ils sont dans un autre conteneur.
2. **`artifacts`** avec `paths:` permet de transmettre des fichiers ou répertoires entre jobs d'un même pipeline. Ici, on attache les fichiers au job `build`. Le job `test` les récupère via `dependencies: [build]`.
3. `dependencies` télécharge tous les artifacts des jobs listés et les extrait dans le répertoire de travail. `needs` est plus flexible : il permet d'exécuter un job dès qu'un job amont termine, sans attendre tout le stage, et offre un contrôle plus fin (option `artifacts: true/false`).

:::
