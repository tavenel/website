---
license: © 2026 Tom Avenel under 󰵫  BY-SA 4.0
title: Organisation et gouvernance des projets GitLab
type: cours
sidebar:
  order: 5
---

## Objectifs pédagogiques

À l'issue de ce chapitre, vous serez capable de :

* Structurer une organisation GitLab à l'échelle d'une équipe ou d'une entreprise.
* Comprendre les rôles des groupes, sous-groupes et projets.
* Mettre en place une gouvernance des développements basée sur les issues et les merge requests.
* Organiser un backlog avec labels, boards, jalons et epics.
* Sécuriser les contributions grâce aux branches protégées et aux approbations.
* Utiliser les mécanismes d'automatisation intégrés à GitLab.

## Pourquoi GitLab dépasse le simple hébergement Git

De nombreuses équipes utilisent Git uniquement comme un système de gestion de versions.

GitLab va beaucoup plus loin en proposant une plateforme unifiée permettant de gérer :

* le code source ;
* les demandes d'évolution ;
* les anomalies ;
* les revues de code ;
* les pipelines CI/CD ;
* la documentation ;
* la sécurité ;
* les déploiements.

L'objectif est de centraliser l'ensemble du cycle de vie logiciel au sein d'un même outil.

Cette approche réduit les changements de contexte et améliore la traçabilité des développements.

## Organiser son espace GitLab

### Les groupes

Un groupe représente généralement :

* une entreprise ;
* une direction informatique ;
* une équipe produit ;
* une entité métier.

Les groupes permettent :

* d'appliquer des règles communes ;
* de mutualiser des ressources ;
* de gérer les droits d'accès ;
* de centraliser les indicateurs.

Exemples :

```text
Entreprise
├── Plateforme
├── Infrastructure
├── Applications
└── Data
```

### Les sous-groupes

Les sous-groupes servent à découper une organisation importante.

Exemple :

```text
Applications
├── Frontend
├── Backend
├── Mobile
└── API
```

Cette structure facilite :

* la délégation des responsabilités ;
* la gestion des permissions ;
* la navigation dans les projets.

### Avantages de la structure en groupes

* **Héritage des paramètres** : variables CI/CD, runners, labels, milestones définis au niveau groupe.
* **Permissions cascadées** : un membre ajouté au groupe parent accède à tous les sous-projets.
* **Epics** : disponibles au niveau groupe pour tracker des initiatives transverses.
* **Group-level analytics** : vues consolidées pour DORA metrics, Value Stream Analytics (Premium/Ultimate).

### Les projets

Le projet constitue l'unité principale de travail.

Un projet contient généralement :

* un dépôt Git ;
* un pipeline CI/CD ;
* des issues ;
* des merge requests ;
* un wiki ;
* des packages ;
* des environnements de déploiement.

Un projet correspond souvent à :

* une application ;
* un microservice ;
* une bibliothèque logicielle ;
* un module d'infrastructure.

## Gestion des droits et des rôles

GitLab applique un modèle de permissions hiérarchique.

| Rôle       | Utilisation principale            |
| ---------- | --------------------------------- |
| Guest      | Consultation                      |
| Reporter   | Lecture et suivi                  |
| Developer  | Contribution au code              |
| Maintainer | Administration du projet          |
| Owner      | Administration complète du groupe |

### Principe du moindre privilège

Une bonne pratique consiste à attribuer le niveau minimal nécessaire :

* les développeurs travaillent comme **Developer** ;
* les responsables techniques sont souvent **Maintainer** ;
* le rôle **Owner** doit rester limité.

Cette approche réduit les risques d'erreur ou de modification involontaire.

### Sharing et permissions avancées

La fonctionnalité **Share group/project** permet d'inviter un groupe externe sur un sous-ensemble :

```
Groupe A (owners : équipe core)
  └── Projet api    ← partagé avec Groupe B (role : Developer)
```

