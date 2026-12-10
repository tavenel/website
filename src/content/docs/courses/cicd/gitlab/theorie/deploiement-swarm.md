---
license: © 2026 Tom Avenel under 󰵫  BY-SA 4.0
title: Déploiement Docker et Docker Swarm on-premise
type: cours
sidebar:
  order: 27
---

## Objectifs

- Conteneuriser une application PHP/Laravel avec Docker.
- Utiliser le GitLab Container Registry pour stocker les images.
- Construire et pousser une image Docker depuis un pipeline GitLab CI/CD.
- Déployer une application avec Docker Swarm via GitLab CI/CD.
- Comprendre les stratégies de mise à jour (rolling update, rollback).
- Préparer la transition vers une formation Docker avancée.

## Contexte : infrastructure on-premise

```
┌──────────────┐     ┌──────────────┐     ┌──────────────────┐
│  Poste dev   │     │  GitLab.com  │     │  Serveur on-prem │
│  Windows +   │────►│  CI/CD       │────►│  Docker Swarm    │
│  VSCode SSH  │     │  Runner      │     │  (3 nœuds)       │
└──────────────┘     └──────────────┘     └──────────────────┘
                            │
                    ┌───────▼────────┐
                    │  Container     │
                    │  Registry      │
                    └────────────────┘
```

## GitLab Container Registry

Chaque projet GitLab a un registry intégré : `registry.gitlab.com/<namespace>/<project>`.

### Variables CI/CD prédéfinies utiles

| Variable | Valeur |
| --- | --- |
| `$CI_REGISTRY` | `registry.gitlab.com` |
| `$CI_REGISTRY_IMAGE` | `registry.gitlab.com/equipe/laravel-app` |
| `$CI_REGISTRY_USER` | `gitlab-ci-token` (authentification automatique) |
| `$CI_REGISTRY_PASSWORD` | Token CI éphémère |
| `$CI_COMMIT_SHORT_SHA` | 8 premiers caractères du SHA |

## Conteneuriser une application Laravel

### Dockerfile multi-stage (PHP-FPM + Nginx)

```dockerfile
# Stage 1 : dépendances PHP
FROM php:8.2-fpm AS base
RUN apt-get update && apt-get install -y \
    libzip-dev libpng-dev libonig-dev libxml2-dev \
    && docker-php-ext-install pdo pdo_mysql zip gd
WORKDIR /var/www

# Stage 2 : Composer
FROM composer:2 AS composer
COPY composer.json composer.lock ./
RUN composer install --no-dev --no-scripts --prefer-dist

# Stage 3 : Build Node.js
FROM node:20-alpine AS node
WORKDIR /var/www
COPY package.json package-lock.json ./
RUN npm ci
COPY resources/ resources/
COPY vite.config.js ./
RUN npm run build

# Stage 4 : Image finale PHP-FPM
FROM base
COPY . .
COPY --from=composer /app/vendor ./vendor
COPY --from=node /var/www/public/build ./public/build
RUN chown -R www-data:www-data storage bootstrap/cache
RUN php artisan optimize
EXPOSE 9000
CMD ["php-fpm"]
```

Optimisations :

