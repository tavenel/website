---
license: © 2026 Tom Avenel under 󰵫  BY-SA 4.0
title: Nix flakes
type: cours
sidebar:
  order: 3
description: Nix flakes - architecture, sémantique et fonctionnalités avancées
---

## Présentation

Les flakes sont souvent présentés comme un simple remplacement de `shell.nix`, une version améliorée de `default.nix` ou un mécanisme de verrouillage des dépendances. Cette vision est réductrice.

**Un flake est une interface standardisée et adressable par contenu permettant de décrire, d’identifier, de composer et de consommer des projets Nix.**

Il fournit une frontière reproductible autour d’un projet Nix, de ses dépendances sources et de ses sorties publiques.

Plusieurs distinctions sont essentielles :

- Un flake n’est pas un bac à sable d’évaluation Nix.
- Un flake n’est pas nécessairement un paquet.
- Un flake ne décrit pas obligatoirement un environnement de développement.
- Un flake ne garantit pas, à lui seul, la reproductibilité de ses sorties.
- Un flake n’est pas un mécanisme de déploiement.
- Un flake n’est pas intrinsèquement lié à NixOS.

Ces distinctions permettent de comprendre des usages bien plus avancés que `nix develop` ou `nixos-rebuild`.

## Qu’est-ce qu’un flake exactement ?

Un flake repose sur trois éléments :

- Un arbre de sources.
- Une déclaration de dépendances.
- Un ensemble de sorties exportées.

Le point d’entrée conventionnel est le fichier `flake.nix`.

Exemple minimal :

```nix
{
  description = "Mon projet Nix";

  inputs = {
    nixpkgs.url = "github:NixOS/nixpkgs/nixos-unstable";
  };

  outputs = { self, nixpkgs }: {
    packages.x86_64-linux.default =
      nixpkgs.legacyPackages.x86_64-linux.hello;
  };
}
```

Conceptuellement, `outputs` est une fonction :

```nix
outputs = inputs: {
  # Interface exportée
};
```

Le mécanisme des flakes lui fournit les arguments d’entrée, puis évalue cette fonction. L’ensemble d’attributs obtenu constitue l’API publique du flake.

Les noms de sorties sont des conventions interprétées par les commandes Nix et par les consommateurs. Un flake n’a pas besoin d’exposer toutes les catégories de sorties.

Par exemple :

```bash
nix build
nix develop
nix run
nix flake check
nix flake show
```

Chaque commande recherche des sorties correspondant à une structure particulière.

Un flake peut également exposer des attributs arbitraires, destinés à être consommés par d’autres flakes ou par des outils personnalisés.

On peut donc considérer un flake comme un module doté d’une interface standard :

```text
                  flake.nix
                      |
             +--------+--------+
             |                 |
           inputs            outputs
             |                 |
       dépendances        API publique
             |                 |
       nixpkgs, etc.      packages
                          apps
                          devShells
                          nixosConfigurations
                          homeConfigurations
                          overlays
                          templates
                          checks
```

## Les entrées : un graphe de dépendances

L’un des aspects les plus puissants des flakes est leur modèle de dépendances.

```nix
{
  inputs = {
    nixpkgs.url = "github:NixOS/nixpkgs/nixos-unstable";

    flake-parts.url = "github:hercules-ci/flake-parts";

    home-manager = {
      url = "github:nix-community/home-manager";
      inputs.nixpkgs.follows = "nixpkgs";
    };

    my-tool = {
      url = "github:someone/my-tool";
      inputs.nixpkgs.follows = "nixpkgs";
    };
  };
}
```

Cette déclaration ne se contente pas de référencer quatre dépendances : elle définit un graphe de dépendances.

Sans `follows`, Home Manager peut apporter sa propre entrée nixpkgs, tout comme un autre flake. Le graphe peut alors ressembler à ceci :

```text
mon-flake
├── nixpkgs A
├── home-manager
│   └── nixpkgs B
└── my-tool
    └── nixpkgs C
```

Avec `follows` :

```text
mon-flake
├── nixpkgs A
├── home-manager
│   └── nixpkgs A
└── my-tool
    └── nixpkgs A
```

Cela permet notamment :

- D’éviter la duplication inutile des entrées.
- De rendre les versions des dépendances plus cohérentes.
- De réduire la complexité d’évaluation et de maintenance.
- De faciliter la cohérence entre les paquets et les modules utilisant nixpkgs.

`follows` n’est toutefois pas toujours souhaitable. Certaines dépendances ont volontairement besoin d’une version différente de nixpkgs.

### `follows` : partager une dépendance dans le graphe

`follows` indique qu’une entrée doit réutiliser une autre entrée du graphe, au lieu de résoudre sa propre référence indépendamment.

