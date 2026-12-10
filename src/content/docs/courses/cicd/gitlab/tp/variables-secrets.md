---
license: © 2026 Tom Avenel under 󰵫  BY-SA 4.0
title: TP Gestion des variables et des secrets dans GitLab CI/CD
type: cours
sidebar:
  order: 14
---

## Contexte professionnel

Les pipelines CI/CD manipulent quotidiennement des informations de configuration indispensables au fonctionnement des applications :

* URL de bases de données ;
* clés d'API ;
* jetons d'authentification ;
* paramètres d'environnement ;
* identifiants de services externes ;
* certificats et secrets de déploiement.

Dans un contexte professionnel, il est impératif de séparer ces informations du code source afin de :

* protéger les données sensibles ;
* faciliter les changements de configuration ;
* adapter les paramètres selon les environnements ;
* respecter les exigences de sécurité et de conformité.

GitLab CI/CD propose un système complet de gestion des variables permettant de stocker, protéger et injecter dynamiquement des informations dans les pipelines.

Dans cet exercice, vous allez apprendre à utiliser les variables GitLab, à protéger des secrets et à mettre en œuvre des configurations spécifiques à chaque environnement.

## Objectifs pédagogiques

À l'issue de cet exercice, vous serez capable de :

* Définir des variables dans un pipeline GitLab.
* Utiliser les variables prédéfinies fournies par GitLab.
* Créer des variables dans l'interface GitLab.
* Protéger des informations sensibles grâce au masquage.
* Comprendre les mécanismes d'héritage et de priorité des variables.
* Configurer des variables spécifiques à un environnement.
* Appliquer les bonnes pratiques de gestion des secrets.

## Compétences visées

* GitLab CI/CD
* Gestion des secrets
* Sécurité des pipelines
* Configuration applicative
* DevSecOps
* Gouvernance des déploiements

## Contexte de l'exercice

Votre entreprise développe une application déployée sur plusieurs environnements :

* développement ;
* préproduction (staging) ;
* production.

L'application doit pouvoir accéder à différentes ressources selon l'environnement cible :

* bases de données distinctes ;
* services externes ;
* APIs partenaires.

Pour éviter de stocker ces informations directement dans le dépôt Git, l'équipe DevOps a décidé d'utiliser les variables GitLab CI/CD.

Votre mission consiste à mettre en place cette stratégie de gestion des configurations et des secrets.

## Prérequis

Avant de commencer, assurez-vous de disposer :

* d'un projet GitLab ;
* d'un pipeline fonctionnel ;
* des droits permettant de modifier les variables du projet ;
* d'un GitLab Runner opérationnel.

## Partie 1 – Définir des variables dans le pipeline

### Objectif

Découvrir les variables définies directement dans le fichier `.gitlab-ci.yml`.

Créez la configuration suivante :

```yaml
variables:
  APP_NAME: "ma-super-app"
  APP_ENV: "staging"

stages:
  - build

build:
  stage: build
  image: alpine:3.20
  script:
    - echo "Application $APP_NAME"
    - echo "Environnement $APP_ENV"
    - echo "Job ID $CI_JOB_ID"
    - echo "Commit $CI_COMMIT_SHORT_SHA"
```

### Analyse

Deux types de variables sont utilisés :

* Des **variables personnalisées** : `APP_NAME`, `APP_ENV`. Elles sont définies par l'équipe projet.
* Des **variables prédéfinies par GitLab** : `CI_JOB_ID`, `CI_COMMIT_SHORT_SHA`. Elles sont automatiquement injectées par GitLab.

### Actions à réaliser

1. Ajoutez le fichier au dépôt.
2. Lancez un pipeline.
3. Consultez les logs.
4. Vérifiez les valeurs affichées.

### Résultat attendu

Le pipeline affiche :

* le nom de l'application ;
* l'environnement cible ;
* l'identifiant du job ;
* le SHA court du commit.

## Partie 2 – Créer une variable sensible

### Objectif

Stocker une information confidentielle sans l'intégrer au dépôt Git.

### Création du secret

1. Accédez à : `Paramètres > CI/CD > Variables`
2. Ajoutez une **variable de projet** ayant pour clé `API_TOKEN` avec une valeur fictive (`my-secret-token-123`).
3. Cochez **Masquée** et décochez **Protéger la variable**.

### Utilisation dans le pipeline

Ajoutez le job suivant :

