---
license: © 2026 Tom Avenel under 󰵫  BY-SA 4.0
title: Workflows CI/CD avancés - GitOps, Canary Deployment, Blue-Green et Feature Flags
type: cours
sidebar:
  order: 24
---

## Contexte professionnel

À mesure qu'une organisation gagne en maturité DevOps, la simple automatisation du build et des tests ne suffit plus. Les équipes doivent être capables de :

* déployer fréquemment en production ;
* réduire les risques liés aux mises en production ;
* garantir la traçabilité des changements ;
* restaurer rapidement un service en cas d'incident ;
* découpler le déploiement technique de l'activation fonctionnelle.

Ces objectifs ont conduit à l'émergence de pratiques avancées telles que :

* **GitOps** ;
* **Canary Deployment** ;
* **Blue-Green Deployment** ;
* **Feature Flags**.

Ces approches sont aujourd'hui largement utilisées dans les environnements Cloud Native et Kubernetes afin d'augmenter la fiabilité des déploiements tout en accélérant les cycles de livraison.

## Objectifs pédagogiques

À l'issue de cette séquence, vous serez capable de :

* Comprendre les principes fondamentaux du GitOps.
* Différencier CI (Continuous Integration) et CD (Continuous Delivery / Deployment).
* Mettre en œuvre des stratégies de déploiement progressif.
* Réduire les risques de mise en production grâce aux canary deployments et aux feature flags.
* Comprendre le rôle des outils GitOps tels qu'ArgoCD ou Flux.
* Identifier les stratégies de rollback adaptées à chaque contexte.

## GitOps : Git comme source unique de vérité

Dans un modèle traditionnel, les pipelines CI/CD exécutent directement des commandes de déploiement vers les serveurs ou les clusters.

Cette approche présente plusieurs difficultés :

* faible traçabilité ;
* risque de dérive de configuration ;
* difficultés de rollback ;
* dépendance forte entre le pipeline CI et l'infrastructure cible.

Le GitOps répond à ces problématiques en appliquant un principe simple :

> L'état souhaité du système doit être décrit dans Git et uniquement dans Git.

L'infrastructure ne reçoit plus directement les ordres du pipeline.

Un opérateur spécialisé surveille les dépôts Git et applique automatiquement les changements.

Les solutions les plus répandues sont : **ArgoCD** et **FluxCD**.

### Principe de fonctionnement

```text
Développeur
    │
    ▼
Merge Request
    │
    ▼
Pipeline CI
(Build + Tests + Scan)
    │
    ▼
Publication de l'image Docker
    │
    ▼
Mise à jour des manifestes Git
    │
    ▼
ArgoCD / Flux
    │
    ▼
Cluster Kubernetes
```

Le pipeline ne déploie plus directement : il modifie uniquement les manifestes décrivant l'état cible.

### Exemple de pipeline CI

```yaml
build-and-push:
  stage: build
  image: docker:27
  script:
    - docker build -t "$CI_REGISTRY_IMAGE:$CI_COMMIT_SHORT_SHA" .
    - docker push "$CI_REGISTRY_IMAGE:$CI_COMMIT_SHORT_SHA"
```

Le pipeline produit une image immuable identifiée par le SHA du commit.
Cette image pourra être référencée dans les manifestes Kubernetes.

### Mise à jour du dépôt de configuration

```yaml
update-manifest:
  stage: deploy
  image: alpine/git:2.45
  script:
    - git clone https://oauth2:$DEPLOY_TOKEN@gitlab.com/org/infra-config.git
    - cd infra-config
    - sed -i "s|image:.*|image: $CI_REGISTRY_IMAGE:$CI_COMMIT_SHORT_SHA|" apps/myapp/values.yaml
    - git commit -am "Update myapp to $CI_COMMIT_SHORT_SHA"
    - git push
```

Le dépôt d'infrastructure devient alors l'unique référence de l'état attendu du système.

### Bénéfices du GitOps

* **Traçabilité** : chaque changement est historisé dans Git.
* **Auditabilité** : chaque déploiement est associé à un commit, un auteur, une date et une revue éventuelle.
* **Rollback simplifié** : un retour arrière consiste généralement à restaurer un commit précédent.
* **Réconciliation automatique** : si quelqu'un modifie l'infrastructure manuellement, ArgoCD ou Flux détecte la dérive (depuis le code du commit) et la corrige.

## Canary Deployment

Le Canary Deployment consiste à exposer progressivement une nouvelle version de l'application.

Exemple :

| Étape   | Pourcentage du trafic |
| ------- | --------------------- |
| Phase 1 | 10 %                  |
| Phase 2 | 50 %                  |
| Phase 3 | 100 %                 |

L'objectif est de détecter rapidement les anomalies sur un nombre limité d'utilisateurs.

### Exemple GitLab

```yaml
deploy-canary-10:
  stage: deploy
  script: ./deploy.sh --percentage 10
  environment:
    name: production
  when: manual
```

