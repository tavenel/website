---
license: © 2026 Tom Avenel under 󰵫  BY-SA 4.0
title: Introduction à Nix
type: cours
sidebar:
  order: 2
description: Introduction au langage Nix et à son écosystème
---

## Présentation de Nix

### Les différentes dimensions de Nix

Le terme Nix désigne plusieurs éléments complémentaires.

| Élément      | Rôle                                                                                                       |
| ------------ | ---------------------------------------------------------------------------------------------------------- |
| Langage Nix  | Langage déclaratif et fonctionnel utilisé pour décrire des valeurs, des paquets et des configurations.     |
| Nix CLI      | Interface en ligne de commande permettant d'évaluer, construire, installer et gérer les éléments du store. |
| Nix store    | Espace de stockage des sources, dérivations et résultats de construction.                                  |
| Nixpkgs      | Collection de paquets et de bibliothèques Nix, comprenant notamment le système de modules.                 |
| NixOS        | Distribution Linux dont la configuration système est décrite avec Nix.                                     |
| Home Manager | Gestion déclarative de l'environnement utilisateur avec un système de modules similaire à celui de NixOS.  |
| Flakes       | Mécanisme de gestion des entrées, dépendances et sorties d'un projet Nix.                                  |

Ces composants ne sont pas interchangeables.

Le langage Nix permet de décrire une dérivation, mais ce n'est pas lui-même le moteur qui compile le logiciel. Le moteur Nix réalise les dérivations et gère leurs dépendances.

De la même manière, NixOS n'est pas un langage distinct : il utilise le langage Nix et le système de modules de Nixpkgs pour construire une configuration système.

### Le modèle déclaratif

Une configuration Nix décrit un état souhaité plutôt qu'une succession d'opérations à effectuer.

Par exemple, une configuration traditionnelle pourrait installer un paquet avec une commande impérative :

```
apt install nginx
```

Avec NixOS, le paquet et le service peuvent être déclarés dans la configuration :

```
{
  services.nginx.enable = true;
}
```

Le système de modules interprète cette déclaration, calcule la configuration résultante et construit les éléments nécessaires.

Le caractère déclaratif ne signifie pas que Nix ignore les opérations. Il signifie que les opérations de construction et de déploiement sont déduites d'une description de l'état attendu.

## Le langage Nix

### Caractéristiques générales

Le langage Nix est un langage fonctionnel, paresseux et fortement orienté vers la composition de valeurs.

Ses principales caractéristiques sont :

- évaluation paresseuse (*lazy evaluation*) ;
- fonctions de première classe ;
- fonctions anonymes et application partielle ;
- immutabilité des valeurs ;
- expressions plutôt qu'instructions ;
- ensembles d'attributs (*attribute sets*) ;
- listes et fonctions de transformation ;
- absence d'effets de bord ordinaires dans le langage lui-même.

Nix utilise une syntaxe relativement compacte. Une bonne compréhension de cette syntaxe est indispensable pour lire les configurations NixOS et les expressions Nixpkgs.

### Valeurs et types

Les principaux types du langage sont :

| Type                 | Exemple                          |
| -------------------- | -------------------------------- |
| Entier               | `42`                             |
| Flottant             | `3.14`                           |
| Booléen              | `true`                           |
| Chaîne               | `"hello"`                        |
| Chemin               | `./configuration.nix`            |
| Liste                | `[ 1 2 3 ]`                      |
| Ensemble d'attributs | `{ name = "nix"; version = 1; }` |
| Fonction             | `x: x + 1`                       |
| Null                 | `null`                           |

Les valeurs sont immuables : une valeur définie ne peut pas être modifiée en place.

Une expression peut toutefois produire une nouvelle valeur à partir d'une autre.

### Expressions

Tout élément du langage Nix est une expression qui produit une valeur.

Exemple :

```
1 + 2
```

Cette expression produit `3`.

Une expression peut être composée d'autres expressions :

```
{
  name = "example";
  version = 1;
  enabled = true;
}
```

Le résultat est un ensemble d'attributs.

Contrairement à un langage impératif, Nix ne repose pas sur une succession d'instructions exécutées dans un ordre déterminé. La structure du programme est construite autour de valeurs et de leur composition.

### Ensembles d'attributs

Les ensembles d'attributs sont une structure fondamentale du langage.

```
{
  name = "nginx";
  version = "1.27";
  enable = true;
}
```

L'accès aux attributs se fait avec la notation pointée :

```
package.name
```

Les ensembles peuvent être imbriqués :

```
{
  services = {
    nginx = {
      enable = true;
      virtualHosts.example = {
        root = "/var/www";
      };
    };
  };
}
```

La notation pointée peut également être utilisée pour déclarer directement des attributs imbriqués :

```
{
  services.nginx.enable = true;
  services.nginx.virtualHosts.example.root = "/var/www";
}
```

Ces deux expressions produisent des structures équivalentes.

### Définition d'attributs et `inherit`

Le mot-clé `inherit` permet de reprendre une valeur existante dans un nouvel ensemble.

```
let
  packageName = "nginx";
  packageVersion = "1.27";
in
{
  inherit packageName packageVersion;
}
```

Il est également possible d'importer un attribut depuis un autre ensemble :

```
let
  pkgs = import <nixpkgs> {};
in
{
  inherit (pkgs) hello git vim;
}
```

Cette syntaxe équivaut à :

```
let
  pkgs = import <nixpkgs> {};
in
{
  hello = pkgs.hello;
  git = pkgs.git;
  vim = pkgs.vim;
}
```

### Variables locales avec `let ...`

Le mot-clé `let` permet de définir des valeurs locales.

```
let
  name = "nix";
  version = "2.25";
in
{
  package = name;
  release = version;
}
```

Le résultat est :

```
{
  package = "nix";
  release = "2.25";
}
```

Les définitions d'un bloc `let` peuvent se référencer mutuellement.

```
let
  firstName = "Ada";
  lastName = "Lovelace";
  fullName = "${firstName} ${lastName}";
in
fullName
```

Cette possibilité repose sur la portée récursive des définitions locales.

### Fonctions

Les fonctions sont des valeurs de première classe.

Une fonction simple s'écrit :

```
x: x + 1
```

Elle reçoit un argument `x` et retourne `x + 1`.

L'application d'une fonction s'effectue sans parenthèses obligatoires :

```
(x: x + 1) 41
```

Résultat :

```
42
```

Une fonction peut être stockée dans une variable :

```
let
  increment = x: x + 1;
in
increment 41
```