```yaml
job-secret:
  stage: build
  image: alpine:3.20
  script:
    - echo "Token $API_TOKEN"
    - echo "Longueur $(echo $API_TOKEN | wc -c)"
```

### Observation

Dans les logs, la valeur réelle ne doit pas apparaître.

GitLab remplace automatiquement le contenu par `[MASKED]`

### Pourquoi masquer un secret ?

Le masquage protège :

* les tokens d'API ;
* les mots de passe ;
* les clés privées ;
* les certificats ;
* les identifiants d'accès.

Cette pratique est indispensable dans toute démarche DevSecOps.

### Limitation importante

:::caution

Le masquage GitLab ne fonctionne que si la valeur respecte certaines contraintes :

* longueur minimale (8 charactères);
* format compatible ;
* absence de certains caractères spéciaux : guillemets, ....

En cas de non-respect, GitLab **refuse l'option _Masked_**.

:::

## Partie 3 – Variables spécifiques aux environnements

### Objectif

Utiliser une même variable avec des valeurs différentes selon l'environnement cible.

### Création des variables

Dans l'interface GitLab, ajoutez deux variables avec le même nom mais des environnements différents, par exemple :

* `DB_URL` = `staging-db.local` (environment: staging)
* `DB_URL` = `prod-db.local` (environment: production)

Ne pas mettre les variables en masqué pour pouvoir lire leur valeur dans les logs.

### Configuration du pipeline

Nous allons maintenant utiliser cette variable dans le pipeline et afficher sa valeur dans chaque environnement :

```yaml
deploy-staging:
  stage: build
  image: alpine:3.20
  environment: staging
  script:
    - echo "DB $DB_URL"

deploy-production:
  stage: build
  image: alpine:3.20
  environment: production
  script:
    - echo "DB $DB_URL"
  only:
    - main
```

### Avantages

Cette approche permet :

* d'éviter la duplication des pipelines ;
* de limiter les erreurs de configuration ;
* de sécuriser les déploiements ;
* de centraliser les paramètres d'environnement.

## Bonnes pratiques professionnelles

* **Ne jamais stocker de secrets dans Git**. Les secrets doivent être stockés :
  * dans GitLab Variables ;
  * dans un coffre-fort de secrets ;
  * dans une solution dédiée (Vault, AWS Secrets Manager, Azure Key Vault).
* **Utiliser les variables protégées** pour les environnements sensibles : production, préproduction critique, ... Activez l'option :
`Protected` afin de limiter leur exposition aux branches protégées.
* **Séparer configuration et code**. Le pipeline doit être identique entre les environnements : seules les variables doivent changer.
* **Limiter les permissions** en appliquant le principe du moindre privilège :
  * accès minimal ;
  * secrets dédiés par environnement ;
  * rotation régulière des jetons.

## Questions de validation

1. Comment masquer une variable sensible dans les logs ?
2. Quelle est la priorité entre variable YAML, variable UI et variable prédéfinie ?
3. Quand utiliser `environment:` sur un job ?

:::correction

1. Pour masquer une variable sensible, il faut cocher **Masked** dans l'interface UI et respecter les contraintes de format pour que GitLab accepte le masquage.
2. De manière générale, GitLab applique une hiérarchie de priorité.
Du niveau le plus élevé au plus faible :

| Priorité | Type                                                                    |
| -------- | ----------------------------------------------------------------------- |
| 1        | Variables définies dans l'interface GitLab (Project, Group ou Instance) |
| 2        | Variables de type File                                                  |
| 3        | Variables définies dans `.gitlab-ci.yml`                                |
| 4        | Variables prédéfinies GitLab (`CI_*`)                                   |

Ainsi, une variable définie dans l'interface GitLab peut écraser une variable du même nom présente dans le pipeline.
3. Le mot clé `environment:` associe un job à un environnement (staging, production). Cela permet :

* d'historiser les déploiements ;
* d'afficher l'environnement dans GitLab ;
* d'utiliser des variables spécifiques à un environnement ;
* de faciliter les opérations de rollback ;
* de suivre les versions déployées.

Les cas d'usage les plus courants sont :

* staging ;
* préproduction ;
* production ;
* review apps temporaires.

Dans un contexte professionnel, il est recommandé d'associer tous les jobs de déploiement à un environnement GitLab afin d'améliorer la traçabilité et la gouvernance des mises en production.

:::
