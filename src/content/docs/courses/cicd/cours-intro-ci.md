---
license: © 2026 Tom Avenel under 󰵫  BY-SA 4.0
title: Introduction à l'intégration continue
type: cours
sidebar:
  order: 2
description: Introduction à l'intégration continue
---
```mermaid
mindmap
  root((Intégration Continue))

    Principes
      Développement itératif
      Intégration fréquente du code
      Tests automatisés à chaque changement

    Objectifs
      Détection rapide des erreurs
      Qualité du code
      Réduction du coût de correction
      Déploiement plus rapide

    Étapes Clés
      Commit du code
      Déclenchement du pipeline
      Compilation
      Exécution des tests
      Analyse statique
      Packaging
      Notification des résultats

    Outils Populaires
      Jenkins
      GitLab CI
      GitHub Actions

    Tests
      Unitaires
      Intégration
      Fonctionnels
      End-to-end

    Qualité du Code
      Analyse statique - SonarQube
      Linting
      Couverture de code
```

---

## ⚠️ Problèmes courants

- Lenteur des déploiements manuels ⏳
- Erreurs humaines fréquentes au déploiement : ❌
  - Configurations incorrectes ⚙️
  - Oublis de fichiers, … 📄
  - Besoin d'interventions d'urgence 🚨
- Modifications difficiles à suivre : 🔄
  - Quelle version en production ? 🏷️
  - Quels changements sur la production ? 🔍
  - Conflits de dépendances 🔄
- Tests non systématiques ❌
- Pas de communication entre dev et ops 📞

---

## De Git à la CI/CD

En utilisant Git, vous savez :

- versionner du code ;
- travailler en branches ;
- fusionner via des merge/pull requests.

La CI/CD ajoute une question : **que se passe-t-il automatiquement quand le code change ?**

```text
git push  →  ???  →  code testé, validé, parfois déployé
```

La CI/CD remplit ce « ??? » par une **automatisation** déclenchée par les événements Git (push, merge request, tag).

La CI/CD ne remplace pas Git : elle s'y branche. Chaque déclenchement de pipeline part d'un commit précis.

---

## 🔄 Intégration continue

> Ensemble de pratiques consistant à vérifier que chaque modification du code source ne produit pas de régression 🔄

---

> Continuous Integration is a software development practice where members of a team integrate their work frequently, usually each person integrates at least daily – leading to multiple integrations per day. Each integration is verified by an automated build (including test) to detect integration errors as quickly as possible. Many teams find that this approach leads to significantly reduced integration problems and allows a team to develop cohesive software more rapidly. Martin Fowler, ThoughtWorks Chief Scientist

---

## Qu'est-ce que l'intégration continue (CI) ?

L'**intégration continue** consiste donc à intégrer fréquemment les modifications de code dans une branche partagée, en validant automatiquement chaque intégration.

Principe :

1. un développeur pousse du code ;
2. un système automatique récupère ce code ;
3. il le **compile** (build) ;
4. il exécute les **tests** ;
5. il signale immédiatement les erreurs.

Objectif : détecter les problèmes **au plus tôt**, quand ils sont encore peu coûteux à corriger.

![Liste des pipelines](@assets/gitlab/pipeline-list.png)

---

## 🔄 Shift Left

La CI se positionne dans une stratégie **Shift Left** : 🔄

