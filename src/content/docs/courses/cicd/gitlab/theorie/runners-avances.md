---
license: © 2026 Tom Avenel under 󰵫  BY-SA 4.0
title: Runners avancés
type: cours
sidebar:
  order: 15
---

## Objectifs

- Distinguer instance, group et project runners.
- Choisir un executor adapté au contexte (Shell, Docker, Kubernetes, Custom).
- Comprendre isolation, performance, sécurité et coût.
- Configurer et enregistrer un runner, gérer les tags.

## Architecture runner

```
┌──────────────┐     polling (HTTPS)      ┌─────────────────┐
│  GitLab      │◄─────────────────────────│  GitLab Runner  │
│  (serveur)   │      récupère les jobs   │  (agent)        │
│              │─────────────────────────►│                 │
│              │      renvoie logs,       │                 │
│              │      artifacts, statuts  │                 │
└──────────────┘                          └────────┬────────┘
                                                   │
                                          ┌────────▼────────┐
                                          │   Executor       │
                                          │ (Shell/Docker/   │
                                          │  K8s/Custom)     │
                                          └─────────────────┘
```

Le runner **poll** l'instance GitLab, ne nécessite pas de port entrant. Communication toujours initiée par le runner → compatible avec réseaux privés / VPN.

## Types de runners

| Type | Portée | Usage typique |
| ------ | -------- | --------------- |
| **Instance runner** | Tous les projets de l'instance | Runners mutualisés pour l'organisation entière (admin instance requis) |
| **Group runner** | Tous les projets d'un groupe (et descendants) | Équipe ou département |
| **Project runner** | Un seul projet | Runner dédié (matériel spécifique, GPU, sécurité) |
| **GitLab-hosted runner** | Comptes GitLab.com selon abonnement | SaaS : Linux x86, Windows, macOS, GPU (Beta) |

### GitLab-hosted runners (SaaS)

| Type | Disponible | Specs |
| ------ | ----------- | ------- |
| **Linux** (small/medium/large/xlarge) | Free+ | 1-4 vCPU, 3.75-16 Go RAM |
| **Linux GPU** | Premium+ | Avec GPU Nvidia |
| **Windows** | Premium+ | Windows Server |
| **macOS** | Premium+ | macOS sur Apple Silicon (Beta) |
| **ARM** | Toutes offres | Graviton2/3 |

Quotas : Free = 400 min/mois, Premium = 10 000 min/mois. <!-- interface -->

## Executors : quel moteur d'exécution choisir ?

### Shell executor

Exécute les commandes directement sur la machine hôte.

```bash
# /etc/gitlab-runner/config.toml
[[runners]]
  executor = "shell"
```

- ✅ Simple, pas de surcoût Docker.
- ✅ Accès direct aux fichiers locaux, outils installés.
- ❌ Pas d'isolation entre jobs (risque de pollution).
- ❌ Sécurité : un job peut altérer la machine hôte.
- ❌ Pas reproductible (état machine variable).

### Docker executor

Chaque job tourne dans un conteneur dédié.

```toml
[[runners]]
  executor = "docker"
  [runners.docker]
    image = "alpine:3.20"
```

- ✅ Isolation par conteneur.
- ✅ Reproductible : image identique partout.
- ✅ Nettoyage automatique (conteneur détruit après job).
- ✅ Services (PostgreSQL, Redis…) instanciables.
- ❌ Nécessite Docker Engine sur le runner.
- ❌ Overhead du daemon Docker.
- ❌ Docker-in-Docker (DinD) complexe pour build d'images.

### Docker Autoscaler

Wrapper autour du Docker executor : crée un autoscaler avec le **fleeting** plugin pour créer dynamiquement des conteneurs Docker utilisés comme runners en fonction de la charge de la CI/CD.

_Docker Autoscaler remplace Docker Machine executor (déprécié)_.

### Kubernetes executor

Chaque job tourne dans un pod Kubernetes dédié.

```toml
[[runners]]
  executor = "kubernetes"
  [runners.kubernetes]
    namespace = "gitlab-runners"
```

- ✅ Élasticité du cluster (autoscaling natif).
- ✅ Isolation par pod.
- ✅ Respect des quotas/resources Kubernetes.
- ✅ Idéal pour environnements cloud-native.
- ❌ Complexité (services via `services`, RBAC, network policies).
- ❌ Cache nécessite un stockage objet (S3, GCS, MinIO).
- ❌ Latence de démarrage du pod plus élevée que Docker.

### Parallels et Virtualbox executors

Utilisent des machines virtuelles dans VirtualBox ou Parallels pour exécuter les jobs.

- Le seul requirement est un serveur SSH sur la VM et un shell Bash ou PowerShell.
- Une nouvelle VM est clonée pour chaque build
- ❌ Pas de support du cache local.

### Instance executor (GitLab 17+)

Exécuteur conçu pour l’autoscaling de machines virtuelles.

- Contrairement aux exécuteurs Docker ou Kubernetes, chaque job peut s’exécuter directement sur une instance complète (VM ou machine dédiée)
- Contrôle total sur le système d’exploitation et les ressources matérielles
- Généralement utilisé lorsque les jobs nécessitent un accès privilégié au système ou une forte isolation.
- Les instances sont créées à la demande en fonction de la charge CI/CD.
- L'autoscaling s’appuie sur Fleeting et un plugin cloud (AWS, Google Cloud, Azure, etc.).
- Les VM utilisées doivent contenir au minimum Git, le binaire GitLab Runner et les dépendances nécessaires aux jobs.

### Custom executor

Implémentation libre. Le runner délègue les phases (prepare, run, cleanup) à vos scripts.

Cas d'usage : runner LXC, Firecracker micro-VM, runner sur mainframe.

## Enregistrer un runner

