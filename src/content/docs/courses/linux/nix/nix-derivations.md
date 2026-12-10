---
license: © 2026 Tom Avenel under 󰵫  BY-SA 4.0
title: Dérivations Nix
type: cours
sidebar:
  order: 4
description: Les dérivations Nix - définition, fonctionnement et rôle
---

## Introduction

Une dérivation est l'un des concepts fondamentaux de Nix. Sa
compréhension permet de comprendre comment Nix construit les logiciels,
comment fonctionne le store, comment les dépendances sont suivies et
comment Nix favorise la reproductibilité des constructions.

Une dérivation peut être décrite comme une spécification déclarative
d'un calcul que Nix peut réaliser afin de produire un artefact dans le
store Nix.

Plus précisément, elle décrit une opération de construction, ses
entrées, son environnement d'exécution et les sorties attendues.

Une dérivation n'est pas la construction elle-même : elle en est la
spécification.

Cette distinction est fondamentale.

## Modèle conceptuel

La compilation d'un programme C nécessite notamment :

- Le code source.
- Un compilateur C.
- Un éditeur de liens.
- Des options de compilation.
- Des variables d'environnement.
- Un script de construction.
- Un emplacement destiné au résultat.

Dans un système de construction traditionnel, ces éléments sont souvent
répartis entre des Makefiles, des scripts shell, des paquets système et
l'environnement de la machine.

Nix rassemble ces exigences dans une spécification de construction
explicite.

``` text
Expression Nix
      |
      | évaluation
      v
Dérivation (.drv)
      |
      | réalisation
      v
Exécution de la construction
      |
      v
Sortie dans /nix/store
```

Exemple de dérivation de bas niveau :

``` nix
derivation {
  name = "hello";
  system = "x86_64-linux";
  builder = "/bin/sh";
  args = [ "-c" "echo Hello > $out" ];
}
```

Cette dérivation décrit un calcul qui crée un fichier contenant `Hello`.

L'exemple est volontairement minimaliste et ne constitue pas une
construction robuste : en pratique, le constructeur doit généralement
être fourni par un chemin du store Nix plutôt que par un exécutable
arbitraire de l'hôte.

La primitive `derivation` est le mécanisme de bas niveau sur lequel
reposent les fonctions de construction de plus haut niveau.

## Une dérivation est un objet du store

Lorsqu'une dérivation est évaluée, Nix crée un fichier `.drv` dans le
store.

Exemple :

``` text
/nix/store/abc123...-hello.drv
```

Ce fichier contient la spécification de construction sous une forme
sérialisée.

Il ne s'agit pas d'un script shell, mais de métadonnées structurées
décrivant le calcul.

Une représentation conceptuelle simplifiée pourrait ressembler à ceci :

``` nix
{
  name = "hello";

  system = "x86_64-linux";

  builder = "/nix/store/...-bash/bin/bash";

  args = [
    "-e"
    "/nix/store/...-builder.sh"
  ];

  outputs = [ "out" ];

  inputDrvs = {
    "/nix/store/...-glibc.drv" = [ "out" ];
    "/nix/store/...-gcc.drv" = [ "out" ];
  };

  inputSrcs = [
    "/nix/store/...-source"
  ];

  env = {
    PATH = "/nix/store/...-binutils/bin";
    ...
  };
}
```

Il s'agit d'une représentation conceptuelle, et non du format littéral
d'un fichier `.drv`.

Le format sérialisé est un format spécifique à Nix, historiquement
appelé ATerm.

### Attributs importants

  -----------------------------------------------------------------------
  Attribut                            Signification
  ----------------------------------- -----------------------------------
  `name`                              Nom associé à la dérivation

  `system`                            Plateforme sur laquelle le
                                      constructeur est destiné à
                                      s'exécuter

  `builder`                           Exécutable qui réalise la
                                      construction

  `args`                              Arguments transmis au constructeur

  `outputs`                           Sorties produites par la dérivation

  `inputDrvs`                         Dépendances qui sont elles-mêmes
                                      des dérivations

  `inputSrcs`                         Sources déjà disponibles dans le
                                      store

