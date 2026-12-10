---
license: © 2026 Tom Avenel under 󰵫  BY-SA 4.0
title: Supply Chain Security
type: cours
sidebar:
  order: 22
---

## Objectifs

- Comprendre les risques de la chaîne d'approvisionnement logicielle.
- Générer et exploiter un SBOM (Software Bill of Materials).
- Signer les artifacts et vérifier leur provenance.
- Utiliser les attestations SLSA.

## Qu'est-ce que la Supply Chain Security ?

La chaîne logicielle va du code source au déploiement. Chaque maillon peut être compromis :

```
Code source → Dépendances → Build → Artifact → Registre → Déploiement
     ↑            ↑          ↑        ↑          ↑           ↑
   Malveillance  CVE       Poison  Tamper   Image      Config
   (MR, commit) (log4j)   (xz)    (modif)   compromise  drift
```

## SBOM — Software Bill of Materials

Un SBOM est la **liste de tous les composants** d'un logiciel (dépendances directes et transitives, licences, versions).

### Génération dans GitLab CI

```yaml
include:
  - template: Jobs/Dependency-Scanning.gitlab-ci.yml

gemnasium-python-dependency_scanning:
  variables:
    DS_PYTHON_VERSION: "3"
  artifacts:
    reports:
      dependency_scanning: gl-dependency-scanning-report.json
      cyclonedx: gl-sbom-cyclonedx.cdx.json
```

Le rapport CycloneDX est un SBOM standardisé (format JSON).

### Exploitation

- **Vérifier les vulnérabilités** : croiser le SBOM avec les bases CVE.
- **Vérifier les licences** : conformité open source.
- **Traçabilité** : que contient vraiment l'image déployée ?

## Signature des artifacts et images

### Cosign (Sigstore)

```yaml
sign-image:
  stage: deploy
  image: bitnami/cosign:2.4
  script:
    - cosign sign --key env://COSIGN_PRIVATE_KEY "$CI_REGISTRY_IMAGE:$CI_COMMIT_SHORT_SHA"
  variables:
    COSIGN_PRIVATE_KEY: $COSIGN_KEY    # variable masquée et protégée
```

### Vérification avant déploiement

```yaml
verify-before-deploy:
  stage: deploy
  image: bitnami/cosign:2.4
  script:
    - |
      cosign verify \
        --key env://COSIGN_PUBLIC_KEY \
        "$CI_REGISTRY_IMAGE:$CI_COMMIT_SHORT_SHA" || {
          echo "❌ Signature invalide ! Déploiement bloqué."
          exit 1
        }
    - kubectl set image deployment/app app="$CI_REGISTRY_IMAGE:$CI_COMMIT_SHORT_SHA"
```

## SLSA (Supply-chain Levels for Software Artifacts)

Framework de maturité de la chaîne logicielle :

| Niveau | Description | Exigences |
| -------- | ------------- | ----------- |
| **SLSA 1** | Build documenté | Script ou CI documenté |
| **SLSA 2** | Build versionné + service de build | CI avec provenance |
| **SLSA 3** | Build isolé + hermétique | Build reproductible, pas d'accès réseau |
| **SLSA 4** | Build vérifié + revu | Two-person review, isolation complète |

### Attestation de provenance (SLSA 3+)

GitLab peut générer des attestations de provenance :

```yaml
build-with-provenance:
  image: docker:27
  services: [docker:27-dind]
  id_tokens:
    SIGSTORE_ID_TOKEN:
      aud: sigstore
  script:
    - docker build -t "$CI_REGISTRY_IMAGE:$CI_COMMIT_SHORT_SHA" .
    - docker push "$CI_REGISTRY_IMAGE:$CI_COMMIT_SHORT_SHA"
    - |
      cosign attest \
        --type slsaprovenance \
        --predicate predicate.json \
        "$CI_REGISTRY_IMAGE:$CI_COMMIT_SHORT_SHA"
```

L'attestation prouve : qui a buildé, quand, à partir de quel commit, avec quel pipeline.

## Signed Commits

```bash
git config --global user.signingkey <KEY_ID>
git commit -S -m "Secure commit"
git push
```

GitLab affiche le badge **Verified** pour les commits signés. Recommandé pour tous les commits sur `main`.

## Dépendances épinglées

```yaml
# ✅ Épingler les images par SHA
image: alpine@sha256:a8560b36e8b82d4a1e4b8d88f09b...

# ✅ Lockfiles versionnés
# package-lock.json (npm), go.sum (Go), Gemfile.lock (Ruby)

# ✅ Hashes dans requirements.txt
# requirements.txt
Django==4.2.11 --hash=sha256:...
```

## Checklist Supply Chain

- [ ] SBOM généré à chaque build (CycloneDX).
- [ ] Images signées avec Cosign/Sigstore.
- [ ] Signature vérifiée avant déploiement.
- [ ] Attestations de provenance (SLSA 3+).
- [ ] Commits signés (généraliser dans l'équipe).
- [ ] Dépendances épinglées (lockfiles, hashes).
- [ ] Scan des dépendances (Dependency Scanning).
- [ ] Scan des conteneurs (Container Scanning).
- [ ] Règles d'approbation MR pour les changements de dépendances.

## Quiz de rappel

1. Qu'est-ce qu'un SBOM ?
2. Quel outil signe les images OCI dans GitLab CI ?
3. Que garantit une attestation SLSA de provenance ?
4. Pourquoi épingler les images Docker par SHA plutôt que par tag ?

:::correction

1. Software Bill of Materials : liste exhaustive des composants logiciels, dépendances et licences.
2. Cosign (projet Sigstore).
3. Qui a buildé l'artifact, quand, à partir de quel code source, avec quel pipeline. Traçabilité complète.
4. Un tag (`:latest`, `:v1.0`) est mutable (peut pointer vers une autre image). Un SHA est immuable.

:::
