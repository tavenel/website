---
license: © 2026 Tom Avenel under 󰵫  BY-SA 4.0
title: Devenv
type: cours
sidebar:
  order: 7
description: Environnements de développement avec devenv
---

## Positionnement de devenv

`devenv` est un outil qui utilise Nix pour décrire un environnement de développement complet. Il ne remplace ni Nix ni Nixpkgs : il fournit une couche spécialisée qui organise les fonctionnalités Nix autour des besoins d’un projet logiciel.

Un environnement peut notamment déclarer :

- les paquets disponibles dans le `PATH` ;
- les langages et leurs toolchains ;
- les variables d’environnement ;
- les fichiers à générer ;
- les scripts et tâches du projet ;
- les services comme PostgreSQL, Redis ou MySQL ;
- les processus applicatifs à lancer et superviser ;
- les tests et les hooks Git ;
- les conteneurs construits à partir de l’environnement.

La différence fondamentale avec un simple shell Nix est donc le niveau d’abstraction : `mkShell` fournit principalement un environnement de construction et d’exécution ; `devenv` ajoute un modèle de configuration orienté projet, avec des mécanismes intégrés pour orchestrer les outils et les services.&#x20;

## Architecture générale

Un projet `devenv` utilise principalement deux fichiers :

```
mon-projet/
├── devenv.nix
├── devenv.yaml
├── devenv.lock
└── ...
```

### `devenv.nix`

C’est le fichier principal de configuration. Il contient une fonction Nix qui retourne un ensemble d’options :

```nix
{ pkgs, ... }:

{
  packages = [
    pkgs.git
    pkgs.jq
  ];
}
```

La configuration est déclarative : elle décrit l’environnement souhaité, et `devenv` se charge de l’évaluer et de construire les éléments nécessaires.

Les arguments disponibles peuvent notamment inclure :

- `pkgs` : l’ensemble de paquets Nixpkgs ;
- `lib` : les fonctions utilitaires de Nixpkgs ;
- `config` : la configuration évaluée ;
- `inputs` : les dépendances déclarées dans les entrées de devenv.

La forme exacte des arguments dépend de la version et du contexte de configuration ; il est préférable de consulter les options documentées plutôt que de supposer qu’un argument est disponible dans tous les cas.

### `devenv.yaml`

Ce fichier déclare les entrées externes utilisées par le projet. Il sert notamment à référencer des flakes ou des configurations partagées.

Exemple minimal :

```yaml
inputs:
  nixpkgs:
    url: github:NixOS/nixpkgs/nixpkgs-unstable
```

`devenv` utilise ensuite ces entrées pour évaluer la configuration. Les versions résolues sont enregistrées dans `devenv.lock`.

### `devenv.lock`

Ce fichier verrouille les révisions des dépendances déclarées dans `devenv.yaml`.

Il joue un rôle analogue à `flake.lock` dans un projet utilisant directement les flakes :

- `devenv.yaml` déclare les dépendances ;
- `devenv.lock` en fixe les révisions ;
- `devenv.nix` décrit l’environnement à construire.

Il faut versionner ces fichiers avec le dépôt afin que les développeurs et la CI utilisent les mêmes dépendances.

## Installation et initialisation

Une installation classique, une fois Nix disponible :

```sh
nix profile install nixpkgs#devenv
```

Initialisation dans un dépôt existant :

```sh
cd mon-projet
devenv init
```

Cette commande crée les fichiers de base. La configuration peut ensuite être modifiée dans `devenv.nix`.

Les commandes principales sont :

| Commande           | Fonction                                     |
| ------------------ | -------------------------------------------- |
| `devenv init`      | Initialise une configuration                 |
| `devenv shell`     | Entre dans l’environnement                   |
| `devenv up`        | Démarre les processus déclarés               |
| `devenv down`      | Arrête les processus lancés en arrière-plan  |
| `devenv tasks run` | Exécute une ou plusieurs tâches              |
| `devenv test`      | Exécute les vérifications de l’environnement |
| `devenv search`    | Recherche des paquets et options             |
| `devenv update`    | Met à jour les entrées verrouillées          |
| `devenv info`      | Affiche des informations sur l’environnement |
| `devenv eval`      | Évalue une option ou un attribut             |
| `devenv build`     | Construit un attribut                        |
| `devenv repl`      | Ouvre un REPL Nix                            |