### Fonctions à plusieurs arguments

Nix utilise principalement des fonctions à un argument. Une fonction qui semble prendre plusieurs arguments est généralement une fonction retournant une autre fonction.

```
x: y: x + y
```

Application :

```
((x: y: x + y) 10) 20
```

Résultat :

```
30
```

Cette caractéristique permet l'application partielle.

```
let
  add = x: y: x + y;
  addTen = add 10;
in
addTen 5
```

Résultat :

```
15
```

### Fonctions avec ensembles d'attributs

Dans Nix, les fonctions reçoivent fréquemment un ensemble d'attributs.

```
{ name, version }:
"${name}-${version}"
```

Appel :

```
({
  name = "nginx";
  version = "1.27";
})
```

Les accolades dans la déclaration de la fonction indiquent que l'argument attendu est un ensemble contenant les attributs nommés.

Une valeur par défaut peut être définie :

```
{ name, version ? "latest" }:
"${name}-${version}"
```

Il est également possible d'accepter des attributs supplémentaires :

```
{ name, ... }:
name
```

L'expression `...` indique que la fonction accepte des attributs qui ne sont pas explicitement mentionnés dans sa signature.

Le contenu complet de l'ensemble peut être récupéré avec `@` :

```
args@{ name, ... }:
{
  inherit name;
  original = args;
}
```

Cette syntaxe est fréquente dans les modules NixOS.

### Évaluation paresseuse

Nix utilise l'évaluation paresseuse : une expression n'est évaluée que lorsque sa valeur est nécessaire.

Exemple :

```
let
  unused = throw "Cette expression ne doit pas être évaluée";
in
42
```

Résultat :

```
42
```

L'expression `unused` n'est jamais utilisée. Elle n'est donc pas évaluée et l'erreur n'est pas déclenchée.

Cette propriété est particulièrement importante dans les configurations complexes.

Elle permet notamment de construire des ensembles contenant des valeurs qui dépendent les unes des autres sans imposer un ordre d'évaluation impératif.

### Ensembles récursifs avec `rec`

Le mot-clé `rec` permet aux attributs d'un ensemble de se référencer mutuellement.

```
rec {
  firstName = "Ada";
  lastName = "Lovelace";
  fullName = "${firstName} ${lastName}";
}
```

Sans `rec`, les attributs ne sont pas automatiquement visibles les uns des autres.

Une alternative souvent préférable est l'utilisation de `let` :

```
let
  firstName = "Ada";
  lastName = "Lovelace";
in
{
  inherit firstName lastName;
  fullName = "${firstName} ${lastName}";
}
```

Cette forme rend les dépendances plus explicites.

### Conditions

Les expressions conditionnelles utilisent `if ... then ... else`.

```
let
  production = true;
in
{
  debug = if production then false else true;
}
```

Une expression `if` doit toujours comporter une branche `else`.

### Assertions et vérifications

Les assertions permettent de vérifier une condition pendant l'évaluation.

```
assert version >= 2;

{
  version = 2;
}
```

L'évaluation échoue si la condition est fausse.

Le mot-clé `assert` est particulièrement utile pour vérifier des préconditions dans des fonctions et des modules.

### Listes

Les listes sont des séquences ordonnées.

```
[ "git" "vim" "curl" ]
```

Les listes sont notamment utilisées pour déclarer les paquets :

```
{
  environment.systemPackages = [
    pkgs.git
    pkgs.vim
    pkgs.curl
  ];
}
```

Quelques fonctions utiles :

```
builtins.length [ 1 2 3 ]
builtins.head [ 1 2 3 ]
builtins.tail [ 1 2 3 ]
builtins.elem 2 [ 1 2 3 ]
```

Résultats respectifs :

```
3
1
[ 2 3 ]
true
```

### Fonctions de transformation des listes

Les fonctions `map`, `filter` et `foldl'` sont très utilisées.

`map` applique une fonction à chaque élément :

```
map (x: x * 2) [ 1 2 3 ]
```

Résultat :

```
[ 2 4 6 ]
```

`filter` conserve les éléments qui satisfont un prédicat :

```
filter (x: x > 2) [ 1 2 3 4 ]
```

Résultat :

```
[ 3 4 ]
```

`foldl'` réduit une liste à une valeur :

```
builtins.foldl' (acc: x: acc + x) 0 [ 1 2 3 4 ]
```

Résultat :

```
10
```

Ces fonctions permettent de manipuler des collections sans utiliser de boucles impératives.

### Chaînes et interpolation

Les chaînes sont délimitées par des guillemets doubles.

```
"Hello Nix"
```

L'interpolation utilise `${...}` :

```
let
  name = "Nix";
in
"Hello ${name}"
```

Les chaînes multi-lignes peuvent utiliser deux apostrophes :

```
''
  Première ligne
  Deuxième ligne
''
```

Cette syntaxe est particulièrement utile pour générer des fichiers de configuration et des scripts.

### Les chemins

Les chemins constituent un type distinct des chaînes.

```
./configuration.nix
../modules/ssh.nix
/etc/nixos
```

Un chemin peut être importé :

```
import ./configuration.nix
```

L'opérateur `+` peut combiner un chemin et une chaîne :

```
./config + "/nginx.conf"
```

Cette expression produit un chemin.

La distinction entre chemin et chaîne est importante, notamment parce que les chemins peuvent être copiés dans le store Nix lors de leur utilisation dans certains contextes.

### `with`

Le mot-clé `with` permet de rendre les attributs d'un ensemble accessibles sans préfixe.

```
with builtins;
{
  length = length [ 1 2 3 ];
  head = head [ 1 2 3 ];
}
```

Cette syntaxe peut être pratique, mais son usage excessif nuit à la lisibilité. La provenance des noms utilisés devient moins évidente.

Dans les configurations modernes, il est souvent préférable d'utiliser des références explicites :

```
{
  length = builtins.length [ 1 2 3 ];
}
```

## La bibliothèque standard et Nixpkgs

### `builtins`

Le langage Nix fournit un ensemble de fonctions intégrées accessibles via `builtins`.

Exemples :

```
builtins.attrNames
builtins.attrValues
builtins.mapAttrs
builtins.filter
builtins.toJSON
builtins.readFile
builtins.pathExists
```

Ces fonctions sont disponibles sans importer de bibliothèque externe.

La documentation complète est accessible dans le manuel du langage Nix.

### `lib`

Nixpkgs fournit une bibliothèque de fonctions appelée `lib`.

