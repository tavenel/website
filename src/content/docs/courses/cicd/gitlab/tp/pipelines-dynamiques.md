---
license: © 2026 Tom Avenel under 󰵫  BY-SA 4.0
title: TP Concevoir des pipelines dynamiques avec les pipelines Parent/Child GitLab
type: cours
sidebar:
  order: 24
---

## Contexte professionnel

Dans les petites applications, un unique pipeline CI/CD suffit généralement à couvrir l'ensemble du cycle de vie :

* compilation ;
* tests ;
* analyse qualité ;
* déploiement.

Cependant, lorsque les systèmes deviennent plus complexes, cette approche atteint rapidement ses limites.

On rencontre notamment ce problème dans :

* les architectures microservices ;
* les plateformes multi-produits ;
* les projets monorepo ;
* les infrastructures multi-environnements ;
* les organisations disposant de plusieurs équipes autonomes.

Dans ces contextes, un pipeline unique devient difficile à maintenir :

* le fichier `.gitlab-ci.yml` grossit considérablement ;
* les responsabilités sont mélangées ;
* les temps d'exécution augmentent ;
* la gouvernance devient complexe.

GitLab propose alors une approche plus modulaire grâce aux **pipelines Parent/Child** et aux **pipelines multi-projets**.

Ces mécanismes permettent :

* de découper un pipeline en plusieurs sous-pipelines ;
* de générer dynamiquement des workflows ;
* d'orchestrer plusieurs projets ;
* de construire des chaînes de livraison complexes.

Dans cet exercice, vous allez découvrir comment un pipeline peut générer puis déclencher automatiquement d'autres pipelines.

## Objectifs pédagogiques

À l'issue de cet exercice, vous serez capable de :

* Comprendre l'architecture Parent/Child dans GitLab.
* Générer dynamiquement une configuration CI/CD.
* Déclencher un pipeline enfant.
* Contrôler la propagation des statuts entre pipelines.
* Déclencher des pipelines dans d'autres projets GitLab.
* Transmettre des variables entre pipelines.
* Identifier les cas d'usage des pipelines dynamiques.

## Compétences visées

* GitLab CI/CD avancé
* Orchestration DevOps
* Industrialisation des pipelines
* Architecture CI/CD
* Automatisation multi-projets

## Contexte de l'exercice

Votre entreprise exploite une plateforme composée de plusieurs composants :

* une API ;
* un portail web ;
* un moteur de traitement ;
* plusieurs services techniques.

Chaque composant possède son propre pipeline.

L'équipe DevOps souhaite centraliser le pilotage de ces pipelines tout en conservant leur autonomie.

Votre mission consiste à construire un pipeline capable de générer puis déclencher dynamiquement d'autres pipelines.

## Partie 1 – Comprendre les pipelines Parent/Child

### Principe

Un pipeline parent peut :

1. générer dynamiquement une configuration ;
2. la publier sous forme d'artifact ;
3. déclencher un pipeline enfant basé sur cette configuration.

Architecture :

```text
Pipeline Parent
       │
       ▼
 Génération YAML
       │
       ▼
 Pipeline Enfant
       │
       ▼
   Exécution
```

Cette approche permet de construire des pipelines adaptatifs dont le contenu dépend :

* du code source ;
* des fichiers modifiés ;
* de l'environnement ;
* de règles métier.

## Partie 2 – Générer dynamiquement un pipeline enfant

### Objectif

Créer un pipeline enfant dont la configuration est produite à l'exécution.

Ajoutez la configuration suivante :

```yaml
stages:
  - generate
  - trigger

generate-config:
  stage: generate
  image: alpine:3.20

  script:
    - echo "Génération du pipeline enfant..."
    - 'echo "stages: [test]" > child.yml'
    - 'echo "test-job:" >> child.yml'
    - 'echo "  stage: test" >> child.yml'
    - 'echo "  image: alpine:3.20" >> child.yml'
    - 'echo "  script: echo \"Job dynamique\"" >> child.yml'

  artifacts:
    paths:
      - child.yml

trigger-child:
  stage: trigger
  # Waits for generate-config to complete and downloads its artifacts (child.yml)
  needs:
    - job: generate-config
      artifacts: true
  trigger:
    # Use the dynamically generated child.yml from the generate-config artifact
    include:
      - artifact: child.yml
        job: generate-config
    strategy: depend
```

## Comprendre le fonctionnement

### Étape 1 : génération du fichier

Le job :

```yaml
generate-config
```

construit dynamiquement :

```yaml
stages:
  - test

test-job:
  stage: test
  image: alpine:3.20
  script:
    - echo "Job dynamique"
```

et l'enregistre dans :

```text
child.yml
```

### Étape 2 : publication

Le fichier est conservé comme artifact :

```yaml
artifacts:
  paths:
    - child.yml
```

Le pipeline parent pourra ensuite le réutiliser.

### Étape 3 : déclenchement

Le job :

```yaml
trigger-child
```

utilise :

```yaml
trigger:
  include: child.yml
```

pour créer un nouveau pipeline à partir du fichier généré.

La section `needs` permet d'envoyer l'artifact `child.yml` au job enfant :