- **Multi-stage build** : les outils de build (composer, npm) ne sont PAS dans l'image finale.
- **`.dockerignore`** : exclure `vendor/`, `node_modules/`, `.git/`, `tests/` pour accélérer le build.
- **Ordonner les layers** : copier `composer.json` avant le code source (le cache Docker réutilise les layers si les dépendances n'ont pas changé).

### .dockerignore

```
.git/
vendor/
node_modules/
tests/
.env
.env.*
storage/logs/*.log
docker-compose.yml
Dockerfile
.gitlab-ci.yml
```

### docker-compose.yml (développement local)

```yaml
version: '3.8'
services:
  app:
    build: .
    ports:
      - "9000:9000"
    volumes:
      - .:/var/www
    environment:
      DB_HOST: mysql
    depends_on:
      - mysql

  nginx:
    image: nginx:alpine
    ports:
      - "80:80"
    volumes:
      - .:/var/www
      - ./docker/nginx.conf:/etc/nginx/conf.d/default.conf
    depends_on:
      - app

  mysql:
    image: mysql:8.0
    environment:
      MYSQL_ROOT_PASSWORD: ${DB_PASSWORD}
      MYSQL_DATABASE: laravel
    volumes:
      - mysql_data:/var/lib/mysql
    ports:
      - "3306:3306"

volumes:
  mysql_data:
```

## Build et push d'image dans le pipeline

```yaml
build-docker:
  stage: build
  image: docker:latest
  services:
    - docker:dind
  before_script:
    - docker login -u "$CI_REGISTRY_USER" -p "$CI_REGISTRY_PASSWORD" "$CI_REGISTRY"
  script:
    - docker build -t "$CI_REGISTRY_IMAGE:$CI_COMMIT_SHORT_SHA" .
    - docker tag "$CI_REGISTRY_IMAGE:$CI_COMMIT_SHORT_SHA" "$CI_REGISTRY_IMAGE:latest"
    - docker push "$CI_REGISTRY_IMAGE" --all-tags
```

### Conventions de tags

Ne **jamais** utiliser uniquement `:latest` en production. Convention recommandée :

```
$CI_REGISTRY_IMAGE:$CI_COMMIT_SHORT_SHA      # SHA immuable
$CI_REGISTRY_IMAGE:$CI_COMMIT_TAG            # tag Git (v1.2.0)
$CI_REGISTRY_IMAGE:$CI_COMMIT_REF_SLUG       # branche (main, develop)
```

Le tag SHA est **immuable** — on sait exactement quel code est déployé.

## Docker Swarm

Docker Swarm est l'orchestrateur intégré à Docker, plus simple que Kubernetes.

### Concepts clés

| Concept | Équivalent K8s | Description |
| --- | --- | --- |
| **Node** | Node | Une machine physique ou VM participant au cluster |
| **Manager** | Control plane | Ordonnance les services, maintient l'état souhaité |
| **Worker** | Worker | Exécute les conteneurs |
| **Service** | Deployment | Un ensemble de tâches (containers) identiques |
| **Task** | Pod | Un conteneur en cours d'exécution |
| **Stack** | Namespace + deployments | Un ensemble de services déployés ensemble |
| **Overlay network** | CNI | Réseau multi-hôte entre les conteneurs |

### Initialiser un cluster Swarm (1 manager + 2 workers)

```bash
# Sur le manager
docker swarm init --advertise-addr <IP_MANAGER>

# La commande affiche le token pour joindre des workers :
# docker swarm join --token SWMTKN-... <IP_MANAGER>:2377

# Sur chaque worker
docker swarm join --token <TOKEN> <IP_MANAGER>:2377

# Vérifier le cluster depuis le manager
docker node ls
```

## Déploiement Swarm via GitLab CI/CD

### docker-compose.yml pour Swarm

```yaml
version: '3.8'
services:
  app:
    image: ${CI_REGISTRY_IMAGE}:${CI_COMMIT_SHORT_SHA}
    deploy:
      replicas: 3
      update_config:
        parallelism: 1          # Mettre à jour 1 conteneur à la fois
        delay: 10s              # Attendre 10s entre chaque mise à jour
        failure_action: rollback
        order: start-first      # Démarrer le nouveau avant d'arrêter l'ancien
      rollback_config:
        parallelism: 1
        delay: 10s
      restart_policy:
        condition: on-failure
        delay: 5s
        max_attempts: 3
    environment:
      APP_ENV: production
      DB_HOST: mysql
      DB_PASSWORD: ${DB_PASSWORD}
    networks:
      - app-network
    ports:
      - "80:80"

  mysql:
    image: mysql:8.0
    deploy:
      replicas: 1
      placement:
        constraints:
          - node.role == manager     # Placer MySQL uniquement sur le manager
    environment:
      MYSQL_ROOT_PASSWORD: ${DB_PASSWORD}
      MYSQL_DATABASE: laravel
    volumes:
      - mysql_data:/var/lib/mysql
    networks:
      - app-network

  redis:
    image: redis:7-alpine
    deploy:
      replicas: 1
    networks:
      - app-network

networks:
  app-network:
    driver: overlay      # Réseau multi-hôte

volumes:
  mysql_data:
    driver: local
```

### Job de déploiement Swarm

```yaml
deploy-swarm-staging:
  stage: deploy
  image: docker:latest
  tags:
    - onpremise           # Exécuté sur le runner du serveur on-premise
  environment:
    name: staging
    url: http://laravel-staging.local
  before_script:
    - docker login -u "$CI_REGISTRY_USER" -p "$CI_REGISTRY_PASSWORD" "$CI_REGISTRY"
  script:
    - docker stack deploy -c docker-compose.yml laravel --with-registry-auth
  needs:
    - build-docker

deploy-swarm-production:
  stage: deploy
  image: docker:latest
  tags:
    - onpremise
  environment:
    name: production
    url: https://laravel.example.com
  before_script:
    - docker login -u "$CI_REGISTRY_USER" -p "$CI_REGISTRY_PASSWORD" "$CI_REGISTRY"
  script:
    - docker stack deploy -c docker-compose.yml laravel --with-registry-auth
  needs:
    - deploy-swarm-staging
  rules:
    - if: $CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH
      when: manual
```

### Smoke tests post-déploiement

```yaml
smoke-test:
  stage: verify
  image: curlimages/curl:latest
  script:
    - curl --fail -s -o /dev/null -w "%{http_code}" "$CI_ENVIRONMENT_URL" | grep 200
    - curl --fail -s "$CI_ENVIRONMENT_URL/api/health"
  needs:
    - deploy-swarm-production
```

## Stratégies de mise à jour

### Rolling update (mise à jour progressive)

```
Avant :  [App v1] [App v1] [App v1]
Pendant : [App v2] [App v1] [App v1]  ← 1 nouveau, 2 anciens
          [App v2] [App v2] [App v1]
Après :   [App v2] [App v2] [App v2]  ← service mis à jour sans interruption
```

```yaml
update_config:
  parallelism: 1       # 1 conteneur à la fois
  delay: 10s           # Pause de 10s entre chaque
  order: start-first   # Démarrer le nouveau, puis arrêter l'ancien
```

Avantage : **zéro downtime**. L'application reste disponible pendant la mise à jour.

### Rollback automatique

```yaml
update_config:
  failure_action: rollback     # Si la mise à jour échoue, revenir à la version précédente
  monitor: 30s                  # Surveiller 30s après le démarrage
```

### Rollback manuel

```bash
# Revenir à la version précédente du service
docker service rollback laravel_app

# Ou déployer explicitement une version antérieure
docker service update --image registry.gitlab.com/equipe/laravel-app:abc123 laravel_app
```

## Commandes Swarm utiles

```bash
# Voir l'état du cluster
docker node ls

# Voir les services en cours
docker service ls

# Voir les tâches (containers) d'un service
docker service ps laravel_app

# Logs d'un service (agrégés)
docker service logs laravel_app

# Inspecter un service
docker service inspect laravel_app

# Mettre à l'échelle
docker service scale laravel_app=5

# Supprimer un stack
docker stack rm laravel
```

## Gestion des secrets Docker

```bash
# Créer un secret dans le swarm
echo "mon-mot-de-passe" | docker secret create db_password -

# Utiliser dans docker-compose.yml
services:
  app:
    secrets:
      - db_password

secrets:
  db_password:
    external: true
```

Le secret est monté dans `/run/secrets/db_password` dans le conteneur. Avantage : les secrets ne sont pas visibles dans `docker inspect` ni dans les variables d'environnement.

## Pipeline complet : build Docker → Swarm

```yaml
stages:
  - build
  - test
  - quality
  - build-docker
  - deploy

# --- Stage 1 : Tests et qualité ---

phpunit:
  stage: test
  image: php:8.2
  services:
    - mysql:8.0
  script:
    - php artisan test

sonarqube:
  stage: quality
  image: sonarsource/sonar-scanner-cli:latest
  script:
    - sonar-scanner -Dsonar.host.url=$SONAR_HOST_URL -Dsonar.login=$SONAR_TOKEN

# --- Stage 2 : Build Docker ---

build-docker:
  stage: build-docker
  image: docker:latest
  services:
    - docker:dind
  before_script:
    - docker login -u "$CI_REGISTRY_USER" -p "$CI_REGISTRY_PASSWORD" "$CI_REGISTRY"
  script:
    - docker build -t "$CI_REGISTRY_IMAGE:$CI_COMMIT_SHORT_SHA" .
    - docker push "$CI_REGISTRY_IMAGE:$CI_COMMIT_SHORT_SHA"

# --- Stage 3 : Déploiement ---

deploy-staging:
  stage: deploy
  image: docker:latest
  tags: [onpremise]
  environment:
    name: staging
    url: http://laravel-staging.local
  script:
    - docker stack deploy -c docker-compose.yml laravel --with-registry-auth
  needs: [build-docker]

deploy-production:
  stage: deploy
  image: docker:latest
  tags: [onpremise]
  environment:
    name: production
    url: https://laravel.example.com
  script:
    - docker stack deploy -c docker-compose.yml laravel --with-registry-auth
  needs: [deploy-staging]
  rules:
    - if: $CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH
      when: manual
```

## Checklist déploiement Docker/Swarm

- [ ] Dockerfile multi-stage optimisé (image finale < 200 Mo si possible).
- [ ] `.dockerignore` exclut `vendor/`, `node_modules/`, `.git/`, `.env`.
- [ ] Images taguées par SHA (immuable) — jamais `:latest` seul en production.
- [ ] Runner Docker sur le serveur on-premise avec accès à `/var/run/docker.sock`.
- [ ] `docker login` avant push et avant déploiement.
- [ ] `deploy:update_config` avec rolling update et rollback automatique.
- [ ] Smoke test post-déploiement (`curl /health`).
- [ ] Secrets Swarm (`docker secret`) ou variables GitLab masquées (pas les deux).
- [ ] Placement constraints pour isoler la base de données.
- [ ] Backups de la base de données planifiés (hors CI/CD).

## Quiz de rappel

1. Pourquoi utiliser un multi-stage build dans un Dockerfile ?
2. Quelle commande déploie un stack Docker Swarm ?
3. Quel est l'avantage d'un rolling update ?
4. Comment configurer un rollback automatique si le déploiement échoue ?
5. Où sont stockées les images Docker construites par le pipeline GitLab ?

:::correction

1. Pour séparer les outils de build (composer, npm) de l'image finale — l'image est plus petite et plus sécurisée.
2. `docker stack deploy -c docker-compose.yml <nom> --with-registry-auth`
3. Zéro downtime : l'application reste disponible pendant la mise à jour, les conteneurs sont remplacés un par un.
4. `update_config: failure_action: rollback` dans le `docker-compose.yml`.
5. Dans le GitLab Container Registry : `registry.gitlab.com/<namespace>/<project>`.

:::
