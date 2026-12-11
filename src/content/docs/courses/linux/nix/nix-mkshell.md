---
license: © 2026 Tom Avenel under 󰵫  BY-SA 4.0
title: mkShell
type: cours
sidebar:
  order: 6
description: Environnements de développement avec mkShell et flakes
---

## Présentation de `mkShell`

### Qu'est-ce que `mkShell`

`mkShell` est une fonction fournie par Nixpkgs, généralement accessible depuis `pkgs.mkShell`.

Elle permet de construire une dérivation dont le résultat est destiné à servir d'environnement de développement.

Exemple minimal :

```
pkgs.mkShell {
  packages = [
    pkgs.git
    pkgs.nodejs
  ];
}
```

Cet environnement contient Git et Node.js dans son `PATH`.

Il est activé avec :

```sh
nix develop
```

Lorsque la commande est exécutée depuis un projet contenant un flake avec une sortie `devShells`, Nix entre dans l'environnement correspondant.

### `mkShell` est une dérivation

`mkShell` ne crée pas un environnement virtuel au sens de Python ou de Node.js.

Il construit une dérivation Nix qui décrit les outils et les dépendances nécessaires à l'environnement.

Les paquets restent stockés dans `/nix/store`. L'environnement de développement expose leurs exécutables et leurs fichiers pendant la session.

Cela apporte plusieurs propriétés :

- les versions des outils sont déterminées par les entrées du flake ;
- les dépendances sont déclarées explicitement ;
- l'environnement peut être reconstruit sur une autre machine ;
- plusieurs projets peuvent utiliser des versions différentes d'un même outil ;
- aucun paquet n'a besoin d'être installé globalement sur le système.

### Différence entre `mkShell` et `mkDerivation`

`mkDerivation` sert à décrire la construction d'un logiciel ou d'un paquet.

`mkShell` est spécialisé dans la création d'un environnement de développement. Il s'appuie sur les mécanismes de construction de Nixpkgs, mais fournit une interface adaptée à cet usage.

| Fonction              | Utilisation                                                                                    |
| --------------------- | ---------------------------------------------------------------------------------------------- |
| `stdenv.mkDerivation` | Construire un paquet ou un logiciel.                                                           |
| `mkShell`             | Définir un environnement de développement.                                                     |
| `mkShellNoCC`         | Définir un environnement similaire sans ajouter l'environnement de compilation C/C++ standard. |

`mkShell` ne remplace donc pas `mkDerivation` pour empaqueter un logiciel.

## Intégration dans un flake

### Structure minimale

Un flake peut exposer un environnement de développement dans la sortie `devShells`.

```nix
{
  description = "Example development environment";

  inputs.nixpkgs.url =
    "github:NixOS/nixpkgs/nixos-unstable";

  outputs = { nixpkgs, ... }:
    let
      system = "x86_64-linux";
      pkgs = nixpkgs.legacyPackages.${system};
    in
    {
      devShells.${system}.default = pkgs.mkShell {
        packages = [
          pkgs.git
          pkgs.nodejs
        ];
      };
    };
}
```

La sortie est organisée selon la convention :

```
devShells.<system>.<name>
```

Dans cet exemple :

- `devShells` désigne les environnements de développement ;
- `x86_64-linux` désigne la plateforme cible ;
- `default` désigne l'environnement utilisé par défaut.

La commande suivante active l'environnement :

```sh
nix develop
```

Il est également possible de sélectionner explicitement un environnement :

```sh
nix develop .#default
```

### Plusieurs plateformes

Un flake peut définir des environnements pour plusieurs systèmes.

```nix
{
  description = "Multi-platform development environment";

  inputs.nixpkgs.url =
    "github:NixOS/nixpkgs/nixos-unstable";

  outputs = { nixpkgs, ... }:
    let
      systems = [
        "x86_64-linux"
        "aarch64-linux"
        "x86_64-darwin"
        "aarch64-darwin"
      ];

      forAllSystems = nixpkgs.lib.genAttrs systems;
    in
    {
      devShells = forAllSystems (system:
        let
          pkgs = nixpkgs.legacyPackages.${system};
        in
        {
          default = pkgs.mkShell {
            packages = [
              pkgs.git
              pkgs.nix
            ];
          };
        }
      );
    };
}
```

