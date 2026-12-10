---
license: © 2026 Tom Avenel under 󰵫  BY-SA 4.0
title: TP – Fiabilité et Résilience des Pipelines GitLab CI/CD
type: cours
sidebar:
  order: 19
---

## Contexte professionnel

Dans un environnement de production, un pipeline CI/CD doit être capable de résister aux aléas techniques :

* indisponibilité temporaire d'un runner ;
* problème réseau ponctuel ;
* registre Docker momentanément inaccessible ;
* timeout d'une API externe ;
* échec d'un déploiement ;
* anomalie détectée après mise en production.

Une chaîne CI/CD robuste ne doit pas échouer au premier incident transitoire.

Les équipes DevOps mettent en œuvre plusieurs mécanismes pour améliorer la résilience des pipelines :

* relance automatique des jobs (`retry`) ;
* limitation du temps d'exécution (`timeout`) ;
* gestion des erreurs non bloquantes (`allow_failure`) ;
* exécution conditionnelle de tâches correctives (`when: on_failure`) ;
* automatisation des rollbacks ;
* collecte systématique des rapports d'exécution.

Cet exercice a pour objectif de découvrir ces mécanismes et de comprendre leur rôle dans une démarche d'exploitation fiable.

## Objectifs pédagogiques

À l'issue de cet exercice, vous serez capable de :

* Configurer des mécanismes de relance automatique.
* Limiter la durée d'exécution d'un job.
* Tolérer certains échecs sans interrompre un pipeline.
* Déclencher des actions correctives automatiques.
* Concevoir une stratégie de rollback.
* Améliorer la résilience globale d'une chaîne CI/CD.

## Compétences visées

* GitLab CI/CD avancé
* DevOps et exploitation
* Gestion des incidents
* Résilience des systèmes
* Fiabilité opérationnelle

## Partie 1 – Relance automatique et gestion des timeouts

### Objectif

Automatiser la gestion des erreurs temporaires et éviter les blocages prolongés.

### Configuration

Ajoutez le job suivant :

```yaml
stages:
  - build

risky-job:
  stage: build
  image: alpine:3.20

  script:
    - echo "Tentative $CI_JOB_ID"
    - exit 1

  retry:
    max: 2
    when:
      - script_failure
      - runner_system_failure

  timeout: 5 minutes
```

### Analyse

Le job est volontairement configuré pour échouer :

```bash
exit 1
```

GitLab va automatiquement relancer le job avec 2 retry, soit un total maximal de **3 exécutions**.

Analyser l'exécution du pipeline et vérifier que les 3 jobs ont bien été lancés (même si l'erreur est ici irrécupérable).

### Types d'échecs pris en compte

```yaml
when:
  - script_failure
  - runner_system_failure
```

* **script_failure** : échec du script exécuté. La commande retourne un code différent de zéro.
* **runner_system_failure** : erreur liée à l'infrastructure GitLab Runner (perte réseau, problème Docker, indisponibilité du runner)

```yaml
timeout: 5 minutes
```

GitLab arrête automatiquement le job après 5 minutes même si le script est toujours en cours d'exécution.

### Cas d'usage réel

:::tip

Cette configuration est souvent utilisée pour :

* les téléchargements de dépendances ;
* les scans de sécurité ;
* les tests d'intégration ;
* les opérations dépendant d'API externes.

:::

## Partie 2 – Tolérer certains échecs avec `allow_failure`

### Objectif

Permettre au pipeline de poursuivre son exécution malgré l'échec de certaines vérifications.

### Configuration

```yaml
stages:
  - test
  - report

test-scan:
  stage: test
  image: alpine:3.20

  script:
    - echo "Scan de sécurité"
    - exit 1

  allow_failure: true

notify:
  stage: report
  image: alpine:3.20

  script:
    - echo "Notification envoyée"

  needs:
    - test-scan
```

### Analyse

* Le scan échoue : `exit 1` mais grâce à `allow_failure: true` le pipeline continue.
* Le pipeline passe alors en état "Avertissement" dans l'interface GitLab.

### Pourquoi faire cela ?

Certaines vérifications ne doivent (généralement) pas empêcher la livraison :

* audit qualité ;
* analyse SonarQube ;
* scan de dépendances ;
* génération de métriques.

## Partie 3 – Déclencher un rollback automatique

### Objectif

Automatiser la remédiation après un déploiement défectueux.

### Configuration

Gitlab ne fournit pas de rollback automatique au sein d'un pipeline (il est cependant possible de faire un rollback d'un environnement déployé). Il est souvent recommandé d'ajouter un job de rollback dans le pipeline si un souci est trouvé au moment du déploiement :

```yaml
deploy:
  stage: test
  image: alpine:3.20

  script:
    - echo "Déploiement"


health-check:
  stage: test
  image: alpine:3.20

  script:
    - echo "Vérification post-déploiement"
    - exit 1

  needs:
    - deploy

  allow_failure: false


rollback:
  stage: test
  image: alpine:3.20

  script:
    - echo "Rollback"

  needs:
    - health-check

  when: on_failure
```

## Bonnes pratiques professionnelles

* **Utiliser `retry` avec modération**. Les relances automatiques doivent traiter les erreurs temporaires et ne pas masquer des défauts applicatifs.
* **Définir des timeouts réalistes** : des timeouts trop longs ralentissent l'ensemble de la plateforme CI/CD, mais des timeouts trop courts provoquent des échecs aléatoires du pipeline sans lien avec les changements testés.
* **Prévoir des rollbacks documentés** : chaque déploiement critique doit disposer d'une procédure **testée** de retour arrière et d'une documentation associée.
* **Conserver les rapports d'échec** avec `when: always` pour les rapports JUnit, les logs, les rapports de sécurité et les métriques d'analyse.

:::tip

Ajoutez `after_script` pour capturer l'état après l'échec d'un job (par exemple lister les fichiers présents et leur contenu).

:::

## Questions de validation

1. Quelle est la différence entre `retry: max: 2` et `retry: 2` ?
2. Que fait `when: on_failure` sur un job ?
3. Peut-on combiner `allow_failure: true` et `retry:` ?

:::correction

1. Aucune différence : `retry: 2` est un raccourci pour `retry: max: 2`. Les deux permettent 3 exécutions max.
2. Le job ne s'exécute que si le job précédent (via `needs:`) a échoué. Utile pour les rollbacks automatiques.
3. Oui. Le job sera réessayé jusqu'à `max` fois, mais son échec final ne bloquera pas le pipeline grâce à `allow_failure: true`.

:::
