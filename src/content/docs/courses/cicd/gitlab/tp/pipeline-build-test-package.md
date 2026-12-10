---
license: © 2026 Tom Avenel under 󰵫  BY-SA 4.0
title: TP Pipeline build / test / package
type: cours
sidebar:
  order: 8
---

## Présentation

Dans cet exerice, vous allez concevoir un pipeline CI/CD structuré en plusieurs étapes représentant un cycle de livraison logiciel réaliste :

* **build** : génération d’un artefact applicatif
* **test** : validation fonctionnelle de l’artefact produit
* **package** : création d’un livrable distribuable

Vous apprendrez également à distinguer deux mécanismes essentiels de GitLab CI :

* les **artifacts** (transfert de résultats entre jobs)
* le **cache** (optimisation des performances inter-pipelines)

### Contexte

Une équipe de développement souhaite fiabiliser sa chaîne de livraison logicielle.

Le pipeline doit :

* générer une version de l’application
* vérifier la cohérence du contenu généré
* produire un livrable compressé
* optimiser les temps d’exécution via cache et parallélisation

### Objectifs pédagogiques

À l’issue de ce lab, vous serez capable de :

* Structurer un pipeline en plusieurs stages cohérents
* Produire et consommer des artifacts entre jobs
* Utiliser `needs` pour optimiser l’enchaînement des jobs
* Mettre en place un cache pour accélérer les pipelines
* Comprendre les différences entre cache et artifacts dans GitLab CI

## Mise en place du pipeline multi-stages

### Objectif

Définir une structure de pipeline complète en 3 étapes : build, test, package.

Ajoutez ou remplacez le fichier `.gitlab-ci.yml` :

```yaml
stages: [build, test, package]

variables:
  PIP_CACHE_DIR: "$CI_PROJECT_DIR/.cache/pip"

cache:
  key: "$CI_COMMIT_REF_SLUG"
  paths: [.cache/pip]

build:
  stage: build
  image: python:3.12-alpine
  script:
    - mkdir -p dist
    - echo "version=$CI_COMMIT_SHORT_SHA" > dist/app.txt
  artifacts:
    paths: [dist/]
    expire_in: 1 week

test:
  stage: test
  image: alpine:3.20
  needs: [build]
  script:
    - grep version dist/app.txt

package:
  stage: package
  image: alpine:3.20
  needs:
    - job: build
      artifacts: true
    - job: test
  script:
    - tar czf app.tgz dist
  artifacts:
    paths: [app.tgz]
```

### Questions

1. Combien de stages sont définis dans ce pipeline ?
2. Quel est le rôle global de ces stages ?
3. Quelle image est utilisée pour le build ?
4. Quel fichier est généré dans le build ?

:::correction

1. 3 stages sont définis dans ce pipeline : `build`, `test`, `package`
2. Le rôle global de ces stages est de structurer le cycle de livraison : construction → validation → packaging
3. L'image Docker utilisée pour le build est `python:3.12-alpine`.
4. Le fichier généré dans le build est `dist/app.txt`.

:::

## Quiz de rappel

1. Quelle est la différence entre `artifact` et `cache` ?
2. À quoi sert `needs:` ?
3. Pourquoi fixer `expire_in` ?
4. Pourquoi le job `package` a-t-il une référence `needs` à la fois sur `test` et sur `build` ?

:::correction

1. Quelle est la différence entre `artifact` et `cache` ?

| `artifacts`                                                                                                      | `cache`                                                                                    |
| ---------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------ |
| Sert à **transmettre des fichiers produits par un job** vers d'autres jobs ou à les conserver après l'exécution. | Sert à **accélérer les pipelines** en réutilisant des fichiers entre plusieurs exécutions. |
| Conservé comme résultat du pipeline.                                                                             | Conservé comme données temporaires réutilisables.                                          |
| Exemple : binaire compilé, rapport de tests, couverture de code.                                                 | Exemple : dépendances npm, Maven, pip, Composer.                                           |
| Téléchargé explicitement par les jobs suivants (ou via `needs`).                                                 | Restauré automatiquement lorsqu'une clé de cache correspond.                               |
| Généralement spécifique à un pipeline.                                                                           | Peut être partagé entre plusieurs pipelines.                                               |

1. À quoi sert `needs:` ? `needs:` permet de **définir des dépendances directes entre jobs** et d'exécuter un job dès que ses dépendances sont terminées, sans attendre la fin complète du stage précédent.

Sans `needs` :

```text
build stage
 ├─ build1
 └─ build2

test stage
 └─ test
```

Le job `test` attend que **tout le stage build** soit terminé.

Avec `needs` :

```yaml
test:
  stage: test
  needs:
    - build1
```

`test` démarre dès que `build1` est terminé, même si `build2` est encore en cours.

Avantages :

* Réduit la durée totale du pipeline.
* Permet un parallélisme plus fin.
* Peut récupérer directement les artifacts des jobs dont il dépend.

1. Pourquoi fixer `expire_in` ? `expire_in` définit la durée de conservation des artifacts, afin de réduire les coûts de stockage et pour respecter les politiques de rétention de l'entreprise. Cela permet de conserver les fichiers assez longtemps pour le débogage ou les audits, puis de les supprimer automatiquement. Sans `expire_in`, GitLab applique la politique par défaut de l'instance, qui peut conserver les artifacts plus longtemps que nécessaire.

2. Pourquoi le job `package` a-t-il une référence `needs` à la fois sur `test` et sur `build` ?

Avec needs, GitLab ne télécharge par défaut que les artifacts des jobs listés dans needs. Or test n'a pas d'artifacts, donc le dossier dist/ (produit par build) n'est jamais disponible dans package.
Ajouter `artifacts: true` pour le job _build_ dans le `needs` du job _package_ dit explicitement à GitLab de télécharger les artifacts du job _build_ (le dossier `dist/`) dans le workspace du job _package_.

:::

## Points d’attention

* Le stage `test` dépend du bon fonctionnement de `build`
* Le dossier `dist/` doit être explicitement transmis via artifacts
* Le cache n’est pas garanti entre tous les runners
* `needs` peut réduire significativement la durée du pipeline
* Sans `artifacts: true`, les fichiers du build ne sont pas disponibles dans `package`
