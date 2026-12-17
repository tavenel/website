---
license: © 2026 Tom Avenel under 󰵫  BY-SA 4.0
title: Nix Profile
type: cours
sidebar:
  order: 8
description: Installation traditionnelle avec nix profile.
---

## Présentation

`nix profile` est une commande de Nix permettant de gérer des ensembles de paquets installés dans des profils utilisateur ou personnalisés.

Un profil est un environnement contenant des paquets Nix accessibles depuis le système. Il permet notamment d'installer, de mettre à jour et de supprimer des paquets sans modifier une configuration NixOS ou Home Manager.

Contrairement à `nix shell` ou `nix develop`, qui créent des environnements temporaires, les installations réalisées avec `nix profile` sont persistantes.

## Fonctionnement

Un profil Nix repose sur plusieurs mécanismes :

- **Paquets installés** : références vers des paquets ou applications disponibles dans le store Nix.
- **Générations** : chaque modification du profil crée une nouvelle génération.
- **Historique** : les générations précédentes peuvent être consultées et restaurées.
- **Lien symbolique** : le profil actif expose les paquets installés dans un environnement accessible.

Le profil utilisateur par défaut se trouve généralement dans :

```text
~/.local/state/nix/profiles/profile
```

Les exécutables sont notamment accessibles depuis :

```text
~/.nix-profile/bin/
```

Le chemin exact peut varier selon la configuration et la version de Nix.

## Gestion des paquets

### Installation

La commande `nix profile install` permet d'installer un paquet depuis un flake :

```bash
nix profile install nixpkgs#ripgrep
nix profile install nixpkgs#fd
nix profile install nixpkgs#neovim
```

Il est également possible d'installer un paquet depuis un flake local :

```bash
nix profile install .
```

La référence `nixpkgs#ripgrep` désigne l'attribut `ripgrep` du flake `nixpkgs`.

### Consultation des paquets installés

```bash
nix profile list
```

Cette commande affiche les éléments installés dans le profil actif.

### Mise à jour

Pour mettre à jour les paquets installés :

```bash
nix profile upgrade --all
```

Pour mettre à jour un paquet spécifique :

```bash
nix profile upgrade ripgrep
```

La mise à jour dépend des références utilisées et de leur résolution. Une référence verrouillée dans un flake peut continuer à pointer vers la même version tant que le verrouillage n'a pas évolué.

### Suppression

Pour supprimer un paquet :

```bash
nix profile remove ripgrep
```

La suppression d'un paquet du profil ne supprime pas nécessairement immédiatement ses fichiers du store Nix. Le ramasse-miettes (`nix-collect-garbage`) peut supprimer les objets devenus inutilisés lorsqu'ils ne sont plus référencés.

## Gestion des générations

Chaque modification du profil produit une nouvelle génération. Ce mécanisme permet de revenir à un état précédent.

### Consulter l'historique

```bash
nix profile history
```

### Revenir à la génération précédente

```bash
nix profile rollback
```

### Sélectionner une génération précise

```bash
nix profile switch-generation 3
```

Les générations permettent de restaurer rapidement un ensemble de paquets après une modification non souhaitée.

## Profils personnalisés

Il est possible de créer plusieurs profils indépendants afin de séparer différents ensembles de paquets.

Exemple :

```bash
nix profile install \
  --profile ~/.local/state/nix/profiles/dev \
  nixpkgs#neovim

nix profile install \
  --profile ~/.local/state/nix/profiles/admin \
  nixpkgs#htop
```

Les exécutables sont alors accessibles séparément :

```text
~/.local/state/nix/profiles/dev/bin/nvim
~/.local/state/nix/profiles/admin/bin/htop
```

Chaque profil possède son propre ensemble de paquets et son propre historique de générations.

## Comparaison avec les autres mécanismes Nix

| Mécanisme                    | Usage                                              | Caractère             |
| ---------------------------- | -------------------------------------------------- | --------------------- |
| `nix profile`                | Gestion de paquets dans un profil                  | Persistant, impératif |
| `nix-env`                    | Ancien gestionnaire de profils                     | Persistant, impératif |
| `environment.systemPackages` | Installation de paquets système NixOS              | Déclaratif            |
| Home Manager                 | Gestion de l'environnement utilisateur             | Déclaratif            |
| `nix shell`                  | Environnement temporaire contenant des paquets     | Éphémère              |
| `nix develop`                | Environnement de développement défini par un flake | Éphémère              |

### `nix profile` et `nix shell`

Ces deux commandes permettent d'utiliser des paquets sans modifier la configuration système.

Avec `nix profile`, les paquets sont installés durablement dans un profil :

```bash
nix profile install nixpkgs#jq
```

Avec `nix shell`, les paquets sont uniquement disponibles dans le shell courant :

```bash
nix shell nixpkgs#jq
```

À la fermeture du shell, l'environnement temporaire disparaît.

### `nix profile` et Home Manager

Les deux mécanismes peuvent installer des applications utilisateur, mais leur approche diffère.

`nix profile` permet de gérer directement un ensemble de paquets à travers des commandes impératives.

Home Manager permet de déclarer l'ensemble de l'environnement utilisateur dans une configuration versionnable et reproductible :

```nix
{
  home.packages = with pkgs; [
    ripgrep
    fd
    neovim
  ];
}
```

Home Manager est généralement préférable lorsque l'environnement utilisateur est déjà géré par une configuration Nix.

## Cas d'utilisation

`nix profile` est particulièrement adapté aux situations suivantes :

- Installer rapidement un outil sans modifier une configuration NixOS.
- Ajouter ponctuellement une application à son environnement utilisateur.
- Tester un paquet avant de l'intégrer à Home Manager.
- Maintenir plusieurs ensembles de paquets indépendants avec des profils personnalisés.
- Installer des applications sur une distribution Linux qui n'utilise pas NixOS.

## Bonnes pratiques

Dans un environnement utilisant NixOS, Home Manager et les flakes, une séparation cohérente des responsabilités peut être adoptée :

- **NixOS** : paquets système, services et configuration de la machine.
- **Home Manager** : applications utilisateur, dotfiles et configuration de l'environnement personnel.
- **Nix profile** : installations ponctuelles ou indépendantes de la configuration déclarative.
- **Nix shell et Nix develop** : environnements temporaires et environnements de développement par projet.