`env`                               Variables d'environnement fournies
                                      au constructeur
  -----------------------------------------------------------------------

La distinction entre `inputDrvs` et `inputSrcs` est particulièrement
importante.

Lors de la compilation d'une application, les dépendances peuvent être
représentées ainsi :

``` text
Dérivation de l'application
├── Code source
│   └── inputSrcs
├── GCC
│   └── inputDrvs
├── glibc
│   └── inputDrvs
└── Make
    └── inputDrvs
```

Nix doit savoir quelles entrées sont des artefacts sources et quelles
entrées doivent elles-mêmes être construites.

C'est ainsi qu'il établit le graphe des dépendances de construction.

## De l'expression Nix à la dérivation

Il faut distinguer le langage Nix d'une dérivation.

Considérons :

``` nix
let
  pkgs = import <nixpkgs> {};
in
  pkgs.hello
```

Il s'agit d'une expression Nix ordinaire.

Elle s'évalue en un ensemble d'attributs représentant un paquet. Parmi
ces attributs figurent généralement :

``` nix
{
  type = "derivation";
  name = "hello-2.12.2";
  drvPath = "/nix/store/...-hello-2.12.2.drv";
  outPath = "/nix/store/...-hello-2.12.2";
}
```

La version et les chemins exacts dépendent de la révision de nixpkgs et
de la plateforme.

Le point essentiel est le suivant :

Un paquet Nix est généralement un ensemble d'attributs décrivant une
dérivation ; la dérivation constitue la spécification de construction
proprement dite.

Ces propriétés peuvent être inspectées avec :

``` bash
nix eval --raw nixpkgs#hello.drvPath
```

Et :

``` bash
nix eval --raw nixpkgs#hello.outPath
```

Le premier chemin identifie la dérivation. Le second identifie sa sortie
attendue.

``` text
hello.drvPath
    |
    v
/nix/store/...-hello.drv
    |
    | construction
    v
/nix/store/...-hello
```

Le fichier `.drv` décrit la construction ; le chemin de sortie identifie
l'artefact qui en résulte.

### `mkDerivation` : une abstraction de plus haut niveau

La plupart des développeurs Nix utilisent rarement directement la
primitive de bas niveau `derivation`.

Ils utilisent plutôt :

``` nix
pkgs.stdenv.mkDerivation {
  pname = "my-program";
  version = "1.0";

  src = ./src;

  buildInputs = [
    pkgs.openssl
  ];

  nativeBuildInputs = [
    pkgs.cmake
  ];
}
```

`mkDerivation` est une abstraction de plus haut niveau construite autour
du mécanisme de dérivation.

Elle prend en charge une grande partie de la complexité :

- Construction de l'environnement de compilation.
- Mise en place des phases standard.
- Décompression et préparation des sources.
- Configuration des options du compilateur et de l'éditeur de liens.
- Gestion des phases de compilation et d'installation.
- Gestion des conventions propres aux plateformes.
- Configuration des sorties.

Dans cet exemple, le constructeur par défaut repose généralement sur
l'environnement de construction standard de nixpkgs (`stdenv`).

``` text
mkDerivation
     |
     v
Construction de l'environnement
     |
     v
Génération du script constructeur
     |
     v
Dérivation de bas niveau
     |
     v
Objet .drv dans le store
```

`mkDerivation` permet ainsi de décrire ce qui doit être construit sans
avoir à implémenter manuellement tous les détails du processus de
construction.

## Les dérivations forment un graphe de dépendances

Une dérivation peut dépendre d'autres dérivations.

Exemple :

``` nix
stdenv.mkDerivation {
  pname = "my-app";
  version = "1.0";

  src = ./src;

  nativeBuildInputs = [
    pkgs.cmake
    pkgs.pkg-config
  ];

  buildInputs = [
    pkgs.openssl
    pkgs.zlib
  ];
}
```