Elle contient de nombreuses fonctions utilitaires pour manipuler les ensembles, listes, chaînes, chemins et structures de configuration.

Exemples :

```
lib.mapAttrs
lib.filterAttrs
lib.concatStringsSep
lib.optional
lib.optionals
lib.mkIf
lib.mkMerge
lib.mkDefault
lib.mkForce
```

`lib` n'est pas un élément intrinsèque du langage. Elle est fournie par Nixpkgs.

Exemple d'importation :

```
let
  pkgs = import <nixpkgs> {};
in
{
  inherit (pkgs) lib;
}
```

Dans un flake, `lib` est généralement accessible depuis l'entrée Nixpkgs :

```
inputs.nixpkgs.lib
```

### `pkgs`

`pkgs` désigne généralement l'ensemble des paquets de Nixpkgs pour une plateforme donnée.

Exemple :

```
let
  pkgs = import <nixpkgs> {
    system = "x86_64-linux";
  };
in
{
  packages = [
    pkgs.git
    pkgs.vim
    pkgs.hello
  ];
}
```

Dans une configuration NixOS ou Home Manager, `pkgs` est généralement fourni automatiquement par le système de modules.

Il ne faut pas confondre :

- `nixpkgs` : la source et la bibliothèque de paquets ;
- `pkgs` : une instance de l'ensemble des paquets évaluée avec une configuration donnée.

## Importation et composition des expressions

### `import`

La fonction `import` évalue un fichier Nix et retourne la valeur de son expression.

Fichier `message.nix` :

```
{
  text = "Hello";
}
```

Utilisation :

```
let
  message = import ./message.nix;
in
message.text
```

Résultat :

```
"Hello"
```

Un fichier Nix peut également retourner une fonction :

```
{ name }:
{
  greeting = "Hello ${name}";
}
```

Importation et application :

```
(import ./greeting.nix) {
  name = "Nix";
}
```

`import` ne constitue pas un système de modules. Il ne fusionne pas automatiquement les valeurs retournées par plusieurs fichiers.

### Composition d'ensembles

La composition de deux ensembles peut être réalisée avec l'opérateur `//`.

```
{
  name = "nix";
  version = 1;
}
//
{
  version = 2;
  enabled = true;
}
```

Résultat :

```
{
  name = "nix";
  version = 2;
  enabled = true;
}
```

En cas de collision, l'ensemble de droite prend la priorité.

Cette opération est superficielle : elle ne réalise pas une fusion récursive des ensembles imbriqués.

Exemple :

```
{
  services.nginx.enable = true;
}
//
{
  services.openssh.enable = true;
}
```

Le résultat ne contient pas automatiquement les deux services. L'attribut `services` du second ensemble remplace celui du premier.

Pour réaliser une fusion récursive, la bibliothèque Nixpkgs fournit notamment `lib.recursiveUpdate`.

```
lib.recursiveUpdate
  {
    services.nginx.enable = true;
  }
  {
    services.openssh.enable = true;
  }
```

## Le store Nix

### Présentation

Le store Nix est l'espace dans lequel sont stockés les éléments gérés par Nix.

Sur les installations classiques, il se trouve dans :

```
/nix/store
```

Il contient notamment :

- les sources copiées dans le store ;
- les dérivations ;
- les résultats de construction ;
- les dépendances nécessaires à l'exécution des paquets.

Un élément du store possède un chemin unique, généralement composé d'un hash et d'un nom descriptif.

Exemple :

```
/nix/store/abc123...-hello-2.12.1
```

Le hash permet de distinguer les éléments du store.

Deux constructions ayant des entrées et paramètres différents peuvent produire des chemins distincts, même si leurs noms de paquets sont identiques.

### Immutabilité du store

Les éléments du store sont conçus pour être immuables après leur construction.

Une nouvelle version d'un paquet produit généralement un nouveau chemin dans le store plutôt que de modifier le paquet existant.

Cette propriété permet :

- la coexistence de plusieurs versions ;
- les mises à jour reproductibles ;
- les retours à une génération précédente ;
- le partage des dépendances entre plusieurs configurations.

### Les références du store

Un paquet peut dépendre d'autres chemins du store.

Par exemple, un programme peut référencer :

- un interpréteur ;
- des bibliothèques partagées ;
- des certificats ;
- des fichiers de données.

Ces références constituent les dépendances d'exécution du paquet.

L'ensemble des dépendances transitives nécessaires à un élément est appelé sa fermeture de références (*closure*).

Pour examiner cette fermeture :

```
nix path-info -r /nix/store/...-hello
```

Pour obtenir des informations de taille :

```
nix path-info -rSh /nix/store/...-hello
```

## Les dérivations

### Définition

Une dérivation est une description déclarative d'une construction.

Elle définit les informations nécessaires à la réalisation d'un résultat dans le store :

- les sources ;
- les dépendances de construction ;
- les outils utilisés ;
- les variables d'environnement ;
- le constructeur ;
- les sorties attendues.

Une dérivation n'est pas le paquet construit. Elle décrit comment produire ce paquet.

Le fichier de dérivation est lui-même stocké dans le store, avec une extension `.drv`.

### Cycle de construction

Le processus général est le suivant :

```
Expression Nix
     |
     v
Évaluation
     |
     v
Dérivation (.drv)
     |
     v
Construction ou substitution
     |
     v
Résultat dans le store
     |
     v
Fermeture de dépendances
```

L'évaluation transforme une expression Nix en une dérivation.

La dérivation est ensuite réalisée par le moteur de construction Nix.

Si un résultat compatible existe déjà dans un cache binaire, il peut être téléchargé plutôt que reconstruit localement.

### `derivation` et `mkDerivation`

Le langage Nix fournit une fonction primitive appelée `derivation`.

Elle permet de construire directement une description de construction, mais son utilisation à bas niveau est rarement nécessaire.

Nixpkgs fournit une abstraction plus pratique : `stdenv.mkDerivation`.

Exemple :

```
{ pkgs }:

pkgs.stdenv.mkDerivation {
  pname = "example";
  version = "1.0";

  src = ./src;

  buildPhase = ''
    echo "Building example"
  '';

  installPhase = ''
    mkdir -p $out/bin
    echo "Hello" > $out/bin/example
    chmod +x $out/bin/example
  '';
}
```

`mkDerivation` prend en charge de nombreux détails de la construction, notamment les phases standards, les dépendances et l'environnement de build.

### Les dépendances de construction

Une dérivation peut dépendre d'autres dérivations.

