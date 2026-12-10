---
license: © 2026 Tom Avenel under 󰵫  BY-SA 4.0
title: GitLab Registries et gestion des packages
type: cours
sidebar:
  order: 18
---

## Contexte professionnel

Dans une démarche DevOps moderne, les pipelines CI/CD ne se limitent plus à compiler du code ou exécuter des tests. Ils produisent également des artefacts destinés à être distribués, déployés et réutilisés :

* images de conteneurs Docker/OCI ;
* bibliothèques logicielles ;
* packages applicatifs ;
* modules d'infrastructure ;
* chartes Helm ;
* dépendances internes.

Pour répondre à ces besoins, GitLab intègre deux composants majeurs :

* le **Container Registry**, destiné au stockage des images OCI/Docker ;
* le **Package Registry**, destiné au stockage des artefacts logiciels.

Ces services permettent de centraliser la chaîne de livraison logicielle au sein de la même plateforme que le code source, les Merge Requests et les pipelines CI/CD.

## Objectifs pédagogiques

À l'issue de cette séquence, vous serez capable de :

* Comprendre le rôle du GitLab Container Registry.
* Publier et consommer des images OCI dans GitLab.
* Utiliser le GitLab Package Registry pour différents écosystèmes logiciels.
* Mettre en œuvre une stratégie de versionnement adaptée aux environnements professionnels.
* Comprendre les mécanismes de nettoyage et de gouvernance des registres.
* Intégrer les registres GitLab dans une chaîne DevOps complète.

## Pourquoi utiliser un registre ?

### Limites des artefacts traditionnels

Dans de nombreux projets, les binaires sont produits puis stockés localement ou sur un serveur de fichiers.

Cette approche pose rapidement plusieurs problèmes :

* absence de versionnement robuste ;
* difficultés de partage entre équipes ;
* manque de traçabilité ;
* dépendance à des mécanismes externes de stockage.

Un registre permet de centraliser et sécuriser ces éléments.

### Bénéfices d'un registre intégré

* **Traçabilité** : chaque package est lié à un commit, un pipeline, un auteur et une date de publication.
* **Sécurité** : les accès sont contrôlés par GitLab (utilisateurs, groupes, tokens et permissions projet).
* **Intégration CI/CD** : les pipelines peuvent publier et déployer automatiquement.
* **Réutilisation** : les équipes peuvent partager facilement des images Docker, des bibliothèques internes, des modules Terraform ou des charts Helm.

## GitLab Container Registry

Chaque projet GitLab dispose d'un registre OCI/Docker intégré.

Pour un projet :

```text
mygroup/myapp
```

le registre associé est :

 <!-- interface -->

```text
registry.gitlab.com/mygroup/myapp
```

Les images construites par les pipelines peuvent y être stockées puis réutilisées pour :

* les déploiements Kubernetes ;
* les environnements de test ;
* les Review Apps ;
* les environnements de production.

### Architecture typique

```text
Développeur
      │
      ▼
Commit Git
      │
      ▼
Pipeline CI
      │
      ▼
Build image OCI
      │
      ▼
Container Registry
      │
      ▼
Kubernetes / Docker / OpenShift
```

L'image devient alors l'unité de livraison de référence.

### Authentification automatique

GitLab fournit automatiquement plusieurs variables prédéfinies.

```yaml
build-image:
  image: docker:27
  services:
    - docker:27-dind

  script:
    - docker login -u "$CI_REGISTRY_USER" \
      -p "$CI_REGISTRY_PASSWORD" \
      "$CI_REGISTRY"
```

Variables importantes :

| Variable               | Description                 |
| ---------------------- | --------------------------- |
| `CI_REGISTRY`          | URL du registre GitLab      |
| `CI_REGISTRY_IMAGE`    | Chemin complet du dépôt OCI |
| `CI_REGISTRY_USER`     | Utilisateur temporaire CI   |
| `CI_REGISTRY_PASSWORD` | Jeton d'authentification CI |

L'authentification est entièrement gérée par GitLab pendant l'exécution du pipeline.

### Construire et publier une image

```yaml
build-image:
  image: docker:27
  services:
    - docker:27-dind

  script:
    - docker build -t "$CI_REGISTRY_IMAGE:$CI_COMMIT_SHORT_SHA" .
    - docker push "$CI_REGISTRY_IMAGE:$CI_COMMIT_SHORT_SHA"
```

Le SHA du commit devient alors un identifiant immuable de l'image.

### Stratégies de tagging

Le choix des tags est fondamental pour assurer la traçabilité :

* **Tag SHA (recommandé)** `myapp:a84d2c1` : immuable, reproductible et parfaitement traçable.
* **Tag de branche** : `myapp:develop` : pratique pour les environnements de développement mais le contenu change dans le temps.
* **Tag de version** : `myapp:v1.4.2` : utilisé lors des releases officielles.
* **Tag latest** : `myapp:latest` : très pratique en développement mais déconseillé seul en production.