Le graphe de dépendances résultant peut être représenté ainsi :

``` text
my-app.drv
├── cmake.drv
├── pkg-config.drv
├── openssl.drv
└── zlib.drv
```

Le graphe réel est généralement beaucoup plus important. Chaque
dépendance peut elle-même avoir ses propres dépendances :

``` text
my-app.drv
├── cmake.drv
│   ├── gcc.drv
│   ├── glibc.drv
│   └── ...
├── openssl.drv
│   ├── perl.drv
│   └── ...
└── zlib.drv
    └── ...
```

Il s'agit d'un graphe orienté de dépendances.

Nix utilise ce graphe pour déterminer :

- Ce qui doit être construit.
- Ce qui peut être construit en parallèle.
- Ce qui est déjà disponible dans le store.
- Ce qui peut être téléchargé depuis un cache binaire.
- Ce qui doit être reconstruit après une modification.

### Ordonnancement des constructions

Lors de l'exécution de :

``` bash
nix build nixpkgs#hello
```

Nix n'exécute pas immédiatement le constructeur de Hello.

Il commence par évaluer l'expression et obtenir la dérivation.

Il détermine ensuite si la sortie est déjà disponible.

Si ce n'est pas le cas, Nix parcourt le graphe des dépendances et
s'assure que les entrées nécessaires sont disponibles.

Les dépendances peuvent être construites simultanément lorsque leurs
relations de dépendance le permettent.

Le graphe, et non une séquence impérative de commandes, détermine
l'ordre des constructions.

### Dépendances de construction et dépendances d'exécution

Une dérivation peut utiliser une dépendance pendant la compilation sans
que cette dépendance fasse nécessairement partie de la fermeture
d'exécution du résultat.

Exemple :

``` nix
nativeBuildInputs = [
  pkgs.cmake
  pkgs.pkg-config
];

buildInputs = [
  pkgs.openssl
];
```

CMake et pkg-config sont des outils de construction.

OpenSSL est une bibliothèque nécessaire à la compilation et
potentiellement à l'exécution.

La fermeture d'exécution effective est déterminée par les références
vers les chemins du store présentes dans la sortie, et non simplement
par la liste des dépendances de construction déclarées.

Un compilateur peut donc être nécessaire pour produire un binaire sans
être nécessaire à son exécution.

## Chemin de dérivation et chemin de sortie

Une dérivation possède normalement deux identités distinctes :

- Son chemin de dérivation.
- Son chemin de sortie.

Exemple :

``` text
/nix/store/abc123...-hello.drv
/nix/store/def456...-hello
```

Ces chemins ne sont pas interchangeables.

Le fichier `.drv` identifie la spécification de construction.

Le chemin de sortie identifie l'artefact attendu à l'issue de cette
construction.

Pour les dérivations ordinaires adressées par leurs entrées
(*input-addressed*), le chemin de sortie est déterminé à partir de
l'identité de la dérivation et du nom de la sortie.

Une modification d'une entrée peut donc modifier l'identité de la
dérivation et, par conséquent, le chemin de sortie attendu.

Considérons :

``` nix
pkgs.stdenv.mkDerivation {
  pname = "my-app";
  version = "1.0";
  src = ./src;
}
```

Si le code source est modifié, l'entrée change. Même si l'expression Nix
reste identique, la dérivation change et le chemin de sortie attendu
change normalement lui aussi.

C'est le fondement du cache de construction de Nix.

### Conséquences pratiques

Supposons qu'une application ait déjà été construite.

Une autre partie de la configuration est ensuite modifiée, sans affecter
les entrées de cette application.

Si ses entrées restent identiques, sa dérivation reste identique. Nix
peut réutiliser la sortie existante sans reconstruire l'application.

Il n'est donc pas nécessaire de tout reconstruire à chaque modification
d'un élément indépendant.

Ce mécanisme se distingue des systèmes de construction traditionnels qui
reposent souvent sur les dates de modification, l'état des répertoires
ou un suivi manuel des dépendances.

