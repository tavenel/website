---
license: © 2026 Tom Avenel under 󰵫  BY-SA 4.0
title: TP Prise en main GitLab
type: cours
sidebar:
  order: 2
---

## Contexte

Vous venez d'intégrer l'équipe DevOps de votre entreprise. Afin de collaborer efficacement avec les autres membres de l'équipe, vous devez mettre en place votre environnement GitLab et créer un premier espace de travail permettant de centraliser le code source, la documentation et les futurs développements.

Votre responsable vous demande de créer un projet GitLab conforme aux standards de l'entreprise et d'y déposer une première documentation de contexte.

## Objectif

Objectif principal : créer un compte, un groupe et un premier projet professionnel.

Objectifs pédagogiques : à l'issue de ce TP, vous serez capable de :

* Accéder à une plateforme GitLab.
* Configurer votre profil utilisateur.
* Comprendre la différence entre un groupe et un projet.
* Créer et organiser un dépôt Git.
* Utiliser l'interface Web de GitLab pour modifier des fichiers.
* Identifier les principaux modules de la plateforme.
* Réaliser un premier commit.

## Durée estimée

30 à 45 minutes

## Prérequis

* Disposer d'un accès à GitLab.com ou à une instance GitLab on-premise.
* Posséder une adresse e-mail valide.
* Disposer d'un navigateur Web récent.

## Partie 1 – Création et configuration du compte

### Étape 1 : Connexion

Connectez-vous à la plateforme GitLab indiquée par le formateur.

Si vous ne possédez pas encore de compte :

1. Créez un compte utilisateur.
2. Activez votre compte à l'aide du courriel de confirmation reçu.

### Étape 2 : Configuration du profil

Accédez à votre profil utilisateur.

Réalisez les opérations suivantes :

* Vérifiez votre nom d'affichage.
* Ajoutez une photo de profil (facultatif).
* Consultez les paramètres de sécurité.
* Ajoutez une clé SSH ou générez un Personal Access Token selon les consignes du formateur.

## Partie 2 – Création d'un espace de travail

### Étape 3 : Création d'un groupe

Créez un groupe nommé :

```text
formation-<nom>
```

Exemple :

```text
formation-dupont
```

### Questions

1. Quel est le rôle d'un groupe dans GitLab ?
2. Quelle différence existe entre un groupe et un projet ?

:::correction

1. Un groupe permet d'organiser plusieurs projets au sein d'un même espace de travail. Il facilite la gestion des utilisateurs, des permissions, des sous-groupes et des ressources partagées.
2.

| Groupe | Projet |
| --- | --- |
| Conteneur organisationnel | Dépôt Git et ressources associées |
| Peut contenir plusieurs projets | Contient le code source |
| Gère les membres et droits | Gère le développement d'une application |

:::

### Étape 4 : Création du projet

Dans le groupe précédemment créé :

1. Créez un nouveau projet.
2. Nommez-le :

```text
formation-gitlab
```

1. Activez l'option permettant de créer automatiquement un fichier README.
2. Laissez les autres paramètres par défaut.

#### Vérification

Le projet doit contenir :

* un dépôt Git ;
* un fichier README.md ;
* un historique de commits.

## Partie 3 – Découverte de l'interface GitLab

![GitLab.com — vue projet](@assets/gitlab/project-overview.png)

Explorez les sections suivantes du projet :

| Rubrique       | Objectif                          |
| -------------- | --------------------------------- |
| Repository     | Gestion des fichiers du dépôt     |
| Issues         | Gestion des demandes et anomalies |
| Merge Requests | Gestion des revues de code        |
| CI/CD          | Gestion des pipelines             |
| Settings       | Paramétrage du projet             |

### Questions

Répondez aux questions suivantes dans un document texte :

1. À quoi servent les Issues ?
2. À quoi sert une Merge Request ?
3. Quel est le rôle d'un pipeline CI/CD ?
4. Quelle section permet de gérer les membres du projet ?

:::correction

1. Les Issues servent à gérer les tâches, anomalies, demandes d'évolution et éléments du backlog d'un projet : corriger un bug. ajouter une fonctionnalité, planifier une amélioration.
2. Une Merge Request permet de proposer l'intégration de modifications réalisées dans une branche vers une autre branche (souvent main). Elle permet la revue de code, les commentaires, les validations et l'exécution automatique des pipelines CI/CD.
3. Un pipeline CI/CD automatise les opérations réalisées sur le code : compilation, tests, analyse qualité, déploiement. Son objectif est de Garantir que le code est fonctionnel avant son intégration ou son déploiement.
4. Selon la version de GitLab : `Project → Manage → Members` ou `Settings → Members`. Cette section permet d'ajouter des utilisateurs, de définir leurs rôles et de gérer leurs permissions.

:::

## Partie 4 – Création d'une documentation

### Étape 5 : Création d'un répertoire de documentation

Depuis l'interface Web GitLab :

1. Créez un répertoire nommé :

```text
docs
```

1. Dans ce répertoire, créez un fichier :

```text
contexte.md
```

1. Saisissez le contenu suivant :

```markdown
# Contexte du projet

Ce projet a été créé dans le cadre de la formation GitLab.

Objectifs :

- Découvrir GitLab
- Manipuler un dépôt Git
- Réaliser des commits
- Préparer les futurs travaux pratiques
```

1. Validez la modification en réalisant un commit directement depuis l'interface Web.

## Livrables

* URL du projet.
* README présent.
* Fichier `docs/contexte.md` commité.

## Quiz de rappel

1. Quel menu permet de voir les pipelines ?
2. Pourquoi créer un groupe plutôt que seulement des projets isolés ?
3. Quel rôle minimum permet généralement de pousser du code ?

:::correction

1. Les pipelines sont visibles dans le menu `Compilationr` puis `Pipelines`.
2. Créer un groupe permet de mutualiser les membres, les variables, les runners, et la gouvernance des projets.
3. Le rôle : _Developer_ permet de pousser du code.

:::