L'équipe du Groupe B peut contribuer au projet `api` sans voir les autres projets du Groupe A.

### Compliance frameworks (Ultimate)

Attribuer un framework de conformité (SOX, SOC2, GDPR, PCI-DSS…) à un groupe/projet. GitLab applique automatiquement les contrôles associés.

## Les Issues : piloter le travail

![GitLab.com — vue des éléments de travail](@assets/gitlab/issues.png)

### Rôle des issues

Une issue représente une unité de travail.

Elle peut correspondre à :

* une fonctionnalité ;
* un correctif ;
* une dette technique ;
* une tâche d'exploitation ;
* une demande métier.

Une issue bien rédigée permet :

* de comprendre le besoin ;
* de planifier le travail ;
* de mesurer l'avancement ;
* de tracer les décisions.

### Quick actions (slash commands)

 <!-- interface -->

Actions disponibles dans les commentaires et descriptions :

| Commande | Effet |
| ---------- | ------- |
| `/assign @user` | Assigner |
| `/label ~label1 ~label2` | Appliquer des labels |
| `/milestone %milestone` | Associer à un milestone |
| `/due date` | Date d'échéance |
| `/weight N` | Poids (estimation) |
| `/estimate 2h30m` | Estimation temporelle |
| `/spend 1h` | Temps passé |
| `/close` | Fermer l'issue |
| `/reopen` | Rouvrir |
| `/duplicate #42` | Marquer comme duplicata |
| `/relate #42` | Lier une issue |
| `/merge` | Lancer le merge si pipeline vert |
| `/wip` / `/draft` | Marquer MR comme brouillon |
| `/approve` | Approuver la MR |

### Bonnes pratiques

Une issue devrait contenir :

* **Le contexte** : pourquoi ce travail est nécessaire.
* **Les critères d'acceptation** : comment déterminer que le besoin est satisfait.
* **Les tâches techniques** : liste des actions à réaliser.
* **Les métadonnées** :
  * labels ;
  * milestone ;
  * responsable ;
  * priorité.

#### Anatomie d'une issue bien formée

```markdown
## Contexte
En tant que [rôle], je veux [action] pour [bénéfice].

## Critères d'acceptation
- [ ] Critère 1
- [ ] Critère 2

## Tâches
- [ ] Tâche technique 1
- [ ] Tâche technique 2

/label ~"feature" ~"backend"
/milestone %"Sprint 6"
/assign @me
/due 2026-06-30
/weight 3
```

## Les Epics : coordonner plusieurs projets (Group-level, Premium+)

Dans les organisations importantes, certaines fonctionnalités concernent plusieurs équipes.

Une epic permet de regrouper plusieurs issues liées à un objectif commun. Utilisation typique : une fonctionnalité transverse nécessitant travail frontend + backend + docs.

Exemples :

```text
Epic : Migration Kubernetes

├── Mise à jour CI/CD
├── Refonte des manifests
├── Adaptation monitoring
└── Documentation
```

```
Epic : Authentification SSO
├── Issue #101 : endpoint OAuth backend
├── Issue #102 : écran login frontend
├── Issue #103 : documentation admin
└── Issue #104 : déploiement config IdP
```

Les epics offrent une vue stratégique au-delà d'un seul projet.

## Planification avec les jalons

![GitLab.com — jalons](@assets/gitlab/milestones.png)

Un jalon (Milestone) représente une échéance. On y attache issues et MR.

Exemples :

* Sprint 12 ;
* Version 2.0 ;
* Livraison client ;
* Trimestre Q4.

Les jalons permettent :

* de regrouper plusieurs issues ;
* de suivre la progression ;
* de mesurer la charge restante.

Bonnes pratiques :

* Nom explicite + date.
* Milestone de début et de fin pour les tranches plus longues.
* Revues régulières : milestone burnup chart pour suivre l'avancement (poids fermé vs total).

