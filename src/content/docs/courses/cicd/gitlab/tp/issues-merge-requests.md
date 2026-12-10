---
license: © 2026 Tom Avenel under 󰵫  BY-SA 4.0
title: TP Issues, MR et revue de code
type: cours
sidebar:
  order: 5
---

## Contexte

Le responsable produit a identifié l'absence d'une documentation d'aide destinée aux utilisateurs. Une demande officielle a été créée afin d'ajouter une première page d'assistance dans le projet.
Votre nouvelle mission consiste à implémenter une nouvelle fonctionnalité documentaire : l'ajout d'une page d'aide utilisateur. Pour cela, vous devrez appliquer le cycle de vie complet d'une évolution logicielle dans GitLab :

**Issue → Branche → Commit → Merge Request → Review → Merge**

Votre équipe applique les règles suivantes :

1. Toute évolution doit être associée à une Issue.
2. Toute modification doit être réalisée dans une branche dédiée.
3. Toute intégration doit passer par une Merge Request.
4. Une revue de code est obligatoire avant la fusion.

## Objectifs pédagogiques

À l'issue de ce TP, vous serez capable de :

* Créer et gérer une Issue.
* Créer une branche liée à une demande métier.
* Réaliser des commits traçables.
* Utiliser les références automatiques entre commits et Issues.
* Créer et gérer une Merge Request.
* Réaliser une revue de code.
* Gérer les discussions et commentaires.
* Fusionner une contribution après validation.

## Partie 1 – Afficher les Issues actuelles

Allez dans **Planification > Éléments de travail** et observez les Issues actuelles du projet :

![GitLab.com — vue des éléments de travail](@assets/gitlab/issues.png)

## Partie 2 – Création de la demande

### Étape 1 : Création de l'Issue

Créez une nouvelle Issue contenant les éléments suivants :

#### Titre

```text
Ajouter une page d'aide
```

#### Description

Décrivez l'objectif de la fonctionnalité :

* création d'une documentation utilisateur ;
* ajout d'informations d'assistance ;
* publication dans le dépôt.

#### Critères d'acceptation

Ajoutez au minimum :

```text
- Le fichier docs/aide.md existe
- Le document contient un titre
- Le document contient au moins trois sections
- La documentation est accessible depuis le dépôt
```

### Questions

1. Quel est le rôle d'une Issue dans un projet logiciel ?
2. Pourquoi définir des critères d'acceptation ?

:::correction

1. Une Issue est un objet de suivi permettant de formaliser une unité de travail dans un projet (fonctionnalité, bug, amélioration, tâche technique). Elle sert à tracer une demande ou un besoin, centraliser les discussions associées, planifier et organiser le travail et assurer la traçabilité entre besoin métier et implémentation technique.
2. Les critères d’acceptation définissent les conditions objectives permettant de considérer une fonctionnalité comme terminée et valide. Ils sont utilisés pour éviter les ambiguïtés fonctionnelles ; aligner développeurs, testeurs et métier ; faciliter les tests (validation fonctionnelle) ; réduire les allers-retours en clarification ; et formaliser le “Definition of Done” d’une fonctionnalité.

:::

## Partie 3 – Création de la branche de travail

### Étape 2 : Création d'une branche liée à l'Issue

Depuis l'Issue :

1. Utilisez l'action permettant de créer une branche.
2. Vérifiez que GitLab associe automatiquement la branche à l'Issue.

Nom attendu (exemple) :

```text
1-ajouter-une-page-daide
```

ou

```text
issue-1-aide-utilisateur
```

selon les conventions proposées par GitLab.

## Partie 4 – Développement de la fonctionnalité

### Étape 3 : Création de la documentation

Dans la branche nouvellement créée :

Créez le fichier :

```text
docs/aide.md
```

Ajoutez le contenu suivant :