Par exemple, compiler un programme C nécessite généralement :

- un compilateur ;
- un système de build ;
- les sources ;
- éventuellement des bibliothèques de développement.

Ces dépendances constituent le graphe de construction.

Il faut distinguer les dépendances de construction des dépendances d'exécution.

Un compilateur peut être nécessaire pour construire un programme sans être nécessaire pour exécuter le programme final.

### Les entrées d'une dérivation

Une dérivation distingue notamment :

- les autres dérivations nécessaires à sa construction (`inputDrvs`) ;
- les sources et chemins du store utilisés comme entrées (`inputSrcs`).

Ces informations permettent à Nix de déterminer le graphe de construction.

### Les sorties

La variable d'environnement `$out` représente généralement la sortie principale d'une dérivation.

Exemple :

```
installPhase = ''
  mkdir -p $out/bin
  cp example $out/bin/
'';
```

Le résultat est installé dans un chemin du store.

Certaines dérivations peuvent définir plusieurs sorties, par exemple une sortie contenant les exécutables et une autre contenant les bibliothèques.

### Chemin de dérivation et chemin de sortie

Il est important de distinguer :

- le chemin `.drv`, qui décrit la construction ;
- le chemin de sortie, qui contient le résultat construit.

Pour examiner le chemin de dérivation d'un paquet :

```
nix eval --raw nixpkgs#hello.drvPath
```

Pour examiner son chemin de sortie :

```
nix eval --raw nixpkgs#hello.outPath
```

Pour afficher la description d'une dérivation :

```
nix derivation show nixpkgs#hello
```

### Reproductibilité

Une construction est reproductible lorsque les mêmes entrées et paramètres produisent le même résultat attendu.

Nix vise à rendre les constructions aussi déterministes que possible en isolant les dépendances et en contrôlant les entrées.

La reproductibilité dépend toutefois de la qualité des expressions de construction.

Une dérivation qui utilise des dépendances externes non déclarées, des données variables ou des informations provenant de l'environnement hôte peut ne pas être reproductible.

### Les types de dérivations

Plusieurs modèles de dérivation existent.

Les dérivations classiques dites *input-addressed* sont identifiées en fonction de leurs entrées de construction.

Les dérivations *fixed-output* déclarent une sortie attendue avec un hash connu. Elles sont notamment utilisées pour récupérer des sources externes.

Les dérivations *content-addressed* utilisent une identification fondée sur le contenu des sorties, selon les mécanismes et fonctionnalités de Nix concernés.

Ces modèles ont des implications différentes sur la manière dont les chemins du store sont déterminés et sur les possibilités de partage des résultats.

## Le système de modules de Nixpkgs

### Pourquoi un système de modules ?

Une configuration NixOS peut contenir des centaines d'options.

Regrouper toute la configuration dans un seul fichier deviendrait rapidement difficile à maintenir.

Le système de modules permet de décomposer cette configuration en plusieurs unités indépendantes, puis de les fusionner.

Un module peut :

- déclarer des options ;
- définir des valeurs ;
- importer d'autres modules ;
- conditionner des définitions ;
- appliquer des priorités ;
- ajouter des contraintes.

Le système calcule une configuration finale à partir de l'ensemble des modules.

### Structure d'un module

Un module NixOS est généralement un ensemble d'attributs :

```
{
  services.openssh.enable = true;
}
```

Il peut également être une fonction recevant un ensemble d'arguments :

```
{ config, lib, pkgs, ... }:

{
  services.openssh.enable = true;
}
```

Les arguments les plus courants sont :

| Argument      | Description                                               |
| ------------- | --------------------------------------------------------- |
| `config`      | Configuration résultante accessible pendant l'évaluation. |
| `lib`         | Bibliothèque de fonctions Nixpkgs.                        |
| `pkgs`        | Ensemble des paquets disponible pour la configuration.    |
| `options`     | Options déclarées dans le système de modules.             |
| `modulesPath` | Chemin vers les modules NixOS fournis par Nixpkgs.        |

Le mécanisme de modules fournit automatiquement les arguments connus. Les arguments supplémentaires peuvent être transmis explicitement.

### La structure `imports`

Un module peut importer d'autres modules.

```
{
  imports = [
    ./networking.nix
    ./ssh.nix
    ./users.nix
  ];
}
```

Le système de modules collecte les modules importés et les évalue dans le même système de configuration.

Les imports permettent de construire une hiérarchie de modules sans avoir à fusionner manuellement les ensembles.

### `options` et `config`

Un module peut déclarer des options dans l'attribut `options` et leur fournir des valeurs dans `config`.

Exemple :

```
{ lib, config, ... }:

{
  options.myService.enable =
    lib.mkEnableOption "my service";

  config = lib.mkIf config.myService.enable {
    environment.systemPackages = [
      pkgs.hello
    ];
  };
}
```

Cet exemple illustre les deux parties fondamentales d'un module :

- `options` définit l'interface ;
- `config` fournit les valeurs de configuration.

Dans un module NixOS, il est également possible de déclarer directement des options système existantes sans créer d'options personnalisées.

### Déclarer une option

La bibliothèque `lib` fournit des fonctions pour déclarer des options.

Exemple :

```
{ lib, ... }:

{
  options.myService.enable =
    lib.mkEnableOption "my service";
}
```

`mkEnableOption` crée une option booléenne dont la valeur par défaut est généralement `false`.

Une option peut être définie plus explicitement :

```
{ lib, ... }:

{
  options.myService.port = lib.mkOption {
    type = lib.types.port;
    default = 8080;
    description = "Port d'écoute du service.";
  };
}
```

Le système de modules utilise le type pour vérifier les valeurs fournies.

### Types d'options

Les types d'options permettent de valider les valeurs et de définir leur comportement de fusion.

Exemples :

```
lib.types.bool
lib.types.str
lib.types.int
lib.types.port
lib.types.path
lib.types.package
lib.types.listOf lib.types.str
lib.types.attrsOf lib.types.str
lib.types.nullOr lib.types.str
```

Une option de type `listOf` peut fusionner plusieurs définitions sous forme de liste.

Une option de type `attrsOf` peut fusionner des ensembles d'attributs selon les règles de son type.

Les types ne servent donc pas uniquement à la validation : ils participent au mécanisme de fusion.

### Le processus de fusion

Le système de modules collecte toutes les définitions d'une option et les fusionne en une valeur finale.

Contrairement à une simple opération `//`, cette fusion tient compte :

