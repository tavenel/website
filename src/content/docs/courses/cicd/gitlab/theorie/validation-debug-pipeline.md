---
license: © 2026 Tom Avenel under 󰵫  BY-SA 4.0
title: Validation et debug de pipeline
type: cours
sidebar:
  order: 16
---

## Objectifs

- Valider le `.gitlab-ci.yml` avant de committer.
- Utiliser le CI Lint intégré et la CLI.
- Diagnostiquer les pipelines bloqués (pending, skipped).
- Déboguer efficacement les jobs en échec.

## Pourquoi valider avant de pousser ?

Pousser un `.gitlab-ci.yml` invalide → pipeline cassé → feedback retardé. La validation préalable économise du temps et des cycles CI.

## CI Lint intégré

Dans GitLab : `https://gitlab.com/<projet>/-/ci/lint`. <!-- interface -->

L'interface affiche :

- Si le YAML est valide/invalide.
- Les jobs créés (liste déroulante).
- Les variables disponibles.
- Les erreurs éventuelles (syntaxe, mots-clés inconnus).

### CI Lint avec simulation de pipeline

Depuis GitLab 15+, le lint peut simuler le pipeline pour une branche donnée :

```bash
# Via l'API
curl --header "Content-Type: application/json" \
  --header "PRIVATE-TOKEN: $GITLAB_TOKEN" \
  "https://gitlab.com/api/v4/ci/lint?include_merged_yaml=true" \
  --data '{"content": "...", "dry_run": true, "ref": "main"}'
```

La réponse montre quels jobs seraient créés, avec quelles variables, et si des règles `when: never` bloquent certains jobs.

### Via la CLI `glab`

```bash
glab ci lint                    # valide le .gitlab-ci.yml local
glab ci lint --include-jobs     # affiche aussi les jobs
```

## Pipeline Editor (Web IDE)

Le **Pipeline Editor** (**Compilation > Editeur de pipelines**) offre la possibilité de modifier et tester directement le fichier de pipeline via l'interface graphique de Gitlab :

- Coloration syntaxique YAML.
- Validation en temps réel.
- Visualisation du graphe de pipeline.
- Lint complet avec simulation d'exécution de pipeline.
- Création de MR directement depuis l'éditeur.

![Pipeline Editor](@assets/gitlab/pipeline-editor.png)

## Debug des logs

### Niveaux de log

```yaml
job-with-debug:
  variables:
    CI_DEBUG_TRACE: "true"          # logs verbeux (attention aux secrets !)
    CI_DEBUG_SERVICES: "true"       # logs des services Docker
  script: ./run.sh
```

:::caution

**Attention** : `CI_DEBUG_TRACE` affiche TOUTES les variables d'environnement. Ne jamais utiliser avec des secrets non masqués.

:::

### Lire efficacement les logs

1. **Section pliée** : `before_script`, `script`, `after_script` sont groupés.
2. **Code retour** : dernière ligne = `exit code 0` (succès) ou `exit code 1` (échec).
3. **Timestamps** : chaque ligne est horodatée → repérer les lenteurs.
4. **Couleurs** : rouge = erreur, jaune = warning.
5. **Bouton "Télécharger"** : télécharger les logs complets pour analyse hors-ligne. <!-- interface -->

### Pattern de debug rapide

Pour ajouter plus d'information pendant une exécution d'un pipeline défectueux, il est parfois utile d'ajouter un job dédié au debug :

```yaml
debug-env:
  stage: test
  image: '$CI_RUNNER_TAGS =~ /linux/ ? "alpine:3.20" : "bash:latest"'
  script:
    - echo "=== Informations système ==="
    - uname -a
    - cat /etc/os-release 2>/dev/null || true
    - echo "=== Variables d'environnement ==="
    - env | sort
    - echo "=== Fichiers du projet ==="
    - ls -laR
    - echo "=== Variables CI ==="
    - echo "Project: $CI_PROJECT_DIR"
    - echo "Branch: $CI_COMMIT_REF_NAME"
    - echo "SHA: $CI_COMMIT_SHA"
```

## Debug des pipelines "pending" (bloqués)

**Un job reste en `pending` si aucun runner ne peut l'exécuter.**

### Causes et solutions

