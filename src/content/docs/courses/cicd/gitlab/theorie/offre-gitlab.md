---
license: © 2026 Tom Avenel under 󰵫  BY-SA 4.0
title: L'offre GitLab
type: cours
sidebar:
  order: 4
---

![GitLab.com — Dashboard](@assets/gitlab/dashboard.png)

## Objectifs

- Positionner GitLab dans une chaîne DevOps/DevSecOps.
- Distinguer GitLab.com, GitLab Dedicated et self-managed.
- Identifier les composants utiles en entreprise.
- Comprendre le modèle de licence et la roadmap.

## GitLab : une plateforme DevSecOps intégrée

GitLab est une **plateforme unique** couvrant l'ensemble du cycle de vie logiciel. Contrairement à un assemblage d'outils (GitHub + Jenkins + SonarQube + Artifactory…), GitLab centralise :

![Le cycle de vie DevOps](@assets/gitlab/devops-cycle.svg)

| Étape | Fonctionnalité GitLab |
| ------- | ---------------------- |
| **Plan** | Issues, epics, boards, milestones, requirements |
| **Create** | Dépôts Git, merge requests, code review, Web IDE, Workspaces |
| **Verify** | CI/CD, tests unitaires/intégration, code quality, SAST |
| **Secure** | Secret detection, dependency scanning, container scanning, DAST, fuzzing |
| **Package** | Container Registry, Package Registry (Maven, npm, PyPI, NuGet…) |
| **Release** | Environments, feature flags, releases, evidence |
| **Configure** | Kubernetes Agent, Terraform, OpenTofu, GitOps |
| **Monitor** | Métriques, logs, alerts, error tracking, DORA metrics |
| **Govern** | Compliance pipelines, scan policies, audit events |

Pour plus d'information, voir la documentation officielle : <https://about.gitlab.com/platform/>

## Éditions et niveaux de licence

GitLab propose trois niveaux fonctionnels progressifs :

### Free

- Toutes les fonctionnalités CI/CD de base.
- Container Registry pour stocker des images Docker (5 Go par projet).
- 400 minutes CI/CD/mois sur GitLab.com.
- Issues, MR, merge approvals, code owners.
- SAST, secret detection.

:::tip

Le niveau _Free_ peut souvent suffire pour une PME. À partir de 50 devs, les niveaux Premium/Ultimate sont à évaluer (ROI sur les fonctionnalités).

:::

### Premium (~29 $/utilisateur/mois)

- Merge request approvals multiples + règles d'approbation.
- Merge trains (files de fusion séquentielles).
- GitLab Pages avec accès privé.
- Code owners, push rules.
- Merge request analytics, contribution analytics.
- CI/CD : environments dashboards, canary deployments, incremental rollouts.

### Ultimate (~99 $/utilisateur/mois)

- SAST, DAST, container scanning, dependency scanning complets.
- Security dashboards, vulnerability management.
- Compliance frameworks, audit events reporting.
- Value Stream Analytics, DORA metrics.
- AI-powered features (GitLab Duo) : Code Suggestions, Chat, merge request summary.
- Streaming audit events, external status checks.

## Modèles d'hébergement

### GitLab.com (SaaS)

- Instance mutualisée hébergée par GitLab Inc.
- Maintenance, mises à jour et montée en charge déléguées.
- Shared runners Linux, Windows, macOS inclus.
- Contraintes : souveraineté des données (stockage USA), quotas de compute, pas d'accès administrateur.

:::caution

**GitLab.com stocke les données aux USA. Il peut être nécessaire d'utiliser un déploiement _Dedicated_ ou _self-managed_ en France pour des questions de conformité.**

:::

### GitLab Dedicated

- Instance SaaS **isolée** pour un seul tenant.
- Disponible sur AWS (Paris, Francfort, Dublin…) et GCP.
- SLA 99,5 %, certifications SOC2/ISO 27001.
- Pour organisations avec exigences fortes de conformité sans vouloir opérer l'infrastructure.

### Self-Managed

