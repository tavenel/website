---
license: © 2026 Tom Avenel under 󰵫  BY-SA 4.0
title: Rappels Docker pour GitLab CI/CD
type: cours
sidebar:
  order: 7
---

## Objectifs

- Comprendre le vocabulaire Docker utilisé dans GitLab CI/CD.
- Différencier **image**, **conteneur**, **registry** et **tag**.
- Savoir lire une ligne `image:` dans un fichier `.gitlab-ci.yml`.
- Comprendre pourquoi un pipeline GitLab utilise souvent Docker même sans construire d'image applicative.

## Pourquoi Docker dans GitLab CI/CD ?

Dans GitLab CI/CD, un job est souvent exécuté par un **runner Docker**. Cela signifie que GitLab lance les commandes du job dans un environnement isolé, reproductible et jetable.

Exemple :

```yaml
test:
  image: node:22-alpine
  script:
    - npm ci
    - npm test
```

Ici, GitLab ne construit pas forcément une image Docker du projet. Il utilise simplement l'image `node:22-alpine` comme **environnement d'exécution** du job.

Pour un développeur, Docker dans la CI sert d'abord à garantir que les commandes s'exécutent toujours avec les mêmes outils : même version de Node.js, Python, Java, Maven, Terraform, etc.

## Conteneur

Un **conteneur** est un processus isolé lancé à partir d'une image.

Il contient :

- un système de fichiers minimal ;
- les outils fournis par l'image ;
- les variables d'environnement du job ;
- les fichiers du projet clonés par GitLab Runner.

Dans un pipeline GitLab :

1. le runner récupère le job ;
2. il télécharge l'image déclarée ;
3. il démarre un conteneur ;
4. il clone le dépôt ;
5. il exécute les commandes `script:` ;
6. il détruit le conteneur à la fin du job.

Un conteneur CI est temporaire. Les fichiers créés dans un job disparaissent à la fin, sauf s'ils sont déclarés comme `artifacts` ou transmis par cache.

## Image

Une **image Docker** est un modèle en lecture seule utilisé pour créer des conteneurs.

Elle contient généralement :

- un système de base Linux ;
- un langage ou runtime : Node.js, Python, Java, Go… ;
- des outils : `npm`, `pip`, `mvn`, `curl`, `git`… ;
- parfois une application préinstallée.

Exemples d'images courantes en CI :

```yaml
image: alpine:3.20
image: node:22-alpine
image: python:3.12-slim
image: maven:3.9-eclipse-temurin-21
image: hashicorp/terraform:1.9
```

Lire `image: node:22-alpine` :

| Élément | Signification |
| --------- | --------------- |
| `node` | Nom de l'image |
| `22` | Version principale de Node.js |
| `alpine` | Variante basée sur Alpine Linux, légère |

## Registry

Un **registry** est un serveur qui stocke et distribue des images Docker/OCI.

Exemples :

| Registry | Exemple d'image |
| ---------- | ----------------- |
| Docker Hub | `node:22-alpine` |
| GitLab Container Registry | `registry.gitlab.com/groupe/projet/app:1.0.0` |
| GitHub Container Registry | `ghcr.io/org/image:tag` |
| Registry privé d'entreprise | `registry.example.internal/team/app:tag` |

Quand un job GitLab démarre, le runner télécharge (*pull*) l'image depuis un registry.

```text
Registry → image → conteneur → commandes du job
```

GitLab propose aussi un **Container Registry intégré** pour stocker les images produites par un projet, mais ce n'est pas obligatoire pour exécuter des pipelines.

## Tag

Un **tag** identifie une version ou une variante d'image.

Exemples :

```text
node:22
node:22-alpine
node:22-bookworm
python:3.12-slim
alpine:3.20
```

Le tag se trouve après `:`.

```text
nom-image:tag
```

### Tags courants

| Tag | Usage typique |
| ----- | --------------- |
| `latest` | Tag par défaut, version choisie par les créateurs de l'image, pratique mais peu reproductible |
| `22`, `3.12`, `21` | Version majeure ou mineure d'un runtime |
| `alpine` | Image très légère, basée sur Alpine Linux |
| `slim` | Image Debian réduite |
| `bookworm`, `bullseye` | Variante basée sur une version Debian précise |

**Évitez `latest` en CI/CD pour les pipelines importants**. Une image `latest` peut changer sans modification du dépôt et casser un pipeline auparavant fonctionnel.

## Docker dans GitLab CI sans construire d'image

Un projet peut utiliser Docker en CI/CD uniquement pour fournir les outils nécessaires aux jobs.

Exemple pour tester une application Python :

```yaml
test:
  image: python:3.12-slim
  script:
    - pip install -r requirements.txt
    - pytest
```

Exemple pour valider Terraform :

```yaml
terraform-validate:
  image: hashicorp/terraform:1.9
  script:
    - terraform init -backend=false
    - terraform validate
```

Dans ces cas :

- aucune image du projet n'est construite ;
- GitLab utilise seulement une image existante comme environnement ;
- le conteneur est détruit après le job.

## Quiz de rappel

1. Quelle est la différence entre une image et un conteneur ?
2. À quoi sert un registry ?
3. Que signifie `node:22-alpine` ?
4. Pourquoi éviter `latest` dans un pipeline important ?
5. Peut-on utiliser Docker en CI/CD sans construire d'image du projet ?

:::correction

1. Une **image** est un modèle statique ; un **conteneur** est une instance lancée à partir de cette image.
2. Un registry stocke et distribue des images Docker/OCI.
3. `node` est l'image, `22-alpine` est le tag : Node.js 22 sur une base Alpine Linux.
4. `latest` peut changer sans modification du code, ce qui rend le pipeline moins reproductible.
5. Oui. On peut utiliser une image uniquement comme environnement d'exécution du job, par exemple `python:3.12-slim` pour lancer des tests.

:::
