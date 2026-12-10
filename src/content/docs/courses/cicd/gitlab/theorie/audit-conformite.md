---
license: © 2026 Tom Avenel under 󰵫  BY-SA 4.0
title: Audit et conformité
type: cours
sidebar:
  order: 23
---

## Objectifs

- Activer et exploiter les Audit Events.
- Mettre en place des Compliance Frameworks (Ultimate).
- Configurer des Scan Result Policies.
- Gérer les Merge Request Approval Policies.
- Streamer les événements d'audit vers un SIEM.

## Audit Events

**Sécurisation > Événements d'audit** (projet, groupe, instance) trace toutes les actions sensibles : <!-- interface -->

- Modification des variables CI/CD.
- Changements de permissions.
- Merge sans approbation.
- Déclenchement manuel de déploiement.
- Suppression d'environnement.
- Push sur branche protégée.

### Filtrer les événements

API :

```bash
curl --header "PRIVATE-TOKEN: $TOKEN" \
  "https://gitlab.com/api/v4/groups/$GROUP_ID/audit_events?created_after=2026-01-01"
```

## Streaming Audit Events (Ultimate)

Envoyer les événements en temps réel vers un SIEM externe.

### Destination HTTP

```yaml
# Settings > Audit Events > Streaming
Destination: https://my-siem.example.com/gitlab-audit
```

Format du payload :

```json
{
  "id": 12345,
  "author_id": 42,
  "entity_id": 56,
  "entity_type": "Project",
  "details": {
    "change": "visibility",
    "from": "private",
    "to": "public"
  },
  "created_at": "2026-06-01T10:00:00Z"
}
```

### Intégrations supportées

- **Splunk** : nativement supporté.
- **Elastic** : via HTTP endpoint.
- **AWS S3** : export des logs.
- **GCP Cloud Logging** : intégration directe (Ultimate).
- **Custom webhook** : n'importe quel endpoint HTTP.

## Compliance Frameworks (Ultimate)

Attribuer un cadre de conformité à un projet/groupe :

1. **Admin > Centre de conformité** (instance) ou **Groupe > Sécurisation > Centre de conformité** <!-- interface -->

2. Créer un framework (ex: "SOX", "GDPR", "PCI-DSS")
3. L'associer à un fichier CI/CD de compliance
4. Appliquer aux projets

```yaml
# compliance-pipeline.yml (exécuté AVANT ou APRÈS le pipeline projet)
include:
  - template: Security/SAST.gitlab-ci.yml
  - template: Security/Secret-Detection.gitlab-ci.yml
  - template: Security/Dependency-Scanning.gitlab-ci.yml

audit-check:
  stage: .pre
  script:
    - echo "Vérification conformité SOX"
    - check-sox-compliance.sh
```

Le pipeline de compliance est **forcé** — il ne peut pas être désactivé par le projet.

## Scan Result Policies (Ultimate)

Allez dans l'onglet **Groupe > Sécurité > Politiques** : <!-- interface -->

### Scan Execution Policy

Imposer des scans obligatoires :

```yaml
type: scan_execution_policy
name: SAST obligatoire
enabled: true
rules:
  - type: pipeline
    branches: [main, "release/*"]
actions:
  - scan: sast
  - scan: secret_detection
```

### Merge Request Approval Policy

Bloquer le merge si vulnérabilités critiques :

```yaml
type: approval_policy
name: Bloquer vulnérabilités critiques
enabled: true
rules:
  - type: any_merge_request
actions:
  - type: require_approval
    approvals_required: 2
    role_approvers: [maintainer, owner]
    vulnerability_attributes:
      severity_levels: [critical, high]
```

Possibilité d'exception manuelle (documentée) si l'approbateur accepte le risque.

## External Status Checks (Ultimate)

Appeler un service externe pour valider une MR avant merge :

```yaml
# Settings > Merge Requests > Status Checks
URL: https://compliance-api.example.com/check
```

Le service externe reçoit les détails de la MR et répond `approved` ou `rejected`.

## Pipeline de conformité type

```yaml
# compliance-pipeline.yml
stages:
  - .pre       # avant les jobs du projet
  - test
  - .post      # après les jobs du projet

sast:
  stage: test
  extends: .sast-base

secret-detection:
  stage: .pre
  extends: .secret-detection-base

dependency-scan:
  stage: test
  extends: .dependency-scan-base

audit-log:
  stage: .post
  script:
    - curl -X POST $AUDIT_ENDPOINT -d "pipeline=$CI_PIPELINE_ID&status=completed"
```

## Checklist conformité

- [ ] Audit Events activés (projet, groupe, instance).
- [ ] Streaming vers SIEM configuré (Ultimate).
- [ ] Compliance Framework pour les projets sensibles.
- [ ] Scan Result Policies : SAST + Secret Detection obligatoires.
- [ ] MR Approval Policies pour vulnérabilités critiques.
- [ ] External Status Checks pour validation externe.
- [ ] Rétention des logs d'audit (adapter au cadre légal : 1 an, 5 ans…).

## Quiz de rappel

1. Que tracent les Audit Events ?
2. À quoi sert un Compliance Framework ?
3. Quelle est la différence entre une Scan Execution Policy et une MR Approval Policy ?

:::correction

1. Toutes les actions sensibles : modifications de variables, permissions, merges, déploiements, etc.
2. Imposer un pipeline de conformité et des contrôles à un projet/groupe (ex: SOX, GDPR).
3. Scan Execution = impose d'exécuter des scans. MR Approval = bloque le merge si vulnérabilités.

:::