## Roadmap (Premium+)

Vue chronologique des epics alignés sur des jalons. Affiche les dates, la progression (poids complétés).

## Organiser le backlog avec les labels

### Pourquoi utiliser des labels

Les labels permettent de classifier les éléments de travail.

Exemples :

#### Type

```text
type::bug
type::feature
type::maintenance
```

#### Priorité

```text
priority::1
priority::2
priority::3
```

#### État

```text
status::todo
status::doing
status::review
status::done
```

#### Équipe

```text
team::backend
team::frontend
team::ops
```

#### Workflow

```text
workflow::blocked
workflow::needs-info
```

### Intérêt des labels structurés

Les labels hiérarchiques facilitent :

* le filtrage ;
* les tableaux Kanban ;
* les rapports d'activité ;
* la planification.

Ils deviennent particulièrement importants lorsque plusieurs équipes partagent une même plateforme GitLab.

Les scoped labels (notation `::`) permettent des filtres précis : `label[]=team::backend label[]=status::doing`.

## Piloter l'activité avec les Boards

![GitLab.com — kanban](@assets/gitlab/kanban.png)

Les boards fournissent une vue visuelle du backlog.

### Types de boards

* **Project board** : Kanban au niveau projet (labels). Gratuit.
* **Group board** : consolidation multi-projets, filtrable par milestone, labels, assignee. Premium.
* **Group board multi-niveaux** : board parent + boards par équipe/projet en synchro descendante. Ultimate.

### Configurer un board Kanban typique

```
[À faire]  →  [En cours]  →  [En revue]  →  [Terminé]
 ~"todo"      ~"doing"       ~"review"      ~"done"
```

Chaque colonne = un label scoped `status::*`. On fait glisser une issue pour changer son label (et donc son statut).

### Board avec epics (Premium/Ultimate)

Afficher les epics comme des swimlanes. Chaque lane = un epic, les cartes = issues liées.

## Les Merge Requests

Une merge request (MR) est une proposition de modification du code.

Elle permet :

* d'examiner les changements ;
* de lancer les pipelines ;
* de discuter des choix techniques ;
* d'approuver les modifications.

![GitLab.com — merge request en succès](@assets/gitlab/merge-request-ok.png)

![GitLab.com — merge request en échec](@assets/gitlab/merge-request-ko.png)

### Cycle de vie recommandé

```text
Issue créée
↓
Branche dédiée à l'issue
↓
Développement dans la branche
↓
Merge Request (brouillon)
↓
Pipeline CI/CD
↓
Revue de code
↓
Validation des changements
↓
Fusion dans la branche stable (main ou develop)
```

Cette démarche améliore considérablement la qualité des livrables.

### Sections clés d'une MR

1. **Description** avec template (contexte, changements, captures).
2. **Pipeline** : statut intégré (vert/rouge, lien vers les jobs).
3. **Discussions** : commentaires inline sur le diff, threads résolubles.
4. **Reviewers / Approvers** : assignés automatiquement via code owners ou manuellement.
5. **Merge checks** : pipeline vert, approbations, résolution des threads.

### Types de merge

| Type | Résultat | Quand l'utiliser |
| ------ | ---------- | ------------------ |
| **Merge commit** | Commit de merge conservé | Branches feature longues avec historique |
| **Merge commit with semi-linear** | Merge commit uniquement si branche à jour | Pipeline validé avant merge |
| **Squash** | Un seul commit squashé | Branches avec nombreux petits commits |
| **Fast-forward merge** | Pas de commit de merge | Branche linéaire propre, pas de merge commit |

### Merge Trains (Premium+)

File d'attente séquentielle : chaque MR mergée déclenche un rebuild des suivantes avec le nouveau `main`. Évite les merges en conflit silencieux.

### Les approbations de code (Premium+)

Une MR peut exiger :

* une ou plusieurs approbations ;
* un pipeline vert ;
* l'absence de discussion non résolue.