- Pratique qui consiste à intégrer les tests et la gestion des connaissances dans les étapes initiales du développement logiciel (plutôt que tardivement dans le processus de production). 🔄
- Objectif : détecter et corriger les bugs et les erreurs (notamment d'intégration) dès les premières étapes du développement 🐛

---

## Livraison ou déploiement continus (CD)

Le sigle **CD** recouvre deux notions proches mais distinctes.

| Terme | Signification | Décision de mise en production |
|-------|---------------|--------------------------------|
| **Continuous Delivery** (livraison continue) | Le code est toujours prêt à être déployé. | Manuelle (un humain clique) |
| **Continuous Deployment** (déploiement continu) | Chaque changement validé est déployé automatiquement. | Automatique |

- Le mouvement DevOps favorise de plus en plus un processus opérationnel entièrement automatisé. 🏗️
- La CI devient une vérification entièrement automatisée dans le pipeline de déploiement. 🔄
- Si succès : l'artéfact généré est déployé automatiquement en production. 🏗️
- Cependant la plupart des équipes pratiquent la **livraison continue** (CD = Delivery) et réservent le déploiement automatique aux environnements de test ou de pré-production.

---

:::tip
Cette méthode opérationnelle est très efficace car elle est entièrement automatisée. Cependant, il est nécessaire de pouvoir agir très rapidement sur la production pour pouvoir fixer d'éventuels problèmes non détectés par le processus automatique. En pratique, on mitige le risque soit dans la CI (étapes manuelles, vérifications fortes, …) soit dans la CD (modèles de déploiements continus n'impactant pas tous les clients par ex).
:::

---

## Workflows Git

Les pipelines d'intégration continue sont fortement liés aux workflows de gestion du code source qui conditionnent les process de développement.

### Pull-request ou merge-request

- Processus d'analyse (revue de code) avant l'intégration (`merge`) d'une branche temporaire dans un branche stable sur le dépôt central.
- Approuvée manuellement par les développeurs ou automatiquement en fonction de critères qualité.

Il existe 2 grands schémas de lancement de pipeline d'intégration continue (et beaucoup de modèles mélangeant un peu de ces deux schémas) :

- Pour chaque commit : à privilégier pour les branches stables du projet, où chaque commit est critique : `master`, ...
- Au moment d'une pull-request : à privilégier pour les branches de travail instables : fonctionnalité, correction de bug, ...
- `Github®`, `Bitbucket`, `Gitlab`, ... peuvent parfois laisser croire que l'intégration continue a été réalisée sur la pull-request mais la référence utilisée est **toujours un commit** (celui qui sera utilisé pour le merge de la branche).
- `qualité de la pull request == qualité du commit de référence de la branche à intégrer`

```mermaid
---
title: Le processus de pull-request
---

graph LR
  subgraph Machine personnelle
    A1{{fa:fa-laptop-code Code, exécute, teste}}-->A2{OK?}-->|Oui|A3[fa:fa-code-branch Push branche fonctionnalité]
    A2-->|Non|A1
  end

  subgraph Serveur git distant
    A3-.->B1[(fa:fa-code-pull-request Serveur CI)]--Analyse qualité-->B1
    B1-->B2{{Revue de code}}-->B3{OK?}-->|Oui|B4[fa:fa-code-merge Merge dans main]
    B3-->|Non|A1
  end

```

---

## 🔄 Pipelines d'intégration continue

- Définition formelle du **processus** à suivre pour **intégrer** des changements. 📌
- Il est souvent représenté de manière graphique par un **schéma d'enchaînement d'actions**. 📊
- Automatisé même si des étapes manuelles sont possibles.
- Chaque étape valide la précédente. Si une étape échoue, le pipeline s'arrête : le code défectueux ne progresse pas.

```mermaid
---
title: Un pipeline CI/CD
---

graph LR
  subgraph Intégration continue
    Source-->Build-->Test
  end

  subgraph Déploiement continu
    Package-->Deploy-->Production
  end
```

