---
title: Construire des images professionnelles
description: Construire des images professionnelles
type: cours
sidebar:
  order: 2
tags:
- docker
license: © 2026 Tom Avenel under 󰵫  BY-SA 4.0
---
## Enjeux

Un Dockerfile fonctionnel ne garantit pas qu'une image soit adaptée à un environnement professionnel.

Une image destinée à la production doit répondre à plusieurs exigences :

- **Reproductibilité** : reconstruire une image doit produire un résultat prévisible.
- **Sécurité** : limiter les composants, dépendances et vulnérabilités.
- **Performance** : réduire les temps de construction et de téléchargement.
- **Maintenabilité** : faciliter les mises à jour et les corrections.
- **Traçabilité** : savoir précisément quels composants et versions sont embarqués.

Ces exigences sont parfois contradictoires. Une image extrêmement minimale peut être difficile à diagnostiquer ; une image contenant tous les outils nécessaires au développement peut présenter une surface d'attaque inutilement importante.

L'objectif est donc de trouver un compromis adapté à l'usage.

## Rappels Dockerfile

- Fichier texte qui décrit comment créer une nouvelle image Docker®. 📄
- Décrit une suite d'instructions à exécuter les unes à la suite des autres pour générer l'image. 📜
- N'est plus utilisé une fois l'image créée. 📦

## 🧩 Layers

- Les instructions du `Dockerfile` (`ADD`, …) créent chacun une mini-image (_layer_) 🧩
- La couche suivante hérite de **tout les contexte** de la couche précédente : _user_, _workdir_, … (notamment lors du `FROM`)
- L'image finale est l'empilement de tous les _layers_ 🧩
- En cas de modification, seuls les nouveaux _layers_ sont modifiés ! 🔄
- Les images utilisent _UnionFS_ : chaque layer **ajoute** les changements du filesystem (nouveau fichier, suppression, …) au layer précédent => **un layer ne supprime jamais de données dans l'image finale** 🧩

#### Exemple de layers

```dockerfile
# Dockerfile A
FROM node:20-alpine
RUN apk add curl
COPY appA /app
```

```dockerfile
# Dockerfile B
FROM node:20-alpine
RUN apk add curl
COPY appB /app
```

Images construites :

```
Image A
 ├ Layer 3 : appA
 ├ Layer 2 : curl
 └ Layer 1 : node

Image B
 ├ Layer 3 : appB
 ├ Layer 2 : curl
 └ Layer 1 : node
```

```mermaid
flowchart TB

%% Dockerfiles
subgraph DOCKERFILES["Dockerfiles"]
    DF1["Dockerfile A"]
    DF2["Dockerfile B"]
end

%% Shared layers
subgraph LAYERS["Shared Image Layers"]
    L1["Layer 1 : base image (node:20-alpine)"]
    L2["Layer 2 : RUN apk add curl"]
end

%% Image specific layers
subgraph IMG_A["Image A"]
    A3["Layer 3 : COPY appA"]
end

subgraph IMG_B["Image B"]
    B3["Layer 3 : COPY appB"]
end

%% Containers
subgraph CONTAINERS["Running Containers"]
    C1["Container A1 Writable layer"]
    C2["Container A2 Writable layer"]
    C3["Container B1 Writable layer"]
end

%% Build relationships
DF1 --> L1
DF2 --> L1

L1 --> L2

L2 --> A3
L2 --> B3

%% Containers using images
A3 --> C1
A3 --> C2
B3 --> C3
```

## Copy-on-Write

Les fichiers des couches de l'image sont partagés en lecture.

Lorsqu'un conteneur modifie un fichier provenant d'une couche inférieure, le moteur de stockage doit généralement en créer une copie dans la couche inscriptible.

```text
Image
  |
  +-- Layer 1
  |
  +-- Layer 2
  |
  +-- Layer 3
         |
         v
Conteneur
  |
  +-- Writable layer
```

Cette opération est appelée Copy-on-Write (CoW).

Elle permet de partager efficacement les couches communes entre plusieurs conteneurs.

Cependant, elle peut entraîner des coûts supplémentaires pour les écritures fréquentes.

C'est pourquoi les données applicatives importantes ne devraient pas être conservées dans la couche inscriptible du conteneur.

## Multi stage

Les multi-stage builds permettent de distinguer deux environnements :

- **Build environment** : contient les compilateurs, outils de construction, dépendances de développement et sources.
- **Runtime environment** : contient uniquement les éléments nécessaires à l'exécution de l'application.

Cette séparation réduit la taille de l'image finale et limite les composants exposés.

Exemple : compilation d'une application Go.

```dockerfile
# Étape de compilation
FROM golang:1.24 AS builder

WORKDIR /src

COPY go.mod go.sum ./
RUN go mod download

COPY . .
RUN CGO_ENABLED=0 go build -o /app

# Image finale
FROM scratch

COPY --from=builder /app /app

USER 65532:65532

ENTRYPOINT ["/app"]
```

L'image finale ne contient ni compilateur, ni gestionnaire de paquets, ni code source.