Puis :

```yaml
deploy-canary-50:
  stage: deploy
  script: ./deploy.sh --percentage 50
  needs: [deploy-canary-10]
```

Enfin :

```yaml
deploy-full:
  stage: deploy
  script: ./deploy.sh --percentage 100
  needs: [deploy-canary-50]
```

### Cas d'usage

Le canary est particulièrement pertinent lorsque :

* le trafic est important ;
* l'impact d'une erreur est élevé ;
* les comportements utilisateurs sont difficiles à reproduire en test.

Exemples :

* plateformes e-commerce ;
* applications bancaires ;
* services SaaS à forte audience.

### Avantages

* Réduction du risque.
* Détection précoce des anomalies.
* Rollback rapide.
* Validation progressive en conditions réelles.

## Blue-Green Deployment

Deux environnements identiques sont maintenus simultanément :

| Environnement | Statut            |
| ------------- | ----------------- |
| Blue          | Production active |
| Green         | Nouvelle version  |

La nouvelle version est déployée sur l'environnement inactif.

Après validation :

* le trafic est basculé ;
* l'ancien environnement reste disponible en secours.

### Exemple

```yaml
deploy-blue:
  stage: deploy
  script: kubectl apply -f deployment-blue.yaml
```

Validation :

```yaml
smoke-test:
  stage: verify
  script: curl --fail https://blue.example.com/health
```

Bascule :

```yaml
switch-traffic:
  stage: deploy
  script: ./switch-traffic.sh blue green
```

### Avantages

* **Rollback quasi instantané** : il suffit de revenir sur l'ancien environnement.
* **Temps d'indisponibilité nul** : les utilisateurs ne subissent aucune interruption.
* **Validation préalable** : les tests sont effectués avant l'exposition au trafic réel.

### Limites

* Double consommation de ressources.
* Infrastructure plus coûteuse.
* Gestion plus complexe.

## Feature Flags

Un Feature Flag permet de contrôler l'activation d'une fonctionnalité indépendamment du déploiement.

Le code est présent en production mais reste désactivé : on décorrèle l'activation de la fonctionnalité de son déploiement (features béta, …)

### Exemples d'utilisation

* **Dark Launch** : déployer sans rendre visible la fonctionnalité.
* **Beta Test** : activer uniquement pour un groupe pilote.
* **Activation progressive** : exposer progressivement la fonctionnalité à des utilisateurs (similaire au canary, mais pour les fonctionnalités).
* **Rollback instantané** : désactiver le flag sans redéployer.

### Exemple d'appel API

Gitlab supporte les feature_flags qui peuvent être activés depuis l'API :

```bash
curl --header "PRIVATE-TOKEN: $TOKEN" \
  "https://gitlab.com/api/v4/projects/$PROJECT_ID/feature_flags/my-feature"
```

## Comparaison des stratégies de déploiement

| Stratégie      | Risque      | Rollback   | Complexité |
| -------------- | ----------- | ---------- | ---------- |
| Big Bang       | Élevé       | Lent       | Faible     |
| Rolling Update | Moyen       | Rapide     | Moyenne    |
| Blue-Green     | Faible      | Instantané | Élevée     |
| Canary         | Très faible | Instantané | Élevée     |
| Feature Flags  | Minimal     | Immédiat   | Variable   |

Quelques exemples de stratégie à adopter :

* Application interne peu critique : Rolling Update.
* Application métier importante : Canary ou Blue-Green.
* Forte exigence de disponibilité : Blue-Green.
* Déploiements fréquents : Feature Flags + Canary.
* Environnement Kubernetes moderne : GitOps + Canary + Feature Flags.

## Bonnes pratiques en entreprise

* **Ne jamais déployer directement depuis un poste utilisateur** : tous les changements doivent être tracés dans Git.
* **Utiliser des images immuables** : tagger les images avec : `CI_COMMIT_SHA` ou `CI_COMMIT_SHORT_SHA`
* **Automatiser les vérifications post-déploiement** : smoke tests, health checks, alerting.
* **Documenter les procédures de rollback**
* **Supprimer les Feature Flags obsolètes** (dette technique)

# Quiz de validation

1. Quel est le principe fondamental du GitOps ?
2. Quelle est la différence entre Canary et Blue-Green ?
3. Quel est l'avantage principal d'un Feature Flag ?

:::correction

1. Git devient la source unique de vérité décrivant l'état souhaité du système. Un opérateur (ArgoCD ou Flux) synchronise automatiquement l'infrastructure réelle avec cet état déclaré.
2. Le Canary dirige progressivement un pourcentage croissant du trafic vers la nouvelle version. Le Blue-Green maintient deux environnements complets et bascule tout le trafic d'un environnement à l'autre après validation.
3. Il permet de dissocier le déploiement du code de son activation fonctionnelle. Une fonctionnalité peut être activée, désactivée ou restaurée instantanément sans nouveau déploiement.

:::
