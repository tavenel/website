---
license: © 2026 Tom Avenel under 󰵫  BY-SA 4.0
title: TP – Construire et publier une image OCI dans le GitLab Container Registry
type: cours
sidebar:
  order: 20
---

## Contexte professionnel

Dans les architectures modernes basées sur les conteneurs, la construction d'une image n'est qu'une première étape.

Pour pouvoir être :

* déployée sur Swarm / Kubernetes ;
* utilisée par plusieurs environnements ;
* intégrée dans une chaîne CI/CD ;
* partagée entre équipes ;

l'image doit être stockée dans un registre centralisé.

Le **GitLab Container Registry** fournit un registre OCI/Docker intégré à GitLab permettant de :

* stocker les images produites par les pipelines ;
* versionner les artefacts applicatifs ;
* tracer précisément les déploiements ;
* sécuriser la distribution des images.

Dans un contexte DevOps, le Container Registry devient le point de référence entre les phases :

```text
Build
  ↓
Registry
  ↓
Tests
  ↓
Déploiement
```

Cet exercice vous permettra de construire automatiquement une image OCI depuis GitLab CI/CD et de la publier dans le registre intégré à GitLab.

## Objectifs pédagogiques

À l'issue de cet exercice, vous serez capable de :

* Comprendre le rôle d'un Container Registry.
* Construire une image OCI/Docker depuis un pipeline GitLab.
* Publier une image dans le GitLab Container Registry.
* Utiliser les variables prédéfinies de GitLab pour l'authentification.
* Versionner correctement les images produites.
* Réutiliser une image construite dans les étapes suivantes du pipeline.
* Comprendre les alternatives modernes à Docker-in-Docker.

## Compétences visées

* GitLab CI/CD
* Docker
* OCI (Open Container Initiative)
* Registry de conteneurs
* DevOps
* Supply Chain Logicielle

## Pourquoi utiliser un Container Registry ?

Lorsque l'on utilise des conteneurs, un registre d'image est absolument nécessaire : sans celui-ci, l'image resterait disponible uniquement sur la machine du développeur.

Un registre d'images de conteneurs permet de stocker les images de conteneur produites dans la CI/CD. Le registre par défaut en Docker est le _Docker Hub_ mais celui-ci impose un ensemble de limitations et il est souvent plus optimal de stocker les images produites au plus proche du serveur les ayant construites, ou qui les déploiera. L'utilisation d'un serveur de CI/CD dédié permet également d'avoir son propre registre d'images de conteneurs et de ne pas partager l'instance avec d'autres clients, limitant tout risque de fuite.

## Architecture cible

Nous allons utiliser une architecture aujourd'hui standard dans la majorité des environnements Kubernetes et Cloud Native :

```text
Source Git
    ↓
Pipeline GitLab
    ↓
docker build
    ↓
GitLab Container Registry
    ↓
Tests
    ↓
Déploiement
```

## Prérequis

Avant de commencer, vérifiez que :

* le Container Registry GitLab est activé ;
* un runner compatible Docker est disponible ;
* le projet contient un dépôt Git fonctionnel ;
* les pipelines GitLab CI/CD sont opérationnels.

## Partie 1 – Création de l'image applicative

### Objectif

Créer une image OCI simple qui servira de support aux exercices suivants.

### Création du Dockerfile

À la racine du projet, créez le fichier :

```dockerfile
# Dockerfile

# Utilise une image légère basée sur Alpine Linux.
FROM alpine:3.20

CMD ["echo", "Hello depuis le registry"]
```

## Partie 2 – Construire et publier l'image

### Objectif

Automatiser la construction et la publication de l'image via GitLab CI/CD.

### Pipeline de build

Ajoutez le job suivant pour construire et publier l'image Docker dans le registre d'images de conteneurs de Gitlab.

GitLab fournit automatiquement plusieurs variables destinées au registre :

| Variable                | Description                      |
| ----------------------- | -------------------------------- |
| `$CI_REGISTRY`          | URL du registre GitLab           |
| `$CI_REGISTRY_IMAGE`    | Chemin complet du dépôt d'images |
| `$CI_REGISTRY_USER`     | Utilisateur automatique          |
| `$CI_REGISTRY_PASSWORD` | Jeton d'authentification         |
| `$CI_COMMIT_SHORT_SHA`  | SHA court du commit              |