Cette fonctionnalité peut également s’appliquer à des entrées imbriquées. Elle permet donc d’agir sur le graphe de dépendances transitives, et pas uniquement sur les dépendances directes.

### `flake.lock` : verrouiller le graphe de dépendances

Le fichier de verrouillage n’est pas simplement une liste de commits Git épinglés. Il représente le graphe de dépendances résolu.

Exemple simplifié :

```json
{
  "nodes": {
    "nixpkgs": {
      "locked": {
        "type": "github",
        "owner": "NixOS",
        "repo": "nixpkgs",
        "rev": "abc123...",
        "narHash": "sha256-..."
      },
      "original": {
        "type": "github",
        "owner": "NixOS",
        "repo": "nixpkgs",
        "ref": "nixos-unstable"
      }
    }
  },
  "root": "root"
}
```

La distinction entre `original` et `locked` est importante :

- `original` décrit la référence demandée.
- `locked` décrit la référence effectivement résolue.

Le champ `narHash` identifie le contenu de l’arbre de sources selon sa représentation NAR.

Le lockfile épingle donc non seulement une révision de dépôt, mais également le contenu source récupéré.

C’est ce qui rend la résolution des dépendances d’un flake nettement plus prévisible qu’un ensemble de références Git non contraintes.

### Les entrées ne sont pas limitées aux dépôts Git

Les entrées d’un flake peuvent désigner différentes sources :

```nix
inputs = {
  nixpkgs.url = "github:NixOS/nixpkgs/nixos-unstable";

  my-config.url = "path:../my-config";

  remote-config.url = "git+https://example.org/config.git";

  source.url = "github:owner/project?dir=nix";

  archive.url = "tarball+https://example.org/source.tar.gz";
};
```

Une entrée peut elle-même être un flake ou un simple arbre de sources Nix.

Les flakes constituent ainsi un mécanisme général de composition des dépendances, et pas uniquement une interface pour le gestionnaire de paquets.

## `self` : un flake est également sa propre dépendance

L’argument `self` représente le flake lui-même, notamment ses sorties et les informations relatives à ses sources.

Les sorties peuvent donc se référencer mutuellement :

```nix
{
  outputs = { self, nixpkgs, ... }: {
    packages.x86_64-linux.default =
      self.packages.x86_64-linux.my-tool;

    packages.x86_64-linux.my-tool =
      nixpkgs.legacyPackages.x86_64-linux.hello;
  };
}
```

Cela permet, par exemple, de définir une configuration NixOS qui utilise un paquet fourni par le même flake :

```nix
nixosConfigurations.my-machine =
  nixpkgs.lib.nixosSystem {
    system = "x86_64-linux";

    modules = [
      ./hosts/my-machine

      {
        environment.systemPackages = [
          self.packages.x86_64-linux.my-tool
        ];
      }
    ];
  };
```

La configuration NixOS consomme alors le paquet exposé par le flake sans avoir besoin de connaître les détails de sa construction.

### Références entre sorties et récursivité

Les sorties peuvent se référencer mutuellement pour former une interface cohérente :

```nix
{
  packages.x86_64-linux.my-tool = ...;

  apps.x86_64-linux.my-tool = {
    type = "app";
    program =
      "${self.packages.x86_64-linux.my-tool}/bin/my-tool";
  };

  devShells.x86_64-linux.default =
    pkgs.mkShell {
      inputsFrom = [
        self.packages.x86_64-linux.my-tool
      ];
    };
}
```

Le paquet, l’application et l’environnement de développement dérivent ainsi d’une même définition sous-jacente.

Les ensembles d’attributs récursifs sont évalués de manière paresseuse, mais cela ne rend pas les cycles de dépendances valides : un cycle effectivement évalué provoquera toujours une erreur.

## Les sorties arbitraires : les flakes comme API Nix

Les flakes sont souvent présentés comme s’ils devaient obligatoirement exposer un schéma fixe :

```nix
{
  packages = {};
  devShells = {};
  nixosConfigurations = {};
  homeConfigurations = {};
}
```

Ce n’est pas le cas.

**Les sorties d’un flake sont fondamentalement un ensemble d’attributs Nix arbitraire.**

Les noms de sorties standard sont des conventions reconnues par certaines commandes Nix.

Un flake peut donc exposer ses propres attributs :

```nix
{
  myCustomAPI = {
    version = "1.0";

    configuration = {
      foo = true;
      bar = 42;
    };
  };

  myInfrastructure = {
    # Valeurs Nix arbitraires
  };
}
```

Cette structure est valide. L’interface en ligne de commande standard ne saura pas nécessairement construire ou inspecter ces sorties personnalisées, mais d’autres expressions Nix peuvent les consommer.

Un flake peut ainsi servir de :

