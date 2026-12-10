---
license: © 2026 Tom Avenel under 󰵫  BY-SA 4.0
title: TP Automatiser les tests multi-configurations avec les matrices GitLab CI/CD
type: cours
sidebar:
  order: 17
---

## Contexte professionnel

Dans les projets modernes, il est rare qu'une application soit exécutée dans un unique environnement.

Les équipes doivent souvent garantir la compatibilité de leurs applications avec :

* plusieurs versions de langages ;
* plusieurs systèmes d'exploitation ;
* plusieurs versions de bases de données ;
* différentes architectures d'exécution ;
* plusieurs versions de frameworks.

Par exemple, une application Node.js peut devoir fonctionner sur :

* Node.js 18 (LTS) ;
* Node.js 20 ;
* Node.js 22.

De même, une application peut être certifiée pour :

* PostgreSQL ;
* MySQL ;
* MariaDB.

Sans automatisation, ces validations nécessitent la création de nombreux jobs similaires, ce qui augmente considérablement la taille et la complexité du pipeline.

Pour répondre à cette problématique, GitLab propose le mécanisme **`parallel:matrix`**, qui permet de générer automatiquement plusieurs jobs à partir d'une combinaison de variables.

Cette approche est particulièrement utilisée dans :

* les projets open source ;
* les éditeurs de logiciels ;
* les équipes de validation qualité ;
* les plateformes DevOps industrialisées.

## Objectifs pédagogiques

À l'issue de cet exercice, vous serez capable de :

* Comprendre le fonctionnement de `parallel:matrix`.
* Générer automatiquement plusieurs variantes d'un même job.
* Tester plusieurs versions d'un logiciel.
* Construire des matrices multi-dimensions.
* Produire des artifacts spécifiques à chaque combinaison.
* Identifier les avantages et limites des matrices de tests.

## Compétences visées

* GitLab CI/CD avancé
* Automatisation des tests
* Validation multi-environnements
* Industrialisation DevOps
* Qualité logicielle

## Contexte de l'exercice

Votre entreprise développe une plateforme distribuée utilisée par plusieurs clients.

Chaque client possède des contraintes techniques différentes :

* certaines infrastructures utilisent PostgreSQL ;
* d'autres utilisent MySQL ;
* certains serveurs exécutent des versions différentes des runtimes.

L'équipe qualité souhaite automatiser la validation de toutes les configurations supportées.

Votre mission consiste à construire des pipelines capables de générer automatiquement ces campagnes de tests.

## Partie 1 – Tester plusieurs versions de Node.js

### Objectif

Valider automatiquement une application sur plusieurs versions du runtime Node.js.

Ajoutez le job suivant :

```yaml
stages:
  - test

test:
  stage: test

  parallel:
    matrix:
      - NODE_VERSION: ["18", "20", "22"]

  image: node:${NODE_VERSION}-alpine

  script:
    - node --version
    - npm --version
```

### Comprendre la matrice

GitLab génère automatiquement trois jobs :

```text
test: [18]
test: [20]
test: [22]
```

Chaque job reçoit une valeur différente pour :

```yaml
NODE_VERSION
```

### Résultat attendu

Dans les logs, vous devez observer les versions liées aux jobs :

* Job 1 : `v18.x.x`
* Job 2 : `v20.x.x`
* Job 3 : `v22.x.x`

### Enjeu professionnel

:::tip

Cette approche permet de détecter rapidement :

* une incompatibilité avec une nouvelle version ;
* une dépendance obsolète ;
* un changement de comportement du runtime.

Elle est largement utilisée dans les projets devant supporter plusieurs versions LTS.

:::

## Partie 2 – Construire une matrice multi-dimensions

### Objectif

Tester plusieurs combinaisons de paramètres simultanément.

Ajoutez :

```yaml
stages:
  - test

test:
  stage: test

  parallel:
    matrix:
      - OS: ["alpine", "ubuntu"]
        DB: ["postgres", "mysql"]

  image: ${OS}:3.20

  script:
    - echo "Testing ${OS} with ${DB}"
```

### Combinaisons

GitLab calcule automatiquement toutes les combinaisons possibles. Ici, la matrice a 2 valeurs pour `OS` et 2 valeurs pour `DB`, soit 2x2=4 jobs au total :

```text
alpine + postgres
alpine + mysql
ubuntu + postgres
ubuntu + mysql
```

Chaque combinaison devient un job indépendant.

### Cas d'usage réel

:::tip

Cette technique est couramment utilisée pour :

* tests multi-bases de données ;
* validation multi-OS ;
* validation multi-runtimes ;
* certification logicielle.

:::

## Partie 3 – Générer des artifacts spécifiques à chaque cellule

### Objectif

Produire des résultats propres à chaque combinaison de la matrice.

### Exemple

Ajoutez :

```yaml
stages:
  - test

test:
  stage: test

  parallel:
    matrix:
      - VERSION: [3.19, 3.20]

  image: alpine:${VERSION}

  script:
    - echo "Alpine $VERSION" > result-${VERSION}.txt

  artifacts:
    paths:
      - result-*.txt
```

### Avantages

Dans les projets réels, chaque cellule de la matrice peut produire :

* des rapports de tests ;
* des journaux d'exécution ;
* des résultats de benchmark ;
* des rapports de couverture ;
* des artefacts de compilation.

Cela permet d'identifier précisément quelle configuration a généré un problème.

## Partie 4 – Exclure certaines combinaisons

### Objectif

Éviter les configurations non supportées.

### Exemple

Il est possible de spécifier explicitement les combinaisons de la matrice non supportées en utilisant l'instruction `exclude` et en fournissant la ou les combinaison(s) exacte(s) à exclure :

```yaml
parallel:
  matrix:
    - A: [1, 2]
      B: [x, y, z]

  exclude:
    - A: 1
      B: y
```

La combinaison : `A=1 & B=y` ne sera pas générée.

## Bonnes pratiques professionnelles

* **Limiter la taille des matrices** car la complexité devient exponentielle (par exemple, une matrice 5x5x5 produit 125 jobs... ce qui peut vite saturer les runners).
* **Mutualiser les scripts** : la logique métier doit rester identique entre les cellules. Seules les variables doivent changer.
* **Produire des artifacts distincts** en incluant la variable de matrice dans le nom des fichiers afin d'éviter les collisions : `report-node18.xml`, `report-node20.xml`, `report-node22.xml`.
* **Utiliser les matrices pour la certification**. Les matrices constituent une excellente solution pour les validations multi-versions, les tests de compatibilité et les campagnes de recette automatisées.

## Questions de validation

1. Combien de jobs la matrice suivante génère-t-elle ?

   ```yaml
   A: [1,2]
   B: [x,y,z]
   ```

2. Peut-on accéder à la valeur d'une variable de matrice dans un script ?
3. Comment exclure une combinaison spécifique ?

:::correction

1. 2 × 3 = 6 jobs. Chaque combinaison produit un job distinct.
2. Oui, via `$A` et `$B` (noms de variable définis dans la matrice). Chaque variable définie dans la matrice devient une variable d'environnement GitLab.
3. Avec `exclude:`. Par exemple, avec `exclude: - A: 1 B: y`, GitLab ignorera la combinaison `A==1 & B==1`.

:::
