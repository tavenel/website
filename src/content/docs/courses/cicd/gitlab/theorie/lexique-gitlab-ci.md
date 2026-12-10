---
license: © 2026 Tom Avenel under 󰵫  BY-SA 4.0
title: Lexique GitLab CI/CD — Termes essentiels
type: cours
sidebar:
  order: 2
---

Ce document sert d'antisèche pendant et après la formation. Chaque terme est défini en une phrase, avec un exemple YAML quand c'est pertinent.

---

## Architecture CI/CD

| Terme | Définition |
| --- | --- |
| **Pipeline** | Ensemble de jobs exécutés en séquence ou en parallèle, défini dans `.gitlab-ci.yml`. Déclenché par un push, une merge-request, un tag ou manuellement. |
| **Job** | Plus petite unité d'exécution. Un job = un ensemble de commandes (`script`). |
| **Stage** | Groupe logique de jobs (ex: `build`, `test`, `deploy`). Les stages s'exécutent dans l'ordre défini. Tous les jobs d'un même stage s'exécutent en parallèle. |
| **Runner** | Agent qui exécute les jobs. Peut être partagé (gitlab.com), de groupe, ou spécifique à un projet. Utilise un executor (Docker, shell, Kubernetes...). |
| **Executor** | Moteur d'exécution du runner. Les plus courants : `docker` (chaque job dans un conteneur isolé), `shell` (directement sur la machine). |
| **Image** | Image Docker utilisée comme environnement du job. Ex: `php:8.2`, `node:20-alpine`, `docker:latest`. |

```yaml
# Exemple minimal
stages:          # Les stages, dans l'ordre
  - build
  - test

build-job:       # Un job
  stage: build
  image: php:8.2
  script:
    - echo "Build"
```

---

## Mots-clés du `.gitlab-ci.yml`

### Exécution

| Mot-clé | Définition |
| --- | --- |
| `script` | Commandes shell exécutées par le job. Obligatoire (sauf si `trigger`). |
| `before_script` | Commandes exécutées AVANT `script`. Héritables si définies au niveau `default:`. |
| `after_script` | Commandes exécutées APRÈS `script`, même si le job échoue. |
| `stage` | Stage auquel le job appartient. |
| `image` | Image Docker du job (écrase `default:image`). |
| `services` | Conteneurs Docker supplémentaires (ex: `mysql:8.0`) accessibles par _hostname_. |
| `variables` | Variables d'environnement injectées dans le job. |
| `tags` | Liste de tags pour sélectionner un runner spécifique. |
| `needs` | Dépendances entre jobs (exécution en DAG, parallélisme maximal). |
| `dependencies` | Quels artifacts récupérer depuis les jobs précédents. |

```yaml
my-job:
  stage: test
  image: php:8.2
  services:
    - mysql:8.0
  variables:
    DB_HOST: mysql
  before_script:
    - composer install
  script:
    - php artisan test
  after_script:
    - echo "Terminé"
  tags:
    - onpremise
  needs:
    - build-job
```

### Contrôle de flux

| Mot-clé | Définition |
| --- | --- |
| `rules` | Conditions qui déterminent si un job est créé ou non (remplace `only`/`except`). |
| `when` | Quand exécuter le job : `on_success` (défaut), `always`, `on_failure`, `manual`, `delayed`, `never`. |
| `allow_failure` | Si `true`, le job peut échouer sans bloquer le pipeline. |
| `retry` | Nombre de tentatives en cas d'échec. `retry: 2` => 3 essais au total. |
| `timeout` | Durée maximale du job. Format : `2h 30m`, `15 minutes`. |
| `parallel` | Nombre d'instances parallèles du même job. |
| `parallel:matrix` | Combinaisons de variables pour créer plusieurs jobs parallèles. |
| `environment` | Lie le job à un environnement (staging, production) pour le suivi de déploiement. |
| `trigger` | Déclenche un pipeline enfant ou un pipeline multi-projet. |

```yaml
deploy:
  stage: deploy
  rules:
    - if: $CI_COMMIT_BRANCH == "main"
      when: manual
  environment:
    name: production
    url: https://app.example.com
  allow_failure: false
  retry: 2
  timeout: 30 minutes
```

### Artefacts et cache