- Bibliothèque Nix réutilisable.
- Collection de modules NixOS.
- Collection de modules Home Manager.
- Définition d’infrastructure.
- Plateforme de développement.
- Définition de CI/CD.
- API de configuration propre à un projet.
- Collection d’outils et de scripts.

Il peut même ne fournir aucun paquet.

### Les flakes comme bibliothèques réutilisables

Un flake peut exposer une bibliothèque de fonctions Nix :

```nix
{
  outputs = { self, nixpkgs, ... }: {
    lib = {
      mkDevEnvironment = import ./lib/mk-dev-environment.nix;

      mkNixosHost = import ./lib/mk-nixos-host.nix;

      mkProject = import ./lib/mk-project.nix;
    };
  };
}
```

Un autre flake peut la consommer :

```nix
{
  inputs.my-lib.url = "github:me/my-nix-lib";

  outputs = { self, nixpkgs, my-lib, ... }: {
    # Utilisation de my-lib.lib.mkProject
  };
}
```

Le mécanisme de dépendances des flakes permet ainsi de distribuer une bibliothèque Nix versionnée, sans mécanisme de packaging supplémentaire.

### Les flakes comme fournisseurs de configuration

Il est possible de séparer les définitions de machines des modules réutilisables :

```text
nix-config/
├── flake.nix
├── hosts/
│   ├── desktop/
│   └── laptop/
├── modules/
│   ├── desktop/
│   ├── development/
│   └── services/
└── users/
    └── main/
```

Le flake peut exposer des modules :

```nix
{
  nixosModules = {
    development = ./modules/development;
    services = ./modules/services;
  };

  homeManagerModules = {
    user = ./users/main;
  };
}
```

D’autres flakes peuvent importer ces modules sans en copier l’implémentation.

C’est une manière efficace de modulariser un écosystème Nix entre plusieurs dépôts.

## Manipuler les dépendances : overrides et versions multiples

Au-delà de `follows`, le mécanisme des entrées offre plusieurs possibilités de manipulation du graphe.

### Surcharger une entrée

Une entrée peut être remplacée temporairement sans modifier les sources du projet.

Par exemple :

```nix
inputs.nixpkgs.url = "github:NixOS/nixpkgs/nixos-unstable";
```

Pour tester une autre révision :

```bash
nix build \
  --override-input nixpkgs github:NixOS/nixpkgs/nixos-25.11
```

Il est également possible d’utiliser un répertoire local :

```bash
nix build \
  --override-input my-tool path:../my-tool
```

Ces possibilités sont utiles pour :

- Tester la compatibilité avec différentes révisions de nixpkgs.
- Utiliser temporairement un fork local.
- Déboguer un changement en amont.
- Tester une pull request avant sa fusion.
- Développer plusieurs flakes interdépendants.

### Utiliser plusieurs versions de nixpkgs

Il peut être pertinent de conserver plusieurs versions de nixpkgs dans un même flake :

```nix
inputs = {
  nixpkgs.url = "github:NixOS/nixpkgs/nixos-unstable";

  nixpkgs-stable.url = "github:NixOS/nixpkgs/nixos-25.11";
};
```

Puis :

```nix
outputs = { nixpkgs, nixpkgs-stable, ... }:
let
  system = "x86_64-linux";

  pkgs = import nixpkgs {
    inherit system;
  };

  stablePkgs = import nixpkgs-stable {
    inherit system;
  };
in {
  # Utilisation des deux ensembles de paquets
};
```

Cela peut être utile lorsqu’une application est momentanément défectueuse dans unstable, lorsqu’un environnement doit combiner des outils stables et récents, ou lorsque plusieurs composants ont des cycles de mise à jour différents.

Les entrées ne sont donc pas nécessairement unifiées à l’échelle du flake : le graphe reste contrôlable.

### `follows` sur des entrées imbriquées

Il est possible de faire suivre plusieurs dépendances imbriquées :

```nix
inputs = {
  nixpkgs.url = "github:NixOS/nixpkgs/nixos-unstable";

  home-manager = {
    url = "github:nix-community/home-manager";
    inputs.nixpkgs.follows = "nixpkgs";
  };

  some-flake = {
    url = "github:someone/some-flake";

    inputs = {
      nixpkgs.follows = "nixpkgs";
      flake-parts.follows = "flake-parts";
    };
  };
};
```

Une entrée peut même suivre un chemin de dépendance imbriqué. Cela permet d’agir sur les dépendances transitives des flakes utilisés.

## L’arbre de sources fait partie de l’identité du flake

Un aspect souvent négligé concerne la manière dont Nix traite les sources d’un flake.

Un flake n’est pas évalué directement depuis un répertoire mutable comme une expression Nix traditionnelle. Nix résout d’abord son arbre de sources et le rend disponible dans le store.