Chaque système possède son propre environnement, construit avec les paquets adaptés à sa plateforme.

### Plusieurs environnements dans un même flake

Il est possible de définir plusieurs environnements spécialisés.

```nix
{
  devShells.${system} = {
    default = pkgs.mkShell {
      packages = [
        pkgs.git
        pkgs.nix
      ];
    };

    frontend = pkgs.mkShell {
      packages = [
        pkgs.nodejs
        pkgs.pnpm
        pkgs.typescript
      ];
    };

    backend = pkgs.mkShell {
      packages = [
        pkgs.python3
        pkgs.uv
        pkgs.postgresql
      ];
    };
  };
}
```

Les environnements sont sélectionnés avec :

```sh
nix develop .#frontend
nix develop .#backend
```

Le nom `default` reste celui utilisé par `nix develop` sans sélecteur explicite.

## Les options principales de `mkShell`

### `packages`

`packages` est l'option la plus courante.

Elle définit les paquets qui seront disponibles dans l'environnement, notamment dans le `PATH`.

```nix
pkgs.mkShell {
  packages = with pkgs; [
    git
    ripgrep
    fd
    fzf
    jq
    yq
  ];
}
```

Il est généralement préférable d'utiliser `packages` pour les outils directement nécessaires au développeur.

Les exécutables des paquets déclarés sont accessibles dans le shell.

Exemple :

```sh
git --version
rg --version
jq --version
```

### `nativeBuildInputs`

`nativeBuildInputs` définit les dépendances nécessaires à l'environnement de construction sur la machine qui réalise la construction.

Dans le contexte d'un shell, ces dépendances sont également rendues disponibles.

```nix
pkgs.mkShell {
  nativeBuildInputs = with pkgs; [
    pkg-config
    cmake
    ninja
  ];
}
```

Cette option est utile pour les outils intervenant dans les phases de construction, notamment les systèmes de build et les outils de configuration.

### `buildInputs`

`buildInputs` est traditionnellement utilisé pour déclarer les dépendances nécessaires à la construction, notamment les bibliothèques et en-têtes utilisés par le logiciel compilé.

```nix
pkgs.mkShell {
  buildInputs = with pkgs; [
    openssl
    zlib
    libxml2
  ];
}
```

Dans un shell de développement, ces dépendances peuvent notamment fournir :

- les bibliothèques partagées ;
- les fichiers d'en-tête ;
- les fichiers `.pc` utilisés par `pkg-config` ;
- les chemins nécessaires aux outils de compilation.

La distinction entre `nativeBuildInputs` et `buildInputs` provient du modèle de construction croisée de Nixpkgs.

Pour un environnement de développement natif simple, `packages` suffit souvent. Les deux autres options restent utiles lorsque les dépendances de compilation doivent être décrites plus précisément.

### `inputsFrom`

`inputsFrom` permet de reprendre certaines dépendances de construction d'une ou plusieurs dérivations existantes.

Exemple :

```nix
let
  myPackage = pkgs.callPackage ./package.nix {};
in
pkgs.mkShell {
  inputsFrom = [
    myPackage
  ];

  packages = [
    pkgs.gdb
  ];
}
```

L'environnement reprend les dépendances pertinentes de `myPackage`.

Cela évite de déclarer une seconde fois les outils nécessaires à la construction du paquet.

Cette option est particulièrement utile lorsqu'un projet possède déjà une dérivation décrivant ses dépendances de build.

### `shellHook`

`shellHook` permet d'exécuter un script lorsque l'environnement est activé.

