---
license: © 2026 Tom Avenel under 󰵫  BY-SA 4.0
title: TP Images Docker et exécution des jobs sur les GitLab Runners
type: cours
sidebar:
  order: 11
---

## Contexte professionnel

L'un des principaux avantages de GitLab CI/CD est la possibilité d'exécuter chaque job dans un environnement parfaitement maîtrisé grâce aux conteneurs Docker.

Dans les organisations modernes, il est fréquent qu'un même pipeline utilise plusieurs technologies :

* applications Python ;
* services Java ;
* outils Go ;
* scripts Shell ;
* applications Node.js ;
* outils de sécurité ;
* outils d'infrastructure (Terraform, Ansible, Kubernetes, etc.).

Plutôt que d'installer l'ensemble de ces outils sur les serveurs CI/CD, GitLab utilise des **images Docker** qui fournissent dynamiquement l'environnement nécessaire à chaque job.

Cette approche garantit :

* la reproductibilité des pipelines ;
* l'isolation des exécutions ;
* la réduction des conflits de dépendances ;
* la portabilité entre environnements.

Dans cet exercice, vous allez découvrir comment GitLab utilise les images Docker et comment les runners exécutent concrètement les jobs.

## Objectifs pédagogiques

À l'issue de cet exercice, vous serez capable de :

* Comprendre le rôle des images Docker dans GitLab CI/CD.
* Choisir une image adaptée à un besoin technique.
* Utiliser différentes images dans un même pipeline.
* Comprendre le fonctionnement des GitLab Runners.
* Identifier les runners utilisés par un projet.
* Comprendre le rôle des tags de runners.
* Appliquer les bonnes pratiques de sélection d'images.

## Compétences visées

* GitLab CI/CD
* Docker
* GitLab Runner
* Conteneurisation
* Automatisation des pipelines
* Industrialisation des développements

## Contexte de l'exercice

Votre entreprise développe plusieurs applications :

* une API Python ;
* un microservice Go ;
* une application web JavaScript.

L'équipe DevOps souhaite standardiser les pipelines CI/CD afin que chaque composant soit construit et testé dans son environnement natif.

Votre mission consiste à expérimenter différentes images Docker et à analyser le rôle des runners dans l'exécution des pipelines.

## Prérequis

Avant de commencer :

* disposer d'un projet GitLab ;
* avoir accès à un GitLab Runner ;
* disposer d'un pipeline fonctionnel.
* Bonus : avoir Docker installé localement (pour les expérimentations complémentaires) ;

## Partie 1 – Utiliser une image Python

### Objectif

Exécuter un job dans un environnement Python dédié.

### Étapes

1. Modifiez votre fichier `.gitlab-ci.yml`
2. Effectuez un commit.
3. Poussez le code.
4. Consultez les logs du pipeline.

```yaml
stages:
  - test

python-check:
  stage: test
  image: python:3.12-slim
  script:
    - python --version
    - pip --version
    - python -c "print('✓ Python OK')"
```

### Analyse

Le paramètre :

```yaml
image: python:3.12-slim
```

indique à GitLab :

1. de télécharger l'image Docker si nécessaire ;
2. de démarrer un conteneur ;
3. d'exécuter le script dans ce conteneur.

### Résultat attendu

Les logs doivent montrer :

```text
Pulling docker image python:3.12-slim
```

Puis :

```text
Python 3.12.x
pip x.x.x
✓ Python OK
```

### Enjeu professionnel

Cette approche garantit que tous les développeurs et tous les pipelines utilisent exactement la même version de Python.

Cela élimine le célèbre problème :

> Ça fonctionne sur ma machine.

## Partie 2 – Utiliser plusieurs images dans un même pipeline

### Objectif

Exécuter différents jobs dans des environnements techniques distincts.

### Étapes

Ajoutez un second job :

```yaml
stages:
  - test

python-check:
  stage: test
  image: python:3.12-slim
  script:
    - python --version
    - python -c "print('✓ Python OK')"

golang-check:
  stage: test
  image: golang:1.23-alpine
  script:
    - go version
    - echo "✓ Go OK"
```

### Analyse

Chaque job dispose désormais de son propre environnement :

| Job          | Image              |
| ------------ | ------------------ |
| python-check | python:3.12-slim   |
| golang-check | golang:1.23-alpine |

Les deux jobs peuvent s'exécuter :

* indépendamment ;
* en parallèle ;
* sans conflit de dépendances.

### Observation attendue

Dans les logs, GitLab télécharge successivement :

```text
python:3.12-slim
```

et

```text
golang:1.23-alpine
```

:::tip

Cette pratique est très fréquente dans les architectures microservices où plusieurs langages cohabitent, par exemple :