Cela a plusieurs conséquences.

### Flakes dans un dépôt Git et fichiers suivis

Lorsque le flake se trouve dans un dépôt Git, Nix utilise généralement l’arbre de sources Git.

Les fichiers non suivis peuvent donc être invisibles pour le flake.

Exemple :

```text
mon-projet/
├── flake.nix
├── flake.lock
├── package.nix
└── config.nix  (non suivi par Git)
```

Une expression qui importe un fichier absent de l’arbre de sources peut échouer :

```nix
{
  outputs = { ... }: {
    packages.x86_64-linux.default =
      import ./package.nix;
  };
}
```

Il faut notamment ajouter les fichiers concernés à l’index Git :

```bash
git add flake.nix flake.lock package.nix
```

Il n’est pas nécessaire de les valider dans un commit, mais ils doivent être inclus dans l’arbre de sources utilisé par Nix.

### Arbres de travail modifiés

Un flake peut être évalué avec des modifications qui n’ont pas encore été validées dans Git. Nix signale alors que l’arbre est modifié (*dirty*).

C’est pratique pendant le développement, mais l’identité de la source ne correspond plus simplement au hash du commit courant.

Un arbre Git propre fournit une relation plus claire entre :

- La révision Git.
- La source du flake.
- Les entrées de construction.
- Les chemins du store obtenus.

### Métadonnées de `self`

Il est possible de récupérer des informations sur la source du flake :

```nix
outputs = { self, ... }: {
  lib.revision =
    self.rev or "dirty";

  lib.lastModified =
    self.lastModified or null;
};
```

Ces informations peuvent servir à intégrer des métadonnées de version dans une application ou une configuration :

```text
my-tool --version

my-tool 1.4.0
revision: abc1234
```

Elles permettent de relier les artefacts produits à leur révision source.

## Produire des sorties pour plusieurs systèmes

Un flake peut décrire des sorties pour plusieurs plateformes :

```nix
{
  outputs = { nixpkgs, ... }:
  let
    systems = [
      "x86_64-linux"
      "aarch64-linux"
      "x86_64-darwin"
      "aarch64-darwin"
    ];

    forAllSystems = nixpkgs.lib.genAttrs systems;
  in {
    packages = forAllSystems (system:
      let
        pkgs = nixpkgs.legacyPackages.${system};
      in {
        default = pkgs.hello;
      }
    );
  };
}
```

Les sorties peuvent ensuite être ciblées explicitement :

```bash
nix build .#packages.x86_64-linux.default
nix build .#packages.aarch64-linux.default
```

Il faut distinguer trois opérations :

- Évaluer un flake pour une plateforme.
- Construire une dérivation sur une plateforme.
- Effectuer une compilation croisée vers une autre plateforme.

Déclarer des sorties pour quatre systèmes ne garantit pas que les quatre pourront être construits depuis la machine courante.

Cette fonctionnalité est particulièrement utile pour les outils en ligne de commande multiplateformes, les bibliothèques, les environnements de développement et les matrices de CI.

### Multi-système et Flake Parts

Flake Parts permet d’éviter de répéter la construction des sorties par système :

```nix
perSystem = { pkgs, ... }: {
  packages.default = ...;

  devShells.default = ...;

  formatter = pkgs.nixfmt;
};
```

La distinction conceptuelle reste importante :

**Flake Parts est un framework de composition des sorties d’un flake ; il ne fait pas partie de la spécification des flakes elle-même.**

Il fournit un système de modules permettant de construire l’arbre de sorties. Cette approche est comparable à la manière dont les modules NixOS composent une configuration système.

## `nix flake check` : des sorties vérifiables

Les flakes peuvent exposer des sorties `checks`, destinées à être évaluées et construites pour valider un projet.

Exemple :

```nix
{
  checks.x86_64-linux = {
    unit-tests = pkgs.runCommand "unit-tests" {
      nativeBuildInputs = [ pkgs.python3 ];
    } ''
      python -m unittest ${./tests}
      touch $out
    '';

    formatting = pkgs.runCommand "formatting" {
      nativeBuildInputs = [ pkgs.nixfmt ];
    } ''
      nixfmt --check ${./flake.nix}
      touch $out
    '';
  };
}
```

Puis :

```bash
nix flake check
```

Nix évalue les sorties prises en charge et construit les vérifications.

Cela fournit une interface pratique pour la CI. Les vérifications peuvent inclure :

- Tests unitaires.
- Tests d’intégration.
- Vérification du formatage.
- Analyse statique.
- Tests de machines virtuelles NixOS.
- Validation de configurations.
- Tests de construction de paquets.

Le flake décrit ainsi non seulement ce que le projet produit, mais également comment le valider.

Une organisation possible :