## Hachage de la dérivation et hachage de la construction

Cette distinction mérite une attention particulière.

Nix utilise plusieurs mécanismes de hachage.

Pour une dérivation classique adressée par ses entrées :

- La spécification de la dérivation détermine le chemin de sortie
    attendu.
- Le constructeur s'exécute et produit le contenu de la sortie.
- Nix vérifie et enregistre l'objet obtenu dans le store.

Le chemin de sortie attendu n'est pas simplement le hachage du binaire
final.

Il est dérivé de la spécification de construction et de ses dépendances.

Nix peut donc connaître l'emplacement attendu de la sortie avant même
que la construction ait été exécutée.

``` text
Entrée source A
     |
     v
Dérivation A
     |
     v
Chemin de sortie attendu A
     |
     v
Construction
     |
     v
Sortie A
```

Cette propriété permet de référencer la sortie d'une dérivation dans une
autre dérivation avant même que la première ait été construite.

Il existe toutefois des exceptions et d'autres modèles d'adressage,
notamment les dérivations à sortie fixe (*fixed-output derivations*).

## Dérivations à sortie fixe

Jusqu'ici, les dérivations décrites utilisent des chemins de sortie
dépendant de leur spécification de construction.

Mais que se passe-t-il lorsqu'il faut télécharger une archive source ?

Exemple :

``` nix
pkgs.fetchurl {
  url = "https://example.org/source.tar.gz";
  hash = "sha256-...";
}
```

Ce mécanisme repose généralement sur une dérivation à sortie fixe.

La différence essentielle est que le chemin de sortie est déterminé par
le hachage de contenu attendu, plutôt que par la recette complète de
construction.

``` text
URL
 |
 v
Dérivation de téléchargement
 |
 v
SHA-256 attendu
 |
 v
Chemin de sortie fixe
 |
 v
Fichier téléchargé
```

Si l'URL est modifiée mais que le fichier obtenu possède exactement le
même hachage de contenu attendu, la sortie peut conserver le même chemin
dans le store.

Cela est utile parce que l'identité de l'artefact dépend alors de son
contenu, et non de sa provenance.

Exemple :

``` nix
src = pkgs.fetchFromGitHub {
  owner = "example";
  repo = "my-project";
  rev = "v1.0.0";
  hash = "sha256-...";
};
```

L'archive source est vérifiée à partir du hachage attendu. Si le contenu
téléchargé ne correspond pas, la construction échoue.

### Pourquoi les dérivations à sortie fixe existent-elles ?

Le téléchargement depuis Internet diffère fondamentalement de la
compilation d'un logiciel.

L'objectif n'est pas que l'URL détermine l'identité de l'artefact, mais
que son contenu la détermine.

Une dérivation à sortie fixe peut accéder au réseau, contrairement à une
dérivation ordinaire exécutée dans un bac à sable Nix.

Cette exception est possible parce que Nix vérifie le résultat obtenu
par rapport au hachage déclaré.

L'opération réseau elle-même n'est donc pas nécessairement
reproductible, mais l'artefact accepté est vérifié par son contenu.

## Dérivations adressées par leur contenu

Les dérivations à sortie fixe ne sont pas la seule alternative aux
dérivations classiques adressées par leurs entrées.

Nix prend également en charge les objets du store adressés par leur
contenu et les dérivations adressées par leur contenu
(*content-addressed derivations*).

  -----------------------------------------------------------------------
  Modèle d'adressage                  Élément déterminant l'identité de
                                      la sortie
  ----------------------------------- -----------------------------------
  Adressage par les entrées           Spécification de la dérivation et
  (*input-addressed*)                 identité de la sortie

  Sortie fixe (*fixed-output*)        Hachage de contenu attendu et
                                      déclaré

Adressage par le contenu            Contenu effectif de la sortie
  (*content-addressed*)
  -----------------------------------------------------------------------

Les dérivations adressées par leur contenu permettent d'associer
l'identité de la sortie au résultat lui-même.

