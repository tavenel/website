---
license: © 2026 Tom Avenel under 󰵫  BY-SA 4.0
title: TP Gestion des environnements et stratégies de déploiement avec GitLab CI/CD
type: cours
sidebar:
  order: 13
---

## Contexte professionnel

Dans une organisation moderne, le déploiement d'une application ne se limite pas à la mise en production. Les équipes exploitent généralement plusieurs environnements afin de sécuriser les mises en production et d'améliorer la qualité des livraisons :

* **Développement** : validation initiale des développements.
* **Staging (préproduction)** : environnement représentatif de la production utilisé pour les validations fonctionnelles et techniques.
* **Production** : environnement accessible aux utilisateurs finaux.
* **Review Apps** : environnements temporaires créés à la demande pour valider une fonctionnalité avant son intégration.

GitLab permet de gérer ces environnements directement depuis les pipelines CI/CD, en conservant un historique complet des déploiements, des versions déployées et des utilisateurs ayant effectué les opérations.

Dans cet exercice, vous allez mettre en œuvre plusieurs stratégies couramment utilisées dans les entreprises : déploiement automatique vers un environnement de validation, déploiement manuel vers la production, création d'environnements temporaires pour les Merge Requests et simulation de procédures de rollback.

## Objectifs pédagogiques

À l'issue de cet exercice, vous serez capable de :

* Déclarer des environnements GitLab.
* Déployer automatiquement vers un environnement de staging.
* Mettre en œuvre un déploiement manuel vers la production.
* Comprendre l'historisation des déploiements dans GitLab.
* Créer et gérer des Review Apps.
* Simuler une procédure de rollback.
* Ajouter des contrôles post-déploiement.
* Sécuriser les déploiements concurrents.

## Compétences visées

* GitLab CI/CD
* Gestion des environnements
* Déploiement continu
* Continuous Delivery
* Gestion des releases
* Validation post-déploiement
* Bonnes pratiques DevOps
* Gouvernance des mises en production

## Contexte de l'exercice

Votre entreprise développe une application web utilisée par plusieurs milliers d'utilisateurs.

L'équipe souhaite mettre en place une stratégie de déploiement plus mature :

1. Chaque fusion sur la branche principale doit être automatiquement déployée en préproduction.
2. Les mises en production doivent rester sous contrôle humain.
3. Les équipes métiers doivent pouvoir tester les nouvelles fonctionnalités avant leur fusion grâce à des environnements temporaires.
4. Les déploiements doivent être historisés afin de faciliter les audits et les investigations.
5. Une procédure de retour arrière doit être disponible en cas d'incident.

Votre mission consiste à configurer cette chaîne de déploiement dans GitLab CI/CD.

## Prérequis

Avant de commencer, assurez-vous de disposer :

* d'un projet GitLab fonctionnel ;
* d'un pipeline CI/CD opérationnel ;
* des stages `build`, `test` et `package` déjà configurés ;
* d'un GitLab Runner actif.

## Partie 1 – Déployer automatiquement vers l'environnement de staging

### Objectif

Créer un environnement de préproduction permettant de valider les versions avant leur mise en production.

Ajoutez le job suivant :

```yaml
stages: [build, test, package, deploy]

deploy-staging:
  stage: deploy
  image: alpine:3.20
  script:
    - echo "Deploy commit $CI_COMMIT_SHORT_SHA to staging"
    - echo "STAGING_READY=true" > staging.env
  artifacts:
    paths: [staging.env]
    expire_in: 1 day
  environment:
    name: staging
    url: https://staging.example.internal
  rules:
    - if: $CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH
```

### Actions à réaliser

1. Ajoutez le job au pipeline.
2. Effectuez un commit.
3. Poussez les modifications.
4. Vérifiez l'exécution du pipeline.
5. Consultez le menu **Opération > Environnements**.

### Résultat attendu

![GitLab.com — environments](@assets/gitlab/environments.png)

Un environnement nommé **staging** apparaît dans GitLab.

GitLab conserve désormais :

* le commit déployé ;
* la date du déploiement ;
* l'utilisateur ayant déclenché le pipeline ;
* l'URL associée à l'environnement.

## Partie 2 – Déployer vers la production avec validation humaine

### Objectif

Mettre en place un mécanisme de validation avant déploiement en production.

Ajoutez le job suivant :

```yaml
deploy-production:
  stage: deploy
  image: alpine:3.20
  needs: [deploy-staging]
  script:
    - echo "Deploy to PRODUCTION"
    - echo "Version $CI_COMMIT_SHORT_SHA"
    - echo "Deployé par $GITLAB_USER_LOGIN"
    - echo "Date $(date -u)"
  environment:
    name: production
    url: https://app.example.internal
  resource_group: production
  rules:
    - if: $CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH
      when: manual
```

### Analyse

Cette configuration reproduit une pratique très courante :

* déploiement automatique en préproduction ;
* validation humaine avant la production ;
* traçabilité complète des mises en production.

Le paramètre :

```yaml
when: manual
```

empêche le déploiement automatique.

Un opérateur doit explicitement déclencher le job.

### Étapes

