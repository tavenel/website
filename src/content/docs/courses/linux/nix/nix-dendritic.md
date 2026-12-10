---
license: © 2026 Tom Avenel under 󰵫  BY-SA 4.0
title: Nix pattern Dendritic
type: cours
sidebar:
  order: 5
description: Le Pattern Dendritic dans l'écosystème Nix
---

## Présentation générale

Le *Pattern Dendritic* est un modèle d’organisation de configurations Nix. Il ne s’agit ni d’une bibliothèque, ni d’un framework, ni d’une fonctionnalité intégrée à Nix : c’est une convention architecturale qui s’appuie sur le système de modules de Nixpkgs et, fréquemment, sur Flake Parts.

Son objectif principal est d’organiser une configuration autour de ses fonctionnalités — ou *aspects* — plutôt qu’autour des types de configurations qu’elle produit.

Dans une organisation traditionnelle, les fichiers sont souvent regroupés par technologie ou par cible :

```text
.
├── flake.nix
├── nixos/
│   ├── configuration.nix
│   ├── networking.nix
│   └── services.nix
├── home-manager/
│   ├── home.nix
│   └── shell.nix
└── hosts/
    ├── workstation.nix
    └── server.nix
```

Cette organisation sépare les configurations NixOS, Home Manager et les hôtes. Elle devient parfois moins pratique lorsqu’une fonctionnalité concerne plusieurs de ces couches. Par exemple, la configuration de SSH peut nécessiter des paramètres système, des clés ou des fichiers utilisateur, ainsi que des outils et des réglages propres au compte.

Le Dendritic Pattern propose de regrouper les éléments par fonctionnalité :

```text
.
├── flake.nix
├── flake-parts.nix
├── hosts/
│   ├── workstation.nix
│   └── server.nix
└── modules/
    ├── ssh.nix
    ├── networking.nix
    ├── development/
    │   ├── nix.nix
    │   └── editors.nix
    └── audio.nix
```

Un aspect peut alors contribuer à plusieurs types de configurations sans être artificiellement découpé selon les couches techniques.

Le terme *dendritic* évoque une structure ramifiée : chaque fichier représente un aspect cohérent de la configuration, et ces aspects sont ensuite assemblés pour produire les systèmes finaux.

## Le principe fondamental : un système de modules à deux niveaux

Le point essentiel du Dendritic Pattern est l’utilisation de deux niveaux de systèmes de modules.

Le premier niveau est le système de modules externe, généralement celui de Flake Parts. Il construit la configuration du flake et collecte les définitions de modules destinées aux systèmes internes.

Le second niveau correspond aux systèmes de modules qui produisent les configurations concrètes : NixOS, Home Manager, nix-darwin, Nixvim ou tout autre système reposant sur le mécanisme de modules de Nix.

Un fichier Nix ordinaire est ainsi interprété comme un module du système externe. Ce module peut déclarer un module destiné à un système interne, par exemple un module NixOS ou Home Manager.

Cette distinction permet de comprendre comment un même aspect peut contribuer à plusieurs configurations tout en conservant les mécanismes habituels de composition des modules Nix.

### Système externe

Le système externe collecte et organise les définitions de modules. Avec Flake Parts, les modules sont généralement exposés dans l’espace de noms :

```nix
flake.modules.<classe>.<aspect>
```

Par exemple :

```nix
flake.modules.nixos.ssh
flake.modules.homeManager.ssh
```

La première partie identifie la classe de configuration cible ; la seconde identifie l’aspect fonctionnel.

### Systèmes internes

Les modules ainsi déclarés sont ensuite transmis au système de modules correspondant.

Un module NixOS est évalué par le système de modules NixOS. Un module Home Manager est évalué par le système de modules Home Manager.

Les options et les règles de fusion propres à ces systèmes restent donc disponibles. Le Dendritic Pattern ne remplace pas ces systèmes : il organise la manière dont leurs modules sont définis, collectés et assemblés.

## Classes et aspects

La convention centrale repose sur deux notions : les classes et les aspects.

### Classes

Une classe représente un type de configuration ou un système de modules cible.

Exemples courants :

- `nixos` : configurations de systèmes NixOS ;
- `homeManager` : configurations Home Manager ;
- `darwin` : configurations nix-darwin ;
- `nixvim` : configurations Nixvim ;
- d’autres classes peuvent être définies pour des systèmes de modules spécifiques.