```nix
pkgs.mkShell {
  packages = with pkgs; [
    nodejs
    pnpm
  ];

  shellHook = ''
    echo "Entering development environment"

    export NODE_ENV=development
  '';
}
```

Le script est exécuté à l'entrée dans le shell.

Il peut notamment servir à :

- afficher un message ;
- définir des variables d'environnement ;
- initialiser certains outils ;
- vérifier la présence de fichiers locaux ;
- préparer des répertoires temporaires ;
- configurer des paramètres propres au projet.

`shellHook` est un script shell, généralement interprété par Bash dans l'environnement Nix.

Il ne doit pas servir à installer des dépendances ou à télécharger des outils à chaque activation. Ces éléments doivent être déclarés dans la dérivation.

### `stdenv`

`mkShell` utilise par défaut le `stdenv` fourni par Nixpkgs.

Il est possible d'en sélectionner un autre :

```nix
pkgs.mkShell {
  stdenv = pkgs.llvmPackages.stdenv;

  packages = [
    pkgs.clang
    pkgs.lld
  ];
}
```

Cela permet de construire un environnement utilisant une chaîne de compilation différente.

### `name`

L'attribut `name` permet de définir un nom pour la dérivation.

```nix
pkgs.mkShell {
  name = "frontend-development";

  packages = [
    pkgs.nodejs
    pkgs.pnpm
  ];
}
```

Il s'agit principalement d'un nom descriptif pour la dérivation, et non du nom utilisé pour sélectionner le shell dans le flake.

La sélection se fait avec le nom de la sortie `devShells`.

### `hardeningDisable`

`hardeningDisable` permet de désactiver certaines options de renforcement de sécurité utilisées par l'environnement de compilation.

```nix
pkgs.mkShell {
  hardeningDisable = [
    "fortify"
  ];
}
```

Cette option est spécifique aux besoins de compilation et ne doit pas être utilisée sans raison technique.

### `NIX_LDFLAGS` et `NIX_CFLAGS_COMPILE`

Certaines constructions nécessitent des paramètres supplémentaires pour le compilateur ou l'éditeur de liens.

Exemple :

```nix
pkgs.mkShell {
  packages = with pkgs; [
    pkg-config
    gcc
  ];

  NIX_CFLAGS_COMPILE = "-I${pkgs.openssl.dev}/include";

  NIX_LDFLAGS = "-L${pkgs.openssl.out}/lib";
}
```

Ces variables permettent de préciser des chemins de recherche supplémentaires.

Il est toutefois préférable d'utiliser les mécanismes standards de Nixpkgs et `pkg-config` lorsque les paquets les fournissent.

## Variables d'environnement

### Définir des variables directement

Les attributs supplémentaires passés à `mkShell` peuvent définir des variables d'environnement.

```nix
pkgs.mkShell {
  packages = [
    pkgs.nodejs
  ];

  NODE_ENV = "development";
  PROJECT_NAME = "example";
}
```

Ces variables sont disponibles dans le shell :

```sh
echo "$NODE_ENV"
echo "$PROJECT_NAME"
```

Les variables peuvent également référencer des chemins du store :

```nix
pkgs.mkShell {
  PROJECT_TOOLS = "${pkgs.git}/bin";
}
```

### Variables conditionnelles et calculées

Les variables peuvent être construites à partir d'expressions Nix.

```nix
let
  projectVersion = "1.0.0";
in
pkgs.mkShell {
  PROJECT_VERSION = projectVersion;

  PROJECT_ROOT = toString ./.;
}
```

Il est possible de combiner ces valeurs avec `shellHook`.

```nix
pkgs.mkShell {
  PROJECT_VERSION = "1.0.0";

  shellHook = ''
    echo "Project version: $PROJECT_VERSION"
  '';
}
```

### Variables définies à l'activation

Une variable peut également être définie directement dans `shellHook`.

```nix
pkgs.mkShell {
  shellHook = ''
    export EDITOR=nvim
    export VISUAL=nvim
  '';
}
```

