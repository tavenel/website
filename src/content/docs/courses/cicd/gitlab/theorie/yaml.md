---
license: © 2026 Tom Avenel under 󰵫  BY-SA 4.0
title: Écrire du YAML pour GitLab CI/CD
type: cours
sidebar:
  order: 3
---

## Objectifs

- Connaître la syntaxe YAML de base : scalaires, listes, dictionnaires.
- Éviter les erreurs classiques : indentation, guillemets, booléens ambigus.
- Comprendre comment GitLab interprète les chaînes YAML dans `script`.

## Qu'est-ce que YAML ?

**YAML** (*YAML Ain't Markup Language*) est un langage de sérialisation lisible par un humain. GitLab CI/CD l'utilise pour décrire le pipeline dans le fichier `.gitlab-ci.yml`.

Le fichier YAML est traduit en **JSON** par GitLab avant exécution. Une erreur de syntaxe YAML empêche le pipeline de démarrer.

:::caution
**Pas de tabulation.** L'indentation YAML utilise exclusivement des **espaces**. Une tabulation provoque une erreur de syntaxe.
:::

## Briques de base

### Scalaires (chaînes, nombres, booléens)

```yaml
# Chaîne simple (pas de guillemets nécessaires)
image: alpine:3.20

# Nombre
max: 3

# Booléen
allow_failure: true
```

### Listes (séquences)

```yaml
# Syntaxe avec tirets
stages:
  - build
  - test
  - deploy

# Syntaxe inline (équivalente, moins lisible)
tags: [linux, docker]
```

### Dictionnaires (mappings)

```yaml
# Association clé: valeur
job-name:
  stage: test
  image: node:22-alpine
  script:
    - npm test
```

### Imbrication

```yaml
cache:
  key:
    files:
      - package-lock.json
  paths:
    - node_modules/
```

Chaque niveau d'imbrication ajoute **2 espaces** d'indentation (ni 4, ni 1).

## Guillemets et caractères spéciaux

YAML est permissif mais certaines valeurs exigent des guillemets.

| Cas | Exemple | Explication |
| ----- | --------- | ------------- |
| OK sans guillemets | `image: alpine:3.20` | Pas d'ambiguïté |
| Booléens ambigus | `value: "yes"` | `yes`/`no`/`on`/`off`/`true`/`false` sont interprétés comme booléens sans guillemets |
| Deux-points | `message: "build: ok"` | `:` démarre un mapping sinon |
| Caractères spéciaux | `password: "p@ss:word!"` | Combinaison `@` + `:` |
| Chaîne vide | `var: ""` | Évite `null` implicite |
| Valeur numérique forcée | `version: "3.10"` | Sinon `3.10` peut être interprété comme `3.1` |

:::caution
GitLab traite `on`, `off`, `yes`, `no`, `true`, `false` comme des **booléens** en YAML. Si vous voulez la chaîne littérale, utilisez des **guillemets**.
:::

## Chaînes multi-lignes

`|` (literal block) conserve les sauts de ligne :

```yaml
script:
  - |
    echo "Ligne 1"
    echo "Ligne 2"
```

`>` (folded block) transforme les sauts de ligne en espaces (pour les paragraphes) :

```yaml
description: >
  Ceci est un long texte qui sera
  replié en une seule ligne dans
  l'interprétation YAML.
```

## Ancres et alias (YAML natif)

Éviter la duplication de configuration avec `&` (ancre) et `*` (alias) :

```yaml
.node-cache: &node-cache
  cache:
    key:
      files: [package-lock.json]
    paths: [node_modules/]

build:
  <<: *node-cache    # Fusionne le cache
  stage: build
  script: npm run build

test:
  <<: *node-cache
  stage: test
  script: npm test
```

:::tip
GitLab propose aussi `extends:` et `!reference` qui sont plus puissants que les ancres YAML pour du CI/CD complexe. Voir le cours sur les templates et includes.
:::

## Erreurs YAML fréquentes

| Erreur | Symptôme | Correction |
| -------- | ---------- | ------------ |
| Tabulation au lieu d'espaces | `YAML invalid` | Utiliser exclusivement des espaces |
| Indentation incohérente | `mapping values are not allowed` | Indenter de 2 espaces par niveau |
| Booléen non protégé | Variable vaut `true` au lieu de `"yes"` | Guillemets : `"yes"` |
| `script:` sans tiret | Le job échoue | `script:` attend une liste : `- commande` |
| `script: make` | `make` interprété comme mapping | Toujours utiliser `- make` |
| `script:` avec texte inline | Fonctionne mais fragile | Préférer la forme liste : `- echo OK` |

## Le cas particulier de `script:`

Dans GitLab CI/CD, `script:` est **toujours une liste de chaînes**. Chaque élément est exécuté comme une commande shell distincte.

```yaml
# ✅ Liste explicite
script:
  - apt-get update
  - apt-get install -y curl
  - curl --version

# ✅ Commande unique
script:
  - echo "Hello"

# ❌ Erreur YAML : interprété comme un dictionnaire
script:
  echo "Hello"      # manque le tiret
```

Pour exécuter plusieurs commandes dans la même session shell, utiliser `|` :

```yaml
script:
  - |
    export VERSION=$(cat VERSION)
    echo "Version: $VERSION"
    make build VERSION=$VERSION
```

## Références

- [Spécification YAML 1.2](https://yaml.org/spec/1.2.2/)
- [Documentation GitLab : syntaxe `.gitlab-ci.yml`](https://docs.gitlab.com/ee/ci/yaml/)
- [Ancres YAML dans GitLab CI](https://docs.gitlab.com/ee/ci/yaml/yaml_optimization.html)

## Quiz de rappel

1. Pourquoi les tabulations sont-elles interdites en YAML ?
2. Comment forcer la chaîne `"yes"` dans une variable GitLab CI sans qu'elle devienne un booléen ?
3. Quelle est la différence entre `|` et `>` en YAML multi-lignes ?
4. Pourquoi `script: echo hello` est-il incorrect ?

:::correction

1. La spécification YAML impose les espaces pour l'indentation. Une tabulation produit une erreur de syntaxe immédiate.
2. Entourer la valeur de guillemets : `"yes"`. Sans guillemets, `yes` est interprété comme le booléen `true`.
3. `|` (literal) conserve les retours à la ligne. `>` (folded) les convertit en espaces.
4. Parce que `script:` attend une **liste**. Sans tiret, YAML voit un dictionnaire implicite et GitLab ne peut pas l'exécuter. La forme correcte est `script: - echo hello`.

:::