La classe indique donc *où* un module sera évalué.

### Aspects

Un aspect représente une fonctionnalité ou une préoccupation transversale.

Exemples :

- `ssh` ;
- `networking` ;
- `audio` ;
- `development` ;
- `shell` ;
- `monitoring` ;
- `virtualisation`.

L’aspect indique *ce que* le module configure.

Un aspect peut ne concerner qu’une classe, ou contribuer à plusieurs classes. La configuration SSH peut ainsi fournir un module NixOS pour le service système et un module Home Manager pour les réglages utilisateur.

### Exemple : un aspect SSH

Un fichier peut déclarer plusieurs modules associés à la même fonctionnalité :

```nix
{ config, ... }:
{
  flake.modules.nixos.ssh = { ... }: {
    services.openssh = {
      enable = true;
      settings.PasswordAuthentication = false;
    };
  };

  flake.modules.homeManager.ssh = { ... }: {
    programs.ssh = {
      enable = true;
      enableDefaultConfig = false;
    };
  };
}
```

Cet exemple est schématique : les options exactes dépendent des versions et des modules disponibles dans les systèmes cibles. Il illustre surtout le regroupement, dans un même aspect, des contributions NixOS et Home Manager.

## Le rôle de Flake Parts

Flake Parts fournit un système de modules pour structurer les sorties d’un flake. Il permet de décomposer la configuration du flake en modules composables, plutôt que de concentrer toutes les définitions dans un unique `flake.nix`.

Le Dendritic Pattern s’appuie couramment sur Flake Parts pour utiliser ce système externe et exposer les modules destinés aux systèmes internes.

L’espace de noms `flake.modules.<classe>.<aspect>` est fourni par le module `modules` de Flake Parts. Il permet de déclarer des modules différés, classés par type de configuration et par fonctionnalité.

Il est important de distinguer les deux concepts :

- Flake Parts est un outil de composition de flake fondé sur un système de modules.
- Le Dendritic Pattern est une convention d’architecture qui peut utiliser Flake Parts, mais qui n’est pas intrinsèquement dépendante de lui.

Une architecture dendritique peut être construite avec d’autres mécanismes de composition, notamment `lib.evalModules`, à condition de reproduire les principes nécessaires.

## Importation automatique des fichiers avec import-tree

Une configuration dendritique utilise souvent `import-tree` pour importer automatiquement les fichiers Nix d’un répertoire.

Sans importation automatique, chaque module doit être ajouté explicitement à la configuration :

```nix
imports = [
  ./modules/ssh.nix
  ./modules/networking.nix
  ./modules/audio.nix
];
```

Cette liste devient rapidement fastidieuse dans un dépôt comportant de nombreux aspects.

Avec `import-tree`, l’arborescence des fichiers devient la source des imports. Le point d’entrée reste minimal et les nouveaux fichiers sont pris en compte automatiquement selon les règles de l’outil.

Exemple de principe :

```nix
{
  imports = [
    (inputs.import-tree ./modules)
  ];
}
```

La syntaxe exacte dépend de la manière dont `import-tree` est intégré au flake.

Dans la convention documentée par Dendrix, les chemins contenant `/_` sont ignorés par `import-tree`. Cette convention permet notamment de conserver des fichiers auxiliaires dans l’arborescence sans les importer comme modules ordinaires.

L’importation automatique ne signifie pas que tous les modules finissent activés dans tous les systèmes. Elle signifie que leurs définitions sont disponibles dans le système externe. Les configurations concrètes choisissent ensuite les modules qu’elles composent.

## Composition des configurations d’hôtes

Les fichiers d’hôtes décrivent les systèmes concrets à construire. Ils sélectionnent les aspects nécessaires et les transmettent au constructeur de configuration approprié.

Par exemple, une configuration NixOS peut composer les modules correspondant à l’hôte :

```nix
{ inputs, config, ... }:
{
  flake.nixosConfigurations.workstation =
    inputs.nixpkgs.lib.nixosSystem {
      system = "x86_64-linux";

      modules = [
        config.flake.modules.nixos.ssh
        config.flake.modules.nixos.networking
        config.flake.modules.nixos.audio
        ./workstation-hardware.nix
      ];
    };
}
```