Cette politique permet d'éviter :

* les régressions ;
* les erreurs de configuration ;
* les violations de règles internes.

## Branches protégées et règles

Gitlab permet d'ajouter des sécurités sur les branches et les actions réalisées sur un dépôt de code : impossibilité de changer le pipeline de CI/CD depuis une branche de feature, interdire le déploiement en production ou l'intégration de changements directement dans la branche principale sans merge-request.

### Branches protégées

Les branches sensibles doivent être protégées.

Généralement :

```text
main
release/*
hotfix/*
```

Les protections permettent :

* d'interdire les pushes directs ;
* d'imposer des merge requests ;
* d'exiger un pipeline valide ;
* d'imposer des approbations.

### Protection standard

```yaml
main:
  allowed_to_merge: Maintainers
  allowed_to_push: "No one"  # push par MR uniquement
  code_owner_approval: true
  require_pipeline: true
```

### Push rules (Premium+)

Contrôles côté serveur avant acceptation du push :

* Rejeter les commits sans `Signed-off-by`.
* Interdire les fichiers > 100 Mo.
* Vérifier l'auteur du commit (email autorisé).
* Expressions régulières sur message de commit, nom de branche.
* Bloquer les secrets (regex personnalisée).

### CODEOWNERS

Le fichier `CODEOWNERS` (`CODEOWNERS` à la racine OU `./docs/CODEOWNERS` OU `./gitlab/CODEOWNERS`) permet d'identifier automatiquement les responsables d'une partie du dépôt.

Exemple :

```text
# Toute modification d'infrastructure doit être approuvée par Ops
terraform/*    @team-ops
kubernetes/*   @team-ops

# Le backend nécessite une double approbation
src/api/       @backend-lead @tech-lead

# Docs : tout le monde peut approuver
docs/          @team-docs @anyone
```

Lorsqu'un fichier concerné est modifié :

* les personnes désignées sont sollicitées ;
* leur approbation peut devenir obligatoire.

## Documentation intégrée

### Wiki du projet

![GitLab.com — wiki](@assets/gitlab/wiki.png)

* Git repository séparé : chaque page est un fichier Markdown versionné.
* Idéal pour : documentation architecture, guides internes, décisions d'équipe, glossaire.
* Accessible via `project.wiki.git` en clonage Git standard.

### Extrait de code (Snippet)

![GitLab.com — snippet](@assets/gitlab/snippet.png)

* Extrait de code partagé : public, interne, ou privé (selon projet).
* Supporte 100+ langages avec coloration syntaxique.
* Commentaires possibles.
* Idéal pour : partage de scripts, configs, one-liners, notes techniques.
* Depuis GitLab 16+ : snippets au niveau projet, groupe ou personnel.

Ils évitent la duplication d'informations dans plusieurs projets.

### GitLab Pages

GitLab peut héberger des sites statiques directement depuis un pipeline CI/CD en utilisant l'instruction `pages`.

Cas d'usage :

* documentation technique ;
* rapports de tests ;
* catalogues d'API ;
* sites internes.

Cette fonctionnalité permet de publier automatiquement le contenu généré lors d'un pipeline.

```yaml
deploy-pages:
  stage: deploy
  script:
    - mkdir public
    - cp -r build/* public/
  artifacts:
    paths: [public]
  environment: production
  pages: true  # specifies that this is a Pages job and publishes the default public directory
```

Le site est servi à `https://<namespace>.gitlab.io/<project>`.

## Automatisation et standardisation

### Templates d'issues et de merge-request

Les templates permettent d'harmoniser l'écriture des issues et des merge requests. On utilise pour cela des fichiers `.gitlab/issue_templates/*.md` et `.gitlab/merge_request_templates/*.md` avec le contenu automatiquement ajouté aux issues / merge-request :