Deux dérivations différentes qui produisent un contenu identique peuvent
ainsi, sous les conditions appropriées, référencer le même objet du
store adressé par son contenu.

Ce mécanisme peut permettre des possibilités supplémentaires de partage.

Il est toutefois plus complexe qu'un simple hachage de fichier utilisé
comme nom de chemin. Nix doit également gérer les références vers
d'autres objets du store et leurs identités.

Les dérivations adressées par leur contenu constituent un domaine plus
spécialisé que les dérivations classiques adressées par leurs entrées.

Dans la plupart des développements de paquets, les dérivations
ordinaires et les dérivations à sortie fixe sont beaucoup plus
courantes.

## Exécution d'une dérivation

Considérons :

``` nix
pkgs.stdenv.mkDerivation {
  pname = "hello-example";
  version = "1.0";

  src = ./src;

  nativeBuildInputs = [
    pkgs.gnumake
    pkgs.gcc
  ];

  buildPhase = ''
    make
  '';

  installPhase = ''
    mkdir -p $out/bin
    cp hello $out/bin/
  '';
}
```

Lorsqu'une telle dérivation est réalisée par Nix, le processus se
déroule globalement comme suit :

1. **Évaluation de l'expression Nix** : Nix construit la dérivation et
    les informations relatives à ses dépendances.
2. **Vérification de la sortie** : si la sortie attendue existe déjà et
    est valide, aucune construction n'est nécessaire.
3. **Consultation des caches binaires** : Nix peut télécharger une
    sortie déjà construite au lieu de la compiler localement.
4. **Préparation de l'environnement** : Nix rend disponibles les
    entrées nécessaires et prépare l'environnement du constructeur.
5. **Exécution du constructeur** : la construction s'exécute avec les
    entrées et l'environnement déclarés.
6. **Enregistrement de la sortie** : Nix vérifie la sortie, enregistre
    ses références vers le store et la rend disponible.

### Le bac à sable

Sous Linux, Nix peut utiliser un mécanisme d'isolation des constructions
appelé *sandboxing*.

Une construction isolée a généralement accès :

- Aux chemins du store correspondant à ses entrées déclarées.
- À son répertoire temporaire de construction.
- Aux emplacements désignés pour ses sorties.
- À un système de fichiers et à un environnement de processus
    restreints.

Elle ne peut généralement pas accéder arbitrairement aux fichiers de
l'hôte ni au réseau.

Cette isolation limite les dépendances accidentelles à des éléments
installés sur la machine de développement.

Par exemple, une commande exécutée manuellement :

``` bash
gcc main.c -o main
```

peut utiliser des en-têtes et des bibliothèques provenant du système
hôte.

Dans une construction Nix correctement configurée, le compilateur et les
dépendances proviennent de chemins explicitement déclarés dans le store.

Cela réduit la contamination par l'environnement de la machine.

Le *sandboxing* ne doit toutefois pas être confondu avec une frontière
de sécurité complète contre du code de construction malveillant. Les
garanties exactes dépendent notamment de la plateforme et de la
configuration de Nix.

### La variable `$out`

Une convention particulièrement importante est la variable `$out`.

Dans une dérivation simple :

``` nix
pkgs.stdenv.mkDerivation {
  pname = "example";
  version = "1.0";

  buildCommand = ''
    mkdir -p $out
    echo "Hello from Nix" > $out/message
  '';
}
```

Nix fournit `$out` comme chemin de sortie désigné.

Le constructeur doit créer la sortie à cet emplacement.

Exemple de résultat :

``` text
/nix/store/xyz...-example-1.0/
└── message
```

Le constructeur ne choisit pas arbitrairement l'emplacement final de
l'artefact.

Nix attribue le chemin de sortie attendu et le constructeur y place le
résultat.

## Dérivations à sorties multiples

Une dérivation ne produit pas nécessairement une seule sortie.

Elle peut en produire plusieurs, chacune disposant de son propre chemin
dans le store.

Exemple :

