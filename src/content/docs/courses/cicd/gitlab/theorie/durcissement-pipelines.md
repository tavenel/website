---
license: © 2026 Tom Avenel under 󰵫  BY-SA 4.0
title: Durcissement des pipelines CI/CD
type: cours
sidebar:
  order: 21
---

## Objectifs

- Identifier les 7 principales attaques sur les pipelines CI/CD.
- Appliquer les contre-mesures pour chaque attaque.
- Protéger les secrets et l'intégrité du pipeline.

## Pourquoi durcir les pipelines ?

Un pipeline CI/CD a accès aux secrets, au code source, aux environnements de déploiement. Un pipeline compromis = toute la chaîne compromise.

## Les 7 attaques principales

### 1. Injection dans les scripts

```yaml
# ❌ Vulnérable
script:
  - curl "https://api.example.com/data?branch=$CI_COMMIT_REF_NAME"
```

Si un attaquant crée une branche `x; cat /etc/passwd;`, la commande devient :

```bash
curl "https://api.example.com/data?branch=x; cat /etc/passwd;"
```

**Contre-mesure** : toujours quoter les variables :

```yaml
script:
  - curl "https://api.example.com/data?branch=${CI_COMMIT_REF_NAME}"
```

### 2. Exfiltration des secrets via les logs

```yaml
# ❌ Expose le token dans les logs
script: echo "Using token: $API_TOKEN"

# ❌ Expose TOUTES les variables
variables:
  CI_DEBUG_TRACE: "true"
```

**Contre-mesure** :

- Variables **masquées** (masked).
- Jamais `echo $SECRET`.
- `CI_DEBUG_TRACE` uniquement temporairement sur branches non sensibles.

### 3. Modification du `.gitlab-ci.yml` depuis une branche non protégée

Un attaquant ouvre une MR qui modifie le pipeline pour exfiltrer des secrets.

**Contre-mesure** :

- Branches protégées (`main`).
- `rules:` pour restreindre les jobs sensibles aux branches protégées.
- Merge approvals obligatoires (Premium+).

### 4. Code review malveillant

Une MR introduit du code qui, lors du build, vole des secrets.

**Contre-mesure** :

- Code review systématique.
- Code owners pour les fichiers sensibles.
- SAST / secret detection dans le pipeline MR.

### 5. Supply chain : dépendances compromises

Une librairie tierce modifiée contient du code malveillant.

**Contre-mesure** :

- Dependency scanning.
- Lockfiles (`package-lock.json`, `go.sum`, `Gemfile.lock`).
- Audit des dépendances (`npm audit`, `pip audit`).
- SBOM (Software Bill of Materials).

### 6. Runner compromis

Un runner Docker mal configuré peut permettre l'évasion de conteneur.

**Contre-mesure** :

- Runners isolés par projet.
- Pas de `privileged: true` sauf nécessité absolue.
- `DOCKER_TLS_CERTDIR` activé pour DinD.
- Mettre à jour GitLab Runner régulièrement.
- Runners protégés pour les jobs sensibles.

### 7. Modification d'artifacts entre jobs

Un job non protégé modifie un artifact utilisé par un job de déploiement.

**Contre-mesure** :

- `dependencies:` pour limiter les artifacts reçus.
- `artifacts:when: on_success`.
- Signatures et checksums.

## Durcissement pratique du `.gitlab-ci.yml`

```yaml
workflow:
  rules:
    - if: $CI_PIPELINE_SOURCE == "merge_request_event"
    - if: $CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH
    - when: never

# Pas de CI_DEBUG_TRACE par défaut
# Tous les secrets sont masqués et protégés
# Les jobs de déploiement sont limités à main

deploy-production:
  script: ./deploy.sh
  environment: production
  resource_group: production
  rules:
    - if: $CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH
      when: manual
  needs: [tests]
  dependencies: [tests]    # ne télécharge QUE les artifacts de tests
```

## Checklist durcissement

- [ ] Variables sensibles masquées + protégées.
- [ ] Branches `main` et `release/*` protégées.
- [ ] Approbations obligatoires sur les MR (Premium+).
- [ ] SAST + Secret Detection dans le pipeline MR.
- [ ] Dependency scanning.
- [ ] Docker socket non exposé sauf DinD contrôlé.
- [ ] Runners protégés pour production.
- [ ] `CI_DEBUG_TRACE` désactivé en production.
- [ ] Pipeline de déploiement non modifiable par branches non protégées.
- [ ] Artifacts signés (Premium+).

## Quiz de rappel

1. Citez 3 des 7 attaques sur les pipelines CI/CD.
2. Comment sécuriser un job de déploiement production ?
3. Pourquoi ne pas utiliser `CI_DEBUG_TRACE` en production ?

:::correction

1. Injection, exfiltration secrets, modification malveillante du YAML, code review malveillant, supply chain, runner compromis, modification d'artifacts.
2. Branche protégée, approbation manuelle, variables protégées, resource group.
3. Il expose TOUTES les variables d'environnement dans les logs, y compris les secrets.

:::