### Token d'enregistrement (instance/group/project)

 <!-- interface -->

```sh
gitlab-runner register
  --url https://gitlab.example.com
  --token <registration-token>
  --executor docker
  --docker-image alpine:3.20
  --description "Runner Docker Equipe Backend"
  --tag-list "backend,docker,linux"
```

### Nouveau workflow : création runner + token d'authentification (GitLab 15.10+)

 <!-- interface -->

1. Dans **Paramètres > CI/CD > Runners**, cliquer sur **Créer un runner de projet**.
2. Cocher "**Exécuter les jobs sans étiquettes**" si besoin.
3. Copier le token d'authentification.
4. Lancer : `gitlab-runner run --token <runner-auth-token>`.

Les runners créés via ce workflow n'utilisent plus le registration token global (déprécié dans GitLab 18).

## Tags

Les runners déclarent des tags, les jobs les utilisent pour le ciblage :

```yaml
# Runner : tags = ["docker", "linux", "x86_64"]
build:
  tags: ["docker", "linux"]  # tourne sur ce runner
```

```yaml
# Runner A : tags = ["linux", "x86_64"]
# Runner B : tags = ["linux", "arm64"]
test:
  tags: ["linux"]  # tourne sur runner A OU B (pas les deux en parallèle)
```

Bonnes pratiques :

- Tags descriptifs : `linux`, `docker`, `gpu`, `security-scanner`.
- Éviter le tag unique `ci` (ne discrimine rien).
- Toujours définir au moins un tag s'il y a plusieurs runners différents.

## Sécurité

### Runners protégés

Un runner marqué **Protected** n'exécute que des jobs de branches/tags protégés.

```yaml
# Ce job ne tournera QUE sur un runner protégé
deploy-prod:
  tags: ["prod-runner"]
  script: ./deploy.sh
  environment: production
```

Le runner `prod-runner` doit être coché `protected` dans les settings.

### Runners et secrets

- Les runners exécutent du code arbitraire (`.gitlab-ci.yml`). Ne jamais placer de secret sur le runner lui-même.
- Utiliser les variables CI/CD (masquées, protégées).
- Sur self-managed : restreindre l'accès aux runners protégés aux administrateurs.
- Isoler les runners sensibles (réseau dédié, pas d'accès à l'infra interne).

### GitLab Runner hardening (self-managed)

```toml
[[runners]]
  # Désactiver l'overlay de workspace entre jobs
  environment = ["GIT_STRATEGY=clone"]

  # Limiter la concurrence
  limit = 4

  # Configurer des volumes read-only si nécessaire
  [runners.docker]
    volumes = ["/cache"]
    # Pas de montage de /var/run/docker.sock sauf si strictement nécessaire
```

## Performance et scaling

### Concurrence

```toml
concurrent = 10  # maximum 10 jobs simultanés par machine runner
```

### Cache distribué

Pour les runners en cluster, le cache local `~/.cache` ne fonctionne pas. Il est alors nécessaire de configurer un cache objet (s3) partagé :

```toml
[runners.cache]
  Type = "s3"
  [runners.cache.s3]
    ServerAddress = "s3.amazonaws.com"
    BucketName = "gitlab-runner-cache"
```

### Fleet scaling

Le **fleeting** permet au runner de provisionner dynamiquement des instances cloud pour exécuter des jobs :

- Plugin AWS : instances EC2 à la demande ou spot.
- Plugin GCP : instances Compute Engine.
- Plugin Azure : VM Scale Sets.

```toml
[[runners]]
  executor = "docker-autoscaler"
  [runners.docker]
    image = "alpine:3.20"
  [runners.autoscaler]
    plugin = "fleeting-plugin-aws"
    # Configuration du plugin : AMI, type d'instance, zone…
```

Avantage : instances éphémères (job = 1 instance), pas d'état persistant, scaling horizontal automatique.

_Fleet scaling remplace Docker Machine_.

## Monitoring runner

Métriques exposées par le runner (endpoint `/metrics`, Prometheus) :

 <!-- interface -->

- `gitlab_runner_jobs_total` : nombre de jobs exécutés.
- `gitlab_runner_jobs_current` : jobs en cours.
- `gitlab_runner_jobs_queue_duration_seconds` : temps d'attente en file.
- `gitlab_runner_errors_total` : erreurs.
- `gitlab_runner_version_info` : version.

```toml
listen_address = ":9252"
```

## Diagnostics et troubleshooting

| Symptôme | Causes probables | Actions |
| ---------- | ----------------- | --------- |
| Job "stuck" / pending | Pas de runner avec les tags, runner offline | Vérifier `gitlab-runner status`, vérifier les tags |
| "Job failed (system failure)" | OOM killer, crash runner, timeout Docker | Vérifier `dmesg`/journalctl, augmenter mémoire runner |
| Image pull error | Registre inaccessible, auth invalide | `docker pull` manuel, vérifier `DOCKER_AUTH_CONFIG` |
| Workspace corrompu | `GIT_STRATEGY=fetch` avec cache incohérent | Passer à `GIT_STRATEGY=clone` temporairement |
| Cache manquant | Configuration cache distribué absente | Vérifier `runners.cache` dans `config.toml` |

## Checklist runner entreprise

- [ ] Runners protégés pour les environnements sensibles.
- [ ] Tags cohérents et documentés.
- [ ] Cache distribué configuré (S3/GCS/MinIO).
- [ ] Métriques Prometheus activées pour monitoring.
- [ ] Autoscaling configuré (si cloud).
- [ ] Mises à jour régulières (GitLab Runner suit les releases mineures mensuelles).
- [ ] Pas de `docker.sock` exposé sauf pour les jobs de build d'images avec DinD contrôlé.
- [ ] Documentation des runners disponibles pour les développeurs.