``` nix
pkgs.stdenv.mkDerivation {
  pname = "my-library";
  version = "1.0";

  outputs = [
    "out"
    "dev"
    "doc"
  ];

  # Configuration de construction...
}
```

Les sorties peuvent être :

``` text
/nix/store/...-my-library-1.0
/nix/store/...-my-library-1.0-dev
/nix/store/...-my-library-1.0-doc
```

Leur contenu peut être organisé ainsi :

  Sortie   Contenu
  -------- ---------------------------------------
  `out`    Bibliothèques d'exécution
  `dev`    En-têtes et fichiers de développement
  `doc`    Documentation

Cette organisation est particulièrement utile pour les logiciels
volumineux.

Un utilisateur qui souhaite uniquement exécuter une application n'a pas
nécessairement besoin des en-têtes de développement ou de la
documentation.

La séparation des sorties peut réduire la taille des fermetures et
améliorer l'efficacité des caches binaires.

Une sortie particulière peut être référencée ainsi :

``` nix
pkgs.my-library.dev
```

Les sorties peuvent également être inspectées avec :

``` bash
nix derivation show /nix/store/...drv
```

## Dérivations et fermetures

Une dérivation et une fermeture (*closure*) sont deux notions
différentes.

Une dérivation décrit comment construire un élément.

Une fermeture décrit les objets du store nécessaires à l'utilisation
d'un objet donné.

Exemple :

``` text
my-app
├── glibc
├── openssl
└── zlib
```

La fermeture d'exécution de `my-app` inclut les chemins du store
référencés qui sont nécessaires à son fonctionnement.

Elle ne comprend pas nécessairement :

- GCC.
- CMake.
- Make.
- Le code source original.
- Toutes les dépendances de construction.

Ces éléments ont pu être nécessaires pour produire l'application, mais
pas pour l'exécuter.

C'est cette distinction qui permet à Nix de produire des environnements
d'exécution relativement réduits à partir d'environnements de
construction beaucoup plus importants.

Une représentation simplifiée :

``` text
Graphe des dépendances de construction

my-app.drv
├── Outils de construction
│   ├── GCC
│   ├── Make
│   └── CMake
└── Bibliothèques
    ├── OpenSSL
    └── zlib
          |
          v
      my-app
          |
          v
    Fermeture d'exécution
    ├── my-app
    ├── glibc
    ├── OpenSSL
    └── zlib
```

La fermeture effective dépend des références présentes dans les sorties.

Pour inspecter une fermeture :

``` bash
nix path-info -r ./result
```

Pour en examiner la taille :

``` bash
nix path-info -rSh ./result
```

Ces commandes sont particulièrement utiles pour optimiser des images de
conteneurs ou réduire la taille des environnements de déploiement.

## Caches binaires : réutilisation des sorties

Une conséquence majeure des dérivations est la possibilité de réutiliser
des résultats de construction produits par d'autres machines.

Supposons que deux machines disposent :

- De la même dérivation.
- Du même chemin de sortie attendu.
- D'un accès au même cache binaire.

Si la première machine a déjà construit le paquet, la seconde peut
récupérer la sortie au lieu de la compiler à nouveau.

``` text
             Même dérivation
              /          \
             /            \
      Machine A          Machine B
          |                  |
       Construction      Consultation
          |               du cache
          v                  |
      Sortie store            v
                         Téléchargement
                         de la sortie
```

Des services tels que Cachix et le cache officiel de NixOS distribuent
des artefacts de construction de cette manière.

Un cache binaire distribue des objets du store déjà construits, associés
à leurs identités attendues.

La correspondance de l'identité d'une dérivation ne prouve toutefois
pas, à elle seule, que deux machines produiront des octets identiques.
La reproductibilité dépend également du caractère déterministe de la
construction et de son isolation correcte.

### Utilisation en intégration continue

Un pipeline CI peut fonctionner ainsi :

``` text
Développeur pousse un commit
          |
          v
      Exécuteur CI
          |
          v
       nix build
          |
          v
      Cache binaire
          |
          v
Réutilisation sur d'autres machines
```