| Cause | Diagnostic | Solution |
| ------- | ----------- | ---------- |
| Tags inexistants | Survoler "pending" → message "no active runners with tags..." | Corriger `tags:` ou enregistrer un runner avec ces tags |
| Runner offline | Paramètres > CI/CD > Runners → statut "offline" | Redémarrer le runner |
| Runner saturé | Tous les slots du runner sont occupés | Augmenter `concurrent` dans config.toml ou ajouter des runners |
| Runner protégé | Job sur branche non protégée, runner protégé | Utiliser un runner non protégé |
| Quota CI dépassé (SaaS) | Compte Free : 400 min/mois épuisées | Attendre le mois suivant ou upgrader |

### Vérifier un job pending

```bash
# Via API : lister les jobs pending d'un projet
curl --header "PRIVATE-TOKEN: $TOKEN" \
  "https://gitlab.com/api/v4/projects/$PROJECT_ID/jobs?scope=pending"

# Voir les détails d'un job spécifique
curl --header "PRIVATE-TOKEN: $TOKEN" \
  "https://gitlab.com/api/v4/projects/$PROJECT_ID/jobs/$JOB_ID"
```

## Debug des jobs "skipped"

**Un job est skipped (ignoré) quand ses `rules:` ne matchent pas le contexte d'exécution.**

### Diagnostic

```yaml
job-avec-debug:
  script: echo "test"
  rules:
    - if: $CI_COMMIT_BRANCH == "main"
    - when: manual
```

Si le job est skipped sur une branche `feature/login` :

- La règle `if: $CI_COMMIT_BRANCH == "main"` ne matche pas.
- Le job tombe sur `when: manual` mais n'est même pas affiché comme manuel car le pipeline n'est pas interactif ?

:::tip

Utilisez le CI Lint avec simulation de branche pour voir quels jobs sont créés ou ignorés AVANT de pousser.

:::

### Vérifier pourquoi un job est skipped

```yaml
debug-rules:
  script: echo "debug"
  rules:
    - if: $CI_PIPELINE_SOURCE == "merge_request_event"
      variables:
        RULE_MATCHED: "merge_request_event"
    - if: $CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH
      variables:
        RULE_MATCHED: "default_branch"
    - when: manual
      variables:
        RULE_MATCHED: "fallback_manual"
  variables:
    RULE_MATCHED: "none"
```

La variable `RULE_MATCHED` montrera quelle règle a matché dans les logs du job.

## Erreurs YAML fréquentes

| Erreur | Exemple | Correction |
| -------- | --------- | ------------ |
| Tabulations | `\tscript: echo` | Remplacer par 2 espaces |
| Indentation incorrecte | `script:` à un niveau de trop | `script:` doit être au même niveau que `stage:` |
| Clé inconnue | `build:` au lieu de `stage: build` | Vérifier l'orthographe des mots-clés |
| Valeur non chaîne | `timeout: 30` | `timeout: 30 minutes` |
| `extends` qui n'existe pas | `extends: .job-inexistant` | Vérifier le nom du job de base |
| Référence circulaire | `needs: [job-a]` + `job-a` qui `needs: [job-b]` | Pas de cycle dans le DAG |

## Checklist validation

- [ ] `.gitlab-ci.yml` validé avec CI Lint avant chaque push.
- [ ] Simulation de pipeline testée pour la branche cible.
- [ ] Jobs "pending" diagnostiqués (tags, runners).
- [ ] Jobs "skipped" compris (règles `rules:`).
- [ ] `CI_DEBUG_TRACE` utilisé uniquement temporairement (pas en production).
- [ ] Logs téléchargés pour analyse si échec complexe.

## Quiz de rappel

1. Quel outil permet de valider le `.gitlab-ci.yml` avant de pousser ?
2. Que signifie un job en statut "pending" ?
3. Comment activer les logs verbeux temporairement ?
4. Comment savoir quelle règle `rules:` a matché pour un job skipped ?
5. Quelle commande CLI permet de valider le YAML local ?

:::cCorrection

1. CI Lint (interface GitLab ou `glab ci lint`).
2. Le job attend un runner disponible avec les bons tags.
3. `variables: CI_DEBUG_TRACE: "true"` (attention aux secrets).
4. Utiliser `rules:variables:` pour définir une variable par règle.
5. `glab ci lint`

:::