## Déclarer les paquets

L’option `packages` ajoute des paquets à l’environnement et rend leurs exécutables disponibles dans le `PATH`.

```nix
{ pkgs, ... }:

{
  packages = with pkgs; [
    git
    ripgrep
    fd
    fzf
    jq
    tree
    curl
  ];
}
```

Il est possible d’utiliser directement `pkgs` pour sélectionner une version précise :

```nix
{
  packages = [
    pkgs.nodejs_22
    pkgs.pnpm
    pkgs.python312
  ];
}
```

Les paquets peuvent fournir des exécutables, des bibliothèques et des fichiers d’en-tête. `devenv` gère leur intégration dans l’environnement du shell.&#x20;

### Différence entre paquets et langages

Deux approches sont possibles :

1. Ajouter explicitement les outils avec `packages`.
2. Utiliser les modules `languages` de devenv.

La première approche est directe et laisse le choix des paquets à la configuration.

La seconde utilise des modules spécialisés qui peuvent configurer plusieurs éléments d’un langage : compilateur ou runtime, gestionnaire de paquets, outils de développement, etc.

## Configurer les langages

Les modules `languages` constituent l’une des principales abstractions de devenv.

Exemple pour JavaScript :

```nix
{
  languages.javascript = {
    enable = true;
  };
}
```

Exemple pour Python :

```nix
{
  languages.python = {
    enable = true;
    version = "3.12";
  };
}
```

Exemple pour Rust :

```nix
{
  languages.rust = {
    enable = true;
    channel = "stable";
  };
}
```

Ces modules permettent de configurer les toolchains sans devoir assembler manuellement tous les paquets nécessaires.

Les options disponibles dépendent du langage. Il faut donc consulter la documentation spécifique du module concerné : certains proposent le choix d’une version, d’un gestionnaire de paquets, d’un compilateur ou d’outils complémentaires.

La liste des langages pris en charge est importante et comprend notamment JavaScript, TypeScript, Python, Rust, Go, C, C++, Java, Ruby, PHP et Nix.&#x20;

### Quand préférer `packages`

Un module de langage est intéressant lorsque la configuration standard de devenv correspond aux besoins du projet.

`packages` reste préférable lorsque :

- un outil isolé doit simplement être ajouté ;
- une version ou une variante particulière d’un paquet est nécessaire ;
- le projet utilise une toolchain non couverte par un module ;
- la configuration doit rester très explicite.

Les deux mécanismes peuvent être combinés.

## Variables d’environnement et fichiers

Un environnement de développement doit souvent définir des variables spécifiques au projet.

Exemple :

```nix
{
  env = {
    NODE_ENV = "development";
    PROJECT_ROOT = "$DEVENV_ROOT";
    LOG_LEVEL = "debug";
  };
}
```

Les variables déclarées dans `env` sont disponibles dans le shell et dans les processus de l’environnement.

Il est également possible de créer des fichiers de configuration ou des fichiers d’environnement à partir de la configuration Nix. Cela permet, par exemple, de générer un fichier de configuration local à partir de valeurs déclarées dans `devenv.nix`.

Il faut distinguer les valeurs reproductibles des secrets :

- les chemins, options et paramètres non sensibles peuvent être déclarés dans Nix ;
- les mots de passe, clés privées et tokens ne doivent pas être écrits en clair dans un fichier versionné.

Pour la gestion des secrets, devenv propose une intégration avec SecretSpec. Celle-ci permet de déclarer la manière dont les secrets sont consommés sans les incorporer directement dans la configuration.&#x20;

## Scripts

Les scripts permettent de déclarer des commandes propres au projet.

Exemple :

```nix
{ pkgs, ... }:

{
  scripts.hello.exec = ''
    echo "Hello from devenv"
  '';
}
```

Une fois l’environnement activé :

```sh
hello
```

Le script devient une commande disponible dans le shell.

Un autre exemple :

```nix
{
  scripts.check.exec = ''
    echo "Running project checks"
    npm run lint
    npm run test
  '';
}
```

Les scripts sont particulièrement utiles pour fournir une interface homogène aux développeurs : au lieu de mémoriser plusieurs commandes, le projet expose des commandes nommées.