```text
flake
├── packages
│   └── application
├── devShells
│   └── default
├── checks
│   ├── tests
│   ├── formatting
│   └── lint
└── apps
    └── test
```

La CI n’a pas besoin de connaître l’organisation interne du projet : elle peut simplement exécuter `nix flake check`.

Cette approche peut être associée à Cachix ou à un autre cache binaire.

## `nixConfig` : paramètres Nix associés au projet

Un flake peut exposer un attribut `nixConfig` :

```nix
{
  nixConfig = {
    extra-substituters = [
      "https://cache.example.org"
    ];

    extra-trusted-public-keys = [
      "cache.example.org-1:..."
    ];
  };

  # ...
}
```

Cela permet de déclarer certains paramètres Nix utiles à la consommation du projet, notamment :

- Des caches binaires supplémentaires.
- Des paramètres liés à la construction.
- Des fonctionnalités expérimentales supplémentaires.
- Des réglages facilitant l’amorçage du projet.

Ces paramètres peuvent nécessiter une acceptation explicite de l’utilisateur. Certains sont réservés aux utilisateurs de confiance.

Un flake ne peut pas s’accorder arbitrairement des permissions ni contourner la politique de sécurité de la machine. Il est préférable de limiter `nixConfig` aux paramètres réellement nécessaires.

## Les registres de flakes : une couche d’indirection

Il est possible de référencer des flakes avec des noms courts :

```bash
nix build nixpkgs#hello
```

Au lieu de :

```bash
nix build github:NixOS/nixpkgs#hello
```

Ce mécanisme repose sur un registre de flakes, qui associe des noms symboliques à des références concrètes.

Par exemple :

```bash
nix registry add mylib github:myname/nix-library
```

Puis :

```bash
nix build mylib#some-package
```

Les registres peuvent servir à définir des alias pour des bibliothèques personnelles, des infrastructures Nix d’organisation ou des dépôts internes.

Ils ne sont cependant pas équivalents aux lockfiles :

- Un registre est un mécanisme d’indirection.
- Un lockfile enregistre le graphe de dépendances résolu.

Pour les dépendances reproductibles d’un projet, il est préférable d’utiliser des entrées explicites et un `flake.lock` versionné.

## Les sorties standard : une interface de projet exécutable

Les catégories de sorties standard constituent une interface cohérente :

| Sortie | Rôle | Consommateur |
| --- | --- | --- |
| `packages` | Artefacts constructibles | `nix build` |
| `apps` | Applications exécutables | `nix run` |
| `devShells` | Environnements de développement | `nix develop` |
| `checks` | Vérifications et tests | `nix flake check` |
| `formatter` | Formateur du projet | `nix fmt` |
| `overlays` | Extensions de l’ensemble de paquets | Nixpkgs |
| `nixosModules` | Configuration NixOS réutilisable | Système de modules NixOS |
| `nixosConfigurations` | Configurations système complètes | `nixos-rebuild` |
| `templates` | Squelettes de projets | `nix flake init` |

Ces sorties peuvent être combinées pour fournir une interface complète à un projet.

### `apps` : distribuer des commandes avec un flake

Une sortie `app` expose une commande sans que l’utilisateur ait besoin de connaître directement le chemin du paquet dans le store :

```nix
apps.x86_64-linux.hello = {
  type = "app";
  program = "${pkgs.hello}/bin/hello";
};
```

Puis :

```bash
nix run .#hello
```

Des commandes de maintenance propres au projet peuvent également être distribuées :

```nix
apps.x86_64-linux.update-docs = {
  type = "app";

  program = toString (pkgs.writeShellScript "update-docs" ''
    ${pkgs.astro}/bin/astro check
    ${pkgs.astro}/bin/astro build
  '');
};
```

L’utilisateur peut alors exécuter :

```bash
nix run .#update-docs
```

Il n’est pas nécessaire d’activer préalablement l’environnement de développement.

La distinction entre les trois sorties est utile :

- `packages` expose des artefacts.
- `apps` expose des points d’entrée exécutables.
- `devShells` expose des environnements interactifs.

Ces trois interfaces peuvent reposer sur les mêmes dépendances.

### `templates` : distribuer des architectures de projet

Un flake peut distribuer des modèles de projets :

```nix
templates = {
  astro = {
    path = ./templates/astro;
    description = "Projet de développement Astro";
  };

  nixos-module = {
    path = ./templates/nixos-module;
    description = "Module NixOS réutilisable";
  };
};
```

Un utilisateur peut initialiser un projet avec :

```bash
nix flake init -t github:myname/nix-templates#astro
```

Un template peut fournir :

- Un `flake.nix` fonctionnel.
- Un environnement de développement.
- Une configuration de formateur et de linter.
- Des vérifications CI.
- Des conventions de projet.
- Des scripts réutilisables.