Cet exemple illustre le principe de composition : les modules fonctionnels sont sélectionnés depuis `config.flake.modules.nixos`, puis passés à `nixosSystem`.

La configuration Home Manager associée peut sélectionner les aspects correspondants :

```nix
{ inputs, config, ... }:
{
  flake.homeConfigurations.user =
    inputs.home-manager.lib.homeManagerConfiguration {
      pkgs = inputs.nixpkgs.legacyPackages.x86_64-linux;

      modules = [
        config.flake.modules.homeManager.ssh
        config.flake.modules.homeManager.development
        ./user-specific.nix
      ];
    };
}
```

Les exemples sont volontairement simplifiés : une configuration réelle doit également gérer les paramètres propres à l’hôte, les paquets, les modules matériels, les arguments spéciaux et les conventions de construction retenues.

La sélection explicite des aspects permet de comprendre rapidement les fonctionnalités qui composent chaque hôte.

## `deferredModule` : le mécanisme technique central

Le mécanisme qui rend possible cette architecture est le type `lib.types.deferredModule`.

Dans un système de modules Nix classique, les modules sont évalués et fusionnés afin de produire une configuration. Le type `deferredModule` permet au contraire de collecter des définitions de modules sans les évaluer immédiatement comme configuration finale.

Les modules sont conservés sous forme de valeurs différées. Ils peuvent ensuite être transmis à un autre système de modules, qui les évaluera dans son propre contexte.

C’est précisément ce qui rend possible la composition en deux niveaux :

1. Le système externe évalue les fichiers du flake et collecte les modules NixOS, Home Manager, etc.
2. Les configurations concrètes sélectionnent les modules nécessaires.
3. Le système interne correspondant évalue et fusionne ces modules avec ses propres options et règles.

Le système externe ne tente donc pas d’interpréter les options NixOS comme s’il s’agissait de ses propres options. Il conserve les modules destinés au système NixOS sous forme différée, puis les transmet au système NixOS.

### Schéma conceptuel

```text
                 Flake
                   |
                   v
        Système de modules externe
             (Flake Parts)
                   |
          collecte les définitions
                   |
          +--------+---------+
          |                  |
          v                  v
  flake.modules.nixos   flake.modules.homeManager
          |                  |
          | sélection        | sélection
          v                  v
     nixosSystem      homeManagerConfiguration
          |                  |
          v                  v
  Système de modules   Système de modules
       NixOS             Home Manager
          |                  |
          v                  v
  Configuration NixOS  Configuration utilisateur
```

### Pourquoi différer l’évaluation ?

Le report de l’évaluation évite de mélanger les espaces d’options de plusieurs systèmes de modules.

Un module NixOS peut utiliser `services.openssh`, tandis qu’un module Home Manager peut utiliser `programs.ssh`. Ces options appartiennent à deux systèmes différents.

Le système externe doit pouvoir transporter ces modules sans chercher à résoudre leurs options. Le système cible se charge ensuite de leur évaluation.

Cette séparation constitue le fondement technique du Dendritic Pattern.

## Organisation des fichiers et conventions

Le Dendritic Pattern recommande une organisation centrée sur les fonctionnalités.

Chaque fichier Nix ordinaire est un module du système externe. Il contribue généralement à un aspect cohérent, éventuellement à plusieurs classes.

Les chemins de fichiers décrivent donc les fonctionnalités, et non obligatoirement les types de modules ou les systèmes cibles.

Exemple :

```text
modules/
├── ssh.nix
├── networking.nix
├── audio.nix
├── development/
│   ├── nix.nix
│   ├── editors.nix
│   └── containers.nix
└── monitoring/
    ├── server.nix
    └── client.nix
```

Un aspect peut être réparti sur plusieurs fichiers lorsque cela améliore la lisibilité ou la modularité. Plusieurs fichiers peuvent contribuer au même nom de module, par exemple `flake.modules.nixos.development`.

Cette possibilité permet de réorganiser les fichiers sans nécessairement modifier les noms des modules consommés par les hôtes.

### Un fichier, un aspect cohérent

La règle n’impose pas qu’un aspect tienne dans un seul fichier. Elle encourage plutôt une unité de responsabilité claire.