Une construction peut ainsi être réalisée une seule fois puis réutilisée
sur :

- Les postes de développement.
- Les exécuteurs d'intégration continue.
- Les machines NixOS.
- Les constructions de conteneurs.
- Les serveurs de déploiement.

C'est l'une des raisons pour lesquelles Nix est particulièrement adapté
aux environnements de développement distribués.

## Inspection des dérivations

L'inspection directe des fichiers `.drv` permet de comprendre
concrètement le modèle de construction de Nix.

### Obtenir le chemin de dérivation

``` bash
nix eval --raw nixpkgs#hello.drvPath
```

### Obtenir le chemin de sortie

``` bash
nix eval --raw nixpkgs#hello.outPath
```

### Afficher la structure de la dérivation

``` bash
nix derivation show nixpkgs#hello
```

Ou directement à partir d'un fichier `.drv` :

``` bash
nix derivation show /nix/store/...drv
```

### Construire une dérivation

``` bash
nix build nixpkgs#hello
```

### Construire en affichant les journaux détaillés

``` bash
nix build nixpkgs#hello -L --show-trace
```

### Inspecter les références d'un fichier du store

``` bash
nix-store -q --references /nix/store/...drv
```

### Inspecter les dépendances d'exécution

``` bash
nix-store -q --references ./result
```

### Inspecter les objets qui référencent un chemin

``` bash
nix-store -q --referrers /nix/store/...
```

### Construire sans utiliser les substituts des caches binaires

``` bash
nix build nixpkgs#hello --option substitute false
```

Cette dernière commande permet d'étudier le comportement d'une
construction locale sans télécharger un résultat déjà disponible dans un
cache.

## Expérience pratique : créer une dérivation

L'exemple suivant crée la dérivation la plus simple possible.

Créer un fichier `flake.nix` :

``` nix
{
  outputs = { self }: {
    packages.x86_64-linux.default =
      derivation {
        name = "hello-derivation";

        system = "x86_64-linux";

        builder = "/bin/sh";

        args = [
          "-c"
          ''
            mkdir -p $out
            echo "Hello from a derivation" > $out/message
          ''
        ];
      };
  };
}
```

Le chemin `/bin/sh` est volontairement simpliste. Pour une dérivation
pratique, il est préférable d'utiliser un shell provenant du store Nix.

Une version plus robuste utilise nixpkgs :

``` nix
{
  inputs.nixpkgs.url =
    "github:NixOS/nixpkgs/nixos-unstable";

  outputs = { nixpkgs, ... }:
  let
    system = "x86_64-linux";
    pkgs = nixpkgs.legacyPackages.${system};
  in {
    packages.${system}.default =
      derivation {
        name = "hello-derivation";

        inherit system;

        builder = "${pkgs.bash}/bin/bash";

        args = [
          "-c"
          ''
            mkdir -p $out
            echo "Hello from a derivation" > $out/message
          ''
        ];
      };
  };
}
```

Construire la dérivation :

``` bash
nix build
```

Inspecter la sortie :

``` bash
cat result/message
```

Résultat attendu :

``` text
Hello from a derivation
```

Inspecter le chemin de dérivation :

``` bash
nix eval --raw .#default.drvPath
```

Inspecter le chemin de sortie :

``` bash
nix eval --raw .#default.outPath
```

Afficher la spécification de construction sérialisée :

``` bash
nix derivation show .#default
```

Cet exemple réalise une construction Nix complète sans utiliser
`stdenv.mkDerivation`.

Il permet de rendre visibles les mécanismes normalement masqués par
cette abstraction.

## Dérivation et concepts Nix associés