```markdown
# Aide utilisateur

## Présentation

Cette page présente les informations d'assistance du projet.

## Utilisation

Décrire ici les principales fonctionnalités.

## Support

Pour toute difficulté, contactez l'équipe projet.
```

### Étape 4 : Commit des modifications

Effectuez un commit contenant une référence à l'Issue.

Exemple :

```text
Ajout de la page d'aide

Closes #1
```

(adaptez le numéro selon votre Issue)

### Questions

1. Que signifie le mot-clé `Closes` ?
2. Que se passe-t-il lors de la fusion de la Merge Request ?

:::correction

1. Le mot-clé `Closes` dans un commit ou une Merge Request permet de lier automatiquement une action Git à une Issue. Concrètement, on référence une Issue (ex : `Closes #1`) ; celle-ci est fermée automatiquement lors du merge ; et cela assure la traçabilité entre code et demande métier. Des variantes existent : `Fixes`, `Resolves`.
2. Lors de la fusion (merge) :

* les commits de la branche sont intégrés dans la branche cible (`main` ou `master`) ;
* l’historique Git est mis à jour de façon linéaire ou via merge commit ;
* les pipelines CI/CD associés peuvent être exécutés (selon configuration) ;
* les Issues liées via `Closes #X` sont automatiquement fermées ;
* la Merge Request passe à l’état “merged” et devient non modifiable.

:::

## Partie 5 – Création de la Merge Request

![GitLab.com — merge request](@assets/gitlab/merge-request-ok.png)

### Étape 5 : Ouverture d'une Merge Request

Créez une Merge Request depuis votre branche vers `main` (ou `master` selon votre projet).

La Merge Request doit contenir :

* le contexte de la demande ;
* les modifications réalisées ;
* la référence à l'Issue.

### Vérification

Contrôlez que GitLab affiche :

* l'Issue liée ;
* les commits associés ;
* les fichiers modifiés.

## Partie 6 – Revue de code

### Étape 6 : Affectation d'un reviewer

Assignez un autre apprenant ou le formateur comme reviewer.

### Étape 7 : Revue

Le reviewer doit :

1. Consulter les modifications.
2. Ajouter au moins un commentaire.

### Étape 8 : Prise en compte des remarques

Le développeur :

1. Corrige le document.
2. Réalise un nouveau commit.
3. Répond au commentaire.
4. Marque le fil de discussion comme résolu.

## Partie 7 – Validation et fusion

### Étape 9 : Validation

Après vérification :

* le reviewer approuve la Merge Request ;
* les discussions sont résolues.

### Étape 10 : Fusion

Fusionnez la Merge Request dans la branche principale.

Vérifiez :

* la fermeture automatique de l'Issue ;
* la présence du commit dans l'historique principal.

## Questions de synthèse

1. Pourquoi travailler dans une branche dédiée ?
2. Quels sont les avantages des Merge Requests ?
3. Pourquoi réaliser une revue de code ?
4. Comment GitLab relie-t-il une Issue à un commit ?
5. Quels bénéfices apporte la fermeture automatique des Issues ?
6. Citez une protection utile sur `main`.

:::correction

1. Travailler dans une branche dédiée permet :
   * d’isoler les modifications sans impacter la branche principale ;
   * de travailler en parallèle sur plusieurs fonctionnalités ;
   * de sécuriser la stabilité de `main` ;
   * de faciliter la revue de code ;
   * de permettre des tests et validations avant intégration ;
   * de réduire les conflits dans les environnements collaboratifs.
2. Les Merge Requests apportent :
   * un point de contrôle avant intégration ;
   * une revue de code collaborative ;
   * un historique des discussions techniques ;
   * l’exécution automatique des pipelines CI/CD ;
   * une traçabilité entre code, issue et validation ;
   * une amélioration globale de la qualité logicielle.
3. La revue de code permet :
   * de détecter des erreurs ou incohérences ;
   * d’améliorer la qualité et la lisibilité du code ;
   * de partager les bonnes pratiques dans l’équipe ;
   * de réduire la dette technique ;
   * de sécuriser les modifications avant fusion ;
   * de favoriser la montée en compétence collective.