:::caution
Attention : `scratch` ne convient pas à toutes les applications. Certaines nécessitent des certificats CA, des fichiers de fuseau horaire, un interpréteur ou des bibliothèques système. Il faut également tenir compte des besoins en diagnostic.
:::

## BuildKit

BuildKit est le moteur moderne de construction d'images utilisé par Docker et apporte notamment :

- Une meilleure gestion du cache.
- La possibilité de paralléliser certaines étapes.
- Des montages temporaires pendant le build.
- La gestion sécurisée des secrets.
- Le support de constructions multi-plateformes.
- La génération de métadonnées de build.

### Cache mounts

BuildKit permet de monter un répertoire de cache temporaire, conservé entre plusieurs builds, pour éviter de télécharger plusieurs fois les dépendances des gestionnaires de paquets.

Exemple avec APT :

```dockerfile
# syntax=docker/dockerfile:1

FROM debian:stable-slim

RUN --mount=type=cache,target=/var/cache/apt,sharing=locked \
    --mount=type=cache,target=/var/lib/apt,sharing=locked \
    apt-get update && \
    apt-get install -y curl
```

Le contenu du cache mount n'est pas incorporé dans l'image finale.

Exemple avec npm :

```dockerfile
# syntax=docker/dockerfile:1

FROM node:22

WORKDIR /app

COPY package*.json ./

RUN --mount=type=cache,target=/root/.npm \
    npm ci

COPY . .
```

Le cache npm peut être réutilisé lors des constructions suivantes, sans intégrer son contenu dans l'image.

### Secrets au build

:::caution
Une erreur classique consiste à intégrer un secret dans une instruction `ARG`, `ENV` ou `COPY`.
:::

Exemple à éviter :

```dockerfile
ARG NPM_TOKEN
RUN npm config set //registry.npmjs.org/:_authToken=$NPM_TOKEN
```

Les informations sensibles peuvent se retrouver dans les métadonnées, les couches ou les historiques de construction.

BuildKit propose un mécanisme de montage de secrets :

```dockerfile
# syntax=docker/dockerfile:1

FROM node:22

WORKDIR /app

COPY package*.json ./

RUN --mount=type=secret,id=npmrc,target=/root/.npmrc \
    npm ci
```

Construction :

```bash
docker build \
  --secret id=npmrc,src=$HOME/.npmrc \
  -t mon-app .
```

Le fichier est monté uniquement pendant l'exécution de l'instruction. Il n'est pas intégré à l'image.

### Cache externe

Dans un environnement CI/CD, le cache local d'un builder peut disparaître entre deux exécutions.

BuildKit permet d'exporter et de récupérer un cache depuis un registry :

```bash
docker buildx build \
  --cache-from type=registry,ref=registry.example.com/app:cache \
  --cache-to type=registry,ref=registry.example.com/app:cache,mode=max \
  -t registry.example.com/app:v1 .
```

Cette fonctionnalité permet de réutiliser les couches précédemment construites, même sur une autre machine.

## Images multi-architectures

Buildx permet de construire une image pour plusieurs plateformes, par exemple `linux/amd64` pour processeurs x86-64 et `linux/arm64` pour processeurs ARM 64 bits (Apple Silicon, …) :

```bash
docker buildx build \
  --platform linux/amd64,linux/arm64 \
  -t mon-registry/mon-app:v1 \
  --push .
```

Le registry reçoit une image multi-plateforme composée d'un index référençant les manifestes propres à chaque architecture.

Deux approches sont possibles :

- **Émulation** : exécuter des instructions d'une autre architecture grâce à QEMU.
- **Cross-compilation** : produire un binaire pour une architecture cible depuis une machine d'une autre architecture.

La compilation croisée est généralement préférable lorsque le langage et les outils la permettent.

Lors du téléchargement, Docker sélectionne automatiquement le manifeste correspondant à la plateforme cible.

## Reproductibilité et immutabilité

:::caution
Le nom d'une image ne garantit pas que son contenu reste identique.
:::

Exemple :

```dockerfile
FROM debian:stable
```

Le tag `stable` peut pointer vers une nouvelle version au fil du temps.

Une reconstruction ultérieure peut donc produire une image différente, même sans modification du Dockerfile.

:::info
Il faut distinguer :

- **Tag** : nom lisible et modifiable associé à une version d'image.
- **Digest** : empreinte cryptographique identifiant précisément un contenu.
:::

Exemple :

```dockerfile
FROM debian:bookworm-slim@sha256:...
```

Le digest permet de référencer précisément une image.

Pour obtenir une construction reproductible, il faut également maîtriser :

- Les versions des dépendances.
- Les fichiers de verrouillage (`package-lock.json`, `poetry.lock`, etc.).
- Les dépôts de paquets utilisés.
- Les versions des outils de compilation.
- Les sources externes téléchargées pendant le build.

:::caution
**Attention :** utiliser un digest ne suffit pas à garantir la reproductibilité de l'ensemble du build si les autres dépendances restent flottantes, cependant en cas de changement de contenu le SHA récupéré sera différent.
:::