- du type de l'option ;
- des priorités ;
- des définitions conditionnelles ;
- des valeurs par défaut ;
- des contraintes de cohérence.

Exemple :

Module A :

```
{
  services.openssh.enable = true;
}
```

Module B :

```
{
  services.openssh.enable = true;
}
```

Les deux définitions sont compatibles : la valeur finale est `true`.

En revanche, deux définitions incompatibles de même priorité peuvent provoquer une erreur.

### Priorités des définitions

Le système de modules utilise des priorités pour résoudre les conflits.

Quelques mécanismes importants :

| Mécanisme            | Rôle                                                            |
| -------------------- | --------------------------------------------------------------- |
| Définition ordinaire | Priorité standard.                                              |
| `lib.mkDefault`      | Définition de priorité plus faible qu'une définition ordinaire. |
| `lib.mkForce`        | Définition de priorité plus forte qu'une définition ordinaire.  |
| `lib.mkOverride`     | Permet de définir une priorité personnalisée.                   |

Exemple :

```
{
  services.openssh.enable = lib.mkDefault true;
}
```

Une autre définition ordinaire peut remplacer cette valeur.

Avec `mkForce` :

```
{
  services.openssh.enable = lib.mkForce false;
}
```

La définition forcée prend le dessus sur les définitions ordinaires et les valeurs par défaut.

Les priorités ne sont pas simplement un ordre d'importation : elles font partie du mécanisme de fusion du système de modules.

### Fusion des listes

Les options de type liste peuvent agréger plusieurs définitions.

Module A :

```
{
  environment.systemPackages = [
    pkgs.git
  ];
}
```

Module B :

```
{
  environment.systemPackages = [
    pkgs.vim
  ];
}
```

La configuration finale contient les deux paquets.

Les listes peuvent également être ordonnées à l'aide de fonctions comme :

```
lib.mkBefore
lib.mkAfter
```

Ces fonctions permettent de contrôler l'ordre des éléments dans certaines options de type liste.

### Définitions conditionnelles avec `mkIf`

`lib.mkIf` permet de conditionner un ensemble de définitions.

```
{ lib, config, ... }:

{
  config = lib.mkIf config.myService.enable {
    services.openssh.enable = true;
  };
}
```

Cette approche est préférable à certaines constructions conditionnelles directement autour de la structure complète du module.

`mkIf` permet au système de modules de traiter les définitions conditionnelles dans son mécanisme de fusion.

### Fusion explicite avec `mkMerge`

`lib.mkMerge` permet de fournir plusieurs ensembles de définitions à fusionner.

```
{ lib, ... }:

{
  config = lib.mkMerge [
    {
      services.openssh.enable = true;
    }

    {
      networking.firewall.enable = true;
    }
  ];
}
```

Cette fonction est utile lorsqu'une configuration est construite à partir de plusieurs branches ou fragments.

### Dépendances circulaires et évaluation paresseuse

Les modules peuvent se référencer mutuellement via `config`.

Cette possibilité est puissante, mais nécessite de comprendre les dépendances d'évaluation.

Exemple :

```
{ config, ... }:

{
  services.example.enable =
    config.myFeature.enable;

  myFeature.enable = true;
}
```

Cette configuration est valide si les dépendances ne créent pas de cycle problématique.

Une dépendance circulaire dans laquelle une valeur doit être connue pour calculer sa propre définition peut provoquer une erreur de boucle infinie.

L'évaluation paresseuse de Nix ne supprime donc pas toutes les possibilités de dépendance circulaire.

## Construire une configuration NixOS

### `nixosSystem`

La fonction `nixosSystem` est fournie par Nixpkgs.

Elle permet de construire une configuration NixOS à partir d'un ensemble de modules.

Exemple :

```
nixpkgs.lib.nixosSystem {
  system = "x86_64-linux";

  modules = [
    ./configuration.nix
    ./hardware-configuration.nix
  ];
}
```

Cette fonction orchestre notamment :

- l'initialisation du système de modules NixOS ;
- l'importation des modules fournis ;
- l'évaluation des options ;
- la construction de la configuration finale ;
- l'exposition des résultats nécessaires à la génération d'une configuration système.

Elle ne construit pas directement une image ou une machine virtuelle. Elle retourne un ensemble de valeurs représentant la configuration NixOS évaluée.

### Le paramètre `system`

Le paramètre `system` indique la plateforme cible.

Exemples :

```
"x86_64-linux"
"aarch64-linux"
"x86_64-darwin"
"aarch64-darwin"
```

Cette valeur intervient notamment dans la sélection des paquets et des outils adaptés à la plateforme.

### Le paramètre `modules`

`modules` contient la liste des modules qui composent la configuration.

```
modules = [
  ./hardware-configuration.nix
  ./users.nix
  ./networking.nix
];
```

Il est possible de mélanger :

- des chemins vers des fichiers Nix ;
- des ensembles représentant des modules ;
- des fonctions retournant des modules.

Exemple :

```
modules = [
  ./hardware-configuration.nix

  ({ pkgs, ... }: {
    environment.systemPackages = [
      pkgs.git
      pkgs.vim
    ];
  })
];
```

### `specialArgs`

`specialArgs` permet de transmettre des arguments supplémentaires aux modules.

```
nixpkgs.lib.nixosSystem {
  system = "x86_64-linux";

  specialArgs = {
    inherit inputs;
  };

  modules = [
    ./configuration.nix
  ];
}
```

Le module peut alors recevoir `inputs` :

```
{ inputs, ... }:

{
  imports = [
    inputs.some-flake.nixosModules.default
  ];
}
```

Cette approche est courante dans les architectures utilisant des flakes.

Il convient toutefois d'éviter de transformer `specialArgs` en mécanisme général de transmission de toutes les dépendances. Les dépendances doivent rester explicites et la composition doit privilégier les mécanismes normaux du système de modules.

### Résultat de `nixosSystem`

La fonction retourne un ensemble contenant notamment :

```
config
options
pkgs
system
```

La configuration complète peut être consultée via :

```
nixosConfigurations.hostname.config
```

Les résultats incluent également les attributs nécessaires à la construction et à l'activation du système.

Dans un flake, une configuration NixOS est généralement exposée sous :

```
nixosConfigurations.hostname
```

### Construction d'une configuration

Pour construire une configuration NixOS exposée par un flake :

```
nix build .#nixosConfigurations.hostname.config.system.build.toplevel
```

Le résultat est une fermeture de store représentant le système complet.

Pour basculer vers cette configuration, la commande habituelle sur NixOS est :