### Exemple complet

```yaml
script:
  - docker build -t "$CI_REGISTRY_IMAGE:$CI_COMMIT_SHORT_SHA" .

  - docker tag \
      "$CI_REGISTRY_IMAGE:$CI_COMMIT_SHORT_SHA" \
      "$CI_REGISTRY_IMAGE:$CI_COMMIT_REF_SLUG"

  - docker tag \
      "$CI_REGISTRY_IMAGE:$CI_COMMIT_SHORT_SHA" \
      "$CI_REGISTRY_IMAGE:latest"

  - docker push "$CI_REGISTRY_IMAGE" --all-tags
```

## Kaniko - Construire sans Docker-in-Docker

### Limites de Docker-in-Docker

La solution Docker-in-Docker nécessite généralement :

* un runner privilégié ;
* davantage de ressources ;
* une surface d'attaque plus importante.

Certaines organisations l'interdisent complètement.

### Kaniko

Kaniko permet de construire une image OCI :

* sans démon Docker ;
* sans privilèges élevés ;
* directement depuis un conteneur.

```yaml
build-kaniko:
  image:
    name: gcr.io/kaniko-project/executor:v1.23.2-debug
    entrypoint: [""]

  script:
    - |
      /kaniko/executor \
        --context "$CI_PROJECT_DIR" \
        --dockerfile "$CI_PROJECT_DIR/Dockerfile" \
        --destination "$CI_REGISTRY_IMAGE:$CI_COMMIT_SHORT_SHA"
```

#### Avantages

* Plus sécurisé.
* Compatible Kubernetes.
* Compatible runners verrouillés.
* Réduction des privilèges.

## GitLab Package Registry

Le Package Registry stocke les dépendances logicielles utilisées par les équipes.

Il joue un rôle comparable à :

* Maven Central ;
* npmjs.org ;
* PyPI ;
* NuGet Gallery.

Mais dans un contexte privé d'entreprise.

### Formats supportés

| Format    | Usage                  |
| --------- | ---------------------- |
| Maven     | Java                   |
| npm       | JavaScript             |
| PyPI      | Python                 |
| NuGet     | .NET                   |
| Composer  | PHP                    |
| Conan     | C/C++                  |
| RubyGems  | Ruby                   |
| Helm      | Kubernetes             |
| Terraform | Infrastructure as Code |
| Generic   | Tout type de fichier   |

### Publication npm

```yaml
publish-npm:
  image: node:22-alpine

  script:
    - npm ci
    - npm publish

  rules:
    - if: $CI_COMMIT_TAG =~ /^v\d+\.\d+\.\d+$/
```

La publication est limitée aux versions officielles.

### Publication Maven

```yaml
publish-maven:
  image: maven:3.9-eclipse-temurin-21

  script:
    - mvn deploy -DskipTests
```

Le package est automatiquement publié dans le registre Maven GitLab.

## Gouvernance et nettoyage du Registry

Sans politique de rétention, vous vous exposez à une croissance illimitée du stockage, et donc de coûts d'infrastructure voir un ralentissement des opérations.

GitLab permet de mettre en place des stratégies de nettoyage :

* supprimer les images anciennes ;
* conserver les N dernières versions ;
* supprimer les tags temporaires ;
* supprimer les images non référencées.
* exemple : supprimer `feature-*`  et `dev-*` après 30 jours.

### Nettoyage via API

```bash
curl --request DELETE \
  --header "PRIVATE-TOKEN: $TOKEN" \
  "https://gitlab.com/api/v4/projects/$PROJECT_ID/registry/repositories/$REPO_ID/tags/$TAG"
```

Cette approche permet d'automatiser la gouvernance du registre.

## Déploiement depuis le Registry

Une fois publiée, l'image peut être utilisée directement par les outils d'orchestration.

### Exemple Kubernetes

```yaml
deploy:
  image: bitnami/kubectl:1.30

  script:
    - kubectl set image deployment/app \
      app="$CI_REGISTRY_IMAGE:$CI_COMMIT_SHORT_SHA"

  environment:
    name: production
```

Le cluster récupère alors l'image depuis le Container Registry GitLab.

## Quiz de validation

1. Quelle est l'URL du Container Registry d'un projet nommé `mygroup/myapp` ?
2. Quel outil permet de builder une image sans Docker daemon ?
3. Citez 3 formats de packages supportés par GitLab.

:::correction

1. `registry.gitlab.com/mygroup/myapp`.
2. Kaniko permet de construire et publier des images directement depuis un conteneur sans utiliser Docker-in-Docker.
3. npm, Maven, PyPI, NuGet, Composer, Conan, RubyGems, Helm, Terraform, Generic.

:::
