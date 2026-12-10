---
license: © 2026 Tom Avenel under 󰵫  BY-SA 4.0
title: TP Premier pipeline GitLab CI/CD
type: cours
sidebar:
  order: 6
---

## Présentation

Dans cet exercice, vous allez mettre en œuvre votre premier pipeline GitLab CI/CD. Vous découvrirez comment GitLab détecte automatiquement un fichier de configuration CI/CD, exécute des jobs sur un runner et fournit des journaux d'exécution permettant d'identifier rapidement les erreurs.

L'objectif est de comprendre le cycle complet : **Modification du code → Commit → Pipeline → Analyse des logs → Correction → Nouveau pipeline**

### Contexte

Vous venez d'intégrer une équipe qui souhaite mettre en place l'intégration continue sur ses projets GitLab.

Votre première mission consiste à créer un pipeline simple permettant :

* de vérifier la présence de fichiers du projet ;
* d'afficher des informations sur l'exécution ;
* de générer un artifact ;
* de conditionner l'exécution de certains jobs selon le contexte.

### Objectifs pédagogiques

À l'issue de cet exercice, vous serez capable de :

* Créer un pipeline GitLab CI/CD minimal.
* Déclencher automatiquement un pipeline après un push.
* Lire et interpréter les logs d'un job.
* Identifier un échec d'exécution et le corriger.
* Utiliser des artifacts pour partager des fichiers entre jobs.
* Contrôler l'exécution d'un job grâce aux règles (`rules`).

## Partie 1 — Création du premier pipeline

### Objectif

Créer un pipeline minimal et vérifier son exécution.

### Étape 1 — Créer le fichier `.gitlab-ci.yml`

À la racine du projet, créez le fichier suivant :

```yaml
stages: [test]

hello-ci:
  stage: test
  image: alpine:3.20
  script:
    - echo "Pipeline exécuté par $GITLAB_USER_LOGIN"
    - echo "Commit $CI_COMMIT_SHORT_SHA sur $CI_COMMIT_REF_NAME"
    - test -f README.md && echo "✓ README.md trouvé"
```

#### Questions

1. Combien de stages sont définis ?
2. Quel est le nom du job créé ?
3. Quelle image Docker est utilisée ?
4. Quelles variables GitLab sont affichées ?

:::correction

1. 1 stage : `test`.
2. Nom du job : `hello-ci`.
3. Image docker : `alpine:3.20`.
4. Variables Gitlab :
   * `$GITLAB_USER_LOGIN`
   * `$CI_COMMIT_SHORT_SHA`
   * `$CI_COMMIT_REF_NAME`

:::

### Étape 2 — Déclencher le pipeline

Intégrez le pipeline dans votre dépôt distant :

```bash
git add .gitlab-ci.yml
git commit -m "ci: add first pipeline"
git push
```

![Liste des pipelines](@assets/gitlab/pipeline-list.png)

#### Questions

1. Un pipeline est-il automatiquement créé après le push ?
2. Quel est son statut ?
3. Combien de jobs contient-il ?

:::correction

1. Un pipeline est-il automatiquement créé après le push ? Oui, le fichier `.gitlab-ci.yml` est une convention et est automatiquement chargé par Gitlab pipelines.
2. Quel est son statut ? Réussi (*Passed* / vert) si aucune erreur n'est présente : vérifier l'exactitude du fichier sinon.
3. Combien de jobs contient-il ? 1 seul job (`hello-ci`).

:::

### Étape 3 — Observer le pipeline

Dans GitLab :

1. Ouvrez **Compilation > Pipelines**.
2. Sélectionnez le pipeline créé.
3. Ouvrez le job `hello-ci`.

![Log de job](@assets/gitlab/job-log.png)

Analysez les informations affichées :

| Élément             | Valeur observée |
| ------------------- | --------------- |
| Utilisateur GitLab  |                 |
| Branche             |                 |
| SHA court du commit |                 |
| Runner utilisé      |                 |

#### Questions

1. Où apparaît le nom du runner ?
2. Que se passe-t-il si une commande du script échoue ?
3. Quelle différence faites-vous entre le statut du job et celui du pipeline ?

:::correction