Un aspect peut être réparti en plusieurs fichiers pour séparer des parties substantielles d’une même fonctionnalité. À l’inverse, il n’est pas utile de créer un aspect distinct pour chaque option ou chaque petit réglage.

L’objectif est de trouver un niveau de granularité qui facilite la compréhension et la réutilisation.

### Activer une fonctionnalité par sa composition

Dans cette approche, l’inclusion d’un module dans une configuration représente généralement l’activation de la fonctionnalité.

Il n’est donc pas nécessaire d’ajouter systématiquement une option artificielle telle que :

```nix
{
  myFeatures.ssh.enable = true;
}
```

si le seul rôle de cette option est de décider si le module SSH doit être inclus.

La sélection du module peut suffire :

```nix
modules = [
  config.flake.modules.nixos.ssh
];
```

Les options `enable` restent pertinentes lorsqu’elles font partie de l’interface fonctionnelle réelle du logiciel ou du service configuré. Le principe vise à éviter les options d’activation redondantes qui ne font que reproduire la composition des modules.

## Bonnes pratiques et pièges à éviter

Le Dendritic Pattern impose une discipline cohérente. Quelques règles permettent d’éviter les architectures inutilement complexes.

### Ne pas déclarer artificiellement des options pour les modules différés

Les modules destinés aux systèmes internes doivent être exposés au moyen du mécanisme prévu, notamment `flake.modules.<classe>.<aspect>` avec le module `modules` de Flake Parts.

Il est préférable d’utiliser les types et mécanismes de composition existants plutôt que de créer une hiérarchie d’options personnalisée pour transporter les modules.

### Éviter les `specialArgs` utilisés comme mécanisme général de transmission

Les `specialArgs` sont utiles pour transmettre des valeurs nécessaires à l’évaluation des modules. Ils ne doivent pas devenir un mécanisme générique permettant de contourner la composition des modules.

Une architecture qui transmet systématiquement de grandes quantités de contexte par `specialArgs` devient difficile à suivre et peut masquer les dépendances réelles.

### Ne pas multiplier les noms de modules sans nécessité

Un aspect doit représenter une fonctionnalité identifiable. Créer une multitude de noms de modules pour des fragments minuscules rend la composition plus difficile à comprendre.

Le découpage doit répondre à un besoin réel de réutilisation, d’isolation ou de lisibilité.

### Éviter la sur-abstraction

Le Dendritic Pattern n’implique pas que chaque expression ou chaque option doive devenir un aspect autonome.

Un module trop fragmenté peut être plus difficile à comprendre qu’un module regroupant plusieurs réglages étroitement liés.

### Ne pas ajouter d’options `enable` redondantes

Lorsque la présence d’un module dans la liste des modules d’un hôte suffit à activer la fonctionnalité, une option supplémentaire n’apporte généralement rien.

La composition doit rester explicite et lisible.

## Avantages

Le Dendritic Pattern apporte plusieurs bénéfices dans les configurations de taille importante.

### Une organisation par fonctionnalité

Les éléments liés à une même fonctionnalité sont regroupés, même lorsqu’ils concernent plusieurs systèmes de modules.

La configuration SSH, par exemple, peut être comprise et maintenue à un endroit plutôt que recherchée dans plusieurs répertoires techniques.

### Une meilleure réutilisation entre hôtes

Les hôtes sélectionnent les aspects dont ils ont besoin. Les fonctionnalités communes peuvent être réutilisées sans dupliquer leur définition.

Un poste de travail et un serveur peuvent partager les aspects SSH, réseau ou supervision, tout en sélectionnant des ensembles différents.

### Une composition explicite

La liste des modules d’un hôte donne une vue relativement directe des fonctionnalités qui le composent.

Cette composition rend les différences entre hôtes plus faciles à examiner.

### Une importation simplifiée

Avec un outil comme `import-tree`, l’ajout d’un fichier de module ne nécessite pas de modifier une liste centrale d’imports.

### Une plus grande liberté de réorganisation

Les chemins de fichiers ne sont pas nécessairement l’interface publique des modules. Les modules sont identifiés par leurs noms dans l’espace de noms `flake.modules`.

Les fichiers peuvent donc être déplacés ou regroupés sans modifier automatiquement les références utilisées par les configurations d’hôtes.

### Une intégration de plusieurs systèmes de modules

