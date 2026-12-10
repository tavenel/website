---
license: © 2026 Tom Avenel under 󰵫  BY-SA 4.0
title: Monitoring, métriques et alerting
type: cours
sidebar:
  order: 26
---

## Objectifs

- Identifier les métriques utiles pour le CI/CD et les runners.
- Comprendre l'intégration Prometheus/Grafana avec GitLab self-managed.
- Exploiter les DORA metrics et Value Stream Analytics.
- Mettre en place un monitoring de la plateforme CI/CD.

## Pourquoi monitorer la chaîne CI/CD ?

Un pipeline lent ou instable bloque toute l'équipe. Les métriques permettent de :

- Détecter les régressions (temps de build qui double).
- Identifier les goulots d'étranglement (runners saturés).
- Justifier les investissements (ajouter des runners, optimiser le cache).
- Mesurer l'amélioration continue (DORA metrics).

## Métriques pipeline et jobs

### Dans l'interface GitLab

![GitLab.com — Données d'analyse CI/CD](@assets/gitlab/analyse-cicd.png)

Le tableau de bord de la page **Analyse > Données d'analyse CI/CD** offre un monitoring de la CI/CD : <!-- interface -->

- **Pipeline success rate** : % de pipelines réussis sur la période.
- **Chart temps d'exécution** : distribution des durées par pipeline.
- **Pipeline lead time** : temps entre premier commit et déploiement.
- **Taux d'échec** par branche, par stage.
- **File d'attente runners** : temps d'attente avant exécution.

### Via l'API

```bash
curl --header "PRIVATE-TOKEN: $GITLAB_TOKEN" \
  "https://gitlab.com/api/v4/projects/$PROJECT_ID/pipelines?status=failed&per_page=50"
```

Récupérer les statistiques :

```bash
curl --header "PRIVATE-TOKEN: $TOKEN" \
  "https://gitlab.com/api/v4/projects/$PROJECT_ID/pipelines?statistics=true"
```

## Prometheus et GitLab self-managed

### Métriques exposées par GitLab

GitLab expose des métriques Prometheus sur `/metrics` (nécessite activation) :

| Métrique | Description |
| ---------- | ------------- |
| `gitlab_pipelines_created_total` | Pipelines créés |
| `gitlab_pipelines_duration_seconds` | Durée des pipelines |
| `gitlab_jobs_total` | Jobs exécutés |
| `gitlab_job_duration_seconds` | Durée des jobs |
| `gitlab_runner_machines` | Machines runner actives |
| `gitlab_ci_pipeline_size_builds` | Nombre de jobs par pipeline |
| `http_request_duration_seconds` | Performance de l'API |

### Métriques exposées par GitLab Runner

| Métrique | Description |
| ---------- | ------------- |
| `gitlab_runner_jobs_total` | Total jobs traités |
| `gitlab_runner_jobs_current` | Jobs en cours |
| `gitlab_runner_jobs_queue_duration_seconds_bucket` | Distribution du temps d'attente |
| `gitlab_runner_errors_total` | Erreurs par type |
| `gitlab_runner_version_info` | Version du runner |
| `gitlab_runner_concurrent_jobs` | Jobs simultanés par runner |

### Configuration Prometheus

```yaml
# prometheus.yml
scrape_configs:
  - job_name: 'gitlab-runner'
    static_configs:
      - targets: ['runner1:9252', 'runner2:9252']

  - job_name: 'gitlab-rails'
    static_configs:
      - targets: ['gitlab.example.com']
    metrics_path: '/-/metrics'
    scheme: https
    bearer_token: '<prometheus-token>'
```

### Alerting

Règles Prometheus typiques :

```yaml
groups:
  - name: gitlab-ci
    rules:
      - alert: HighPipelineFailureRate
        expr: rate(gitlab_pipelines_failed_total[1h]) / rate(gitlab_pipelines_created_total[1h]) > 0.3
        for: 10m
        labels:
          severity: warning
        annotations:
          summary: "Plus de 30% d'échecs sur {{ $labels.project }}"

      - alert: RunnerQueueHigh
        expr: gitlab_runner_jobs_queue_duration_seconds > 300
        for: 5m
        labels:
          severity: critical
        annotations:
          summary: "Queue runner > 5 minutes"

      - alert: RunnerDown
        expr: gitlab_runner_version_info == 0
        for: 2m
        labels:
          severity: critical
        annotations:
          summary: "Runner {{ $labels.runner }} hors ligne"
```

Notifier via Alertmanager → Slack, PagerDuty, email, Webhook.

## Dashboards Grafana

Dashboard Grafana type pour un suivi CI/CD :

```
┌─────────────────────────────────────────────────────────┐
│  Ligne 1 : Vue globale                                  │
│  [Pipeline Success Rate]  [Avg Duration]  [Queue Time]  │
├─────────────────────────────────────────────────────────┤
│  Ligne 2 : Runners                                      │
│  [Runners actifs]  [Jobs concurrents]  [CPU/RAM]        │
├─────────────────────────────────────────────────────────┤
│  Ligne 3 : Détail par projet                            │
│  [Top 10 projets par nombre de pipelines]               │
│  [Heatmap durée pipeline]                               │
├─────────────────────────────────────────────────────────┤
│  Ligne 4 : Tendances                                    │
│  [Pipeline duration over 30d]  [Failure rate trend]     │
└─────────────────────────────────────────────────────────┘
```

## DORA Metrics (DevOps Research and Assessment)

GitLab affiche les 4 métriques DORA (**Analyse > Tableaux de bord de données d'analyse > DORA metrics analytics**, Premium+):

| Métrique | Définition | Objectif Elite |
| ---------- | ------------ | ---------------- |
| **Deployment Frequency** | Fréquence de déploiements en production | On-demand (plusieurs par jour) |
| **Lead Time for Changes** | Temps entre commit et déploiement en production | < 1 heure |
| **Time to Restore Service** | Temps entre incident et résolution | < 1 heure |
| **Change Failure Rate** | % de déploiements causant un incident | 0-15 % |

Ces métriques sont calculées automatiquement si :

- Les déploiements passent par les environnements GitLab.
- Les incidents sont tracés via les issues GitLab.

![GitLab.com — DORA metrics](@assets/gitlab/dora.png)

## Value Stream Analytics (Premium+)

Pour visualise le flux de valeur, accéder au tableau de bord **Analyse > Tableaux de bord de données d'analyse > Value Streams Dashboard** :

```
[Issue créée] → [Issue assignée] → [Premier commit] → [MR créée] → [MR mergée] → [Déployé en prod]
     ↑_____________ ______________↑________________ ↑_____________ ↑______________ ↑
                   │                                            │
            Median time: 2.3 jours                       Median time: 45 minutes
```

Chaque segment identifie les goulets d'étranglement dans le processus de livraison.

![GitLab.com — Value Streams](@assets/gitlab/value-streams.png)

## Error Tracking

Intégration Sentry : les erreurs de production sont liées aux commits GitLab.

```yaml
include:
  - template: Jobs/SAST.gitlab-ci.yml
```

Les erreurs apparaissent dans **Surveillance > Suivi des erreurs** avec le commit et l'auteur fautifs.  <!-- interface -->

## Alertes sur incidents

**Surveillanc > Alertes** peut recevoir des alertes externes (Prometheus Alertmanager, webhook custom) et :

- Créer automatiquement une issue.
- Notifier les on-call.
- Lier l'alerte à l'environnement concerné.

```yaml
# .gitlab-ci.yml : déclarer un endpoint d'alerte
variables:
  GITLAB_ALERT_ENDPOINT: "https://gitlab.com/api/v4/projects/$CI_PROJECT_ID/alerting/notify/webhook.json"
```

## Métriques de build et test

Tracer en complément :

- **Flaky tests** : tests qui échouent aléatoirement → détecter avec historique JUnit.
- **Build time** : tendance de la durée de build par jour.
- **Cache hit rate** : % de restaurations de cache réussies.
- **Artifact size** : taille des artifacts (limite 1 Go par job par défaut).
- **Coverage trend** : évolution de la couverture de code.

## Supervision cloud (GitLab.com SaaS)

Sur SaaS, l'accès direct à Prometheus n'est pas disponible. Alternatives :

- **API GitLab** pour récupérer métriques pipelines/jobs.
- **Webhooks** pour propager événements vers un système externe.
- **GitLab UI** : **Analyses > Données d'analyse CI/CD** pour les métriques projet/groupe. <!-- interface -->
- Intégration Datadog : exporter les métriques vers Datadog via API.

## Checklist monitoring

- [ ] Métriques Prometheus activées pour instance self-managed et runners.
- [ ] Dashboard Grafana configuré avec les métriques essentielles.
- [ ] Règles d'alerte : taux d'échec pipeline > seuil, queue runner > X minutes.
- [ ] Notifications d'alerte configurées (Slack/PagerDuty).
- [ ] DORA metrics suivies mensuellement.
- [ ] Value Stream Analytics consulté par sprint.
- [ ] API monitoring pour les dashboards SaaS.