1. Intégrer le changement de pipeline, vérifier que le pipeline est bloqué par le job `deploy-production` qui nécessite une intervention manuelle.
2. Exécuter manuellement le job (bouton lecture)
3. Vérifier que le pipeline est correctement terminé ("Passed").
4. Vérifier qu'un nouvel environnement a été créé pour la production.

## Partie 3 – Vérifier l'historique des déploiements

### Objectif

Exploiter les fonctionnalités de traçabilité offertes par GitLab en accédant à : `Opération > Environnements`. Observez les informations disponibles :

* environnement cible ;
* commit déployé ;
* utilisateur ;
* date ;
* statut ;
* URL associée.

Cette traçabilité est indispensable en contexte professionnel pour les audits, les investigations post-incident, les procédures qualité et les exigences réglementaires.

## Partie 4 – Mettre en place une Review App

### Objectif

Créer un environnement temporaire pour chaque Merge Request.

Ajoutez la configuration suivante pour lancer un déploiement pour chaque _merge-request_ :

```yaml
deploy-review:
  stage: deploy
  image: alpine:3.20
  script:
    - echo "Deploy review app for branch $CI_COMMIT_REF_NAME"
    - mkdir -p public
    - echo "<h1>Review $CI_COMMIT_REF_NAME</h1><p>SHA $CI_COMMIT_SHORT_SHA</p>" > public/index.html
  artifacts:
    paths: [public]
  environment:
    name: review/$CI_COMMIT_REF_SLUG
    url: https://$CI_ENVIRONMENT_SLUG.review.example.internal
    on_stop: stop-review
    auto_stop_in: 1 hour
  rules:
    - if: $CI_PIPELINE_SOURCE == "merge_request_event"
```

### Job d'arrêt

Ajouter également un job d'arrêt de la pipeline

```yaml
stop-review:
  stage: deploy
  image: alpine:3.20
  script:
    - echo "Stopping review app $CI_COMMIT_REF_NAME"
  environment:
    name: review/$CI_COMMIT_REF_SLUG
    action: stop
  rules:
    - if: $CI_PIPELINE_SOURCE == "merge_request_event"
      when: manual
  variables:
    GIT_STRATEGY: none
```

### Tests à réaliser

1. Créez une branche :

```bash
git switch -c feature/review-test
```

1. Modifiez un fichier.
2. Effectuez un commit.
3. Poussez la branche.
4. Créez une Merge Request.

### Résultat attendu

* Le pipeline MR déclenche `deploy-review` → Gitlab crée automatiquement l'environnement `review/feature-review-test`.
* L'environnement apparaît dans la liste des environnements actifs.
* L'environnement s'arrête automatiquement après 1 heure (ou manuellement avec `stop-review`).

### Pourquoi utiliser des Review Apps ?

Les Review Apps permettent :

* aux équipes métiers de valider une fonctionnalité avant fusion ;
* aux testeurs de disposer d'un environnement dédié ;
* aux développeurs de présenter leurs travaux ;
* de réduire les conflits liés aux environnements partagés.

Cette pratique est très répandue dans les organisations pratiquant une intégration continue efficace, elle demande néanmoins un peu de ressources matérielles.

## Partie 5 – Simuler une procédure de rollback

### Objectif

Comprendre les mécanismes de retour arrière disponibles dans GitLab.

### Enjeu professionnel

Aucune mise en production ne devrait être réalisée sans procédure de retour arrière documentée.

Un rollback permet :

* de réduire l'impact d'un incident ;
* de restaurer rapidement un service ;
* de limiter l'interruption de production.

### Étapes

Accédez à :

```text
Opération > Environnements > production
```

Puis :

* Cliquez sur **Restaurer l'environnement** (si le job précédent a produit des artifacts exploitables) ;
* Ou relancez un ancien job de déploiement via **Retry**.

## Partie 6 – Ajouter des smoke tests post-déploiement

### Objectif

Valider automatiquement qu'une application répond correctement après son déploiement.

### Pourquoi effectuer des smoke tests ?

Les smoke tests permettent de vérifier rapidement :

* que l'application répond ;
* que les principaux services sont opérationnels ;
* qu'aucune erreur critique n'est survenue pendant le déploiement.

Ils constituent souvent la première étape d'une stratégie de validation post-déploiement.

### Étapes

Ajoutez :

```yaml
smoke-test-production:
  stage: deploy
  image: curlimages/curl:8.8.0
  needs: [deploy-production]
  script:
    - |
      if curl --fail -s -o /dev/null -w "%{http_code}" "$CI_ENVIRONMENT_URL/health" | grep -q 200; then
        echo "✓ Smoke test OK"
      else
        echo "✗ Smoke test FAILED"
        exit 1
      fi
  environment:
    name: production
  rules:
    - if: $CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH
      when: manual
```

Lancez le job manuel de déploiement en production et les smoke tests. Vérifiez l'état du pipeline après exécution. Est-ce normal ?

:::correction

Ici, nous déployons sur un environnement de production factice. Il est donc normal que le test échoue à joindre la production.

:::

## Partie 7 - Pipeline complet