Il est possible de les utiliser pour les opérations courantes :

- lancer le serveur de développement ;
- exécuter les tests ;
- formater le code ;
- générer la documentation ;
- effectuer des vérifications avant commit.

## Tâches

Les tâches (`tasks`) vont plus loin que les scripts.

Un script expose une commande. Une tâche permet de décrire une opération dans un graphe d’exécution, avec des dépendances et des possibilités d’exécution parallèle.

Exemple :

```nix
{
  tasks = {
    "app:lint".exec = "npm run lint";
    "app:test".exec = "npm run test";
    "app:build".exec = "npm run build";
  };
}
```

Exécution d’une tâche :

```sh
devenv tasks run app:lint
```

Il est également possible de lancer toutes les tâches d’un espace de noms :

```sh
devenv tasks run app
```

### Dépendances entre tâches

Les tâches peuvent dépendre les unes des autres :

```nix
{
  tasks = {
    "app:lint".exec = "npm run lint";

    "app:test" = {
      exec = "npm run test";
      after = [ "app:lint" ];
    };

    "app:build" = {
      exec = "npm run build";
      after = [ "app:test" ];
    };
  };
}
```

Cette déclaration décrit un ordre logique :

```
lint → test → build
```

Les tâches peuvent ainsi être organisées en graphes, et devenv peut exécuter en parallèle les opérations indépendantes.

Les options `before`, `after` et `wantedBy` permettent de définir les relations entre tâches et processus. Les modes d’exécution (`single`, `before`, `after`, `all`) déterminent quelle partie du graphe doit être exécutée.&#x20;

## Services

Une fonctionnalité importante de devenv est la déclaration de services de développement.

Un service est une abstraction de plus haut niveau qu’un processus. Il représente un logiciel courant, comme PostgreSQL ou Redis, avec une configuration spécialisée.

Exemple :

```nix
{
  services.postgres = {
    enable = true;

    initialDatabases = [
      { name = "app"; }
    ];
  };

  services.redis.enable = true;
}
```

Les services peuvent être démarrés avec :

```sh
devenv up
```

Ils sont intégrés au gestionnaire de processus de devenv.

### Exemple PostgreSQL

```nix
{ pkgs, ... }:

{
  services.postgres = {
    enable = true;
    package = pkgs.postgresql_17;

    initialDatabases = [
      { name = "mydb"; }
    ];
  };
}
```

La configuration peut aller plus loin : extensions, paramètres du serveur, script d’initialisation et autres options propres au service.

L’état persistant des services est conservé dans des répertoires gérés par devenv. Une modification de certaines options d’initialisation ne modifie pas nécessairement une base déjà créée : il faut alors traiter explicitement son état persistant.&#x20;

### Services ou processus ?

Un service est adapté lorsqu’un module devenv existe pour le logiciel concerné.

Un processus est plus générique : il permet de lancer n’importe quelle commande.

Par exemple :

```nix
{
  processes.web.exec = "npm run dev";
}
```

La distinction est similaire à celle entre une définition spécialisée d’un service et le lancement manuel d’un programme.

## Gestion des processus

Les processus (`processes`) permettent de déclarer les programmes qui composent l’environnement de développement.

Exemple :

```nix
{
  processes = {
    frontend.exec = "npm run dev";
    backend.exec = "npm run start";
  };
}
```

Ils sont lancés avec :

```sh
devenv up
```

Le gestionnaire de processus intégré prend en charge plusieurs mécanismes :

- démarrage et arrêt des processus ;
- gestion des dépendances ;
- supervision et politiques de redémarrage ;
- vérifications de disponibilité ;
- surveillance de fichiers ;
- gestion de certains ports et activation par socket.

Les processus peuvent donc représenter une application composée de plusieurs éléments qui doivent fonctionner simultanément.&#x20;

### Dépendances entre processus

Un processus peut dépendre d’un autre.

Exemple conceptuel :

```nix
{
  processes.api = {
    exec = "npm run start";
  };

  processes.worker = {
    exec = "npm run worker";
  };
}
```

Les relations de dépendance permettent de contrôler l’ordre de démarrage et d’attendre qu’un service soit effectivement prêt avant de lancer un autre élément.