![GitLab.com — exemple d'enchaînement de jobs](@assets/gitlab/pipeline-jobs.png)

:::tip
On pourra utiliser plusieurs profils (_pipelines_) d'intégration suivant les changements à intégrer et les ressources disponibles, par exemple :

- `Daily` pour chaque intégration : tests unitaires uniquement
- `Nightly` chaque soir : tests de fonctionnalités non parallélisables
- `Weekly` chaque semaine : `staging` (copie environnement de production) pour scénarios complexes de tests de performances

- On pourra aussi répliquer certains éléments de la boucle d'intégration continue sur l'environnement du développeur pour améliorer les temps de réponse.
- Cela ne dispense pas de reproduire ces étapes sur le serveur d'intégration (environnement neutre).

:::

---

### Vocabulaire

| Terme | Définition | Analogie |
| ------- | ------------ | ---------- |
| **Pipeline** | Ensemble complet des étapes automatisées | Une chaîne de montage |
| **Étape / Stage** | Groupe logique d'actions | Un poste de travail |
| **Job / Tâche** | Unité d'exécution élémentaire | Une opération |
| **Build** | Compilation / préparation de l'application | Assemblage |
| **Test** | Vérification automatique du comportement | Contrôle qualité |
| **Artefact** | Fichier produit par une étape (binaire, rapport…) | Pièce produite |
| **Déploiement** | Mise à disposition de l'application sur un environnement | Expédition |
| **Agent / Runner** | Machine qui exécute les tâches | Un ouvrier |

Le vocabulaire varie légèrement selon les outils (GitLab CI, GitHub Actions, Jenkins…), mais les concepts sont identiques

### Fichier de pipeline

- La configuration du pipeline est généralement codée (Infrastructure-as-Code) par un fichier de configuration en Yaml.
- Indépendamment de l'outil, un pipeline typique ressemble à :

```text
stage "build"
    compiler le code
    produire un artefact

stage "test"
    exécuter les tests unitaires
    exécuter les tests d'intégration

stage "package"
    créer un livrable (archive, image, paquet)

stage "deploy"
    déployer sur l'environnement de test
    (optionnel) déployer en production après validation
```

---

## Promotion Pipelines

- La CD s'appuie sur des **environnements** successifs : _Développement_, _Test / Recette_, _Staging / Pré-production_, _Production_
- _Promotion Pipelines_ : Passage d'un environnement à l'autre pour faire progresser un changement du moins critique au plus critique, en gagnant en confiance avant d'atteindre la production.
- Configuration des **différents environnements** : utiliser des **fichiers / répertoires** dédiés (~pas de branches Git par environnement~)

:::note

- <https://dev.to/codefreshio/how-to-model-your-gitops-environments-and-promote-releases-between-them-1p6i>
- <https://developers.redhat.com/articles/2022/07/20/git-workflows-best-practices-gitops-deployments>
- <https://codefresh.io/blog/stop-using-branches-deploying-different-gitops-environments/>

:::

```mermaid
---
title: Promotion Pipelines
---
flowchart
  %% Actors & repo
  Dev["fa:fa-code-branch Repo Git
  (fichiers IaC: Terraform + app/Dockerfile)"]
  Dev --> CI["fa:fa-gitlab Pipeline CI/CD
  (GitLab CI / GitHub Actions)"]

  %% Build & registry
  subgraph CICD [CI / CD]
    CI --> Build["fa:fa-docker Build image Docker"]
    Build --> Registry["fa:fa-docker Docker Registry
    (image: myapp:123)"]
  end
  
  %% Common IaC code
  CI --> TF_PLAN["fa:fa-file-code Terraform plan
  (même code Terraform)"]

  %% Remote state / vars
  RemoteState["fa:fa-database Backend remote
  (ex: S3 + lock)"]
  TF_PLAN -.-> RemoteState

  %% Integration stage
  subgraph INT [Intégration / Test]
    TF_INT[fa:fa-file-code Terraform apply workspace=integration vars=integration.tfvars]
    TF_PLAN --> TF_INT
    TF_INT --> Deploy_INT["fa:fa-server Déployer infra & app (image: myapp:123)"]
    Registry -.-> Deploy_INT
    Deploy_INT --> Tests_INT["fa:fa-vial-circle-check Tests automatisés
    (unit / intégration)"]
  end

  
  %% Promotion decision
  Tests_INT --> Promote{Promotion : Tests OK ?}
  Promote -.- non[fa:fa-x non] -.-> Fix[fa:fa-code-branch Retour dev
  nouveau commit]
  Fix -.-> Dev
  Promote -.- oui[fa:fa-check oui] -.-> TF_PRE[fa:fa-file-code Terraform apply workspace=preprod vars=preprod.tfvars]

  %% Staging stage
  subgraph STAGING [Staging]
    TF_PRE --> Deploy_PRE["fa:fa-server Déployer infra & app
    (image: myapp:123)"]
    Registry -.-> Deploy_PRE
    Deploy_PRE --> Tests_PRE[fa:fa-vial-circle-check Smoke tests
    e2e]
    Tests_PRE -.-> Approval{Promotion : Approval Gate manuel ou automatisé}
  end

  Approval -.-> TF_PROD[fa:fa-file-code Terraform apply workspace=production vars=prod.tfvars]

  %% Production stage
  subgraph PROD [Production]
    TF_PROD --> Deploy_PROD["fa:fa-server Déployer infra & app (image: myapp:123)"]
    Registry -.-> Deploy_PROD
    Deploy_PROD --> Monitoring[fa:fa-bell Monitoring, Alerts, Rollback]
  end
```

---

## Actionnabilité

- Besoin d'**actionnabilité** après erreur dans le pipeline
- Définir la **gouvernance** : qui est responsable de quoi ?
- Sinon : plus de confiance dans la CI/CD

---

## Pourquoi adopter la CI/CD ?

### Bénéfices

- **Retour rapide** : les erreurs sont détectées en quelques minutes.
- **Qualité** : chaque changement est testé systématiquement.
- **Reproductibilité** : les builds et déploiements suivent toujours le même processus.
- **Réduction du risque** : petites livraisons fréquentes plutôt que de grosses livraisons rares.
- **Traçabilité** : chaque déploiement est lié à un commit précis.
- **Collaboration** : la branche partagée reste toujours dans un état sain.

### Prérequis et bonnes pratiques

- Un **dépôt Git** avec une stratégie de branches claire.
- Des **tests automatisés** (au moins quelques-uns pour commencer).
- Des **builds reproductibles** (mêmes outils, mêmes versions).
- Des **petits commits fréquents** plutôt que de grosses fusions tardives.
- Ne **jamais stocker de secret** en clair dans le dépôt.

**La CI/CD amplifie les pratiques existantes**. Sans tests ni discipline de branches, elle automatise surtout… la propagation des erreurs.

---

## Métriques de performance

| Catégorie            | Fréquence de Déploiement (vitesse) | Délai d'exécution des modifications (vitesse) | Temps moyen pour restorer (stabilité) | Taux d'erreurs lors de changements (stabilité) |
|--------------------|---------------------|---------------------|----------------------|--------------------|
| Elite performers    | > 1/jour (à la demande) | < 1 jour            | < 1 heure           | 0 - 15%            |
| High performers    | 1/jour - 1/semaine  | 1/jour - 1/semaine | < 1 jour            | 0 - 15%            |
| Medium performers  | 1/semaine - 1/mois  | 1/semaine - 1/mois  | < 1 jour            | 0 - 15%            |
| Low performers     | 1/mois - 1/6 mois   | 1/mois - 1/6 mois   | 1 semaine - 1 mois  | 46 - 60%           |

---

## Ressources

- Le site de référence de [Martin Fowler sur l'intégration continue](https://martinfowler.com/delivery.html)
- La [traduction en français du site précédent](https://skalp.developpez.com/traductions/martin-fowler-integration-continue/)
- Le livre sur l'intégration continue : [Continuous Integration](https://martinfowler.com/books/duvall.html)
- Le livre sur le déploiement continu : [Continuous Devilery](https://martinfowler.com/books/continuousDelivery.html)
- Intégration continue avec Gitlab CI : <https://gitlab.com/goffinet/gitlab-ci>
- [Exemple de pipeline Jenkins YAML en Infrastructure-as-Code][gist-jenkins-pipeline-yaml]
- [CD : Gestionnaires d'artéfacts - attaques supply chain](https://blog.wescale.fr/supply-chain-attack-proxies-gestionnaires-dartefacts-et-cartographie)
- [CD : attaques supply chain - livrables de confiance](https://blog.wescale.fr/supply-chain-attack-des-livrables-de-confiance)
- Le pipeline d'Actions Github du site Web du cours (<www.avenel.pro>) : <https://github.com/tavenel/website/actions>
- 🚀 Pour aller plus loin : le [cours sur les pratiques DevOps](/devops).

[gist-jenkins-pipeline-yaml]: https://gist.github.com/jonico/e205b16cf07451b2f475543cf1541e70