* Python pour les APIs ;
* Go pour les composants haute performance ;
* Node.js pour le frontend ;
* Terraform pour l'infrastructure.

:::

## Partie 3 – Comprendre les GitLab Runners

### Objectif

Identifier les agents qui exécutent les jobs.

### Observation

Accédez à : `Paramètres > CI/CD > Runners`

Repérez les runners disponibles, leur statut, leurs tags et leur type.

### Types de runners

| Type de runner | Portée | Principaux avantages | Principaux inconvénients |
    |----------------|--------|----------------------|--------------------------|
    | Shared Runner | Instance GitLab entière | Configuration simplifiée, maintenance centralisée, option rapide pour les petits projets | Ressources partagées, performances imprévisibles, moins de contrôle, modèle freemium sur GitLab.com |
    | Group Runner | Tous les projets d'un groupe | Mutualisation des ressources à l'échelle d'une équipe, gestion simplifiée pour une organisation | Pas d'isolation par projet, peut provoquer de la latence si sur-utilisé |
    | Project Runner | Un seul projet | Isolation forte, performances prévisibles, contrôle accru, adapté aux contextes sensibles ou aux besoins matériels spécifiques | Configuration manuelle par projet, maintenance à la charge de l'équipe, scaling plus complexe |

### Tags courants

Sur GitLab.com, vous pouvez observer des tags tels que :

* `saas-linux-small`
* `saas-windows-medium-amd64`
* `gitlab-org-docker`
* …

Ces tags décrivent les capacités du runner.

## Partie 4 – Définir une image par défaut

### Objectif

Comprendre la différence entre une image globale et une image spécifique à un job.

### Analyse

Voici une configuration de pipeline :

```yaml
image: alpine:3.20

stages:
  - test

python-check:
  image: python:3.12-slim
  stage: test
  script:
    - python --version

golang-check:
  image: golang:1.23-alpine
  stage: test
  script:
    - go version
```

L'image `alpine:3.20` est utilisée comme valeur par défaut :

```yaml
image: alpine:3.20
```

Cette valeur est remplacée par `python:3.12-slim` et `golang:1.23-alpine` mais uniquement pour le job concerné :

```yaml
python-check:
  image: python:3.12-slim
```

### Bonnes pratiques

Pour simplifier la maintenance du pipeline, on recommande de :

* définir une image globale légère ;
* définir des images spécifiques uniquement lorsque nécessaire.

## Comparaison des principales variantes d'images

 | Variante | Image exemple | Caractéristiques | Limites |
    |----------|--------------|------------------|---------|
    | **Alpine** | `python:3.12-alpine` | Extrêmement légère, démarrage rapide, faible consommation de bande passante | Compatibilité parfois réduite, bibliothèques système différentes de Debian |
    | **Slim** | `python:3.12-slim` | Basée sur Debian minimale, excellent compromis taille/fonctionnalités, très utilisée en production | Moins complète qu'une vraie image Debian |
    | **Bookworm** | `python:3.12-bookworm` | Environnement Debian complet, compatibilité maximale | Image plus volumineuse (à privilégier quand des dépendances système complexes sont nécessaires) |

## Bonnes pratiques professionnelles

* **Utiliser des versions explicites** afin de garantir la reproductibilité des pipelines :
  * Préférer `python:3.12-slim`
  * Éviter `python:latest`
* **Limiter la taille des images**. Une image plus légère permet des pipelines plus rapides, moins de consommation réseau et un stockage réduit.
* **Séparer les responsabilités** : chaque job doit disposer uniquement des outils dont il a besoin.
  * Éviter les images contenant plusieurs langages, de nombreux outils inutilisés ou des dépendances non maîtrisées.

## Questions de validation

1. Quelle est la différence entre `image:` au niveau du job vs au niveau du pipeline (top-level) ?
2. Quand utiliser une image `-alpine` vs `-slim` vs `-bookworm` ?
3. À quoi servent les tags de runner (`tags:`) dans un job ?

:::correction

1. `image:` au niveau top-level est l'image par défaut pour tous les jobs. Si un job définit sa propre `image:`, elle surcharge la valeur par défaut pour ce job uniquement.
2. `-alpine` = plus petite (\~5 MB), convient aux scripts shell/binaires statiques. `-slim` = Debian minimale (\~50 MB), bon compromis. `-bookworm` = Debian complète (\~200 MB), pour packages système complexes.
3. Les tags de runner (`tags:`) contraignent un job à s'exécuter uniquement sur un runner possédant ces tags. Utile pour diriger des jobs vers des runners avec du matériel spécifique (GPU, architecture, réseau).

:::