- Instance installée sur votre infrastructure (bare metal, VM, Kubernetes).
- Contrôle total : version, sauvegarde, résilience, réseaux, intégrations.
- Responsabilité opérationnelle : mise à jour, scaling, supervision.
- Options de déploiement : Omnibus (package unique), Helm chart (Kubernetes), GitLab Operator (OpenShift).
- Recommandé : >= 4 vCPU, 16 Go RAM pour une petite instance (jusqu'à 500 utilisateurs).

Attention, un gitlab _self-managed_ est une charge opérationnelle non négligeable (backups, mises à jour mensuelles, scaling) !

## Architecture simplifiée

```
┌─────────────────────────────────────────────┐
│              Instance GitLab (Rails)         │
│  ┌─────────┐  ┌──────────┐  ┌────────────┐  │
│  │ Gitaly  │  │ Sidekiq  │  │ PostgreSQL │  │
│  │ (dépôts) │  │ (jobs bg)│  │  (métadonnées)│ │
│  └─────────┘  └──────────┘  └────────────┘  │
│  ┌─────────┐  ┌──────────┐  ┌────────────┐  │
│  │ Redis   │  │ Puma     │  │ Container  │  │
│  │ (cache) │  │ (web)    │  │ Registry   │  │
│  └─────────┘  └──────────┘  └────────────┘  │
└─────────────────────────────────────────────┘
                 ▲
                 │ jobs CI/CD
                 ▼
┌─────────────────────────────────────────────┐
│              GitLab Runner(s)                │
│  ┌─────────┐  ┌──────────┐  ┌────────────┐  │
│  │ Docker  │  │   Shell  │  │ Kubernetes │  │
│  │executor  │  │ executor │  │  executor  │  │
│  └─────────┘  └──────────┘  └────────────┘  │
└─────────────────────────────────────────────┘
```

### Services et dépendances

- **Gitaly** : serveur Git qui a remplacé l'accès direct au filesystem (performance, sécurité).
- **Praefect** : haute disponibilité Gitaly en clustering (Premium/Ultimate).
- **PostgreSQL** : base de données principale (issues, MR, users, projets, pipelines…).
- **Redis** : cache, files d'attente Sidekiq, sessions.
- **Sidekiq** : exécution des jobs asynchrones (webhooks, pipelines, mise à jour merge requests).
- **Container Registry** : registre OCI/Docker intégré (optionnellement externalisable vers AWS ECR, GCR, Harbor).
- **Pages** : hébergement de sites statiques pour `.gitlab-ci.yml` avec stage `pages`.

## Naviguer dans l'interface

### La top bar

- Recherche globale (projets, issues, MR, code, wiki, users…).
- Menu contextuel `+` pour créer projet, groupe, snippet, issue, MR.
- Notifications (to-dos, MR assignées).

### Le projet

- **Repository** : code source, branches, tags, releases, comparateur.
- **Issues** : backlog, filtres, labels, milestones, épics (group-level).
- **Merge Requests** : code review, pipeline, discussions, approvals.
- **CI/CD** : pipelines, jobs, artifacts, schedules, variables, environments.
- **Packages & Registries** : containers, packages, Terraform modules.
- **Settings** : branches protégées, webhooks, CI/CD variables, access tokens, project-level runners.

### Les groupes

- **Groupes** : conteneur hiérarchique (parent > sous-groupes > projets).
- **Permissions descendants** : un membre hérite du rôle le plus élevé dans la hiérarchie.
- **Partage groupe** : inviter un groupe externe avec un rôle spécifique sur un sous-groupe/projet.

## Rôles et permissions

| Rôle | Accès typique |
| ------ | --------------- |
| **Guest** | Voir les projets publics, créer des issues |
| **Planner** | Voir la gestion de projet : issues, epic, milestones, iterations. Voir et collaborer aux changements de code. |
| **Reporter** | Cloner, voir les pipelines, MR, issues, wiki |
| **Developer** | Commits, branches, MR, créer/déclencher pipelines, gérer packages |
| **Maintainer** | Merge sur branches protégées, gérer CI/CD, membres, webhooks |
| **Owner** | Tout + supprimer le projet/groupe, transférer ownership |

En entreprise : appliquer le **moindre privilège**. Les Developers ne devraient pas modifier les variables CI/CD protégées.

Plus d'information dans la documentation officielle : <https://docs.gitlab.com/user/permissions/#default-roles>.

## Compte GitLab.com : inscription et configuration

Deux options s'offrent à vous :

### Création d'un nouveau compte classique avec une adresse mail

1. Aller sur <https://gitlab.com/users/sign_up>.
2. Fournir : nom, email, username, mot de passe.
3. Vérifier l'email + captcha si demandé (fonctionnalité anti-spam).
4. 2FA fortement recommandé (TOTP ou WebAuthn/YubiKey).
5. SSH keys : `ssh-keygen -t ed25519 -C "email@example.com"` puis copier la clé publique dans `Settings > SSH Keys`.
6. Personal Access Tokens (PAT) avec expiration courte, scopes minimum : `api`, `read_user`, `read_repository`.

### Login SSO

1. Aller sur : <https://gitlab.com/users/sign_in/>.
2. Sélectionner le SSO souhaité : google, github, bitbucket ou salesforce
3. Se connecter avec ses identifiants de SSO et approuver la connexion de Gitlab au service SSO
4. Créer une clé SSH et un PAT comme précédemment.

:::tip

En versions Premium/Ultimate, il est possible d'utiliser un SSO d'entreprise : SAML / OIDC / LDAP pour centraliser l'authentification.

:::

## Migration vers GitLab

GitLab propose un import intégré depuis :

- GitHub (repositories, wikis, issues, pull requests converties en MR)
- Bitbucket Cloud/Server
- GitLab self-managed (import direct par URL + token)
- Gitea
- CSV pour les issues

Bonnes pratiques de migration :

1. Commencer par un projet pilote non critique.
2. Migrer le dépôt Git + l'historique complet avec `git push --mirror`.
3. Configurer les branches protégées, les approbations obligatoires, les variables CI/CD.
4. Migrer les pipelines CI (GitHub Actions → `.gitlab-ci.yml`, Jenkins → `.gitlab-ci.yml`).
5. Former l'équipe.

## Fonctionnalités récentes notables

- **GitLab Duo** : AI Code Suggestions, Merge Request Summary, Duo Chat, Test generation, Vulnerability explanation.
- **CI/CD Catalog** : composants réutilisables et partagés entre projets.
- **CI Steps** : langage CI plus flexible basé sur des steps échangeables (Early Access).
- **Workspaces** : environnements de développement cloud (Web IDE + VS Code Server dans un pod).
- **Streaming audit events** : export d'audit vers SIEM (Splunk, Elastic…).
- **Custom roles** : granularité des permissions (Premium/Ultimate).