Les notions suivantes sont fréquemment confondues.

  -----------------------------------------------------------------------
  Concept                             Signification
  ----------------------------------- -----------------------------------
  Expression Nix                      Code évalué par l'évaluateur Nix

  Dérivation                          Spécification de construction

  `.drv`                              Dérivation sérialisée et stockée
                                      dans le store

  Sortie de dérivation                Artefact produit par la réalisation
                                      d'une dérivation

  Chemin du store                     Identifiant et emplacement d'un
                                      objet du store

  Fermeture (*closure*)               Objet du store et ensemble de ses
                                      références transitives

  Paquet                              Généralement un ensemble
                                      d'attributs Nix représentant un
                                      artefact constructible

  `mkDerivation`                      Fonction de haut niveau qui
                                      construit des dérivations

  `stdenv`                            Environnement de construction
                                      standard de nixpkgs

Cache binaire                       Mécanisme de distribution d'objets
                                      du store déjà construits
  -----------------------------------------------------------------------

La distinction essentielle peut être résumée ainsi :

``` text
Expression Nix
      |
      | évaluation
      v
Dérivation (.drv)
      |
      | réalisation
      v
Sortie dans le store
      |
      | références
      v
Fermeture d'exécution
```

## Séparation entre description et exécution

Nix sépare la description d'un calcul de son exécution.

Cette séparation entraîne plusieurs conséquences importantes.

### L'évaluation ne nécessite pas la construction

Il est possible d'évaluer un paquet et d'inspecter sa dérivation sans le
compiler.

``` bash
nix eval --raw nixpkgs#hello.drvPath
```

Cette possibilité est utile pour les outils, l'analyse et l'inspection
des dépendances.

### Une réalisation ne nécessite pas nécessairement une compilation

La sortie demandée peut déjà exister localement ou être disponible dans
un cache binaire.

Nix peut alors réaliser la dérivation sans exécuter son constructeur.

### Les dérivations sont composables

Une dérivation peut référencer la sortie d'une autre dérivation avant
même que celle-ci ait été construite.

Cela permet à Nix de construire de grands graphes de dépendances de
manière déclarative.

### Les dérivations sont adressables indépendamment

Les dérivations et leurs sorties possèdent des identités dans le store.
Nix peut ainsi les mettre en cache, les distribuer, les référencer et
les réutiliser indépendamment.

### Les dérivations rendent les systèmes de construction déclaratifs

Au lieu de décrire une séquence impérative :

``` text
Installer GCC.
Installer OpenSSL.
Télécharger les sources.
Configurer le projet.
Compiler.
Installer.
```

La dérivation décrit les entrées, les dépendances et la procédure de
construction.

Nix détermine l'ordre d'exécution à partir du graphe de dépendances.

## Modèle mental à retenir

Une dérivation peut être considérée comme un nœud d'un graphe de calcul.

``` text
             DÉRIVATION
    Spécification déclarative d'un calcul
                  |
          +-------+-------+
          |               |
        Entrées         Exécution
          |               |
   Sources, outils,   Constructeur,
   bibliothèques,     arguments,
   dépendances        environnement,
                      plateforme
          |               |
          +-------+-------+
                  |
                  v
          RÉALISATION
     Nix planifie, exécute ou
       substitue le calcul
                  |
                  v
          OBJETS DU STORE
     Artefacts immuables, avec
     identités et références
```

Ce modèle permet de comprendre plusieurs fonctionnalités de Nix :

- `nixpkgs` est essentiellement une collection de fonctions qui
    construisent des dérivations.
- `mkDerivation` est une abstraction permettant de créer des
    dérivations.
- Les configurations NixOS produisent finalement des dérivations pour
    les artefacts du système.
- Les configurations Home Manager produisent des dérivations pour les
    artefacts de l'environnement utilisateur.
- Les flakes exposent des dérivations et d'autres valeurs Nix au moyen
    d'interfaces standardisées.
- Les caches binaires distribuent les sorties des dérivations.
- Les générations NixOS référencent des artefacts du store produits
    par des dérivations.

**La dérivation est l'unité fondamentale de calcul dans Nix.** Les
flakes organisent les projets, les expressions Nix décrivent les
calculs, les dérivations formalisent ces calculs et le store Nix
conserve les résultats réalisés.