C’est utile pour les environnements intégrant une base de données, une API, un worker et un frontend.

## Hooks Git et tests

Devenv peut intégrer des hooks Git et des vérifications automatisées.

Les hooks permettent d’exécuter certaines opérations à des moments précis du cycle Git, par exemple avant un commit.

Les cas d’usage classiques sont :

- formatage automatique ;
- lint ;
- vérification de fichiers ;
- contrôle de conventions ;
- détection de problèmes avant commit.

Les tests peuvent être intégrés à l’environnement, notamment pour vérifier que les processus et les dépendances nécessaires sont correctement configurés.

La commande :

```sh
devenv test
```

permet d’exécuter les vérifications déclarées pour l’environnement. Elle est particulièrement utile dans une CI, afin de vérifier que la configuration du projet reste fonctionnelle.&#x20;

## Composition et réutilisation

La configuration peut être organisée en plusieurs fichiers, puis composée.

Une configuration simple peut rester dans `devenv.nix`. Pour un projet plus important, il est possible de séparer les responsabilités :

```
.
├── devenv.nix
├── devenv.yaml
├── devenv.lock
└── devenv/
    ├── languages.nix
    ├── packages.nix
    ├── services.nix
    ├── tasks.nix
    └── processes.nix
```

Le fichier principal importe les autres modules :

```nix
{ ... }:

{
  imports = [
    ./devenv/languages.nix
    ./devenv/packages.nix
    ./devenv/services.nix
    ./devenv/tasks.nix
    ./devenv/processes.nix
  ];
}
```

Cette organisation repose sur le système de modules de devenv. Elle permet de factoriser des aspects communs et de composer des environnements entre plusieurs répertoires ou dépôts.

Les profils permettent également de définir des variantes d’environnement, par exemple un profil backend, frontend ou testing.&#x20;

## Intégration avec direnv

`devenv shell` permet d’activer explicitement l’environnement.

Pour l’activer automatiquement en entrant dans le répertoire du projet, devenv peut être utilisé avec `direnv`.

Un fichier `.envrc` peut contenir :

```
use devenv
```

Puis :

```
direnv allow
```

L’environnement est alors activé lors de l’entrée dans le répertoire.

Cette intégration est particulièrement pratique pour passer régulièrement d’un dépôt à un autre.

Il faut toutefois distinguer les deux outils :

- `devenv` définit et construit l’environnement ;
- `direnv` détecte le changement de répertoire et active l’environnement correspondant.

Devenv dispose également de mécanismes d’activation et de rechargement de shell qui réduisent le besoin d’ajouter des outils externes selon le flux de travail choisi.&#x20;

## Utiliser devenv avec des flakes

Il existe deux manières principales d’utiliser devenv.

### Utilisation native, sans flake de projet

C’est l’approche la plus directe :

```
mon-projet/
├── devenv.nix
├── devenv.yaml
└── devenv.lock
```

Les commandes sont exécutées avec le CLI dédié :

```sh
devenv shell
devenv up
devenv tasks run app:test
```

Dans cette approche, devenv gère lui-même les entrées et leur verrouillage.

Elle est recommandée par la documentation de devenv pour la plupart des projets qui cherchent avant tout à disposer d’un environnement de développement.&#x20;

### Intégration dans un flake existant

Devenv peut également être intégré à un flake Nix existant et exposé comme un `devShell`.

Cette approche permet de conserver une architecture centrée sur les flakes et de consommer l’environnement depuis les outputs du flake.

Elle est pertinente lorsque :

- le projet possède déjà un flake ;
- d’autres flakes doivent consommer les outputs du projet ;
- l’environnement de développement doit s’inscrire dans une architecture Nix plus large ;
- les contraintes de l’évaluation par flakes sont maîtrisées.

Il faut cependant noter que l’intégration via flake peut limiter certaines fonctionnalités et performances par rapport au CLI natif de devenv. La documentation officielle recommande donc de choisir le CLI natif sauf besoin explicite d’intégration avec un flake.&#x20;

### Un point architectural important

`devenv` et les flakes ne sont pas deux alternatives exclusives.