Il devient ainsi possible de distribuer une architecture de développement complète, et pas seulement un ensemble de fichiers de démarrage.

### `nix flake archive` : rendre disponible le graphe de sources

La commande suivante :

```bash
nix flake archive
```

copie le flake et ses dépendances sources dans le store Nix.

Elle est utile pour rendre disponible localement le graphe de sources, par exemple avant de travailler dans un environnement dont l’accès réseau est restreint.

Il faut distinguer cette opération de la construction des dérivations : archiver les sources ne signifie pas nécessairement construire tous les artefacts ni télécharger toutes leurs dépendances de construction.

## Les flakes comme infrastructure composable

Les flakes deviennent particulièrement intéressants lorsqu’ils sont utilisés pour structurer une architecture Nix répartie entre plusieurs dépôts.

Exemple :

```text
nix-library/
nix-machines/
dev-environments/
```

Chaque dépôt est un flake indépendant.

Le dépôt `nix-library` peut exposer des modules réutilisables :

```nix
{
  nixosModules = {
    common = ./modules/common.nix;
    development = ./modules/development.nix;
    containers = ./modules/containers.nix;
  };

  homeManagerModules = {
    neovim = ./home/neovim.nix;
    shell = ./home/shell.nix;
  };
}
```

Le dépôt `dev-environments` peut exposer des environnements par langage :

```nix
{
  devShells.x86_64-linux = {
    nix = ...;
    astro = ...;
    python = ...;
    rust = ...;
  };
}
```

Enfin, le dépôt `nix-machines` peut consommer les deux autres flakes.

Cette architecture constitue un système de configuration Nix distribué. Chaque dépôt possède son propre cycle de vie et sa propre stratégie de versionnement.

Il devient possible de mettre à jour les environnements de développement sans modifier les configurations des machines, ou de conserver une version stable de la bibliothèque tout en expérimentant avec une version plus récente des environnements.

Cette organisation est plus flexible qu’un flake monolithique regroupant toutes les responsabilités.

## Ce que les flakes ne garantissent pas

Plusieurs idées reçues doivent être écartées lors de la conception d’architectures Nix avancées.

### Un lockfile ne verrouille pas l’intégralité de l’environnement

Un `flake.lock` verrouille les sources des entrées, mais pas l’environnement complet d’exécution.

Il ne verrouille pas automatiquement :

- La version de l’exécutable Nix.
- Le noyau de la machine hôte.
- Les services externes de l’hôte.
- Les variables d’environnement lues pendant l’évaluation.
- Les ressources réseau arbitraires consultées en dehors des entrées déclarées.
- Les outils externes invoqués par une évaluation impure ou par des scripts de construction.

Par exemple :

```nix
builtins.getEnv "MY_VARIABLE"
```

peut introduire un comportement dépendant de l’environnement.

De même, une dérivation qui télécharge une URL arbitraire pendant sa construction ne devient pas reproductible simplement parce que le flake possède un lockfile.

### Les flakes ne constituent pas un bac à sable de sécurité

Un flake n’est ni un conteneur ni une machine virtuelle.

Son évaluation s’effectue dans le contexte des permissions de l’évaluateur Nix et de l’utilisateur.

Les sources sont copiées dans le store, mais cela ne signifie pas que les expressions Nix sont isolées de tous les aspects de la machine hôte.

### Les flakes ne remplacent pas le langage Nix

Un flake constitue essentiellement une convention et une couche d’outillage autour des expressions Nix existantes.

Il continue de s’appuyer sur :

- Les fonctions.
- Les ensembles d’attributs.
- L’évaluation paresseuse.
- Les dérivations.
- Nixpkgs.
- Les modules NixOS.
- Les modules Home Manager.

Les flakes n’introduisent pas un nouveau langage de programmation ni un nouveau système de modules fondamentalement différent.

### Les sorties personnalisées ne sont pas automatiquement interprétables

Si un flake expose :

```nix
{
  myInfrastructure = {
    production = ...;
    staging = ...;
  };
}
```

Nix reconnaît un ensemble d’attributs valide, mais l’interface standard ne sait pas automatiquement ce que signifie `myInfrastructure`.

Un consommateur spécifique ou un framework comprenant cette structure doit être fourni.

Cette limite motive notamment les propositions telles que Flake Schemas, qui visent à rendre extensibles les descriptions et la validation des sorties personnalisées.

## Combiner les flakes avec les autres abstractions Nix

La puissance des flakes vient largement de leur combinaison avec les mécanismes existants de Nix.

### Flakes et modules NixOS

Une fonctionnalité complète peut être distribuée sous forme de module réutilisable.

Exemple de module pour un poste de développement :