Cette approche est utile lorsque la valeur dépend de la session ou nécessite une logique shell.

## Configurer les commandes et alias

### Scripts avec `writeShellApplication`

Nixpkgs fournit `writeShellApplication` pour créer des scripts shell sous forme de paquets.

Exemple :

```nix
let
  projectTest = pkgs.writeShellApplication {
    name = "project-test";

    runtimeInputs = with pkgs; [
      nodejs
      corepack
    ];

    text = ''
      echo "Running project tests"
      pnpm test
    '';
  };
in
pkgs.mkShell {
  packages = [
    projectTest
    pkgs.nodejs
    pkgs.pnpm
  ];
}
```

La commande `project-test` est disponible dans l'environnement.

Cette approche est généralement préférable à la définition de fonctions shell directement dans `shellHook` lorsqu'une commande doit être réutilisable ou bénéficier d'un environnement d'exécution explicite.

### Alias dans `shellHook`

Les alias peuvent être définis dans `shellHook`.

```nix
pkgs.mkShell {
  packages = with pkgs; [
    git
    ripgrep
    fzf
  ];

  shellHook = ''
    alias gs='git status'
    alias gc='git commit'
    alias grep='rg'
  '';
}
```

Les alias ne sont toutefois pas des exécutables installés dans le `PATH`.

Ils dépendent du shell utilisé et de la manière dont le shell initialise ses alias.

Pour une commande qui doit fonctionner indépendamment du shell interactif, un script Nixpackagé est plus robuste.

### Fonctions shell

Il est possible de définir des fonctions dans `shellHook`.

```nix
pkgs.mkShell {
  shellHook = ''
    function croot() {
      cd "$(git rev-parse --show-toplevel)"
    }
  '';
}
```

La fonction est disponible dans la session interactive.

Comme pour les alias, elle n'est pas un exécutable autonome.

## Utiliser plusieurs fichiers Nix

### Séparer les responsabilités

Un flake peut devenir difficile à maintenir si toutes les définitions de l'environnement sont regroupées dans `flake.nix`.

Il est possible d'extraire les environnements dans des fichiers distincts.

Exemple :

```
.
├── flake.nix
└── nix/
    ├── devshells/
    │   ├── default.nix
    │   ├── frontend.nix
    │   └── backend.nix
    └── packages/
        └── project-tools.nix
```

Un fichier d'environnement peut retourner une fonction recevant `pkgs` :

```nix
# nix/devshells/frontend.nix
{ pkgs }:

pkgs.mkShell {
  packages = with pkgs; [
    nodejs
    pnpm
    typescript
  ];
}
```

Le flake l'importe et l'appelle :

```nix
devShells.${system}.frontend =
  import ./nix/devshells/frontend.nix {
    inherit pkgs;
  };
```

Cette organisation facilite la réutilisation et la maintenance.

### Partager des définitions

Les environnements peuvent partager des outils communs.

```nix
let
  commonPackages = with pkgs; [
    git
    nix
    jq
  ];

  commonShell = {
    packages = commonPackages;

    shellHook = ''
      echo "Development environment ready"
    '';
  };
in
{
  devShells.${system} = {
    default = pkgs.mkShell commonShell;

    frontend = pkgs.mkShell (commonShell // {
      packages = commonPackages ++ [
        pkgs.nodejs
        pkgs.pnpm
      ];
    });
  };
}
```

Attention : l'opérateur `//` remplace les attributs de même nom. Dans cet exemple, `packages` est redéfini dans le second ensemble, puis explicitement recomposé avec `commonPackages`.

## Environnements de développement par langage

### JavaScript et TypeScript

Exemple :

```nix
pkgs.mkShell {
  packages = with pkgs; [
    nodejs
    pnpm
    typescript
    eslint
    prettier
  ];

  shellHook = ''
    export NODE_ENV=development
  '';
}
```

Les versions de Node.js et des outils sont déterminées par la version de Nixpkgs sélectionnée dans le flake.

