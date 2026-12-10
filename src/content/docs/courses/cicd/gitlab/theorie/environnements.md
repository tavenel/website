---
license: © 2026 Tom Avenel under 󰵫  BY-SA 4.0
title: Environnements et déploiements
type: cours
sidebar:
  order: 13
---

## Objectifs

- Déclarer et gérer des environnements (review, staging, production).
- Tracer ce qui est déployé, quand et par qui.
- Sécuriser les déploiements avec approbations et variables protégées.
- Mettre en œuvre des stratégies avancées : canary, blue-green, feature flags.

## Qu'est-ce qu'un environnement ?

![GitLab.com — Liste des environnements](@assets/gitlab/environments.png)

Un **environnement** GitLab est une destination de déploiement suivie dans le temps.
L'interface **Opération > Environnements** affiche pour chacun : <!-- interface -->

- **Statut** courant : available, stopped.
- **Historique** des déploiements (qui, quand, quelle version/sha).
- **URL** de l'environnement (pour staging, production…).
- **Dernier commit** déployé.
- **Bouton rollback** : redéploie le précédent artefact (si défini via CI/CD job).

## Déclaration simple

```yaml
deploy-staging:
  stage: deploy
  script: ./deploy.sh staging
  environment:
    name: staging
    url: https://staging.example.com
```

GitLab crée l'environnement `staging` lors de la première exécution et le met à jour à chaque pipeline.

## Environnements de review (Review Apps)

Créer dynamiquement un environnement par Merge Request :

```yaml
deploy-review:
  stage: deploy
  script: ./deploy-review.sh
  environment:
    name: review/$CI_COMMIT_REF_NAME
    url: https://$CI_ENVIRONMENT_SLUG.example.com
    on_stop: stop-review
  rules:
    - if: $CI_PIPELINE_SOURCE == "merge_request_event"

stop-review:
  stage: deploy
  script: ./teardown-review.sh
  environment:
    name: review/$CI_COMMIT_REF_NAME
    action: stop
  rules:
    - if: $CI_PIPELINE_SOURCE == "merge_request_event"
  when: manual
```

Avantages des Review Apps :

- Chaque MR a son propre environnement isolé.
- Les testeurs/clients peuvent valider la fonctionnalité avant merge.
- L'environnement est détruit (stop) après merge ou manuellement.

Gestion du cycle de vie :

- `auto_stop_in: 2 days` : arrêt automatique après 2 jours.
- `on_stop` : job exécuté quand on arrête l'environnement.
- `action: stop` : supprime l'environnement de l'interface.

## Environnements de staging et production

Différence clé : la production doit être **protégée**.

```yaml
deploy-production:
  stage: deploy
  script: ./deploy-prod.sh
  environment:
    name: production
    url: https://app.example.com
  rules:
    - if: $CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH
      when: manual
  resource_group: production
```

### Resource group

`resource_group` empêche deux déploiements concurrents sur le même environnement :

```yaml
resource_group: production
```

Si un pipeline B démarre un déploiement production alors qu'un pipeline A est en cours, B attend que A termine.

## Variables d'environnement et secrets

### Variables protégées

```yaml
variables:
  DATABASE_URL: $PROD_DATABASE_URL  # définie dans Paramètres > CI/CD > Variables, protégée, masquée
```

Toute variable marquée **Protected** n'est disponible que sur les branches/tags protégés. Ainsi, une MR depuis une branche non protégée ne peut pas accéder aux secrets de production.

### Bonnes pratiques

- Variables **masquées** (masked) pour tout secret : elles sont remplacées par `[MASKED]` dans les logs.
- Variables **protégées** pour les environnements sensibles (production, staging admin).
- Utiliser `environment:production` pour bénéficier de la protection implicite (GitLab traite l'environnement nommé `production` différemment).
- Quand disponible, **OIDC** plutôt que des secrets statiques : le pipeline obtient un token JWT temporaire pour s'authentifier auprès du cloud provider.

## GitLab Pages par environnement

```yaml
pages-staging:
  stage: deploy
  script:
    - mkdir public
    - echo "Staging preview" > public/index.html
  artifacts:
    paths: [public]
  environment:
    name: staging
    url: https://namespace.gitlab.io/project
```

## Cluster Kubernetes et Agent

GitLab peut déployer vers Kubernetes via :

1. **GitLab Kubernetes Agent** (recommandé) : agent installé dans le cluster, communication sécurisée pull-based.
2. **Certificat Kubernetes intégré** (déprécié) : GitLab se connecte au cluster avec un certificat.

Avec l'Agent, le déploiement peut être réalisé de manière déclarative :

```yaml
deploy-k8s:
  image: bitnami/kubectl:latest
  script:
    - kubectl apply -f deployment.yaml
  environment:
    name: production
```

## Checklist déploiement entreprise

- [ ] Environnements `staging` et `production` déclarés avec URLs.
- [ ] Resource groups pour éviter les déploiements concurrents.
- [ ] Approbations obligatoires pour `production` (Premium+).
- [ ] Variables protégées et masquées pour tous les secrets.
- [ ] Review Apps pour les MR (avec `auto_stop_in`).
- [ ] Rollback testé et documenté.
- [ ] Pipeline de déploiement versionné (code review sur `.gitlab-ci.yml`).
- [ ] Audit log des déploiements activé.