4. GitLab relie une Issue à un commit grâce à des mots-clés dans le message de commit ou de Merge Request, comme `Closes #ID`, `Fixes #ID` ou `Resolves #ID`. Lors du traitement du commit :
   * GitLab analyse le message ;
   * il identifie l’Issue référencée ;
   * il crée automatiquement un lien bidirectionnel ;
   * il peut fermer automatiquement l’Issue lors du merge.
5. La fermeture automatique des Issues permet :
   * d’éviter les oublis de clôture manuelle ;
   * de garantir la cohérence entre code livré et suivi projet ;
   * de fiabiliser le reporting (issues réellement terminées) ;
   * de simplifier le workflow développeur ;
   * d’améliorer la traçabilité et l’automatisation du cycle de vie des tâches.
6. La branche `main` est une branche critique de référence pour tous les développeurs : on pourra donc par exemple interdire le push direct, rendre obligatories les approvals , et un pipeline vert (succès).

:::

## Workflows GitLab avancés

### Exercice A — Feature branch avec squash merge

Objectif : Comparer historique détaillé côté branche et historique simplifié côté `main`.

1. Créez une issue `Ajouter une FAQ`.
2. Créez une branche depuis l’issue.
3. Faites trois petits commits : structure, contenu, correction.
4. Ouvrez une MR.
5. Activez ou demandez un **Squash commits** avant merge.
6. Fusionnez puis observez l’historique de `main`.

Résultat attendu : la branche contient plusieurs commits de travail ; `main` contient un commit consolidé relié à la MR.

### Exercice B — MR concurrentes et conflit de review

Objectif : Gérer deux fonctionnalités modifiant la même zone documentaire.

1. Binôme A modifie `docs/aide.md` sur `feature/aide-a`.
2. Binôme B modifie la même section sur `feature/aide-b`.
3. Fusionnez d’abord A.
4. B met à jour sa branche depuis `main`, résout le conflit, puis pousse.
5. La MR B doit conserver la discussion et passer verte.

Résultat attendu : Conflit résolu dans B, MR à jour, pipeline vert si configuré, discussion de review conservée.

### Exercice C — Workflow Gitflow simplifié dans GitLab

Objectif : Comprendre le développement par version et hotfix.

1. Créez `develop` depuis `main`.
2. Créez `feature/menu` depuis `develop`, puis MR vers `develop`.
3. Créez `release/1.0` depuis `develop`.
4. Ajoutez un tag `v1.0.0` après validation.
5. Créez `hotfix/1.0.1` depuis `main`, corrigez, MR vers `main`, puis report vers `develop`.

Résultat attendu : Le graphe montre les branches `develop`, `release/*`, `hotfix/*`.

:::tip

Gitflow est utile en cas de : versions maintenues, livraisons planifiées, contraintes fortes. Sinon, gitflow est souvent un workflow trop complexe et peu recommandé aujourd'hui.

:::

### Exercice D — Fork GitLab en contexte entreprise/open source

Objectif : découvrir la contribution sans droit direct sur le dépôt officiel.

1. Le formateur fournit un projet `upstream` en lecture : <https://gitlab.com/formation-gitlab3292824/common/projet-a-forker.git>
2. Chaque participant crée un fork GitLab.
3. Clonez le fork puis ajoutez le remote officiel :

   ```bash
   git remote -v
   git remote add upstream <URL_DEPOT_OFFICIEL>
   git fetch upstream
   ```

4. Créez une branche dans le fork, poussez, ouvrez une MR vers le projet officiel.
5. Récupérez une évolution officielle :

   ```bash
   git fetch upstream
   git switch main
   git merge --ff-only upstream/main
   git push origin main
   ```

Résultat attendu : le fork reste synchronisé avec upstream. La MR cible le projet officiel sans donner de droits d’écriture directs.