```yaml
stages:
  - build
  - run

build-image:
  stage: build

  image: docker:27-cli

  services:
    - docker:27-dind

  variables:
    IMAGE_TAG: $CI_REGISTRY_IMAGE:$CI_COMMIT_SHORT_SHA

  before_script:
    - docker login -u $CI_REGISTRY_USER -p $CI_REGISTRY_PASSWORD $CI_REGISTRY

  script:
    - docker build -t $IMAGE_TAG .
    - docker push $IMAGE_TAG

  rules:
    - if: '$CI_COMMIT_BRANCH == "main"'
```

#### Tag de l'image

La variable ajoutée `IMAGE_TAG` porte le tag de l'image construite avec l'identifiant du commit. Dans le cas d'un projet `groupe/app` et d'un SHA de commit Git `a3f9b12`, le tag généré devient : `registry.gitlab.com/groupe/app:a3f9b12`

#### Authentification au Registry

L'authentification au registre d'image permet au pipeline d'y publier l'image. Cela est possible grâce à la commande :

```bash
docker login \
  -u $CI_REGISTRY_USER \
  -p $CI_REGISTRY_PASSWORD \
  $CI_REGISTRY
```

Cette authentification est entièrement automatisée : aucun mot de passe n'est à créer manuellement.

## Partie 3 – Comprendre Docker-in-Docker

Pourquoi utiliser Docker-in-Docker ?

Le job CI s'exécute lui-même dans un conteneur. Or pour exécuter :

```bash
docker build
```

un démon Docker doit être disponible. C'est le rôle du service docker-in-docker (_dind_) permettant de faire tourner un serveur Docker à l'intérieur d'un conteneur :

```yaml
services:
  - docker:27-dind
```

:::caution

Docker-in-Docker impose cependant quelques limites : consommation mémoire importante, besoin du mode privilégié et surface d'attaque plus élevée. Ne jamais utiliser Docker-in-Docker en production. Si la contrainte est trop importante en CI/CD, on pourra utiliser d'autres outils de build d'image de conteneur ne nécessitant pas Docker comme _Buidah_ ou _Podman_.

:::

## Partie 4 – Vérifier l'image publiée

Une fois le pipeline terminé, ouvrez :

```text
Déploiement
   → Registre de conteneurs
```

Vous devez voir :

* le dépôt d'images ;
* le tag correspondant au commit ;
* la date de publication.

![GitLab.com — container registry](@assets/gitlab/container-registry.png)

## Partie 5 – Réutiliser l'image construite

### Objectif

Utiliser directement l'image produite dans une étape suivante.

### Job de validation

Ajoutez un nouveau job créant un nouveau conteneur depuis l'image tout juste publiée, grâce à la commande `image` :

```yaml
test-image:
  stage: run

  image: $CI_REGISTRY_IMAGE:$CI_COMMIT_SHORT_SHA

  script:
    - curl --version
    - echo "✓ Image fonctionnelle"
```

## Bonnes pratiques professionnelles

* **Ne jamais utiliser uniquement `latest`** car il est impossible de savoir précisément quelle version est déployée.
* **Utiliser des tags immuables** comme `app:a3f9b12`, `app:v1.4.0` ou `app:2026.08.01`
* **Conserver une traçabilité complète** : chaque image doit être liée à :
  * un commit ;
  * un pipeline ;
  * un auteur ;
  * une version.
* **Scanner les images** pour détecter des problèmes de sécurité : analyse SBOM, vérification des CVE.

## Questions de validation

1. Quel est le rôle du service `docker:dind` ?
2. Quelles variables GitLab prédéfinies permettent l'authentification au Registry ?
3. Comment versionner automatiquement une image avec le commit courant ?

:::correction

1. `docker:dind` (Docker-in-Docker) fournit un démon Docker à l'intérieur du conteneur CI. Permet d'exécuter des commandes `docker build`, `docker push` dans le pipeline.
2. `$CI_REGISTRY_USER` (utilisateur automatique), `$CI_REGISTRY_PASSWORD` (token automatique), `$CI_REGISTRY` (URL du registry GitLab).
3. Avec `$CI_COMMIT_SHORT_SHA` : `$CI_REGISTRY_IMAGE:$CI_COMMIT_SHORT_SHA`. On peut aussi utiliser `$CI_PIPELINE_IID` pour un numéro séquentiel.

:::

## Pour aller plus loin

Les pipelines industriels ajoutent généralement :

* génération automatique de tags Git ;
* publication multi-architecture (`amd64`, `arm64`) ;
* signature d'images (Cosign) ;
* génération de SBOM (Software Bill of Material) pour lister l'ensemble des dépendances du projet;
* scan de vulnérabilités ;
* promotion d'images entre environnements.