## Anatomie d'une image OCI

Docker utilise le format OCI (Open Container Initiative), qui standardise notamment le format des images et le format d'exécution des conteneurs.

Une image OCI comprend principalement :

- **Manifest** : décrit la configuration et les couches de l'image.
- **Config** : contient les paramètres d'exécution, notamment les variables d'environnement, l'utilisateur, l'entrypoint et les métadonnées.
- **Layers** : couches du système de fichiers.
- **Index** : permet de référencer plusieurs manifestes, notamment pour les architectures différentes.

L'utilisation de formats standardisés permet de partager des images entre différents outils compatibles, sans dépendre exclusivement de Docker Engine :

- à la construction : `Buildah`, …
- au runtime : `containerd`, `runc`, …

## Métadonnées, SBOM et provenance

Une image ne devrait pas être considérée comme une simple archive contenant une application.

Dans une chaîne de production, il est important de connaître :

- Son origine.
- Les sources utilisées.
- Les outils de construction.
- Les versions des dépendances.
- Les vulnérabilités connues.
- Les modifications apportées depuis sa construction.

### SBOM : Software Bill of Materials

Une SBOM est inventaire de l'ensemble des composants logiciels présents dans une application (inclue toutes les librairies transitives).

Les 2 formats courants sont :

- SPDX.
- CycloneDX.

### Provenance

La provenance décrit les conditions de construction d'un artefact :

- Dépôt source.
- Révision Git.
- Processus de build.
- Builder utilisé.
- Paramètres de construction.

BuildKit peut produire des attestations de provenance et un attestation generator basé sur Syft pour produire un SBOM au format SPDX.

Exemple :

```bash
docker buildx build \
  --provenance=true \
  --sbom=true \
  -t mon-app:v1 \
  --push .
```

### Signature des images

La sécurité d'une image ne repose pas uniquement sur l'absence de vulnérabilités. Il faut aussi pouvoir établir son origine et son intégrité.

La signature permet de vérifier qu'une image provient d'une source de confiance et n'a pas été remplacée par un artefact non autorisé.

Des outils comme Cosign (Sigstore) permettent de signer et vérifier des images OCI.

## 🛠️ Quelques bonnes pratiques

- Vérifier l'**image de base** `FROM` : 🛠️
  - Image **officielle** ? **Reconnue** ? ✅
  - Attention aux **registries** utilisées ⚠️
  - **Layers optimisés** ? ✅
  - Failles de **sécurité** ? Image **maintenue** ? 🔒
  - Ne pas utiliser le tag `latest` mais **préciser un tag** avec numéro de version ou (mieux) directement le `digest` : `FROM NOM_IMAGE@sha256:…`. Voir : `docker manifest inspect NOM_IMAGE` et l'outil `dive`. 🔍
  - **Tout** ce qui est dans l'image récupérée depuis `FROM` est hérité : `USER`, `WORKDIR`, `CMD`, …
- Installation de paquets : `apt`, `apk`, `pip`, … : 📦
  - **Versionner** les éléments à installer 🏷️
  - **Vider les caches** (et `/var/cache`, …) 🗑️
  - **Supprimer** tout paquet ou outil inutile 🗑️
  - Éviter les outils de debug 🛠️
  - **Mettre à jour** les images 🔄
- Fichiers : 📄
  - Utiliser le `.dockerignore` 📄
  - Utiliser `COPY` (obligatoirement local) plutôt que `ADD` (sécurité) 📦
  - Éviter le `COPY . .` 📦
  - Utiliser un `WORKDIR` 📁
- Créer un **utilisateur par défaut** et utiliser l'instruction `USER` (au moins pour le `CMD`) 👤
- Push de l'image : registry _publique_ ou _privée_ ? 🌐
- **Éviter les monolithes** : séparer BDD, backend, frontend, … 🏗️
- Utiliser un multi-stage build si besoin 🏗️
- Mettre à jour les langages de programmation et frameworks (_npm_, _[Java](https://medium.com/@sb.aravind/the-hidden-java-8-tax-in-your-kubernetes-bill-and-how-to-stop-paying-it-8b4f0ad83694)_, …)
- Limiter le **nombre de couches** : chaque instruction `RUN`, `COPY` ou `ADD` ajoute un layer supplémentaire, combiner les commandes si possible : 📦
  - `apt-get update && apt-get install -y … && rm -rf …` 📦
- `apt-get` : 📦
  - L'option `--no-install-recommends` de `apt-get install` permet de ne pas installer les dépendances optionnelles. 📦
  - Supprimer `/var/lib/apt/lists/*` après avoir installé un package **dans le même layer** 📦
- `apk` : 📦
  - L'option `--no-cache` évite le cache de packets 📦
- **Analysez** vos images, par exemple avec [dive](https://github.com/wagoodman/dive) 🔍
- Docker utilise _UnionFS_ : ~retirer un fichier d'un layer précédent n'a **aucune influence** sur la taille de l'image~. 📦
- Utiliser _Docker Slim_ pour réduire drastiquement la taille des images déjà buildées