- Nix fournit le langage, les dérivations et les mécanismes de construction.
- Les flakes fournissent un modèle standardisé d’entrées, de verrouillage et d’outputs.
- devenv fournit un modèle spécialisé pour décrire et orchestrer des environnements de développement.

Il est donc possible d’utiliser devenv dans un écosystème Nix basé sur les flakes, mais il faut choisir consciemment le mode d’intégration.

## Exemple complet : environnement Astro

Un projet Astro nécessite généralement Node.js, un gestionnaire de paquets et les outils du projet. Les dépendances applicatives restent gérées par le gestionnaire du projet (`pnpm`, `npm` ou `yarn`) ; devenv fournit la toolchain et les outils système.

Exemple avec Node.js 22 et pnpm :

```nix
{ pkgs, ... }:

{
  packages = with pkgs; [
    nodejs_22
    pnpm
    git
  ];

  env = {
    NODE_ENV = "development";
  };

  scripts = {
    dev.exec = "pnpm astro dev";
    build.exec = "pnpm astro build";
    preview.exec = "pnpm astro preview";
    check.exec = ''
      pnpm astro check
      pnpm lint
    '';
  };

  tasks = {
    "site:install".exec = "pnpm install --frozen-lockfile";

    "site:check" = {
      exec = "pnpm astro check";
      after = [ "site:install" ];
    };

    "site:build" = {
      exec = "pnpm astro build";
      after = [ "site:check" ];
    };
  };
}
```

Les commandes sont ensuite accessibles dans le shell :

```sh
devenv shell

dev
build
preview
check
```

Les tâches peuvent être exécutées indépendamment :

```sh
devenv tasks run site:install
devenv tasks run site:check
devenv tasks run site:build
```

Le choix de `pnpm install --frozen-lockfile` est important : il demande au gestionnaire de paquets de respecter le lockfile du projet au lieu de le modifier implicitement.

Une autre possibilité consiste à déclarer le module de langage JavaScript de devenv (`languages.javascript.enable = true`) plutôt qu’à ajouter explicitement Node.js et pnpm dans `packages`. Il faut alors configurer les options correspondant aux versions et au gestionnaire de paquets souhaités.

## Exemple complet : dépôt de configuration NixOS

Pour un dépôt qui contient une configuration NixOS, l’environnement doit plutôt fournir les outils de validation, de formatage et d’inspection Nix.

```nix
{ pkgs, ... }:

{
  packages = with pkgs; [
    nix
    nixfmt
    statix
    deadnix
    git
    jq
  ];

  scripts = {
    fmt.exec = "nixfmt .";

    lint.exec = ''
      statix check .
      deadnix .
    '';

    check.exec = ''
      nix flake check
      statix check .
      deadnix .
    '';
  };

  tasks = {
    "nix:format".exec = "nixfmt .";
    "nix:lint".exec = "statix check . && deadnix .";
    "nix:check".exec = "nix flake check";
  };
}
```

Ce type d’environnement peut être utilisé depuis le dépôt commun aux machines, indépendamment de la machine cible.

Il est important de distinguer :

- les outils nécessaires pour développer et valider le flake ;
- les paquets installés sur les machines par la configuration NixOS ;
- les outils nécessaires à la construction ou au déploiement des systèmes.

Le fait qu’un paquet soit présent dans `devenv.nix` ne signifie pas qu’il sera installé sur les machines configurées par le flake.

## Utilisation de conteneurs

Devenv dispose également de fonctionnalités de construction et d’exécution de conteneurs OCI à partir de l’environnement déclaré.

Cela permet de réutiliser une partie de la définition Nix pour produire un environnement conteneurisé, sans devoir maintenir indépendamment une liste de paquets dans un Dockerfile.

Les commandes de gestion des conteneurs sont exposées par le CLI, notamment :

```sh
devenv container build
devenv container run
```

La disponibilité et les modalités exactes dépendent de la configuration de l’environnement et du backend utilisé.&#x20;

Un conteneur construit à partir de devenv peut être intéressant pour exécuter des outils de développement ou une CI dans un environnement contrôlé. Il ne faut toutefois pas confondre :

- **environnement reproductible** : versions et dépendances décrites par Nix ;
- **conteneur** : isolation et distribution d’un système de fichiers et de processus ;
- **sandbox de sécurité** : restrictions explicites sur les accès, les capacités et les ressources.

