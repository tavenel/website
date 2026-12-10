---
license: © 2026 Tom Avenel under 󰵫  BY-SA 4.0
title: IaC et AutoDevOps
type: cours
sidebar:
  order: 29
---

## Objectifs

- Situer Terraform/OpenTofu dans GitLab CI/CD.
- Comprendre et configurer Auto DevOps.

## Infrastructure as Code (IaC)

GitLab peut exécuter le cycle complet Terraform/OpenTofu : `fmt`, `validate`, `plan`, `apply`.

### Terraform dans GitLab CI

```yaml
include:
  - template: Terraform/Base.gitlab-ci.yml

stages:
  - validate
  - test
  - build
  - deploy

# Surcharger les jobs du template
terraform-validate:
  extends: .terraform:validate
  stage: validate

terraform-plan:
  extends: .terraform:plan
  stage: test
  needs: [terraform-validate]
  environment: staging

terraform-apply:
  extends: .terraform:apply
  stage: deploy
  needs: [terraform-plan]
  environment: production
  resource_group: production
  when: manual
```

### OpenTofu (fork de Terraform)

```yaml
tofu-plan:
  image: opentofu/opentofu:1.9
  script:
    - tofu init
    - tofu validate
    - tofu plan -out=tfplan
  artifacts:
    paths: [tfplan]

tofu-apply:
  image: opentofu/opentofu:1.9
  script:
    - tofu apply tfplan
  needs: [tofu-plan]
  when: manual
  resource_group: production
```

### GitLab Managed Terraform State

```yaml
terraform-plan:
  variables:
    TF_STATE_NAME: production
    TF_ADDRESS: ${CI_API_V4_URL}/projects/${CI_PROJECT_ID}/terraform/state/${TF_STATE_NAME}
```

Le state est stocké dans GitLab (backend HTTP). Alternative : S3, GCS, Azure Blob avec clés de chiffrement.

### Bonnes pratiques IaC

- **Plan systématique** avant apply (non détournable).
- **Approbation manuelle** pour `terraform apply` (ou `when: manual`).
- **Variables protégées** pour les credentials cloud.
- **Resource group** pour éviter deux `apply` concurrents.
- **Plan stocké en artifact** pour audit et rollback.
- **`terraform fmt -check`** en pré-commit ou première étape CI.

## Auto DevOps

Auto DevOps est une chaîne CI/CD standardisée qui détecte automatiquement le type de projet.

```yaml
include:
  - template: Auto-DevOps.gitlab-ci.yml
```

Stages automatiques : `build` → `test` → `code_quality` → `SAST` → `dependency_scanning` → `container_scanning` → `review` → `dast` → `deploy` → `production`.

Configuration via variables :

```yaml
variables:
  AUTO_DEVOPS_PLATFORM_TARGET: ECS        # ou KUBERNETES, CLOUD_RUN…
  TEST_DISABLED: "true"                   # désactiver les tests auto
  CODE_QUALITY_DISABLED: "true"
  AUTO_DEVOPS_DOMAIN: "myapp.example.com"
```

Avantages : démarrage rapide, tout inclus. Limites : peu flexible, à adapter aux contraintes entreprise.