Il faut distinguer les outils système fournis par Nix et les dépendances applicatives gérées par le gestionnaire de paquets du projet.

Par exemple, `pnpm install` peut toujours être nécessaire pour installer les dépendances du projet dans `node_modules`.

### Python

Exemple :

```nix
pkgs.mkShell {
  packages = with pkgs; [
    python3
    uv
    ruff
    pyright
  ];
}
```

Nix fournit ici l'interpréteur et les outils de développement.

Les dépendances Python du projet peuvent être gérées par `uv`, Poetry ou un autre outil.

Une autre possibilité consiste à déclarer les dépendances Python directement dans Nix, par exemple avec `python3.withPackages`.

```nix
let
  python = pkgs.python3.withPackages (ps: with ps; [
    requests
    pytest
  ]);
in
pkgs.mkShell {
  packages = [
    python
  ];
}
```

Cette approche rend les dépendances Python elles-mêmes partie de l'environnement Nix.

### Rust

Exemple :

```nix
pkgs.mkShell {
  packages = with pkgs; [
    rustc
    cargo
    rustfmt
    clippy
    rust-analyzer
  ];
}
```

Pour un projet Rust, il est également possible d'utiliser `rustup`, ou de construire une chaîne Rust spécifique avec les outils fournis par Nixpkgs.

Le choix dépend notamment de la stratégie de gestion des toolchains et des composants du projet.

### C et C++

Exemple :

```nix
pkgs.mkShell {
  packages = with pkgs; [
    gcc
    gdb
    cmake
    ninja
    pkg-config
  ];

  buildInputs = with pkgs; [
    openssl
    zlib
  ];
}
```

Les outils de compilation sont exposés dans le `PATH`. Les bibliothèques déclarées sont accessibles aux outils de build.

### Nix

Un environnement de développement dédié à Nix peut contenir :

```nix
pkgs.mkShell {
  packages = with pkgs; [
    nix
    nixd
    nixfmt
    statix
    deadnix
    git
  ];
}
```

Ces outils couvrent notamment :

- l'exécution de commandes Nix ;
- l'analyse du langage ;
- le formatage ;
- la détection de mauvaises pratiques ;
- la détection de code inutilisé.

## Environnements de développement avec Flake Parts

### Présentation

Flake Parts permet d'organiser les sorties d'un flake avec un système de modules.

Les environnements `devShells` sont généralement déclarés dans `perSystem`.

Exemple :

```nix
{
  perSystem = { pkgs, ... }: {
    devShells.default = pkgs.mkShell {
      packages = with pkgs; [
        git
        nix
        nixfmt
      ];
    };
  };
}
```

L'avantage est de pouvoir séparer les environnements dans plusieurs modules Flake Parts.

### Organisation modulaire

Exemple d'arborescence :

```
.
├── flake.nix
└── flake-parts/
    ├── devshells.nix
    └── packages.nix
```

Le fichier principal :

```nix
{
  imports = [
    ./flake-parts/devshells.nix
    ./flake-parts/packages.nix
  ];
}
```

Le fichier `devshells.nix` :

```nix
{ ... }:

{
  perSystem = { pkgs, ... }: {
    devShells.default = pkgs.mkShell {
      packages = with pkgs; [
        git
        nix
        nixfmt
      ];
    };
  };
}
```

Chaque module contribue à la configuration globale du flake.

### Utiliser `flake-utils`

Une autre approche courante consiste à utiliser `flake-utils` pour générer les sorties pour plusieurs plateformes.

```nix
{
  inputs = {
    nixpkgs.url = "github:NixOS/nixpkgs/nixos-unstable";
    flake-utils.url = "github:numtide/flake-utils";
  };

  outputs = { nixpkgs, flake-utils, ... }:
    flake-utils.lib.eachDefaultSystem (system:
      let
        pkgs = nixpkgs.legacyPackages.${system};
      in
      {
        devShells.default = pkgs.mkShell {
          packages = with pkgs; [
            git
            nix
          ];
        };
      }
    );
}
```

