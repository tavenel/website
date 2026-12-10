---
license: © 2026 Tom Avenel under 󰵫  BY-SA 4.0
title: Variables et secrets dans GitLab CI/CD
type: cours
sidebar:
  order: 9
---

## Objectifs

- Comprendre les types de variables CI/CD.
- Configurer des variables masquées et protégées.
- Utiliser les variables prédéfinies efficacement.
- Sécuriser les secrets : OIDC, Vault, bonnes pratiques.

## Types de variables

```mermaid
graph TD
    V[Variables CI/CD] --> CV[Custom Variables]
    V --> PV[Predefined Variables]
    CV --> FV[File Variables]
    CV --> EV[Environment Variables]
    PV --> PRV[Project/GitLab info]
    PV --> RV[Runner info]
    PV --> JV[Job info]
```

### Variables custom

Définies par l'utilisateur dans :

- **Paramètres > CI/CD > Variables** (projet, groupe, instance). <!-- interface -->
- **`.gitlab-ci.yml`** (section `variables:`).
- **API**.
- **rules:variables:**.

### Variables prédéfinies

GitLab injecte automatiquement des variables dans chaque job.
Liste complète : <https://docs.gitlab.com/ee/ci/variables/predefined_variables.html> <!-- interface -->

| Catégorie | Exemples |
| ----------- | --------- |
| Projet | `$CI_PROJECT_NAME`, `$CI_PROJECT_ID`, `$CI_PROJECT_DIR` |
| Branche/Commit | `$CI_COMMIT_REF_NAME`, `$CI_COMMIT_SHORT_SHA`, `$CI_DEFAULT_BRANCH` |
| Pipeline | `$CI_PIPELINE_ID`, `$CI_PIPELINE_SOURCE`, `$CI_PIPELINE_URL` |
| Job | `$CI_JOB_ID`, `$CI_JOB_NAME`, `$CI_JOB_STAGE` |
| Registry | `$CI_REGISTRY`, `$CI_REGISTRY_IMAGE`, `$CI_REGISTRY_USER` |
| Environnement | `$CI_ENVIRONMENT_NAME`, `$CI_ENVIRONMENT_URL`, `$CI_ENVIRONMENT_SLUG` |
| Runner | `$CI_RUNNER_ID`, `$CI_RUNNER_DESCRIPTION`, `$CI_RUNNER_TAGS` |
| Merge Request | `$CI_MERGE_REQUEST_IID`, `$CI_MERGE_REQUEST_TITLE` |

### File Variables

Une variable peut être stockée dans un fichier temporaire (utile pour les clés SSH, certificats) :

```yaml
job:
  variables:
    SSH_KEY:
      value: $PROD_SSH_KEY
      file: true       # écrit le contenu dans un fichier temporaire
  script:
    - ssh -i $SSH_KEY user@server
```

Le fichier est créé automatiquement et son chemin est dans la variable `$SSH_KEY`.

## Où définir les variables ?

| Niveau | Portée | Exemple |
| -------- | -------- | --------- |
| **Instance** (self-managed) | Tous les projets de l'instance | `CI_SERVER_URL` |
| **Groupe** | Tous les projets du groupe (et descendants) | `DOCKER_REGISTRY` |
| **Projet** | Un seul projet | `STAGING_URL` |
| **`.gitlab-ci.yml` global** | Tous les jobs du pipeline | `BUILD_ENV: production` |
| **Job** | Un job spécifique | `TIMEOUT: 30` |
| **rules:variables** | Conditionnel au sein d'un job | Si branche main → `DEPLOY: true` |

## Ordre de priorité (précédence des variables)

Du moins prioritaire au plus prioritaire (le dernier niveau **écrase** les précédents) :