| Mot-clé | Définition |
| --- | --- |
| `artifacts` | Fichiers produits par un job et transmis aux jobs suivants (ou téléchargeables dans GitLab). |
| `artifacts:paths` | Chemins des fichiers à archiver. |
| `artifacts:reports` | Rapports standardisés que GitLab interprète : `junit` (tests), `cobertura` (couverture), `codequality`, `sast`, `dast`, `dotenv`. |
| `artifacts:expire_in` | Durée de conservation des artifacts (ex: `30 days`, `1 hour`). |
| `cache` | Dossier mis en cache entre les exécutions pour accélérer les jobs (ex: `vendor/`, `node_modules/`). |
| `cache:key` | Clé identifiant le cache. `$CI_COMMIT_REF_SLUG` = cache par branche. |
| `dependencies` | Liste des jobs précédents dont on récupère les artifacts. Vide = aucun artifact. |

```yaml
build:
  stage: build
  script:
    - composer install
  artifacts:
    paths:
      - vendor/
    expire_in: 1 hour
  cache:
    key: composer-$CI_COMMIT_REF_SLUG
    paths:
      - vendor/

test:
  stage: test
  script:
    - php artisan test --log-junit report.xml
  artifacts:
    reports:
      junit: report.xml
  dependencies:
    - build      # récupère vendor/
```

---

## Types de variables

| Type | Définition | Exemple |
| --- | --- | --- |
| **Variable prédéfinie** | Injectée automatiquement par GitLab dans chaque job. | `$CI_COMMIT_SHA`, `$CI_PROJECT_NAME`, `$CI_DEFAULT_BRANCH` |
| **Variable custom** | Définie par l'utilisateur dans Paramètres > CI/CD > Variables ou dans le `.gitlab-ci.yml`. | `$DB_PASSWORD`, `$SONAR_TOKEN` |
| **Variable masquée** | Sa valeur est remplacée par `[MASKED]` dans les logs. | Cocher "Mask" dans Settings. |
| **Variable protégée** | Uniquement disponible sur les branches/tags protégés. | `$PROD_DB_PASSWORD` |
| **Variable fichier** | Écrite dans un fichier temporaire (utile pour clés SSH, certificats). | `type: file` |
| **dotenv** | Artifact de type `dotenv` — injecte les variables d'un fichier `.env` dans les jobs suivants. | `artifacts:reports:dotenv: build.env` |

---

## Types de runners

| Type | Définition |
| --- | --- |
| **Shared runner** | Fourni par GitLab.com, disponible pour tous les projets. Limité en minutes CI (400 min/mois en Free). |
| **Group runner** | Disponible pour tous les projets d'un groupe. |
| **Specific runner** | Lié à un projet spécifique. Le plus courant pour les serveurs on-premise. |

---

## Runners : executors

| Executor | Fonctionnement | Usage |
| --- | --- | --- |
| **Docker** | Chaque job s'exécute dans un conteneur Docker isolé. Image définie par `image:`. | ✅ Recommandé. Isolation maximale. |
| **Shell** | Les jobs s'exécutent directement sur la machine du runner. | Simple, mais pas isolé. Réservé aux cas simples. |
| **Docker Machine** | Provisionne des VM à la demande, exécute un conteneur par job. | Scaling automatique. Déprécié au profit de Kubernetes. |
| **Kubernetes** | Chaque job = un pod Kubernetes. | Scaling, isolation. Pour équipes déjà sur K8s. |

---

## Rapports standardisés (artifacts:reports)