```
sudo nixos-rebuild switch --flake .#hostname
```

## Home Manager

### Présentation

Home Manager utilise un système de modules similaire à celui de NixOS, mais orienté vers l'environnement utilisateur.

Il permet de gérer de manière déclarative :

- les programmes utilisateur ;
- les fichiers de configuration ;
- les variables d'environnement ;
- les services utilisateur ;
- les paramètres du shell ;
- les outils de développement.

Exemple :

```
{
  programs.git = {
    enable = true;
    userName = "Example User";
    userEmail = "user@example.org";
  };

  programs.zsh.enable = true;
}
```

### Intégration avec NixOS

Home Manager peut être intégré comme module NixOS.

Cette approche permet de gérer les environnements utilisateur dans le même système de modules que la configuration système.

Exemple :

```
{
  imports = [
    inputs.home-manager.nixosModules.home-manager
  ];

  home-manager.users.alice = {
    programs.git.enable = true;
    programs.zsh.enable = true;
  };
}
```

Home Manager peut également être utilisé indépendamment de NixOS.

### Deux systèmes de modules distincts

Même lorsqu'il est intégré à NixOS, Home Manager conserve son propre système de modules.

Les options NixOS et les options Home Manager ne sont pas évaluées dans le même espace.

Par exemple :

```
services.openssh.enable = true;
```

est une option NixOS, tandis que :

```
programs.ssh.enable = true;
```

est une option Home Manager.

Cette distinction est essentielle pour comprendre les architectures qui composent des modules destinés à plusieurs systèmes.

## Les flakes

### Présentation

Un flake est une unité de projet Nix qui déclare ses dépendances et expose des sorties.

Il repose sur deux éléments principaux :

- `inputs` : les dépendances du projet ;
- `outputs` : les valeurs produites par le projet.

Un flake est généralement décrit dans un fichier `flake.nix`.

Exemple minimal :

```
{
  description = "Example Nix flake";

  inputs = {
    nixpkgs.url = "github:NixOS/nixpkgs/nixos-unstable";
  };

  outputs = { self, nixpkgs }:
    {
      packages.x86_64-linux.default =
        nixpkgs.legacyPackages.x86_64-linux.hello;
    };
}
```

### Les entrées

Les entrées représentent les dépendances du flake.

Elles peuvent pointer vers :

- des dépôts Git ;
- des branches ou des tags ;
- des révisions précises ;
- des chemins locaux ;
- d'autres flakes.

Exemples :

```
inputs = {
  nixpkgs.url = "github:NixOS/nixpkgs/nixos-unstable";

  home-manager.url =
    "github:nix-community/home-manager";

  my-library.url =
    "github:example/my-library";
};
```

Une entrée peut elle-même dépendre d'autres entrées.

Le graphe des dépendances est ainsi construit récursivement.

### Le fichier `flake.lock`

Le fichier `flake.lock` enregistre les révisions exactes des dépendances.

Il permet de stabiliser les entrées du projet.

Par exemple, une entrée peut déclarer une branche `nixos-unstable`, tandis que le fichier `flake.lock` enregistre la révision précise utilisée lors de la résolution.

La commande suivante met à jour les dépendances :

```
nix flake update
```

Pour mettre à jour une seule entrée :

```
nix flake lock --update-input nixpkgs
```

Le fichier `flake.lock` doit généralement être versionné avec le projet afin de conserver un état de dépendances reproductible.

### La fonction `outputs`

La fonction `outputs` reçoit les entrées du flake sous forme d'un ensemble.

```
outputs = { self, nixpkgs, home-manager }:
{
  # Sorties du flake
};
```

`self` représente le flake courant.

Les autres arguments correspondent aux entrées déclarées.

La fonction retourne un ensemble contenant les sorties du projet.

### Les sorties courantes

Les sorties n'ont pas toutes la même signification. Certaines conventions sont reconnues par les commandes Nix et par les outils de l'écosystème.

| Sortie                | Rôle                                    |
| --------------------- | --------------------------------------- |
| `packages`            | Paquets construisibles.                 |
| `apps`                | Applications exécutables via `nix run`. |
| `devShells`           | Environnements de développement.        |
| `checks`              | Vérifications et tests.                 |
| `formatter`           | Formateur de code.                      |
| `nixosConfigurations` | Configurations NixOS.                   |
| `nixosModules`        | Modules NixOS réutilisables.            |
| `overlays`            | Overlays Nixpkgs.                       |
| `templates`           | Modèles de projets.                     |

Les sorties sont des conventions d'organisation et d'intégration. Un flake peut également exposer des attributs personnalisés.

### Les systèmes multiples

Certaines sorties sont spécifiques à une plateforme.

Par exemple :

```
{
  packages.x86_64-linux.default = ...;
  packages.aarch64-linux.default = ...;
}
```

Pour éviter de répéter les mêmes définitions, il est courant d'utiliser une liste de systèmes et `lib.genAttrs`.

```
let
  systems = [
    "x86_64-linux"
    "aarch64-linux"
  ];

  forAllSystems = nixpkgs.lib.genAttrs systems;
in
{
  packages = forAllSystems (system: {
    hello = nixpkgs.legacyPackages.${system}.hello;
  });
}
```

### `follows`

L'attribut `follows` permet de réutiliser une entrée déjà présente dans le graphe du flake.

Exemple :

```
inputs = {
  nixpkgs.url = "github:NixOS/nixpkgs/nixos-unstable";

  home-manager = {
    url = "github:nix-community/home-manager";

    inputs.nixpkgs.follows = "nixpkgs";
  };
};
```

Home Manager utilisera ainsi la même entrée Nixpkgs que le flake principal, au lieu de résoudre sa propre version indépendante.

Cela permet de limiter les duplications de dépendances et de maintenir une cohérence dans le graphe.

### Utilisation des commandes Nix

Quelques commandes fondamentales :

```
nix flake show
nix flake metadata
nix flake check
nix build .#package
nix run .#app
nix develop
nix eval .#attribute
```

Elles permettent respectivement d'explorer les sorties, d'examiner les métadonnées, de vérifier le flake, de construire un paquet, d'exécuter une application, d'entrer dans un environnement de développement et d'évaluer une expression.

## Les modules différés

### Pourquoi différer un module ?

Dans un système de modules classique, les modules sont collectés puis évalués afin de produire une configuration.

Cependant, certaines architectures ont besoin de collecter des modules destinés à d'autres systèmes sans les évaluer immédiatement.