```nix
{ config, lib, pkgs, ... }:

{
  options.mySystem.development.enable =
    lib.mkEnableOption "environnement de développement";

  config = lib.mkIf config.mySystem.development.enable {
    virtualisation.podman.enable = true;

    programs.neovim.enable = true;

    environment.systemPackages = with pkgs; [
      git
      nixd
      ripgrep
      fd
    ];
  };
}
```

Le module est exposé par le flake :

```nix
nixosModules.development = ./modules/development.nix;
```

Un autre flake peut le consommer :

```nix
{
  inputs.my-modules.url = "github:me/nix-modules";

  outputs = { nixpkgs, my-modules, ... }: {
    nixosConfigurations.desktop =
      nixpkgs.lib.nixosSystem {
        system = "x86_64-linux";

        modules = [
          my-modules.nixosModules.development
          ./hosts/desktop.nix
        ];
      };
  };
}
```

L’infrastructure peut ainsi être versionnée indépendamment des machines qui la consomment.

### Flakes et tests NixOS

NixOS dispose d’un framework de tests de machines virtuelles.

Ces tests d’intégration peuvent être exposés comme des vérifications du flake.

Exemple : vérifier qu’un service démarre, écoute sur le port attendu et répond correctement.

```nix
checks.x86_64-linux.my-service =
  pkgs.testers.runNixOSTest {
    name = "my-service";

    nodes.machine = {
      services.my-service.enable = true;
    };

    testScript = ''
      machine.wait_for_unit("my-service.service")
      machine.wait_for_open_port(8080)
    '';
  };
```

Puis :

```bash
nix flake check
```

Cela permet de vérifier le comportement réel d’un système, et pas uniquement de valider l’évaluation d’une configuration.

### Flakes et conteneurs OCI

Nix permet de construire des images de conteneurs OCI :

```nix
packages.x86_64-linux.my-container =
  pkgs.dockerTools.buildLayeredImage {
    name = "my-container";

    contents = with pkgs; [
      bash
      coreutils
      git
    ];

    config = {
      Cmd = [ "${pkgs.bash}/bin/bash" ];
    };
  };
```

Puis :

```bash
nix build .#my-container
```

Le résultat est une archive d’image pouvant être chargée par Docker ou Podman.

Cette approche permet de définir déclarativement le contenu des conteneurs de développement, sans maintenir séparément une procédure d’installation des dépendances dans un Dockerfile.

## Exemple d’architecture pour des environnements de développement avancés

Une architecture comprenant les éléments suivants peut être organisée autour de plusieurs flakes :

- NixOS pour le système hôte.
- Home Manager pour la configuration utilisateur.
- Neovim.
- Des agents de développement exécutés dans des conteneurs.
- Des environnements de développement propres à chaque projet.
- Des toolchains différentes selon les langages.

Une séparation possible consiste à distinguer trois responsabilités.

### Flake de configuration de l’hôte

```text
host-config/
├── flake.nix
├── hosts/
├── modules/
└── home/
```

Responsabilités :

- Configuration NixOS.
- Configuration Home Manager.
- Configuration de Neovim.
- Shell et terminal.
- Runtime Podman ou autre moteur de conteneurs.
- Outils communs à l’hôte.

### Flake de bibliothèque Nix partagée

```text
nix-library/
├── flake.nix
├── lib/
├── modules/
├── packages/
└── containers/
```

Responsabilités :

- Modules NixOS réutilisables.
- Modules Home Manager.
- Construction de conteneurs.
- Fonctions communes de développement.
- Paquets partagés.

### Flakes propres aux projets

```text
projects/
├── nixos-project/
│   └── flake.nix
└── astro-project/
    └── flake.nix
```

Chaque projet expose son environnement et ses propres outils.

Par exemple, un projet Astro peut exposer :

```nix
{
  packages.default = ...;

  devShells.default = ...;

  apps = {
    dev = ...;
    build = ...;
    preview = ...;
  };

  checks = {
    formatting = ...;
    lint = ...;
    build = ...;
  };
}
```

Un projet NixOS peut exposer :

```nix
{
  nixosConfigurations.vm = ...;

  packages.configuration = ...;

  checks = {
    evaluation = ...;
    integration = ...;
    formatting = ...;
  };

  devShells.default = ...;
}
```

Chaque dépôt devient indépendant, utilisable et testable. La configuration de l’hôte n’a pas besoin de connaître les détails internes de chaque projet.

## Fonctionnalités avancées à explorer

Plusieurs fonctionnalités méritent une attention particulière au-delà des usages les plus courants.