1. Le nom du runner apparaît dans les logs du job, généralement dans les premières lignes ("Running on runner-...").
2. Si une commande du script échoue, le job s'arrête immédiatement et est marqué en échec.
3. Le statut du job concerne une tâche individuelle, tandis que le statut du pipeline reflète l'état global de tous les jobs.

:::

## Partie 2 — Analyse d'un échec de pipeline

### Objectif

Comprendre comment diagnostiquer un pipeline en erreur.

### Étape 4 — Introduire volontairement une erreur

Modifiez le job :

```yaml
script:
  - echo "Pipeline exécuté par $GITLAB_USER_LOGIN"
  - echo "Commit $CI_COMMIT_SHORT_SHA"
  - test -f fichier-qui-nexiste-pas.txt
```

Commitez et poussez les modifications.

#### Questions

1. Quel est le statut du job ?
2. Quel est le statut du pipeline ?
3. Quelle commande provoque l'échec ?
4. Quel code de sortie est affiché dans les logs ?

:::correction

1. Statut attendu du Job : *Failed* (échec).
2. Idem : statut attendu du Pipeline : *Failed* (échec).
3. La commande : `test -f fichier-qui-nexiste-pas.txt` provoque l'échec.
4. Le code de sortie est le code d'erreur de la commande ayant provoqué l'échec (`0` si succès, sinon un autre code, généralement `1`).

:::

### Étape 5 — Corriger le problème

Corrigez l'erreur :

* soit en supprimant le test ;
* soit en créant le fichier attendu.

Commitez puis poussez les modifications.

#### Questions

1. Le pipeline repasse-t-il au vert ?
2. Quelle est la meilleure source d'information pour comprendre un échec CI/CD ?
3. Pourquoi est-il préférable de corriger rapidement un pipeline cassé ?

:::correction

1. Le pipeline repasse-t-il au vert ? Oui, après correction (sinon, vérifier le fichier de pipeline et sa bonne intégration dans le dépôt).
2. Les logs du job sont la meilleure source d'information pour comprendre un échec CI/CD.
3. Il est préférable de corriger rapidement un pipeline cassé pour éviter de bloquer les développements, conserver la confiance dans l'intégration continue et détecter rapidement les régressions.

:::

## Partie 3 — Utilisation des artifacts

### Objectif

Partager un fichier produit par un job avec un autre job.

### Étape 6 — Ajouter un second job

Remplacez votre pipeline par :

```yaml
stages: [test, report]

hello-ci:
  stage: test
  image: alpine:3.20
  script:
    - echo "Pipeline de $GITLAB_USER_LOGIN"
    - date -u > date.txt
  artifacts:
    paths: [date.txt]
    expire_in: 1 hour

show-artifact:
  stage: report
  image: alpine:3.20
  needs: [hello-ci]
  script:
    - echo "Artifact reçu :"
    - cat date.txt
```

Commitez puis poussez.

#### Observations à réaliser

Vérifiez que :

* deux stages apparaissent dans la vue pipeline ;
* le stage `report` s'exécute après le stage `test` ;
* le fichier `date.txt` est disponible comme artifact (onglet **Artifacts** à droite dans les détails du job `hello-ci`).
* le contenu du fichier est affiché dans les logs du second job.

![GitLab.com — Artifacts du job](@assets/gitlab/job-artifacts.png)

![GitLab.com — List des artifacts](@assets/gitlab/artifacts.png)

#### Questions

1. Quel job crée l'artifact ?
2. Quel job le consomme ?
3. Où peut-on télécharger l'artifact ?
4. Quelle est la durée de conservation configurée ?
5. Que se passerait-il si l'artifact expirait avant l'exécution du second job ?

:::correction

1. Le job `hello-ci` crée l'artifact.
2. Le job `show-artifact` consomme l'artifact.
3. On peut télécharger l'artifact dans les détails du job `hello-ci`, onglet **Artifacts**.
4. La durée de conservation configurée pour cet artifact est de 1 heure (`expire_in: 1 hour`).
5. Si l'artifact expirait avant l'exécution du second job, le fichier ne serait plus disponible et le job consommateur échouerait.

:::

## Partie 4 — Contrôle d'exécution avec Rules

### Objectif

Conditionner l'exécution d'un job selon le contexte d'exécution du pipeline.

### Étape 7 — Ajouter des règles