Par exemple, un flake peut vouloir exposer simultanément :

- des modules NixOS ;
- des modules Home Manager ;
- des modules nix-darwin.

Ces modules utilisent des options différentes et appartiennent à des systèmes de modules distincts.

Le système externe ne doit donc pas essayer d'évaluer les options de ces systèmes comme s'il s'agissait de ses propres options.

Il doit pouvoir conserver les modules en tant que valeurs et les transmettre ultérieurement au système cible.

### `lib.types.deferredModule`

Nixpkgs fournit le type :

```
lib.types.deferredModule
```

Ce type permet de stocker une définition de module sous forme différée.

Le module n'est pas immédiatement évalué comme une configuration finale. Il est conservé afin d'être transmis à un autre système de modules.

Ce mécanisme est essentiel pour construire des architectures dans lesquelles un système de modules externe collecte des modules destinés à plusieurs systèmes internes.

### Différence entre module ordinaire et module différé

Un module ordinaire est évalué dans le contexte du système de modules auquel il est transmis.

Un module différé peut être conservé comme une valeur dans un autre système de modules, puis transmis au système qui doit réellement l'évaluer.

Cette distinction évite de mélanger les espaces d'options.

### Exemple conceptuel

Considérons un système externe qui collecte un module NixOS :

```
{
  flake.modules.nixos.ssh = {
    services.openssh.enable = true;
  };
}
```

Le système externe ne cherche pas à interpréter `services.openssh.enable` comme une option de son propre système.

Il conserve le module destiné à NixOS.

Une configuration NixOS peut ensuite le sélectionner :

```
modules = [
  config.flake.modules.nixos.ssh
];
```

Le module est alors évalué dans le système de modules NixOS.

### Les deux niveaux d'évaluation

Le modèle peut être résumé ainsi :

```
Niveau externe
    |
    | évalue les modules du flake
    |
    v
Collecte des modules différés
    |
    | sélectionne les modules destinés à une configuration
    |
    v
Niveau interne
    |
    | évalue les modules dans leur système cible
    |
    v
Configuration finale
```

Le système externe organise les modules. Le système interne les interprète.

### limites de `deferredModule`

Le report d'évaluation ne signifie pas que toutes les valeurs peuvent être différées sans précaution.

Les modules doivent rester compatibles avec le système cible et avec les règles de fusion de ce système.

Les dépendances entre les deux niveaux doivent être conçues avec attention. Un module différé n'est pas une configuration complète, mais une définition destinée à être évaluée dans un contexte précis.

## Flake Parts

### Présentation

Flake Parts est une bibliothèque qui fournit un système de modules pour organiser les sorties d'un flake.

Un flake classique concentre généralement ses sorties dans une seule fonction `outputs`.

Flake Parts permet de répartir ces sorties dans plusieurs modules, qui sont ensuite composés pour produire le flake final.

Il utilise le système de modules de Nixpkgs et ajoute des conventions adaptées aux sorties de flakes.

### Structure générale

Un flake utilisant Flake Parts peut être structuré ainsi :

```
{
  description = "Example Flake Parts project";

  inputs = {
    nixpkgs.url = "github:NixOS/nixpkgs/nixos-unstable";

    flake-parts.url = "github:hercules-ci/flake-parts";
  };

  outputs = inputs@{ flake-parts, ... }:
    flake-parts.lib.mkFlake { inherit inputs; } {
      systems = [
        "x86_64-linux"
        "aarch64-linux"
      ];

      perSystem = { pkgs, ... }: {
        devShells.default = pkgs.mkShell {
          packages = [
            pkgs.git
            pkgs.nix
          ];
        };
      };
    };
}
```

Flake Parts fournit une fonction `mkFlake` qui initialise et évalue son système de modules.

### Le système de modules de Flake Parts

Flake Parts distingue notamment :

- les options globales au flake ;
- les options dépendantes d'une plateforme ;
- les modules supplémentaires qui étendent la structure du flake.

Les définitions globales sont généralement placées dans le niveau supérieur du module.

Les définitions dépendantes d'un système sont placées dans `perSystem`.

Exemple :

```
{
  perSystem = { pkgs, ... }: {
    packages.example = pkgs.hello;

    devShells.default = pkgs.mkShell {
      packages = [
        pkgs.git
        pkgs.nix
      ];
    };
  };
}
```

Le contenu de `perSystem` est évalué pour chaque système déclaré dans `systems`.

### `systems`

L'option `systems` définit les plateformes pour lesquelles les sorties dépendantes du système doivent être générées.

```
{
  systems = [
    "x86_64-linux"
    "aarch64-linux"
  ];
}
```

Les définitions de `perSystem` sont alors évaluées pour chaque plateforme.

### Modules Flake Parts

Un module Flake Parts peut être un ensemble ou une fonction.

```
{ ... }:

{
  perSystem = { pkgs, ... }: {
    packages.example = pkgs.hello;
  };
}
```

Il peut également importer d'autres modules :

```
{
  imports = [
    ./packages.nix
    ./devshells.nix
    ./checks.nix
  ];
}
```

La composition s'effectue avec le système de modules de Flake Parts.

### Le module `modules`

Flake Parts fournit un module optionnel nommé `modules`.

Il ajoute notamment l'espace de noms :

```
flake.modules
```

Cet espace permet de déclarer des modules différés destinés à d'autres systèmes de modules.

Exemple :

```
{
  flake.modules.nixos.ssh = {
    services.openssh.enable = true;
  };
}
```

Cet espace de noms est particulièrement important pour le Dendritic Pattern.

Il permet de stocker et d'exposer des modules classés par type de configuration et par fonctionnalité.

### Flake Parts et NixOS

Flake Parts peut également être utilisé pour construire des configurations NixOS.

Une configuration peut être exposée dans :

```
flake.nixosConfigurations.hostname
```

Exemple conceptuel :

```
{
  flake.nixosConfigurations.workstation =
    inputs.nixpkgs.lib.nixosSystem {
      system = "x86_64-linux";

      modules = [
        ./configuration.nix
      ];
    };
}
```

Flake Parts organise les sorties du flake, tandis que `nixosSystem` construit la configuration NixOS.

Ces deux mécanismes ont des rôles distincts et complémentaires.

## Du langage Nix au Dendritic Pattern

### Les mécanismes mis en relation

Le Dendritic Pattern repose sur plusieurs mécanismes déjà présentés :