Flake Parts et `flake-utils` répondent à des besoins similaires concernant la génération des sorties par plateforme, mais reposent sur des modèles d'organisation différents.

Il n'est généralement pas nécessaire de les utiliser simultanément.

## Utilisation avancée de `nix develop`

### Choisir une commande à exécuter

`nix develop` ouvre normalement un shell interactif. Il est également possible d'exécuter directement une commande dans l'environnement :

```sh
nix develop -c node --version
nix develop -c pnpm install
nix develop -c pnpm run build
```

La commande est exécutée dans l'environnement du `devShell`, puis le processus se termine.

Cette possibilité est utile dans les scripts d'automatisation et les pipelines CI.

### Sélectionner un environnement

Pour afficher les sorties disponibles :

```sh
nix flake show
```

Pour entrer dans un environnement nommé :

```sh
nix develop .#frontend
```

Pour utiliser le shell par défaut :

```sh
nix develop
```

La sélection peut également être faite depuis un autre répertoire en précisant le chemin du flake :

```sh
nix develop /chemin/vers/projet#frontend
```

### Environnement plus isolé avec `--pure`

Par défaut, `nix develop` conserve une partie de l'environnement du processus appelant.

L'option `--pure` permet de démarrer avec un environnement plus restreint :

```sh
nix develop --pure
```

Cette option est utile pour identifier les dépendances implicites à la machine hôte.

Un projet qui fonctionne uniquement parce qu'une variable d'environnement ou un outil installé globalement est disponible peut échouer dans un environnement plus isolé.

Il est possible de conserver explicitement certaines variables avec `--keep` :

```sh
nix develop --pure --keep SSH_AUTH_SOCK
```

Il faut toutefois éviter de conserver des variables sans nécessité : elles peuvent introduire des dépendances extérieures à l'environnement déclaré.

### Examiner l'environnement généré

La commande suivante affiche les informations d'environnement calculées pour le shell :

```sh
nix print-dev-env
```

Elle permet notamment d'inspecter les variables, les chemins et les éléments préparés par Nix.

Pour un flake précis :

```sh
nix print-dev-env .#frontend
```

Cette commande est utile pour comprendre ce que `mkShell` met effectivement à disposition.

## Intégration avec `direnv`

### Pourquoi utiliser `direnv`

`nix develop` nécessite une activation explicite de l'environnement.

`direnv` permet d'activer automatiquement un environnement lorsqu'un répertoire est ouvert dans un shell compatible.

Cette intégration est particulièrement pratique pour les projets qui possèdent leur propre flake.

### Configuration avec `.envrc`

À la racine du projet, créer un fichier `.envrc` :

```
use flake
```

Autoriser ensuite le fichier :

```
direnv allow
```

Lorsque le répertoire est ouvert, `direnv` active l'environnement défini par le flake.

En quittant le répertoire, il restaure l'environnement précédent.

### Sélectionner un environnement nommé

Pour activer un environnement autre que `default` :

```
use flake .#frontend
```

Cela permet d'associer un répertoire ou une configuration `direnv` à un environnement particulier.

### Avec `nix-direnv`

`nix-direnv` améliore l'intégration entre `direnv` et Nix.

Il apporte notamment une meilleure gestion du cache des environnements et évite certaines réévaluations inutiles.

Le fichier `.envrc` peut rester très simple :

```
use flake
```

L'utilisation de `direnv` et de `nix-direnv` est optionnelle. Le flake reste utilisable directement avec `nix develop`.

## Exemple complet : environnement Astro

Un projet Astro peut utiliser un `devShell` pour fournir Node.js, pnpm et les outils nécessaires au développement.

### Structure du projet

```
website/
├── flake.nix
├── flake.lock
├── package.json
├── pnpm-lock.yaml
├── astro.config.mjs
├── src/
└── .envrc
```

### `flake.nix`