```markdown
<!-- .gitlab/issue_templates/bug.md -->
## Comportement attendu
…

## Comportement observé
…

## Étapes pour reproduire
1. …
2. …

## Environnement
- OS :
- Navigateur :
- Version déployée :

/label ~"type::bug" ~"needs::triage"
```

### Issue boards automatiques

Exemple : configurer le board pour qu'une nouvelle issue labelisée `~doing` apparaisse automatiquement dans la colonne "En cours".

### Description templates (Premium+)

Permet d'hériter des templates par héritage de groupe. Un template défini au niveau `Groupe Entreprise` est disponible dans tous les sous-projets.

### Webhooks

Les webhooks notifient des systèmes externes lorsqu'un événement se produit.

Exemples :

* création d'une MR ;
* succès ou échec d'un pipeline ;
* ouverture d'une issue ;
* déploiement d'une version.

Ils facilitent l'intégration avec :

* des outils ITSM ;
* des plateformes de supervision ;
* des systèmes de messagerie.

```json
// Exemple payload webhook push
{
  "event_name": "push",
  "ref": "refs/heads/main",
  "commits": [{ "message": "Fix login bug", "author": { "name": "Alice" } }]
}
```

Cas d'usage : déclencher un build externe, notifier Slack, synchroniser Jira.

## Gouvernance recommandée

Pour un projet professionnel, il est conseillé de mettre en place :

* une structure de groupes cohérente ;
* des rôles adaptés ;
* des branches protégées ;
* des merge requests obligatoires ;
* des pipelines CI/CD systématiques ;
* des templates d'issues et de MR ;
* des labels normalisés ;
* une documentation maintenue.

Cette organisation constitue la base d'une démarche DevOps mature et industrialisée.

### Workflow complet : de l'idée au déploiement

```mermaid
graph LR
    A[Issue] --> B[Label & Milestone]
    B --> C[Branche]
    C --> D[Commits + push]
    D --> E[MR Draft]
    E --> F[Pipeline CI]
    F --> G[Review + corrections]
    G --> H[Approbations]
    H --> I[Unmark Draft]
    I --> J[Merge sur main]
    J --> K[Pipeline déploiement]
    K --> L[Environnement staging/prod]
```

### Outils externes et intégrations

| Intégration | Type | Usage |
| ------------- | ------ | ------- |
| Slack/Discord | Notification | Alertes pipeline, MR, issues |
| Jira | Sync bidir. | Jira ↔ GitLab issues |
| ServiceNow | ITSM | Change requests avant déploiement |
| Grafana | Dashboard | Métriques de pipeline et runners |
| Sentry | Monitoring | Lien erreur → commit fautif |
| StatusPage.io | Status | Mise à jour automatique du statut service |

## Points clés à retenir

* Un groupe permet d'organiser plusieurs projets et équipes.
* Les issues représentent l'unité de travail fondamentale.
* Les labels et les boards structurent le backlog.
* Les merge requests sont le mécanisme central de revue et de validation.
* Les branches protégées renforcent la qualité et la sécurité.
* Les templates et les webhooks favorisent l'automatisation.
* GitLab fournit les outils nécessaires pour couvrir l'ensemble du cycle de vie logiciel, de l'idée initiale jusqu'au déploiement en production.

## Checklist de mise en place projet

* [ ] Projet créé dans le groupe approprié (visibilité Private/Internal/Public).
* [ ] Inviter les membres avec le rôle minimal nécessaire.
* [ ] Branches protégées : `main`, `release/*` (merge via MR uniquement, pipeline requis).
* [ ] Push rules configurées (Premium+).
* [ ] Code owners pour les zones sensibles.
* [ ] Templates d'issues (bug, feature, maintenance) et de MR.
* [ ] Labels scoped (`type::`, `priority::`, `status::`, `team::`).
* [ ] Board Kanban configuré.
* [ ] Webhooks si intégrations externes.
* [ ] Wiki initialisé avec README architecture et conventions.