| Mécanisme                  | Fonction dans l'architecture                                                  |
| -------------------------- | ----------------------------------------------------------------------------- |
| Langage Nix                | Décrire les valeurs et les modules.                                           |
| Système de modules Nixpkgs | Déclarer, collecter et fusionner les définitions.                             |
| `deferredModule`           | Conserver des modules sans les évaluer immédiatement dans le système externe. |
| Flake Parts                | Fournir le système de modules externe et organiser les sorties du flake.      |
| `flake.modules`            | Exposer les modules différés par classe et par aspect.                        |
| `nixosSystem`              | Construire les configurations NixOS à partir des modules sélectionnés.        |
| Home Manager               | Construire les configurations utilisateur à partir de ses propres modules.    |

### Le modèle à deux niveaux

Une architecture dendritique repose sur deux systèmes de modules imbriqués.

Le système externe, généralement Flake Parts, collecte les modules et les organise dans un espace de noms.

Les systèmes internes, tels que NixOS ou Home Manager, reçoivent ensuite les modules qui leur sont destinés et les évaluent.

```
                    flake.nix
                       |
                       v
               Flake Parts
             Système externe
                       |
              flake.modules
                       |
          +------------+------------+
          |                         |
          v                         v
   Modules NixOS             Modules Home Manager
          |                         |
          v                         v
     nixosSystem       homeManagerConfiguration
          |                         |
          v                         v
    Système NixOS             Système Home Manager
          |                         |
          v                         v
  Configuration système    Configuration utilisateur
```

### Classes et aspects

L'espace de noms `flake.modules` distingue deux dimensions :

```
flake.modules.<classe>.<aspect>
```

La classe représente le système cible :

```
flake.modules.nixos
flake.modules.homeManager
```

L'aspect représente la fonctionnalité :

```
ssh
networking
audio
development
monitoring
```

Un même aspect peut contribuer à plusieurs classes.

Exemple :

```
{
  flake.modules.nixos.ssh = {
    services.openssh.enable = true;
  };

  flake.modules.homeManager.ssh = {
    programs.ssh.enable = true;
  };
}
```

Une configuration d'hôte sélectionne ensuite les aspects nécessaires.

## Exercices pratiques

### Exercice : expressions et fonctions

Créer un fichier `basics.nix` contenant :

```
let
  name = "Nix";
  version = 2;

  greet = value: "Hello ${value}";
in
{
  message = greet name;
  majorVersion = version;
  doubled = map (x: x * 2) [ 1 2 3 ];
}
```

Évaluer les expressions :

```
nix eval --file basics.nix
```

Questions :

- Quel est le type de la valeur retournée ?
- Quel est le résultat de `doubled` ?
- Pourquoi `greet` peut-elle être appelée comme une fonction ordinaire ?
- Quelle est la différence entre une chaîne et un chemin ?

### Exercice : création d'une dérivation

Créer un fichier `default.nix` :

```
{ pkgs ? import <nixpkgs> {} }:

pkgs.stdenv.mkDerivation {
  pname = "hello-example";
  version = "1.0";

  dontUnpack = true;

  installPhase = ''
    mkdir -p $out/bin
    cat > $out/bin/hello-example <<'EOF'
    #!${pkgs.bash}/bin/bash
    echo "Hello from Nix"
    EOF
    chmod +x $out/bin/hello-example
  '';
}
```

Construire le paquet :

```
nix-build
```

Exécuter le résultat :

```
./result/bin/hello-example
```

Questions :

- Quel est le rôle de `mkDerivation` ?
- Que représente `$out` ?
- Où se trouve le résultat ?
- Quelle est la différence entre le fichier `.drv` et le chemin de sortie ?

### Exercice : premier module NixOS

Créer un module `ssh.nix` :

```
{ ... }:

{
  services.openssh = {
    enable = true;

    settings = {
      PasswordAuthentication = false;
      PermitRootLogin = "no";
    };
  };
}
```

Importer ce module dans une configuration NixOS :

```
{
  imports = [
    ./ssh.nix
  ];
}
```

Questions :

- Quel est le rôle de `imports` ?
- Pourquoi le module reçoit-il un ensemble d'arguments ?
- Dans quel système de modules `services.openssh` est-il évalué ?

### Exercice : fusion de modules

Créer deux modules.

Module A :

```
{ lib, ... }:

{
  services.openssh.enable = lib.mkDefault true;
}
```

Module B :

```
{
  services.openssh.enable = false;
}
```

Importer les deux modules.

Questions :

- Quelle est la valeur finale ?
- Que se passe-t-il si le module A utilise `lib.mkForce true` ?
- Quel est le rôle des priorités ?
- En quoi ce mécanisme diffère-t-il d'une fusion avec `//` ?

### Exercice : construction d'un flake

Créer un fichier `flake.nix` :

```
{
  description = "Introduction to Nix flakes";

  inputs.nixpkgs.url =
    "github:NixOS/nixpkgs/nixos-unstable";

  outputs = { nixpkgs, ... }:
    let
      system = "x86_64-linux";
      pkgs = nixpkgs.legacyPackages.${system};
    in
    {
      packages.${system}.default = pkgs.hello;

      devShells.${system}.default = pkgs.mkShell {
        packages = [
          pkgs.git
          pkgs.nix
        ];
      };
    };
}
```

Exécuter :

```
nix flake show
nix build
nix run
nix develop
```

Questions :

- Quel est le rôle de `inputs` ?
- Quel est le rôle de `outputs` ?
- Pourquoi `system` est-il utilisé ?
- À quoi sert `flake.lock` ?
- Quelle est la différence entre `packages` et `devShells` ?

### Exercice : composition avec Flake Parts

Transformer le flake précédent pour utiliser Flake Parts.

Objectifs :

- déclarer Flake Parts comme entrée ;
- utiliser `mkFlake` ;
- déclarer les systèmes pris en charge ;
- déplacer le paquet dans `perSystem.packages` ;
- déplacer l'environnement de développement dans `perSystem.devShells`.

Vérifier que les commandes de construction et de développement fonctionnent toujours.

### Exercice : modules différés

Ajouter le module `modules` de Flake Parts et déclarer un module NixOS :

```
{
  flake.modules.nixos.example = {
    services.openssh.enable = true;
  };
}
```

Construire ensuite une configuration NixOS qui sélectionne ce module.

Objectifs :

- comprendre la différence entre le système externe et le système NixOS ;
- identifier à quel moment le module est collecté ;
- identifier à quel moment ses options sont réellement évaluées ;
- expliquer le rôle de `deferredModule`.