```nix
{
  description = "Astro development environment";

  inputs.nixpkgs.url =
    "github:NixOS/nixpkgs/nixos-unstable";

  outputs = { nixpkgs, ... }:
    let
      systems = [
        "x86_64-linux"
        "aarch64-linux"
      ];

      forAllSystems = nixpkgs.lib.genAttrs systems;
    in
    {
      devShells = forAllSystems (system:
        let
          pkgs = nixpkgs.legacyPackages.${system};
        in
        {
          default = pkgs.mkShell {
            packages = with pkgs; [
              nodejs
              pnpm
              git
            ];

            shellHook = ''
              echo "Astro development environment"

              export NODE_ENV=development
            '';
          };
        }
      );
    };
}
```

### Utilisation

Initialiser le flake :

```sh
nix flake lock
```

Entrer dans l'environnement :

```sh
nix develop
```

Installer les dépendances du projet :

```sh
pnpm install
```

Démarrer le serveur de développement :

```sh
pnpm dev
```

Construire le site :

```sh
pnpm build
```

### Rôle respectif de Nix et de pnpm

Dans cet exemple, Nix et pnpm ont des responsabilités distinctes.

| Outil            | Responsabilité                                 |
| ---------------- | ---------------------------------------------- |
| Nix              | Fournir Node.js, pnpm et les outils système.   |
| `flake.lock`     | Fixer les révisions des dépendances Nix.       |
| `pnpm-lock.yaml` | Fixer les versions des dépendances JavaScript. |
| pnpm             | Installer et gérer les dépendances du projet.  |
| Astro            | Fournir le framework du site.                  |

Le flake ne remplace donc pas `pnpm-lock.yaml`. Les deux mécanismes de verrouillage sont complémentaires.

## Exemple complet : environnement pour un projet NixOS

Un dépôt qui contient une configuration NixOS peut fournir un environnement regroupant les outils nécessaires à son développement.

```nix
{
  description = "NixOS configuration development environment";

  inputs.nixpkgs.url =
    "github:NixOS/nixpkgs/nixos-unstable";

  outputs = { nixpkgs, ... }:
    let
      systems = [
        "x86_64-linux"
        "aarch64-linux"
      ];

      forAllSystems = nixpkgs.lib.genAttrs systems;
    in
    {
      devShells = forAllSystems (system:
        let
          pkgs = nixpkgs.legacyPackages.${system};
        in
        {
          default = pkgs.mkShell {
            packages = with pkgs; [
              nix
              nixd
              nixfmt
              statix
              deadnix
              git
              jq
            ];

            shellHook = ''
              echo "NixOS configuration development environment"
            '';
          };
        }
      );
    };
}
```

L'environnement fournit notamment :

- `nix` pour les commandes Nix ;
- `nixd` pour l'intégration avec les éditeurs ;
- `nixfmt` pour le formatage ;
- `statix` pour l'analyse statique ;
- `deadnix` pour détecter les éléments inutilisés ;
- `jq` pour manipuler les données JSON.

Les commandes de validation peuvent alors être exécutées depuis le shell :

```sh
nix flake check
nixfmt --check .
statix check
deadnix
```

## `mkShellNoCC`

### Différence avec `mkShell`

`mkShell` utilise par défaut l'environnement de compilation standard de Nixpkgs, qui inclut notamment une chaîne de compilation C/C++.

Pour un environnement qui ne nécessite pas ces outils, `mkShellNoCC` peut être préférable.

```sh
pkgs.mkShellNoCC {
  packages = with pkgs; [
    nodejs
    pnpm
    git
  ];
}
```

Cette variante évite d'ajouter automatiquement le compilateur C/C++ standard.

Elle est adaptée aux projets qui n'ont pas besoin de compiler de code natif.

Attention : certaines dépendances Node.js, Python ou d'autres écosystèmes peuvent nécessiter une compilation native. Dans ce cas, il faudra ajouter explicitement les outils nécessaires.

## Limites et points d'attention