| Fonctionnalité | Intérêt |
| --- | --- |
| `builtins.getFlake` | Consommer programmatiquement un autre flake depuis une expression Nix |
| `--override-input` | Injecter des dépendances alternatives sans modifier les sources |
| `inputs.self` | Référencer le flake courant dans le graphe d’entrées |
| `follows` | Contrôler la résolution des dépendances transitives |
| `nix flake archive` | Matérialiser le graphe de sources dans le store |
| Registres de flakes | Créer des espaces de noms symboliques pour les flakes réutilisables |
| `nixConfig` | Déclarer des paramètres Nix associés au projet |
| `flake.lock` | Suivre et verrouiller le graphe des dépendances |
| Sorties personnalisées | Construire ses propres API Nix |
| Tests VM NixOS | Tester le comportement complet d’un système |

### `builtins.getFlake`

Cette fonction permet de consommer un flake depuis une expression Nix :

```nix
let
  external = builtins.getFlake
    "github:me/my-library";
in
external.lib.someFunction
```

Elle nécessite les fonctionnalités expérimentales correspondantes et présente des implications en matière de pureté : en évaluation pure, la référence doit être verrouillée.

### `inputs.self`

Cette référence permet d’intégrer le flake courant dans le graphe d’entrées, notamment pour certaines propriétés liées à la récupération des sources, comme les sous-modules Git.

### Schémas de sorties personnalisés

L’interface standard reconnaît un ensemble prédéfini de catégories de sorties. Flake Schemas explore la possibilité de rendre ce mécanisme extensible, afin que des types de sorties personnalisés puissent être découverts et vérifiés par des outils génériques.

## Modèle mental : les cinq couches d’un flake

Une manière utile de raisonner sur les flakes consiste à distinguer cinq couches.

### Couche de l’identité des sources

**Quelle source est en cours d’évaluation ?**

- Git.
- Chemins locaux.
- Archives.
- Hashes de sources.
- Révisions.

### Couche du graphe de dépendances

**Quel code Nix et quelles sources externes le projet consomme-t-il ?**

- Entrées.
- Lockfiles.
- `follows`.
- Overrides.

### Couche d’évaluation et de composition

**Comment le projet est-il construit ?**

- Fonctions Nix.
- Flake Parts.
- Modules NixOS.
- Overlays.
- Bibliothèques.

### Couche de l’interface publique

**Que fournit le projet à ses consommateurs ?**

- Paquets.
- Applications.
- Environnements de développement.
- Modules.
- Configurations.
- Sorties personnalisées.

### Couche de consommation et d’exécution

**Que peuvent faire les utilisateurs et les outils d’automatisation avec le projet ?**

- Construire.
- Exécuter.
- Développer.
- Vérifier.
- Déployer.
- Composer.

Cette séparation permet également de localiser plus facilement les problèmes :

| Problème | Couche concernée |
| --- | --- |
| Mauvaise version de nixpkgs | Graphe de dépendances |
| Fichier source manquant | Identité des sources |
| Conflit entre modules | Évaluation et composition |
| Un autre flake ne peut pas consommer un module | Interface publique |
| Construction locale fonctionnelle mais échec en CI | Consommation, exécution ou reproductibilité |

## Ressources complémentaires

- [Manuel de référence Nix — Flakes](https://nixos.org/manual/nix/stable/command-ref/new-cli/nix3-flake.html) : description de l’interface des flakes, des références et des commandes.
- [NixOS Wiki — Flakes](https://wiki.nixos.org/wiki/Flakes) : présentation pratique des structures d’entrées et de sorties.
- [Nix.dev](https://nix.dev/) : documentation pédagogique sur les concepts Nix et les flakes.
- [Flake Schemas](https://github.com/NixOS/nix/issues/3966) : discussions autour de l’extensibilité des schémas de sorties.

L’interface `nix flake` est toujours documentée comme expérimentale dans la documentation Nix 2.35, malgré son adoption très large. Il convient donc de vérifier la documentation correspondant à la version de Nix utilisée.

## Synthèse

| Concept | Responsabilité |
| --- | --- |
| Langage Nix | Exprimer des calculs et des configurations |
| Dérivations | Décrire des opérations de construction |
| Nixpkgs | Fournir des paquets et l’infrastructure de construction |
| Modules NixOS | Composer une configuration système |
| Home Manager | Composer une configuration utilisateur |
| Flakes | Identifier, versionner, composer et exposer des projets Nix |
| Flake Parts | Modulariser et composer les sorties d’un flake |

**Un flake se comprend comme une frontière de projet Nix versionnée et composable, dotée d’une interface publique exploitable par des machines.**

Sa puissance ne réside pas uniquement dans `nix develop`, mais dans sa capacité à transformer presque n’importe quel projet basé sur Nix en un composant réutilisable, versionné et composable.

En raisonnant en termes d’interfaces de projets et de graphes de dépendances plutôt qu’en termes de simples fichiers `flake.nix`, il devient possible de concevoir des architectures Nix beaucoup plus sophistiquées.