| Rapport | Contenu | Affiché dans |
| --- | --- | --- |
| `junit` | Résultats de tests (succès/échecs) | Onglet **Tests** du pipeline + widget MR |
| `coverage_report` | Couverture de code | Widget MR, badge du projet |
| `codequality` | Violations Code Climate | Diff de la MR |
| `sast` | Vulnérabilités statiques (code source) | Onglet **Sécurité** de la MR |
| `dast` | Vulnérabilités dynamiques (app en cours d'exécution) | Onglet **Sécurité** |
| `dotenv` | Variables d'environnement à injecter dans les jobs suivants | Jobs dépendants |
| `dependency_scanning` | Vulnérabilités dans les dépendances | Onglet **Sécurité** |

---

## Mots-clés dans les Issues

- `Close #123`, `Closes #123`, `Fix #123`, `Fixes #123`, `Resolve #123`, `Resolves #123` : ferme l'issue d'ID 123 au moment de la fusion de la merge-request.
- `See #123` : crée un lient avec l'issue d'ID 123 sans la fermer.

### Quick actions (slash commands)

Actions disponibles dans les commentaires et descriptions :

| Commande | Effet |
| ---------- | ------- |
| `/assign @user` | Assigner |
| `/label ~label1 ~label2` | Appliquer des labels |
| `/milestone %milestone` | Associer à un milestone |
| `/due date` | Date d'échéance |
| `/weight N` | Poids (estimation) |
| `/estimate 2h30m` | Estimation temporelle |
| `/spend 1h` | Temps passé |
| `/close` | Fermer l'issue |
| `/reopen` | Rouvrir |
| `/duplicate #42` | Marquer comme duplicata |
| `/relate #42` | Lier une issue |
| `/merge` | Lancer le merge si pipeline vert |
| `/wip` / `/draft` | Marquer MR comme brouillon |
| `/approve` | Approuver la MR |

---

## Bonnes pratiques — checklist

- [ ] `.gitlab-ci.yml` versionné à la racine du dépôt.
- [ ] Stages dans l'ordre : lint → test → build → deploy.
- [ ] `default:image` défini une fois, image spécifique par job si nécessaire.
- [ ] Cache pour `vendor/`, `node_modules/` (accélère les runs suivants).
- [ ] Artifacts `expire_in` défini (évite de saturer le stockage).
- [ ] `rules:` plutôt que `only`/`except` (plus lisible et puissant).
- [ ] Jobs conditionnels sur les MR uniquement : `rules: if: $CI_PIPELINE_SOURCE == "merge_request_event"`.
- [ ] Secrets **jamais** en clair dans `.gitlab-ci.yml`. Toujours en variable masquée.
- [ ] `tags:` pour diriger les jobs on-premise vers le bon runner.
- [ ] `needs:` plutôt que `dependencies:` pour paralléliser au maximum.
- [ ] `timeout:` sur tous les jobs (évite les pipelines bloqués).
- [ ] Rapport `junit` pour voir les tests échoués directement dans la MR.

---

## Dépannage rapide

| Symptôme | Cause probable | Solution |
| --- | --- | --- |
| Job "pending" indéfiniment | Aucun runner disponible ou tag non trouvé | Vérifier `tags:`, vérifier que le runner est en ligne |
| `ERROR: Job failed: exit code 1` | Une commande du `script` a échoué | Lire les logs du job, corriger, repousser |
| `fatal: unable to access` | Problème d'authentification Git | Vérifier les clés SSH, token, proxy |
| `docker: command not found` | Le job n'a pas Docker | Utiliser `image: docker:latest` + `services: [docker:dind]` |
| Variable masquée non reconnue | Erreur de syntaxe dans le nom | `$VAR` pas `${VAR}`. Vérifier exactement le nom dans Settings. |
| Pipeline non déclenché après push | Fichier `.gitlab-ci.yml` absent ou invalide | Vérifier la syntaxe YAML (indentation !), Compilation > Pipelines |
| Cache inefficace | Mauvaise clé de cache ou dossier non versionné | Vérifier `cache:key` et `cache:paths` |

---

## Commandes GitLab CLI utiles (glab)

```bash
glab auth login                        # Se connecter
glab ci lint                           # valide le .gitlab-ci.yml local
glab ci lint --include-jobs            # affiche aussi les jobs
glab ci status                         # Statut du dernier pipeline
glab ci trace                          # Logs du dernier job
glab ci trace --job <nom>              # Logs d'un job spécifique
glab ci list                           # Lister les pipelines récents
glab ci retry                          # Relancer le dernier pipeline
glab mr list                           # Lister les MRs
glab mr checkout 42                    # Checkout local d'une MR
glab mr create -t "Titre" -d "Desc"    # Créer une MR
glab mr merge 42                       # Merger une MR
glab issue list -a @me                 # Lister mes issues
glab variable set <KEY> <VALUE>        # Définir une variable CI/CD
glab variable list                     # Lister les variables
```