La présence d’un conteneur ne garantit pas à elle seule une isolation de sécurité suffisante. Les accès au dépôt, au socket Docker, au réseau, aux credentials et au système hôte doivent être définis séparément.

## Bonnes pratiques

### Versionner la configuration

Conserver dans Git :

- `devenv.nix` ;
- `devenv.yaml` ;
- `devenv.lock` ;
- les fichiers de configuration non sensibles nécessaires au projet.

Le lockfile est essentiel pour stabiliser les dépendances externes.

### Distinguer outils et dépendances applicatives

Les outils système et les toolchains appartiennent à devenv. Les dépendances de l’application restent gérées par l’écosystème du langage.

Pour un projet Node.js, par exemple :

- Node.js et les outils système : devenv ;
- dépendances JavaScript : `package.json` et `pnpm-lock.yaml`.

Cette séparation évite de dupliquer la gestion des dépendances.

### Éviter les scripts monolithiques

Les scripts doivent exposer des opérations simples et compréhensibles. Les tâches sont préférables lorsque des dépendances ou un ordre d’exécution sont nécessaires.

### Ne pas confondre devenv et NixOS

Devenv configure un environnement de développement associé à un projet. Il ne remplace pas :

- la configuration système NixOS ;
- Home Manager ;
- la gestion des services système ;
- la configuration du poste de travail.

### Ne pas mettre les secrets dans Nix

Les valeurs sensibles ne doivent pas être écrites en clair dans `devenv.nix`, `devenv.yaml` ou un fichier versionné. Utiliser un mécanisme dédié aux secrets.

## Différences entre devenv et `mkShell` dans un flake

`mkShell` et devenv permettent tous les deux de construire un environnement de développement à partir de Nixpkgs. Ils ne se situent cependant pas au même niveau d’abstraction.

### Rappel `mkShell`

Dans un flake, un environnement `mkShell` est généralement déclaré dans `devShells` :

```nix
{
  description = "Astro development environment";

  inputs.nixpkgs.url = "github:NixOS/nixpkgs/nixos-unstable";

  outputs = { self, nixpkgs }:
    let
      system = "x86_64-linux";
      pkgs = import nixpkgs { inherit system; };
    in
    {
      devShells.${system}.default = pkgs.mkShell {
        packages = with pkgs; [
          nodejs_22
          pnpm
          git
        ];

        shellHook = ''
          export NODE_ENV=development
          echo "Astro development environment"
        '';
      };
    };
}
```

L'environnement est activé avec :

```sh
nix develop
```

`mkShell` fournit principalement :

- une liste de paquets ;
- des variables d'environnement ;
- un `shellHook` exécuté à l'entrée dans le shell ;
- des mécanismes de composition avec d'autres dérivations via `inputsFrom`.

C'est une solution volontairement simple, construite autour des mécanismes de dérivation de Nixpkgs.

### Comparaison fonctionnelle

| Fonctionnalité                     | `mkShell`             | devenv                                         |
| ---------------------------------- | --------------------- | ---------------------------------------------- |
| Paquets Nixpkgs                    | Oui                   | Oui                                            |
| Variables d'environnement          | Oui                   | Oui                                            |
| Initialisation du shell            | `shellHook`           | Options dédiées                                |
| Configuration des langages         | Manuelle              | Modules `languages`                            |
| Scripts nommés                     | À définir soi-même    | Intégrés                                       |
| Tâches et dépendances              | À construire soi-même | Intégrées                                      |
| Services préconfigurés             | À configurer soi-même | Modules `services`                             |
| Gestion de processus               | À configurer soi-même | Intégrée                                       |
| Supervision et readiness probes    | À construire soi-même | Intégrées                                      |
| Hooks Git                          | À assembler           | Intégration disponible                         |
| Tests de l'environnement           | À assembler           | `devenv test`                                  |
| Gestion des secrets                | À assembler           | Intégration SecretSpec                         |
| Profils d'environnement            | À construire soi-même | Intégrés                                       |
| Conteneurs OCI                     | À construire soi-même | Fonctionnalités dédiées                        |
| Composition de configurations      | Nix/modules           | Imports et mécanismes dédiés                   |
| Intégration native avec les flakes | Native                | Possible, mais moins complète que le CLI dédié |

