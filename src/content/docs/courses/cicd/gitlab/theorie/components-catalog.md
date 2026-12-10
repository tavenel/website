---
license: © 2026 Tom Avenel under 󰵫  BY-SA 4.0
title: CI/CD Components et Catalog
type: cours
sidebar:
  order: 19
---

## Objectifs

- Comprendre le concept de composant CI/CD.
- Créer et publier un composant dans le CI/CD Catalog.
- Utiliser des composants dans un pipeline.
- Versionner et gérer les composants.

## Qu'est-ce qu'un Component CI/CD ?

Un composant est une **unité de pipeline réutilisable et versionnée**, publiée dans le **CI/CD Catalog**. Contrairement à un template `include`, un composant :

- A une version sémantique (tags Git).
- Déclare des `inputs` typés.
- Est découvrable via le Catalog.
- Peut être maintenu par une équipe dédiée.

## Créer un composant

Structure du projet :

```
my-component/
├── .gitlab-ci.yml          # trigger de release
├── template.yml             # le composant
├── README.md
└── LICENSE
```

`template.yml` :

```yaml
#template.yml
spec:
  inputs:
    stage:
      default: build
    image:
      default: node:22-alpine
    node-version:
      type: string
      default: "22"
      description: "Version de Node.js à utiliser"
    run-tests:
      type: boolean
      default: true
---
"$[[ inputs.stage ]]-node":
  stage: $[[ inputs.stage ]]
  image: $[[ inputs.image ]]
  variables:
    NODE_VERSION: $[[ inputs.node-version ]]
  script:
    - npm ci
    - npm run build
    - |
      if [ "$[[ inputs.run-tests ]]" = "true" ]; then
        npm test
      fi
```

`.gitlab-ci.yml` (pour la release) :

```yaml
#.gitlab-ci.yml
stages: [release]
include:
  - template: Jobs/Release-Catalog.gitlab-ci.yml
```

Quand un tag est poussé, le composant est publié automatiquement dans le Catalog.

## Utiliser un composant

```yaml
include:
  - component: gitlab.com/my-org/ci-components/node-build@v1.2.0
    inputs:
      stage: test
      node-version: "20"
```

Références de version :

- `@v1.2.0` — version exacte
- `@~1.2` — mineure (>= 1.2.x, < 1.3)
- `@^1.2` — majeure (>= 1.2.x, < 2.0)
- `@~latest` — dernière version stable

## CI/CD Catalog

<https://gitlab.com/explore/catalog> : explore les composants disponibles.

Chaque entrée montre :

- Nom, description, auteur.
- Versions disponibles.
- Inputs documentés.
- README.
- Statistiques d'utilisation.

## Avantages vs `include:project`

| Critère | Composant Catalog | `include:project` |
| --------- | ------------------- | ------------------- |
| Versioning | Sémantique natif | Manuel (ref) |
| Inputs typés | Oui (`spec:inputs`) | Non |
| Découvrabilité | Catalog | Aucune |
| Documentation | README obligatoire | Non |
| Isolation | Oui (inputs uniquement) | Non (surcharge possible) |

## Quiz de rappel

1. Comment versionner un composant CI/CD ?
2. Quelle est la syntaxe pour utiliser un composant du Catalog ?
3. Quelle directive déclare les inputs d'un composant ?

:::correction

1. Pousser un tag Git (v1.0.0). Le composant est publié automatiquement.
2. `include: component: gitlab.com/group/project@v1.0 inputs: ...`
3. `spec: inputs:` dans le template YAML du composant.

:::
