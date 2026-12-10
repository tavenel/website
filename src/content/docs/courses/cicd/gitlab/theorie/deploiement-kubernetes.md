---
license: © 2026 Tom Avenel under 󰵫  BY-SA 4.0
title: Déploiement cloud et Kubernetes
type: cours
sidebar:
  order: 28
---

## Objectifs

- Comprendre un déploiement automatisé complet (build → push → deploy).
- Relier image, GitLab Container Registry, cluster et manifestes.
- Utiliser le Kubernetes executor pour les jobs CI/CD.
- Déployer avec Helm, Kustomize, GitOps (ArgoCD/Flux).

## Chaîne de déploiement type

```
┌─────────┐    ┌──────────────┐    ┌────────────┐    ┌───────────┐
│  Build  │───►│  Push        │───►│  Deploy     │───►│  Verify   │
│  image  │    │  Registry    │    │  Kubernetes │    │  health   │
└─────────┘    └──────────────┘    └────────────┘    └───────────┘
```

## GitLab Container Registry

Chaque projet GitLab a un registry intégré : `registry.gitlab.com/<namespace>/<project>`.

### Variables CI/CD prédéfinies utiles

| Variable | Valeur |
| ---------- | -------- |
| `$CI_REGISTRY` | `registry.gitlab.com` |
| `$CI_REGISTRY_IMAGE` | `registry.gitlab.com/namespace/project` |
| `$CI_REGISTRY_USER` | `gitlab-ci-token` (authentification automatique) |
| `$CI_REGISTRY_PASSWORD` | Token CI éphémère |
| `$CI_COMMIT_SHORT_SHA` | 8 premiers caractères du SHA |

### Build et push d'image

```yaml
build-image:
  stage: build
  image: docker:27
  services:
    - docker:27-dind
  variables:
    DOCKER_TLS_CERTDIR: ""    # désactiver TLS en DinD pour simplicité
  before_script:
    - docker login -u "$CI_REGISTRY_USER" -p "$CI_REGISTRY_PASSWORD" "$CI_REGISTRY"
  script:
    - docker build -t "$CI_REGISTRY_IMAGE:$CI_COMMIT_SHORT_SHA" .
    - docker push "$CI_REGISTRY_IMAGE:$CI_COMMIT_SHORT_SHA"
```

### Variante avec kaniko (sans privilèges Docker)

```yaml
build-kaniko:
  stage: build
  image:
    name: gcr.io/kaniko-project/executor:v1.23.2-debug
    entrypoint: [""]
  script:
    - /kaniko/executor
      --context "${CI_PROJECT_DIR}"
      --dockerfile "${CI_PROJECT_DIR}/Dockerfile"
      --destination "${CI_REGISTRY_IMAGE}:${CI_COMMIT_SHORT_SHA}"
      --cache=true
```

Kaniko ne nécessite pas de daemon Docker ni de privilèges → plus sécurisé.

### Tags d'image recommandés

Ne **jamais** utiliser uniquement `:latest`. Convention :

```
$CI_REGISTRY_IMAGE:$CI_COMMIT_SHORT_SHA   # sha (immuable)
$CI_REGISTRY_IMAGE:$CI_COMMIT_REF_SLUG    # nom de branche
$CI_REGISTRY_IMAGE:$CI_COMMIT_TAG         # tag Git
```

Exemple :

```yaml
script:
  - docker build -t "$CI_REGISTRY_IMAGE:$CI_COMMIT_SHORT_SHA" .
  - docker tag "$CI_REGISTRY_IMAGE:$CI_COMMIT_SHORT_SHA" "$CI_REGISTRY_IMAGE:latest"
  - docker push "$CI_REGISTRY_IMAGE" --all-tags
```

## Déploiement Kubernetes

### kubectl

```yaml
deploy-k8s:
  stage: deploy
  image: bitnami/kubectl:1.30
  script:
    - kubectl set image deployment/app app="$CI_REGISTRY_IMAGE:$CI_COMMIT_SHORT_SHA"
    - kubectl rollout status deployment/app --timeout=5m
  environment:
    name: production
  resource_group: production
```