1. Variables de **trigger / schedule / pipeline manuel** (déclenchées par l'utilisateur)
2. Variables de **projet** (Paramètres > CI/CD > Variables)
3. Variables de **groupe** (héritage descendant)
4. Variables d'**instance** (self-managed)
5. Variables définies dans `variables:` du `.gitlab-ci.yml` (niveau global)
6. Variables définies dans `variables:` du job
7. `rules:variables:` (dans le job)
8. Variables prédéfinies

## Masquage et protection

### Variables masquées (Masked)

Dans **Paramètres > CI/CD > Variables**, cocher **Variable masquée** pour : <!-- interface -->

- Cacher la valeur dans les logs (`[MASKED]`).
- Fonctionne pour les valeurs conformes à des patterns regex (pas de saut de ligne, longueur > 8, etc.).

Limites :

- Ne masque pas si la valeur apparaît dans un artifact (fichier).
- Ne masque pas si la valeur est splittée (ex: `echo "${SECRET:0:4}"` n'est pas masqué).
- `CI_DEBUG_TRACE` désactive le masquage.

### Variables protégées (Protected)

Une variable protégée n'est disponible **que** sur les branches/tags protégés.

```yaml
# Ce job ne verra $PROD_DB_PASSWORD que sur main (branche protégée)
deploy-prod:
  script:
    - ./deploy.sh $PROD_DB_PASSWORD
  rules:
    - if: $CI_COMMIT_BRANCH == "main"
```

Sécurité : une MR depuis une branche feature ne peut PAS accéder aux variables protégées.

## Variables dans le code

```yaml
variables:
  GLOBAL_VAR: "visible partout"

build:
  variables:
    JOB_VAR: "spécifique à ce job"
  script:
    - echo "$GLOBAL_VAR $JOB_VAR"

  rules:
    - if: $CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH
      variables:
        DEPLOY_ENV: "production"
    - if: $CI_PIPELINE_SOURCE == "merge_request_event"
      variables:
        DEPLOY_ENV: "review"
  script:
    - echo "Deploying to $DEPLOY_ENV"
```

## Secrets et bonnes pratiques

### Ce qu'il NE FAUT PAS faire

```yaml
# ❌ JAMAIS
variables:
  AWS_SECRET_KEY: "wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY"

# ❌ JAMAIS
script:
  - export PASSWORD="monmotdepasse"

# ❌ JAMAIS
script:
  - echo "Using token: $API_TOKEN"
```

### Ce qu'il FAUT faire

```yaml
# ✅ Variable masquée dans Paramètres > CI/CD
script:
  - curl -H "Authorization: Bearer $API_TOKEN" https://api.example.com

# ✅ Variable masquée + protégée pour la production
deploy-prod:
  script: ./deploy.sh
  environment: production
  rules:
    - if: $CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH
```

## OIDC (OpenID Connect) — Pas de secrets statiques

Avec OIDC, le pipeline obtient un JWT temporaire :

```yaml
deploy-aws:
  id_tokens:
    AWS_ID_TOKEN:
      aud: https://gitlab.example.com
  script:
    - |
      # Échange le token JWT GitLab contre des credentials AWS (pas de secret statique !)
      STS_RESPONSE=$(aws sts assume-role-with-web-identity \
        --role-arn arn:aws:iam::123456789:role/GitLabDeploy \
        --role-session-name "gitlab-ci-$CI_JOB_ID" \
        --web-identity-token "$AWS_ID_TOKEN")
```

Configuration AWS IAM :

```json
{
  "Effect": "Allow",
  "Principal": {
    "Federated": "arn:aws:iam::123456789:oidc-provider/gitlab.com"
  },
  "Action": "sts:AssumeRoleWithWebIdentity",
  "Condition": {
    "StringEquals": {
      "gitlab.com:sub": "project_path:mygroup/myproject:ref_type:branch:ref:main"
    }
  }
}
```

Avantages OIDC vs secrets statiques :

- Pas de rotation de clés.
- Token JWT valide uniquement pour la durée du job (5 min).
- Audience et claims vérifiables.
- Pas de secret à stocker dans GitLab.

## HashiCorp Vault

```yaml
deploy-with-vault:
  id_tokens:
    VAULT_JWT:
      aud: https://vault.example.com:8200
  secrets:
    DB_PASSWORD:
      vault: secret/data/production/db/password
      token: $VAULT_JWT
  script:
    - ./deploy.sh
```

Le secret `DB_PASSWORD` est récupéré depuis Vault uniquement pendant le job.

## Récupérer des variables dynamiquement

```yaml
generate-tag:
  script:
    - echo "TAG=$(date +%Y%m%d-%H%M%S)" >> build.env
  artifacts:
    reports:
      dotenv: build.env     # les variables dans build.env sont injectées dans les jobs suivants

use-tag:
  needs: [generate-tag]
  script:
    - echo "Using tag: $TAG"   # récupéré automatiquement
```

Le format `dotenv` injecte toutes les variables du fichier dans l'environnement des jobs dépendants.

## Gouvernance des secrets

Stratégie à 3 niveaux :

- Niveau 1 : variables masquées CI/CD
  - Pas de secrets en clair dans .gitlab-ci.yml
- Niveau 2 : variables protégées
  - Secrets prod accessibles uniquement sur branches/tags protégés
- Niveau 3 : identité temporaire (OIDC)
  - Le runner obtient un token JWT → échange contre credentials cloud
  - Pas de secret statique à gérer

## Checklist sécurité des variables

- [ ] Toutes les variables sensibles sont **masquées**.
- [ ] Les variables de production sont **protégées**.
- [ ] **Jamais** de `echo $SECRET` dans les scripts.
- [ ] **Jamais** de secrets en clair dans `.gitlab-ci.yml`.
- [ ] **Jamais** de commande `printenv` ou `env` avec `CI_DEBUG_TRACE`.
- [ ] OIDC utilisé pour les cloud providers (AWS, GCP, Azure).
- [ ] Vault ou équivalent pour les secrets dynamiques.
- [ ] Rotation régulière des tokens.
- [ ] Audit des variables modifiées (Audit Events).

## Quiz de rappel

1. Où définit-on une variable masquée ?
2. Quelle est la différence entre une variable masquée et protégée ?
3. Qu'est-ce que l'OIDC et pourquoi l'utiliser ?
4. Que signifie `dotenv` dans `artifacts:reports` ?
5. Une variable de groupe est-elle disponible dans les sous-projets ?

:::correction

1. Paramètres > CI/CD > Variables, cocher "Variable masquée". <!-- interface -->
2. Masquée = cachée dans les logs. Protégée = disponible uniquement sur branches/tags protégés.
3. OpenID Connect : authentification sans secret statique via JWT temporaire.
4. Injecte les variables d'environnement d'un fichier `.env` dans les jobs suivants.
5. Oui, les variables de groupe sont héritées par tous les projets et sous-groupes (cascade descendante).

:::