Un même aspect peut contribuer à NixOS, Home Manager, nix-darwin ou d’autres classes. Cette capacité est particulièrement utile lorsque les fonctionnalités traversent les frontières entre système et environnement utilisateur.

## Coûts et limites

Le Dendritic Pattern n’est pas systématiquement préférable à une organisation traditionnelle.

### Une complexité conceptuelle plus élevée

La compréhension de l’architecture nécessite de maîtriser :

- le langage Nix ;
- le système de modules de Nixpkgs ;
- les principes de composition des modules ;
- les modules différés et `deferredModule` ;
- le fonctionnement de Flake Parts lorsque celui-ci est utilisé.

La présence de deux niveaux de systèmes de modules peut être déroutante au début.

### Une navigation parfois moins intuitive

La structure des fichiers ne reflète pas toujours directement la structure des systèmes finaux. Pour retrouver la configuration d’un hôte, il faut parfois suivre les références entre les aspects, les classes et les fichiers qui les composent.

### Un outillage et des conventions supplémentaires

L’importation automatique, les conventions de nommage et les mécanismes de modules différés ajoutent des concepts à connaître et à maintenir.

### Un risque de sur-ingénierie

Pour un petit flake ne produisant qu’un seul environnement de développement ou une seule configuration, une organisation classique peut être plus simple.

Le bénéfice du modèle apparaît surtout lorsque plusieurs configurations partagent des fonctionnalités et que ces fonctionnalités traversent plusieurs systèmes de modules.

## Quand utiliser le Dendritic Pattern ?

Le Dendritic Pattern est particulièrement adapté aux dépôts qui regroupent :

- plusieurs configurations NixOS ;
- plusieurs profils Home Manager ;
- des hôtes ayant des fonctionnalités communes ;
- des modules transversaux entre système et utilisateur ;
- plusieurs systèmes de modules, comme NixOS, Home Manager et nix-darwin.

Il est moins nécessaire pour un flake de projet qui ne définit que quelques `devShells`, `packages`, `checks` ou applications.

Une séparation pragmatique consiste à utiliser une architecture dendritique pour le dépôt qui gère l’infrastructure des machines et une organisation Flake Parts plus conventionnelle pour les flakes propres aux projets.

Par exemple :

- le flake d’infrastructure NixOS/Home Manager peut adopter le Dendritic Pattern pour organiser les aspects communs aux hôtes ;
- le flake d’un projet Astro peut rester centré sur son environnement de développement, ses dépendances, ses vérifications et ses outils ;
- le flake d’un projet NixOS peut utiliser une composition classique si le projet reste limité à une seule configuration ou à un petit nombre de modules.

Le choix dépend de la diversité des configurations produites et du degré de réutilisation recherché, et non d’une obligation d’appliquer le même modèle à tous les dépôts Nix.

## Le Dendritic Pattern n’est pas lié exclusivement à Flake Parts

Flake Parts est un choix fréquent parce qu’il fournit un système de modules externe adapté à la composition des sorties d’un flake et qu’il propose le module `modules`.

Cependant, le principe architectural est plus général. Il repose sur :

1. un système de modules externe qui collecte les définitions ;
2. des valeurs de modules différées ;
3. des systèmes de modules internes qui évaluent ces définitions dans leur propre contexte ;
4. une organisation des fichiers par aspects fonctionnels.

D’autres mécanismes de composition, tels que `lib.evalModules`, peuvent être utilisés pour construire une architecture similaire.

Flake Parts facilite donc la mise en œuvre du modèle, mais ne constitue pas sa définition.

## Prérequis pour approfondir

Avant d’adopter cette architecture, il est utile de maîtriser les notions suivantes :

- la syntaxe et la sémantique du langage Nix ;
- les fonctions de construction de systèmes, notamment `nixosSystem` ;
- le fonctionnement du système de modules de Nixpkgs ;
- les règles de fusion des options et des définitions ;
- les modules différés et le type `lib.types.deferredModule` ;
- la manière dont Flake Parts évalue et compose ses modules.

La compréhension de `deferredModule` et de l’évaluation à deux niveaux est particulièrement importante. Sans elle, le Dendritic Pattern peut sembler n’être qu’une convention de rangement de fichiers, alors que son intérêt repose précisément sur cette séparation des systèmes de modules.