Prérequis : `KUBECONFIG` fourni en variable CI/CD (fichier base64 ou URL d'accès).

### GitLab Kubernetes Agent (recommandé)

L'Agent établit une connexion pull-based depuis le cluster vers GitLab.

1. Installer l'agent dans le cluster : `Opérations > Kubernetes > Connect a cluster`.
2. Enregistrer l'agent : créer `config.yaml` dans le dépôt agent (`<group>/<project>`).

```yaml
# .gitlab/agents/my-cluster/config.yaml
ci_access:
  projects:
    - id: mygroup/backend
    - id: mygroup/frontend
  groups:
    - id: mygroup
```

1. Le job CI utilise `kubectl` via `context` automatique :

```yaml
deploy-through-agent:
  image: bitnami/kubectl:1.30
  script:
    - kubectl apply -f deployment.yaml
```

L'authentification est gérée automatiquement par le token d'agent.

### Helm

```yaml
deploy-helm:
  stage: deploy
  image: alpine/helm:3.15
  script:
    - |
      helm upgrade --install myapp ./chart \
        --namespace production \
        --set image.tag="$CI_COMMIT_SHORT_SHA" \
        --set image.repository="$CI_REGISTRY_IMAGE" \
        --wait --timeout 5m
  environment:
    name: production
```

### Kustomize

```yaml
deploy-kustomize:
  stage: deploy
  image: bitnami/kubectl:1.30
  script:
    - cd k8s/overlays/production
    - kustomize edit set image app="$CI_REGISTRY_IMAGE:$CI_COMMIT_SHORT_SHA"
    - kubectl apply -k . --prune
  environment:
    name: production
```

## GitOps (ArgoCD / Flux)

Le pipeline CI **ne fait pas** le déploiement directement. Il pousse un changement dans un dépôt Git, et l'opérateur GitOps (ArgoCD/Flux) synchronise.

```
MR code → CI build → push image → commit nouveau tag manifeste dans repo config → ArgoCD détecte → sync cluster
```

Avantages :

- Audit trail complet (chaque changement cluster = commit Git).
- Pas de credentials Kubernetes dans le pipeline CI.
- Rollback = `git revert` sur le dépôt de config.
- Séparation des responsabilités : devs ne touchent pas au cluster directement.

Exemple CI :

```yaml
update-manifest:
  stage: deploy
  image: alpine/git:2.45
  script:
    - git clone https://oauth2:$DEPLOY_TOKEN@gitlab.com/org/infra-config.git
    - cd infra-config
    - yq -i ".app.image = \"$CI_REGISTRY_IMAGE:$CI_COMMIT_SHORT_SHA\"" values.yaml
    - git commit -am "Update app to $CI_COMMIT_SHORT_SHA"
    - git push
```

## Kubernetes executor pour les jobs CI

Le runner crée un pod par job CI. Configuration `config.toml` :

```toml
[[runners]]
  executor = "kubernetes"
  [runners.kubernetes]
    namespace = "gitlab-runners"
    cpu_request = "500m"
    cpu_limit = "1"
    memory_request = "512Mi"
    memory_limit = "1Gi"
    service_cpu_request = "100m"
    service_memory_request = "256Mi"
    helper_cpu_request = "50m"
    helper_memory_request = "64Mi"
    pull_policy = "if-not-present"
```

### Pod personnalisé

```yaml
run-tests:
  image: golang:1.22
  variables:
    KUBERNETES_POD_ANNOTATIONS: '{"sidecar.istio.io/inject":"false"}'
    KUBERNETES_SERVICE_ACCOUNT: gitlab-ci
  script:
    - go test ./...
  tags:
    - kubernetes
```

### Overriding du pod complet

```yaml
build:
  variables:
    KUBERNETES_POD_SPEC: |
      containers:
        - name: build
          image: golang:1.22
          command: ["/bin/sh", "-c"]
          args:
            - go build -o app .
          resources:
            limits:
              memory: "2Gi"
              cpu: "1"
          securityContext:
            allowPrivilegeEscalation: false
            runAsNonRoot: true
            runAsUser: 1000
```

### Limitations et considérations

- **Cache** : le cache local ne persiste pas entre pods. Configurer un cache distribué (S3/GCS/MinIO).
- **Volumes** : nécessaires pour Docker-in-Docker (hostPath, emptyDir, PVC).
- **Network policies** : autoriser la communication pod↔GitLab.
- **Resource quotas** : éviter l'épuisement du cluster.
- **RBAC** : service account dédié avec permissions minimales.
- **Scheduling** : utiliser node selectors/affinity pour runner sur nœuds dédiés.

## Déploiement cloud sans Kubernetes

### AWS ECS

```yaml
deploy-ecs:
  image: amazon/aws-cli:2.15
  script:
    - aws ecs update-service --cluster prod --service app --force-new-deployment
  environment: production
```

### GCP Cloud Run

```yaml
deploy-cloudrun:
  image: google/cloud-sdk:alpine
  script:
    - gcloud run deploy app --image "$CI_REGISTRY_IMAGE:$CI_COMMIT_SHORT_SHA" --region europe-west1
  environment: production
```

### Azure Container Apps

```yaml
deploy-aca:
  image: mcr.microsoft.com/azure-cli:2.59
  script:
    - az containerapp update --name app --resource-group prod --image "$CI_REGISTRY_IMAGE:$CI_COMMIT_SHORT_SHA"
  environment: production
```

## Smoke tests post-déploiement

```yaml
smoke-test:
  image: curlimages/curl:8.8.0
  script:
    - curl --fail -s -o /dev/null -w "%{http_code}" "$CI_ENVIRONMENT_URL/health" | grep 200
    - curl --fail -s "$CI_ENVIRONMENT_URL/api/version"
  environment:
    name: production
  needs: [deploy-production]
```

Si le smoke test échoue, déclencher un rollback automatique :

```yaml
rollback:
  when: on_failure
  needs: [smoke-test]
  script:
    - kubectl rollout undo deployment/app
  environment: production
```

## Migration et database

```yaml
db-migrate:
  stage: deploy
  image: python:3.12
  script:
    - alembic upgrade head   # ou sequelize, flyway, liquibase…
  environment: production
  resource_group: production
```

Exécuter les migrations **avant** le déploiement (si non-destructive) ou après (si breaking).

## Checklist déploiement cloud/K8s

- [ ] Images taguées par SHA (immuable), jamais `:latest` en production.
- [ ] Kaniko ou buildah privilégiés à DinD (meilleure sécurité).
- [ ] Agent Kubernetes plutôt que certificats directs (pull-based, plus sûr).
- [ ] Resource groups pour éviter 2 déploiements concurrents.
- [ ] Smoke tests automatiques post-déploiement.
- [ ] Rollback testé et documenté.
- [ ] Variables de secrets protégées et masquées.
- [ ] Service account Kubernetes avec RBAC minimal.
- [ ] Network policies limitant l'accès des pods CI au strict nécessaire.
- [ ] Resource quotas définis pour les runners Kubernetes.
