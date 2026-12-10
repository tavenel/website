---
license: © 2026 Tom Avenel under 󰵫  BY-SA 4.0
title: Prise en main de la CLI GitLab `glab`
type: cours
sidebar:
  order: 26
---

## Contexte

Dans de nombreux environnements DevOps, les développeurs et administrateurs interagissent avec GitLab via l'interface web. Cependant, GitLab propose également un client en ligne de commande nommé GitLab CLI (glab) permettant d'automatiser de nombreuses opérations directement depuis un terminal.

Ce TP a pour objectif de découvrir l'installation, l'authentification et les commandes de base de `glab`.

## Objectifs pédagogiques

À l'issue de ce TP, vous serez capable de :

* Installer `glab`
* Configurer une authentification GitLab
* Consulter des projets depuis le terminal
* Créer et gérer des issues
* Créer une merge request
* Déclencher quelques opérations courantes sans utiliser l'interface web

## Prérequis

* Poste Linux
* Compte GitLab
* Git installé
* Accès à une instance GitLab

## Partie 1 – Installation de glab

Installer `glab` en suivant la documentation : <https://gitlab.com/gitlab-org/cli/#installation>

Un outil très utile pour installer ce genre de CLI utilitaire est `mise` :

```bash
mise use glab
```

Vérification :

```bash
glab version
```

Afficher l'aide générale :

```bash
glab --help
```

## Partie 2 – Authentification

Lancer l'assistant d'authentification.

```bash
glab auth login
```

Choisir le serveur Gitlab utilisé et la méthode d'authentification, le plus simple étant le login Web.

Vérifier l'authentification :

```bash
glab auth status
```

## Partie 3 – Exploration d'un projet

Créons un dépôt GitLab nommé :

```text
glab-demo
```

Créer le projet GitLab depuis le terminal :

```bash
glab repo create --public glab-demo
```

Ajouter un fichier dans le dépôt :

```bash
echo "# Demo glab" > README.md
git add .
git commit -m "Initial commit"
git push --set-upstream origin main
```

Afficher les informations du projet :

```bash
glab repo view
```

Identifier :

* URL du projet
* Visibilité
* Branche par défaut

## Partie 4 – Gestion des Issues

Créer une issue :

```bash
glab issue create \
  --title "Bug de démonstration" \
  --description "Exemple de création via glab"
```

Lister les issues :

```bash
glab issue list
```

Afficher le détail d'une issue :

```bash
glab issue view 1
```

Identifier :

* Auteur
* Date de création
* État

Fermer l'issue :

```bash
glab issue close 1
```

Vérifier :

```bash
glab issue list --closed
```

## Partie 5 – Création d'une Merge Request

Créer une branche :

```bash
git checkout -b feature/demo
```

Modifier le README :

```bash
echo "Ajout d'une fonctionnalité" >> README.md
```

Commit :

```bash
git add README.md
git commit -m "Ajout fonctionnalité"
```

Push :

```bash
git push origin feature/demo
```

Créer une Merge Request :

```bash
glab mr create \
  --title "Ajout fonctionnalité" \
  --description "Merge Request créée depuis glab"
```

Questions :

1. Quel est l'ID de la Merge Request ?
2. Quel est son statut ?

Lister les Merge Requests :

```bash
glab mr list
```

Afficher le détail d'une Merge Request :

```bash
glab mr view 1
```

Identifier :

* Branche source
* Branche cible
* Auteur

## Bonus : commandes utiles

Afficher vos projets :

```bash
glab repo list
```

Afficher les pipelines :

```bash
glab pipeline list
```

Afficher les jobs :

```bash
glab ci list
```

Afficher les releases :

```bash
glab release list
```

Ouvrir dans le navigateur le projet, une issue ou une Merge Request :

```bash
glab repo view --web
```

```bash
glab issue view 1 --web
```

```bash
glab mr view --web
```

Consulter votre profil :

```bash
glab api user
```