```yaml
stages: [build, test, package, deploy]

deploy-staging:
  stage: deploy
  image: alpine:3.20
  script:
    - echo "Deploy commit $CI_COMMIT_SHORT_SHA to staging"
    - echo "STAGING_READY=true" > staging.env
  artifacts:
    paths: [staging.env]
    expire_in: 1 day
  environment:
    name: staging
    url: https://staging.example.internal
  rules:
    - if: $CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH

deploy-production:
  stage: deploy
  image: alpine:3.20
  needs: [deploy-staging]
  script:
    - echo "Deploy to PRODUCTION"
    - echo "Version - $CI_COMMIT_SHORT_SHA"
    - echo "Deployé par - $GITLAB_USER_LOGIN"
    - echo "Date - $(date -u)"
  environment:
    name: production
    url: https://app.example.internal
  resource_group: production
  rules:
    - if: $CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH
      when: manual

smoke-test-production:
  stage: deploy
  image: curlimages/curl:8.8.0
  needs: [deploy-production]
  script:
    - |
      if curl --fail -s -o /dev/null -w "%{http_code}" "$CI_ENVIRONMENT_URL/health" | grep -q 200; then
        echo "✓ Smoke test OK"
      else
        echo "✗ Smoke test FAILED"
        exit 1
      fi
  environment:
    name: production
  rules:
    - if: $CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH
      when: manual

deploy-review:
  stage: deploy
  image: alpine:3.20
  script:
    - echo "Deploy review app for branch $CI_COMMIT_REF_NAME"
    - mkdir -p public
    - echo "<h1>Review $CI_COMMIT_REF_NAME</h1><p>SHA $CI_COMMIT_SHORT_SHA</p>" > public/index.html
  artifacts:
    paths: [public]
  environment:
    name: review/$CI_COMMIT_REF_SLUG
    url: https://$CI_ENVIRONMENT_SLUG.review.example.internal
    on_stop: stop-review
    auto_stop_in: 1 hour
  rules:
    - if: $CI_PIPELINE_SOURCE == "merge_request_event"

stop-review:
  stage: deploy
  image: alpine:3.20
  script:
    - echo "Stopping review app $CI_COMMIT_REF_NAME"
  environment:
    name: review/$CI_COMMIT_REF_SLUG
    action: stop
  rules:
    - if: $CI_PIPELINE_SOURCE == "merge_request_event"
      when: manual
  variables:
    GIT_STRATEGY: none
```

## Bonnes pratiques

* Attention, le nom `production` est traité spécialement par GitLab (affichage, protection implicite de certaines fonctionnalités).
* **Sécuriser la production** en utilisant :
  * des variables protégées ;
  * des approbations de déploiement ;
  * des environnements protégés ;
  * des comptes de service dédiés.
* **Éviter les déploiements concurrents** :
  * utiliser les `resource_group` pour empêcher plusieurs déploiements simultanés sur le même environnement ;
  * réduit fortement les risques d'incohérence.
* **Maîtriser le cycle de vie des Review Apps** : toujours définir `auto_stop_in` afin d'éviter la consommation excessive de ressources.

## Questions de validation

1. Que trace un `environment:` dans GitLab ?
2. Pourquoi limiter staging à la branche par défaut avec `rules:` ?
3. À quoi sert le champ `url:` dans un environnement ?
4. Quel est le rôle de `resource_group` ?
5. Pourquoi utiliser `auto_stop_in` pour les Review Apps ?
6. Quelle est la différence entre `when: manual` et `when: on_success` ?

:::correction

1. Un environnement GitLab conserve l'historique des déploiements effectués vers une cible donnée. Il permet de tracer :
   * le commit déployé ;
   * l'utilisateur ayant déclenché le déploiement ;
   * la date ;
   * le statut ;
   * l'URL associée à l'application.
2. Limiter le déploiement à la branche par défaut permet d'éviter que chaque branche de développement déclenche automatiquement un déploiement en préproduction. Cela garantit que seules les versions validées et fusionnées sont déployées sur l'environnement partagé.
3. Le champ `url` crée un lien direct vers l'application afin que Les équipes puissent accéder rapidement à la version déployée. Ce lien est accessible depuis :
   * la page des environnements ;
   * les déploiements ;
   * les Merge Requests.
4. Le paramètre `resource_group: production` empêche l'exécution simultanée de plusieurs jobs utilisant le même environnement. GitLab place les déploiements en file d'attente afin de garantir qu'un seul déploiement production soit exécuté à la fois. Cela réduit les risques d'écrasement ou d'incohérence.
5. Le paramètre `auto_stop_in: 1 hour` permet de supprimer automatiquement les environnements temporaires après une durée définie, évitant l'accumulation de ressources inutilisées.
6. `when: on_success` démarre automatiquement si les jobs précédents ont réussi. C'est le comportement par défaut de GitLab CI/CD. Au contraire, `when: manual` met le job en attente jusqu'à ce qu'un utilisateur clique sur le bouton d'exécution. Ce mode est généralement utilisé pour les mises en production, les rollbacks et les opérations sensibles demandant une validation humaine.

:::