### Différence de philosophie

`mkShell`: **assembler soi-même un environnement**.

Avec `mkShell`, la configuration reste proche de Nixpkgs et des dérivations.

Par exemple, pour lancer PostgreSQL, Redis et une application web, il faut assembler les paquets, écrire les scripts de démarrage, gérer les processus, définir les dépendances et prévoir leur arrêt.

C'est parfaitement réalisable en Nix, mais cela nécessite de construire soi-même les abstractions.

**devenv : déclarer un environnement de projet**

Avec devenv, les concepts courants du développement logiciel sont directement représentés par des options :

```nix
{
  languages.javascript.enable = true;

  services.postgres.enable = true;

  processes.frontend.exec = "npm run dev";

  tasks."app:test".exec = "npm test";
}
```

La configuration exprime davantage l'intention : un langage, un service, un processus et une tâche.

Devenv fournit ensuite les mécanismes nécessaires pour les assembler et les exécuter.

### Différence d'intégration avec les flakes

C'est un point particulièrement important dans une architecture déjà organisée autour des flakes.

Avec `mkShell`, l'environnement est directement un output standard du flake :

```nix
devShells.${system}.default = pkgs.mkShell {
  packages = [ pkgs.git ];
};
```

Il peut être consommé directement par les outils Nix :

```sh
nix develop
```

Avec devenv, deux modes sont possibles :

- le CLI natif, avec `devenv.nix`, `devenv.yaml` et `devenv.lock` ;
- l'intégration dans un flake, qui expose la configuration devenv comme un `devShell`.

Le CLI natif offre davantage de fonctionnalités spécifiques à devenv, notamment son modèle de configuration, son cache d'évaluation et ses mécanismes de gestion de processus. L'intégration par flake est utile lorsqu'il est important de conserver un point d'entrée unique dans un écosystème de flakes, mais elle comporte certaines limitations.&#x20;

### Quel choix pour quel besoin ?

| Situation                                                      | Choix adapté                          |
| -------------------------------------------------------------- | ------------------------------------- |
| Quelques outils dans un shell                                  | `mkShell`                             |
| Environnement Nix simple et autonome                           | `mkShell`                             |
| Projet avec plusieurs langages                                 | devenv                                |
| Projet avec base de données et services locaux                 | devenv                                |
| Plusieurs processus à lancer simultanément                     | devenv                                |
| Tâches avec dépendances et exécution parallèle                 | devenv                                |
| Environnement de développement très personnalisé en Nix        | `mkShell` ou devenv                   |
| Projet qui doit exposer un `devShell` standard dans son flake  | `mkShell`, ou devenv intégré au flake |
| Projet nécessitant des profils, des tests et une orchestration | devenv                                |

### Synthèse

`mkShell` est une abstraction minimale de Nixpkgs pour créer un environnement de développement. Il est simple, flexible et s'intègre naturellement dans les flakes. Il convient particulièrement bien lorsque les besoins se limitent à installer des outils et à définir quelques variables ou hooks.

Devenv est une couche supplémentaire orientée développement. Il devient intéressant lorsque l'environnement ne se limite plus à un ensemble de paquets, mais comprend aussi des services, plusieurs processus, des tâches, des tests, des profils et des mécanismes de composition.

**Le choix ne porte donc pas sur la puissance de Nix, mais sur le niveau d'abstraction souhaité :**

- `mkShell` laisse construire les abstractions nécessaires ;
- devenv fournit directement un ensemble d'abstractions dédiées au développement.

## Références documentaires

- [Documentation officielle de devenv](https://devenv.sh/?utm_source=chatgpt.com)
- [Guide d'intégration avec les flakes](https://devenv.sh/guides/using-with-flakes/?utm_source=chatgpt.com)
- [Documentation des services](https://devenv.sh/services/?utm_source=chatgpt.com)
- [Documentation des processus](https://devenv.sh/processes/?utm_source=chatgpt.com)
- [Documentation des tâches](https://devenv.sh/tasks/?utm_source=chatgpt.com)
- [Documentation de `mkShell` dans Nixpkgs](https://nixos.org/manual/nixpkgs/stable/?utm_source=chatgpt.com#sec-pkgs-mkShell)
