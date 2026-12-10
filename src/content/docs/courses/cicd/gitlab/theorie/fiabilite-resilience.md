---
license: © 2026 Tom Avenel under 󰵫  BY-SA 4.0
title: Fiabilité et résilience des pipelines GitLab CI/CD
type: cours
sidebar:
  order: 25
---

## Objectifs

À l'issue de ce chapitre, vous serez capable de :

* Améliorer la robustesse des pipelines face aux erreurs temporaires.
* Configurer des mécanismes de reprise automatique avec `retry`.
* Contrôler la durée d'exécution grâce à `timeout`.
* Optimiser l'utilisation des runners avec `interruptible`.
* Éviter les déploiements concurrents grâce à `resource_group`.
* Comprendre le fonctionnement des Merge Trains.
* Mettre en place des pipelines plus fiables et plus prévisibles.

## Pourquoi la résilience est importante ?

Un pipeline CI/CD n'échoue pas toujours à cause d'un problème applicatif.

Les causes les plus fréquentes sont souvent :

* indisponibilité temporaire d'un runner ;
* coupure réseau ;
* registre de conteneurs inaccessible ;
* saturation d'une plateforme cloud ;
* timeout sur un téléchargement de dépendances ;
* concurrence entre plusieurs déploiements.

Sans mécanisme de résilience, ces incidents génèrent :

* des pipelines rouges inutiles ;
* des pertes de temps pour les développeurs ;
* des déploiements incohérents ;
* une baisse de confiance dans la CI/CD.

L'objectif est donc de distinguer :

* les erreurs fonctionnelles (qui doivent faire échouer le pipeline) ;
* les erreurs transitoires (qui peuvent être corrigées automatiquement).

## Réessayer automatiquement avec `retry`

GitLab peut relancer automatiquement un job ayant échoué.

### Syntaxe simple

```yaml
tests:
  script:
    - npm test
  retry: 2
```

GitLab autorise :

```text
1 exécution initiale
+ 2 tentatives supplémentaires
----------------------------
3 exécutions maximum
```

### Syntaxe avancée

```yaml
tests:
  script:
    - npm test
  retry:
    max: 2
    when:
      - runner_system_failure
      - stuck_or_timeout_failure
```

Dans ce cas, GitLab ne relance le job que pour certains types d'erreurs.

### Types d'erreurs réessayables

* `script_failure` : le script retourne un code différent de zéro.
* `runner_system_failure` : le runner rencontre un problème interne (perte de connexion, ...).
* `stuck_or_timeout_failure` : le job reste bloqué et/ou dépasse son délai d'exécution.
* `scheduler_failure` : erreur d'ordonnancement côté GitLab.
* `api_failure` : erreur lors d'un appel API GitLab.
* `runner_unsupported` : le runner ne supporte pas l'exécuteur demandé.

Approche courante : réessayer uniquement les problèmes d'infrastructure :

```yaml
retry:
  max: 3
  when:
    - runner_system_failure
    - stuck_or_timeout_failure
    - api_failure
```

## Limiter la durée d'exécution avec `timeout`

Un job bloqué ne doit pas monopoliser un runner indéfiniment.

```yaml
build:
  script:
    - ./build.sh
  timeout: 30 minutes
```

Après 30 minutes :

```text
Job failed: execution took longer than 30 minutes
```

### Timeout au niveau du projet

GitLab définit un délai maximal global : **Paramètres → CI/CD → Pipelines généraux → Délai d'attente** <!-- interface -->

Chaque job peut ensuite conserver cette valeur, la diminuer ou l'augmenter (dans les limites autorisées).

## Annuler automatiquement avec `interruptible`

Lorsqu'un développeur pousse plusieurs commits successifs sur une branche, il est souvent inutile de terminer les anciens pipelines.

```yaml
heavy-tests:
  script:
    - sleep 3600
  interruptible: true
```

Scénario :

```text
Commit A
│
├── Pipeline A démarre
│
Commit B
│
└── Pipeline A annulé
    Pipeline B démarre
```

## Éviter les déploiements concurrents avec `resource_group`

Deux pipelines peuvent tenter de déployer simultanément.

Exemple :

```text
Pipeline A → Production
Pipeline B → Production
```

Résultat possible :

* conflit ;
* état incohérent ;
* rollback complexe.

### Verrouiller un environnement

```yaml
deploy-prod:
  script:
    - ./deploy.sh
  environment:
    name: production
  resource_group: production
```

GitLab crée une file d'attente FIFO (First In, First Out) :

```text
Deploy A
↓
Deploy B
↓
Deploy C
```

Un seul job est exécuté à la fois.

### Resource Group par branche

Pour isoler les environnements de développement :

```yaml
deploy-review:
  script:
    - ./deploy-review.sh
  resource_group: $CI_COMMIT_REF_NAME
```

Chaque branche dispose alors de son propre verrou.

## Merge Trains (Premium+)

Les Merge Trains sont une fonctionnalité GitLab Premium permettant de sécuriser les fusions successives.

Ils résolvent un problème classique : deux Merge Requests sont validées simultanément. Les deux pipelines sont verts, cependant MR2 n'a jamais été testée avec MR1 déjà fusionnée : un problème peut apparaître après le merge.

GitLab crée une file d'attente où chaque MR est reconstruite avec l'état le plus récent de la branche cible.

```text
MR1
│
├── Pipeline
│
└── Merge

MR2
│
├── Rebuild avec MR1 intégré
│
└── Merge

MR3
│
├── Rebuild avec MR1 + MR2
│
└── Merge
```

## Stratégies recommandées

### Jobs de développement

```yaml
interruptible: true
retry: 2
timeout: 20 minutes
```

### Jobs de build

```yaml
retry:
  max: 2
  when:
    - runner_system_failure
```

### Déploiements

```yaml
resource_group: production
interruptible: false
retry:
  max: 1
```

# Bonnes pratiques

## Quiz de rappel

1. Dans quels cas utiliser `retry` ?
2. Quelle différence existe entre `retry: 2` et `retry: { max: 2, when: [...] }` ?
3. Quel est le rôle de `timeout` ?
4. Que permet `interruptible` ?
5. Comment empêcher deux déploiements simultanés sur un même environnement ?
6. Quel problème les Merge Trains cherchent-ils à résoudre ?

:::correction

1. Pour gérer automatiquement les erreurs temporaires ou liées à l'infrastructure.
2. `retry: 2` réessaie tous les types d'échecs, tandis que la forme avancée limite les cas de relance.
3. Il définit la durée maximale autorisée pour un job.
4. Il permet d'annuler un job devenu obsolète lorsqu'un pipeline plus récent démarre sur la même branche.
5. Avec `resource_group`.
6. Ils garantissent que chaque Merge Request est testée avec l'état le plus récent de la branche cible avant sa fusion.

:::