Utilisez la configuration suivante :

```yaml
hello-ci:
  stage: test
  image: alpine:3.20
  script:
    - echo "Job exécuté"
  rules:
    - if: $CI_COMMIT_BRANCH == "main"
    - if: $CI_PIPELINE_SOURCE == "merge_request_event"
    - when: manual
```

### Cas de test n°1 — Push sur `main`

Effectuez un push sur la branche principale.

#### À observer

1. Le job démarre-t-il automatiquement ?
2. Quel statut obtient-il ?

:::correction

1. Le job démarre automatiquement : **oui**.
2. Statut obtenu : **succès** si aucune erreur n'est présente.

:::

### Cas de test n°2 — Branche de fonctionnalité

Créez une branche :

```bash
git checkout -b feature/test
```

Effectuez un commit puis un push.

#### À observer

1. Le job s'exécute-t-il automatiquement ?
2. Un bouton **Play** apparaît-il ?

:::correction

1. Le job s'exécute automatiquement : **non**.
2. Un bouton **Play** apparaît : **oui**.

:::

### Cas de test n°3 — Merge Request

Créez une Merge Request depuis la branche `feature/test`.

#### À observer

1. Le job s'exécute-t-il automatiquement ?
2. Quelle règle a été appliquée ?

:::correction

1. Le job s'exécute automatiquement : **oui**.
2. Règle appliquée : `if: $CI_PIPELINE_SOURCE == "merge_request_event"`

:::

### Questions

1. Quel est le rôle du mot-clé `rules` ?
2. Quelle différence existe entre un job automatique et un job manuel ?
3. Pourquoi utiliser des règles dans un pipeline réel ?

:::correction

1. Le rôle du mot-clé `rules` est de définir les conditions d'exécution d'un job.
2. Un job automatique démarre seul lorsque les conditions sont remplies ; un job manuel nécessite une action utilisateur (bouton *Play*).
3. Utiliser des règles dans un pipeline réel permet d'éviter les exécutions inutiles, d'adapter les traitements selon les branches, les tags ou les Merge Requests, d'optimiser les ressources CI/CD et d'engager la responsabilité de l'exécutant (mise en production, …).

:::

## Quiz de validation

1. Quel fichier décrit le pipeline GitLab CI/CD ?
2. Quel est le rôle de l'instruction `image:` ?
3. Où consulter la cause précise d'un échec ?
4. Quelle différence existe entre un artifact et une sortie `echo` ?
5. Quel est le rôle de `needs:` ?
6. Pourquoi utiliser des stages distincts ?
7. Dans quel cas un job peut-il devenir manuel ?

:::correction

1. Le fichier `.gitlab-ci.yml` décrit le pipeline GitLab CI/CD.
2. L'instruction `image:` sert à définir l'image Docker utilisée pour exécuter le job.
3. La cause précise d'un échec se trouve généralement dans les logs du job concerné.
4. Un artifact est un fichier conservé et partageable entre jobs ; un `echo` est simplement affiché dans les logs.
5. `needs:` crée une dépendance explicite entre jobs, permettant le transfert des artifacts nécessaires et de contourner l'ordre strict des stages.
6. Utiliser des stages distincts permet d'organiser le pipeline en étapes logiques (test, build, déploiement, etc.) et de contrôler l'ordre d'exécution.
7. Un job peut devenir manuel lorsqu'une règle utilise `when: manual` ou lorsqu'un job est explicitement configuré comme manuel.

:::

## Points d'attention

* Le fichier `.gitlab-ci.yml` doit être placé à la racine du dépôt.
* Vérifiez systématiquement la validité du fichier YAML avant de pousser vos modifications (`CI Lint` ou `glab ci lint`).
  * Une erreur de syntaxe YAML empêche la création du pipeline.
* Les logs constituent la source principale d'investigation lors d'un échec.
* Le job par défaut a un timeout de 60 minutes sur GitLab.com.
* Les artifacts ont une durée de conservation configurable.
  * Les artifacts expirent après 30 jours par défaut (configurable avec `expire_in`).
* Les pipelines consomment des ressources runner ; évitez les exécutions inutiles.
  * Sur GitLab.com Free, les pipelines sont limités à 400 minutes/mois de compute CI/CD.