```yaml
  needs:
    - job: generate-config
      artifacts: true
```

### Résultat attendu

Dans l'interface GitLab :

```text
Pipeline Parent
└── Pipeline Enfant
     └── test-job
```

Vous devez pouvoir naviguer entre les deux pipelines.

### Pourquoi générer dynamiquement un pipeline ?

Cette technique est utilisée pour :

* les monorepos ;
* les infrastructures multi-clients ;
* les déploiements multi-régions ;
* les plateformes Kubernetes complexes.

Exemple :

```text
Client A → Pipeline A
Client B → Pipeline B
Client C → Pipeline C
```

Les pipelines sont générés uniquement lorsque nécessaire.

## Partie 3 – Contrôler le statut du pipeline enfant

### Objectif

Comprendre le rôle de :

```yaml
strategy: depend
```

Configuration :

```yaml
trigger:
  include: child.yml
  strategy: depend
```

### Comportement

Le pipeline parent :

* attend la fin du pipeline enfant ;
* récupère son statut ;
* échoue si le pipeline enfant échoue.

Exemple :

```text
Enfant : SUCCESS
Parent : SUCCESS
```

ou

```text
Enfant : FAILED
Parent : FAILED
```

### Enjeu professionnel

Cette configuration est généralement utilisée lorsque :

* le pipeline enfant réalise des tests ;
* le pipeline enfant effectue des validations obligatoires ;
* le pipeline enfant produit des artefacts indispensables.

## Partie 4 – Déclencher un pipeline dans un autre projet

### Objectif

Orchestrer plusieurs projets GitLab.

Ajoutez :

```yaml
stages:
  - build
  - deploy

build:
  stage: build

  trigger:
    project: mon-groupe/projet-b

deploy:
  stage: deploy

  needs:
    - build

  trigger:
    project: mon-groupe/projet-c
```

### Architecture obtenue

```text
Projet A
   │
   ├──► Projet B
   │
   └──► Projet C
```

Le projet principal devient un orchestrateur.

### Cas d'usage réel

Cette approche est couramment utilisée pour :

* les plateformes microservices ;
* les chaînes de déploiement multi-applications ;
* les plateformes de données ;
* les infrastructures GitOps.

## Partie 5 – Transmettre des variables au pipeline enfant

### Objectif

Personnaliser l'exécution du pipeline déclenché.

Exemple :

```yaml
trigger-child:
  trigger:
    include: child.yml

  variables:
    TARGET_ENV: staging
    APP_VERSION: 1.0.0
```

### Utilisation dans le pipeline enfant

```yaml
deploy:
  script:
    - echo "$TARGET_ENV"
    - echo "$APP_VERSION"
```

Résultat :

```text
staging
1.0.0
```

### Cas d'usage professionnel

Les variables sont fréquemment utilisées pour transmettre :

* l'environnement cible ;
* la version applicative ;
* l'identifiant du client ;
* le type de déploiement ;
* les paramètres de recette.

## Partie 6 – Cas d'usage des pipelines dynamiques

### Monorepo

Un dépôt contient :

```text
frontend/
backend/
mobile/
```

Le pipeline parent détecte les composants modifiés puis génère uniquement les pipelines nécessaires.

### Déploiement multi-environnements

Le pipeline parent crée :

```text
Staging
Préproduction
Production
```

selon les branches ou les tags.

### Déploiement multi-clients

Chaque client reçoit son propre pipeline :

```text
Client A
Client B
Client C
```

avec des paramètres spécifiques.

## Bonnes pratiques professionnelles

* **Limiter la complexité**. Tous les pipelines ne nécessitent pas une architecture Parent/Child et cette approche doit être réservée aux projets où plusieurs workflows coexistent, la configuration devient volumineuse et les besoins d'orchestration sont importants.
* **Versionner les pipelines générés** : conserver les fichiers générés en artifacts facilite l'audit, le diagnostic et la reproductibilité.
* **Utiliser strategy: depend pour les validations critiques**. Sans cette option, un pipeline parent peut apparaître comme réussi alors que le pipeline enfant est en échec.
* **Documenter les échanges de variables**. Dans les architectures complexes, les variables échangées entre pipelines doivent être clairement documentées pour ne pas devenir impossible à tracer.

## Questions de validation

1. Quelle est la différence entre `strategy: depend` et l'absence de strategy ?
2. Un pipeline enfant peut-il avoir ses propres variables ?
3. Comment transmettre des variables à un pipeline enfant ?

:::correction

1. Avec `strategy: depend`, le pipeline parent attend la fin du pipeline enfant et hérite de son statut (succès/échec). Sans cette option, le pipeline parent déclenche simplement l'enfant puis poursuit son exécution et le résultat du pipeline enfant n'influence pas directement celui du parent.
2. Oui, le pipeline enfant a son propre `.gitlab-ci.yml` (ou fichier généré) et peut donc définir ses propres variables. Ces variables sont indépendantes de celles du parent, sauf lorsqu'elles sont explicitement transmises.
3. Les variables peuvent être passées dans le job de déclenchement :

```yaml
trigger-child:
  trigger:
    include: child.yml

  variables:
    TARGET_ENV: production
    VERSION: 2.0.0
```

:::