### Le shell ne constitue pas un conteneur

`nix develop` fournit un environnement de développement, mais ne constitue pas une isolation de sécurité comparable à un conteneur.

Le processus conserve notamment l'accès au système de fichiers et aux ressources autorisées par l'utilisateur.

Pour isoler réellement un environnement d'exécution, il faut utiliser un mécanisme adapté, par exemple un conteneur ou une machine virtuelle.

### Le flake ne garantit pas à lui seul la reproductibilité complète

Le verrouillage de Nixpkgs avec `flake.lock` fixe les versions des paquets Nix utilisés.

Cependant, la reproductibilité globale dépend aussi :

- des dépendances applicatives ;
- des fichiers de verrouillage propres aux langages ;
- des scripts exécutés à l'activation ;
- des variables d'environnement ;
- des dépendances externes non déclarées.

Un environnement Nix reproductible est une base importante, mais ne suffit pas toujours à rendre l'ensemble du processus de développement déterministe.

## Bonnes pratiques

- Déclarer explicitement les outils nécessaires au projet dans `packages`.
- Réserver `nativeBuildInputs` et `buildInputs` aux besoins spécifiques de construction et de compilation.
- Utiliser `shellHook` pour une initialisation légère et non destructive.
- Extraire les environnements complexes dans des fichiers dédiés.
- Utiliser plusieurs sorties `devShells` lorsque les besoins diffèrent réellement.
- Conserver `flake.lock` dans le dépôt.
- Utiliser `nix develop --pure` pour détecter les dépendances implicites à l'environnement hôte.
- Éviter de mélanger la gestion des outils système et celle des dépendances applicatives sans raison.
- Ne pas considérer `nix develop` comme un mécanisme d'isolation de sécurité.

## Synthèse

`mkShell` constitue le mécanisme standard de Nixpkgs pour définir des environnements de développement.

Dans un flake, il est exposé via `devShells.<system>.<name>` et activé avec `nix develop`.

Les éléments essentiels à retenir sont :

| Élément                   | Utilité                                                       |
| ------------------------- | ------------------------------------------------------------- |
| `packages`                | Outils disponibles dans le `PATH`.                            |
| `nativeBuildInputs`       | Outils nécessaires à la construction sur la machine de build. |
| `buildInputs`             | Dépendances de compilation et bibliothèques.                  |
| `inputsFrom`              | Réutilisation des dépendances d'autres dérivations.           |
| `shellHook`               | Initialisation à l'entrée dans l'environnement.               |
| Variables d'environnement | Configuration du contexte de développement.                   |
| `mkShellNoCC`             | Variante sans chaîne de compilation C/C++ standard.           |
| `nix develop`             | Activation de l'environnement.                                |
| `direnv`                  | Activation automatique à l'entrée dans le répertoire.         |

Pour des projets simples, un unique `devShells.default` suffit souvent. Pour des dépôts plus complexes, plusieurs environnements spécialisés et des modules Flake Parts permettent de séparer les responsabilités et de mutualiser les définitions.

## Références documentaires

- [Nixpkgs Manual — `mkShell`](https://nixos.org/manual/nixpkgs/stable/?utm_source=chatgpt.com#sec-pkgs-mkShell)
- [Nixpkgs — `mkShell` source](https://github.com/NixOS/nixpkgs/blob/master/pkgs/build-support/mkshell/default.nix?utm_source=chatgpt.com)
- [Nix Reference Manual — `nix develop`](https://nix.dev/manual/nix/2.24/command-ref/new-cli/nix3-develop?utm_source=chatgpt.com)
- [Nix flakes](https://nix.dev/concepts/flakes.html?utm_source=chatgpt.com)
- [Flake Parts](https://flake.parts/?utm_source=chatgpt.com)
- [direnv](https://direnv.net/?utm_source=chatgpt.com)
- [nix-direnv](https://github.com/nix-community/nix-direnv?utm_source=chatgpt.com)
