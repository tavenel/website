---
license: © 2026 Tom Avenel under 󰵫  BY-SA 4.0
title: De Subversion à Git
type: cours
sidebar:
  order: 5
description: Comprendre Git pour un utilisateur de Subversion
---

## Objectifs

- Comprendre les différences fondamentales entre Git et Subversion.
- Maîtriser le modèle de données Git (blob, tree, commit, branche, tag).
- Utiliser le cycle de travail local : clone, status, add, commit, log, diff.
- Gérer les branches et résoudre les conflits.
- Synchroniser efficacement avec GitLab (push, pull, fetch).

---

## Centralisé (SVN) vs Décentralisé (Git) : changement de paradigme

```
┌─────────────────────────────────────────────────┐
│  SVN : tout passe par le serveur                │
│                                                 │
│  [Dev A] ──► ┌──────────┐ ◄── [Dev B]          │
│              │  Serveur  │                      │
│              │  SVN      │                      │
│              └──────────┘                       │
│                                                 │
│  • Un seul dépôt de référence                   │
│  • Chaque commit va directement sur le serveur  │
│  • Besoin du réseau pour tout (log, diff, ...)  │
└─────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────┐
│  Git : chaque poste est un dépôt complet        │
│                                                 │
│  [Dev A : dépôt complet]                        │
│       ↕ push/pull                               │
│  ┌──────────┐                                   │
│  │  GitLab  │                                   │
│  └──────────┘                                   │
│       ↕ push/pull                               │
│  [Dev B : dépôt complet]                        │
│                                                 │
│  • Chaque développeur a TOUT l'historique       │
│  • Travail hors-ligne possible                  │
│  • Le serveur est un point de synchronisation   │
└─────────────────────────────────────────────────┘
```

| Concept SVN | Équivalent Git | Différence clé |
| --- | --- | --- |
| `svn checkout` | `git clone` | Git copie TOUT l'historique en local |
| `svn commit` | `git add` + `git commit` + `git push` | Git a **3 étapes** (staging area) |
| `svn update` | `git pull` (ou `git fetch` + `git merge`) | Git récupère sans écraser |
| Branche = copie serveur | Branche = pointeur local léger | Git : création instantanée, locale |
| `svn log` (requiert réseau) | `git log` (instantané, local) | Tout est local |
| Numéro de révision global | Hash SHA par commit | Git identifie le contenu, pas l'ordre |

## Trois différences

### Le staging area (index)

- En SVN, `svn commit` envoie toutes les modifications directement.
- En Git, il y a une étape intermédiaire : le **staging area**.

```
Working Directory          Staging (Index)           Repository
┌──────────────┐  git add  ┌──────────┐  git commit  ┌──────────┐
│  Fichiers    │──────────►│  Index   │─────────────►│  Commits │
│  modifiés    │           │ (staging)│              │  (locaux)│
└──────────────┘           └──────────┘              └──────────┘
```

**Pourquoi c'est utile ?**

- On peut sélectionner **quels changements** inclure dans le prochain commit.
- Un commit Git peut contenir une partie seulement des modifications d'un fichier.
- Permet de construire des commits atomiques sans tout commiter d'un coup.

```bash
# Exemple : j'ai modifié 3 fichiers, je ne veux commiter que 2
git add fichier1.php fichier2.php
git commit -m "Refactor auth service"   # fichier3.php n'est PAS dans ce commit
git add fichier3.php
git commit -m "Add new validation rules"
```

### Les branches locales

- En SVN, une branche est une copie complète du dépôt : création lente, nécessite le serveur.
- En Git, une branche est un **simple pointeur** vers un commit.

```bash
# Git : création instantanée, locale, gratuite
git switch -c ma-branche   # < 0.1 seconde, pas de réseau

# SVN : copie du trunk sur le serveur, peut prendre des minutes
svn copy ^/trunk ^/branches/ma-branche -m "Create branch"
```

**Conséquence :** on peut créer des branches pour **tout** : une feature de 2h, un fix de 5 minutes, un essai qu'on jettera.

### L'historique est un graphe, pas une ligne

```
SVN (linéaire) :                    Git (graphe) :
                                     ●──●──● (main)
●──●──●──●──●──●──●──●              │
r1  r2  r3  r4  r5  r6  r7          ├──●──●──● (feature-a)
                                     │        \
                                     │         ●──●─ (merge)
                                     │
                                     ├──●──● (feature-b)
```

En Git, l'historique peut diverger et converger. Les merges sont des commits normaux qui relient deux branches.

## Le modèle de données Git

Git est un **système de contenu adressé par contenu** (content-addressable). Chaque objet est stocké dans `.git/objects/` et identifié par un hash SHA-1.

### Les 4 types d'objets

```
┌──────────┐    ┌──────────┐    ┌──────────┐    ┌──────────┐
│   Blob   │    │   Tree   │    │  Commit  │    │   Tag    │
├──────────┤    ├──────────┤    ├──────────┤    ├──────────┤
│ Contenu  │    │ Pointeurs│    │ Auteur   │    │ Nom      │
│ du       │    │ vers     │    │ Message  │    │ Cible    │
│ fichier  │    │ blobs +  │    │ Arbre    │    │ (commit) │
│          │    │ trees    │    │ Parent(s)│    │ + message│
└──────────┘    └──────────┘    └──────────┘    └──────────┘
```

**Blob** : le contenu brut d'un fichier. Pas de nom, pas de chemin — juste le contenu.
**Tree** : un répertoire. Lie des noms à des blobs et d'autres trees.
**Commit** : un instantané. Pointe vers un tree racine, a un auteur, un message, et au moins un parent.
**Tag** : un pointeur nommé vers un commit spécifique.

### Anatomie d'un commit

```
Commit: a1b2c3d4...
├── Auteur : Tom <tom@example.com>
├── Date : 2026-06-04 10:30:00
├── Message : "Add user authentication"
├── Tree : 9f8e7d6c... (racine du projet à cet instant)
├── Parent : f1e2d3c4... (commit précédent)
└── Parent (2) : b1a2c3d4... (pour un merge commit, 2 parents)
```

```bash
# Explorer un commit
git cat-file -p HEAD          # affiche le commit courant
git cat-file -p HEAD^{tree}   # affiche le tree racine
git cat-file -t <sha>         # type de l'objet (blob, tree, commit, tag)
```

### HEAD, branches et références

```
.git/
├── HEAD        → "ref: refs/heads/main"      # pointe vers la branche courante
├── refs/
│   ├── heads/
│   │   ├── main     → "a1b2c3d4..."          # dernier commit de main
│   │   └── feature  → "e5f6g7h8..."          # dernier commit de feature
│   ├── tags/
│   │   └── v1.0     → "i9j0k1l2..."          # tag annoté
│   └── remotes/
│       └── origin/
│           ├── main → "a1b2c3d4..."          # dernier main connu sur origin
│           └── HEAD → "ref: refs/remotes/origin/main"
```

```bash
cat .git/HEAD                     # ref: refs/heads/main
cat .git/refs/heads/main          # a1b2c3d... (SHA)
```

- Une **branche** Git n'est RIEN d'autre qu'un fichier texte contenant un SHA.
- Créer une branche = créer un fichier de 40 caractères.
- Supprimer une branche = supprimer ce fichier (les commits restent accessibles).

## Le cycle de travail local

### Les commandes quotidiennes

```bash
# Voir l'état des fichiers
git status

# Voir les modifications (non stagées)
git diff

# Voir les modifications stagées (prêtes au commit)
git diff --staged

# Ajouter des fichiers au staging
git add fichier.php               # un fichier spécifique
git add src/                       # tout un répertoire
git add -p                         # ajouter interactivement (hunk par hunk)

# Commiter
git commit -m "Message clair"

# Voir l'historique
git log --oneline --graph --all    # format compact, toutes les branches
git log -p                          # avec le diff
git log --since="2 weeks ago"       # filtrer par date
git log --author="Tom"             # filtrer par auteur

# Voir un commit spécifique
git show HEAD                      # dernier commit
git show a1b2c3d                   # commit spécifique
git show HEAD~2                    # avant-avant-dernier commit
```

### Exemple complet : premier jour avec Git

```bash
# 1. Configurer son identité (une fois)
git config --global user.name "Tom"
git config --global user.email "tom@example.com"

# 2. Cloner le projet
git clone git@gitlab.com:equipe/laravel-app.git
cd laravel-app

# 3. Vérifier où on est
git status            # "On branch main, nothing to commit"
git log --oneline -5  # derniers commits

# 4. Travailler
# ... modifier app/Http/Controllers/UserController.php ...

# 5. Observer ce qu'on a changé
git status            # "modified: app/Http/Controllers/UserController.php"
git diff              # voir exactement ce qui a changé (lignes ajoutées/supprimées)

# 6. Ajouter au staging
git add app/Http/Controllers/UserController.php
git status            # "Changes to be committed: ..."

# 7. Commiter
git commit -m "Add email verification to UserController"

# 8. Vérifier
git log --oneline -1  # on voit notre commit
git status            # "nothing to commit, working tree clean"
```

### Annuler, corriger, revenir en arrière

```bash
# Annuler des modifications locales (revenir au dernier commit)
git restore fichier.php

# Désindexer un fichier (le retirer du prochain commit sans perdre les modifs)
git restore --staged fichier.php

# Modifier le message du dernier commit
git commit --amend -m "Nouveau message corrigé"

# Ajouter un fichier oublié au dernier commit
git add fichier_oublie.php
git commit --amend --no-edit

# Annuler le dernier commit (garder les modifications dans le répertoire de travail)
git reset --soft HEAD~1

# Annuler complètement le dernier commit (perdre les modifications)
git reset --hard HEAD~1

# Créer un commit qui annule un commit précédent (sans réécrire l'historique)
git revert a1b2c3d

# L'historique des mouvements de HEAD (sauvetage ultime)
git reflog
```

**Attention : `git reset --hard` détruit définitivement les modifications non commitées.** Toujours faire un `git status` avant pour vérifier qu'on ne perd rien.

## Les branches

### Créer et basculer

```bash
# Créer une branche et basculer dessus
git switch -c feature/user-export

# Alternative ancienne (même résultat)
git checkout -b feature/user-export

# Lister les branches
git branch            # locales
git branch -r         # distantes (remotes)
git branch -a         # toutes

# Basculer sur une branche existante
git switch main

# Renommer une branche
git branch -m vieux-nom nouveau-nom

# Supprimer une branche locale
git branch -d feature/terminee     # safe : refuse si pas mergée
git branch -D feature/terminee     # force : supprime même sans merge
```

### Fusionner (merge)

```bash
# Étape 1 : se placer sur la branche de destination
git switch main

# Étape 2 : fusionner la branche feature
git merge feature/user-export

# Si tout se passe bien (fast-forward ou merge commit automatique) :
# - Git crée un commit de merge
# - On peut pousser

# Si conflit : voir section 5
```

### Rebaser (garder un historique linéaire)

```bash
# Étape 1 : se placer sur la branche feature
git switch feature/user-export

# Étape 2 : rejouer ses commits par-dessus main
git rebase main

# Résultat : comme si on avait créé la branche depuis le main actuel
# L'historique est linéaire, sans commit de merge
```

**Merge vs Rebase : quand utiliser quoi ?**

| Approche | Avantage | Inconvénient | Quand |
| --- | --- | --- | --- |
| **Merge** | Préserve l'historique exact | Crée des commits de merge | Branches partagées, releases |
| **Rebase** | Historique linéaire, plus lisible | Modifie l'historique | Avant push, branches locales |

**Ne jamais rebaser une branche déjà poussée et partagée.** Le rebase réécrit l'historique — les autres développeurs auront des conflits s'ils ont basé leur travail dessus.

Exception : `git push --force-with-lease` accepté explicitement par l'équipe.

## Résolution de conflits

Un conflit survient quand Git ne peut pas fusionner automatiquement deux modifications concurrentes.

### Reconnaître un conflit

```bash
$ git merge feature/autre
Auto-merging app/UserController.php
CONFLICT (content): Merge conflict in app/UserController.php
Automatic merge failed; fix conflicts and then commit the result.
```

Git ajoute des marqueurs dans le fichier :

```php
<<<<<<< HEAD
    public function store(Request $request): RedirectResponse
    {
        $user = User::create($request->validated());
=======
    public function store(StoreUserRequest $request): JsonResponse
    {
        $user = User::create($request->all());
>>>>>>> feature/autre
        return response()->json($user, 201);
    }
```

- `<<<<<<< HEAD` : votre version (sur la branche courante)
- `=======` : séparation
- `>>>>>>> feature/autre` : l'autre version

### Résoudre un conflit

1. **Lire et comprendre** les deux versions. Ne pas supprimer mécaniquement les marqueurs.
2. **Discuter** avec l'auteur de l'autre branche si l'intention n'est pas claire.
3. **Éditer** le fichier pour obtenir le résultat souhaité.
4. **Tester** localement avant de valider.
5. **`git add`** le fichier résolu, puis **`git commit`** (ou `git rebase --continue`).

```bash
# Pendant un merge avec conflit
git status                       # liste les fichiers en conflit
# Éditer les fichiers pour résoudre
git add fichier_resolu.php
git commit                        # finaliser le merge

# Pendant un rebase avec conflit
git status
# Éditer les fichiers
git add fichier_resolu.php
git rebase --continue             # continuer le rebase

# Annuler le rebase si c'est trop compliqué
git rebase --abort
```

### Outils visuels

Plutôt que d'éditer les marqueurs à la main :

```bash
git mergetool                    # lancer l'outil configuré
```

VSCode a un excellent merge tool intégré (boutons "Accept Current", "Accept Incoming", "Accept Both").
IntelliJ, Meld, P4Merge, Lazygit sont aussi de bonnes options.

---

## Synchronisation avec GitLab

### Push et Pull

```bash
# Envoyer ses commits vers GitLab
git push origin main

# Première fois pour une nouvelle branche
git push -u origin feature/user-export   # -u = suivre la branche distante

# Récupérer les mises à jour sans fusionner
git fetch origin

# Récupérer ET fusionner (fetch + merge)
git pull origin main

# Récupérer ET rebaser (fetch + rebase, recommandé)
git pull --rebase origin main
```

### Le cycle de travail complet

```bash
# 1. Partir de main à jour
git switch main
git pull --rebase

# 2. Créer une branche feature
git switch -c feature/oauth-login

# 3. Travailler, committer régulièrement
git add src/Auth/OAuthService.php
git commit -m "Add OAuth client configuration"
git add src/Auth/OAuthController.php
git commit -m "Handle OAuth callback and token exchange"

# 4. Se resynchroniser avec main avant de pousser
git fetch origin
git rebase origin/main

# 5. Pousser sa branche
git push -u origin feature/oauth-login

# 6. Ouvrir une Merge Request dans GitLab (interface web)
# → ou via le terminal si glab est installé :
glab mr create --title "OAuth login" --description "Closes #42"

# 7. Après merge de la MR dans GitLab, nettoyer
git switch main
git pull --rebase                 # récupérer le merge
git branch -d feature/oauth-login # supprimer la branche locale
```

### Push rejeté : que faire ?

```bash
$ git push origin main
 ! [rejected]  main -> main (non-fast-forward)
error: failed to push some refs to 'gitlab.com:equipe/projet.git'
```

**Cause** : quelqu'un a poussé sur main avant vous.

```bash
# Solution : récupérer, intégrer, repousser
git pull --rebase origin main
# résoudre les conflits éventuels
git push origin main
```

---

## Bonnes pratiques Git

### .gitignore

Toujours avoir un `.gitignore` pour exclure :

```
# Dépendances
vendor/
node_modules/

# Fichiers d'environnement (contiennent des secrets !)
.env
.env.local

# Fichiers d'IDE
.idea/
.vscode/
*.swp

# Builds et logs
public/build/
storage/logs/*.log

# OS
.DS_Store
Thumbs.db
```

Le `.env` ne doit **jamais** être commité. Il contient des secrets. Commitez un `.env.example` à la place, sans valeurs réelles.

### Commits atomiques

Un bon commit est un commit qu'on peut annuler (`git revert`) sans effet de bord.

| ❌ Mauvais commit | ✅ Bons commits |
|---|---|
| "Update many things" (refacto + feature + fix CSS) | "Refactor UserService to use repository pattern" |
|  | "Add user export to CSV feature" |
|  | "Fix button alignment on login page" |

---

## Migration mentale SVN → Git : tableau de correspondance

| Action quotidienne | SVN | Git |
| --- | --- | --- |
| Récupérer le projet | `svn checkout URL` | `git clone URL` |
| Voir ce qui a changé | `svn status` | `git status` |
| Voir le détail des changements | `svn diff` | `git diff` |
| Préparer un commit | *(inclus dans commit)* | `git add fichier` |
| Commiter | `svn commit -m "msg"` | `git commit -m "msg"` |
| Envoyer au serveur | *(fait automatiquement)* | `git push` |
| Mettre à jour depuis le serveur | `svn update` | `git pull --rebase` |
| Voir l'historique | `svn log` | `git log --oneline` |
| Créer une branche | `svn copy ^/trunk ^/branches/X` | `git switch -c X` |
| Changer de branche | `svn switch ^/branches/X` | `git switch X` |
| Fusionner une branche | `svn merge ^/branches/X` | `git merge X` |
| Voir qui a modifié une ligne | `svn blame` | `git blame` |

---

## Antisèche : les 10 commandes Git essentielles

```bash
git status                          # 1. Où j'en suis ?
git diff                            # 2. Qu'est-ce que j'ai changé ?
git add <fichier>                   # 3. Je sélectionne ce que je veux commiter
git commit -m "message"             # 4. Je crée un point dans l'historique
git push                            # 5. J'envoie sur GitLab
git pull --rebase                   # 6. Je récupère le travail des autres
git switch -c <branche>             # 7. Je crée une branche pour ma feature
git merge <branche>                 # 8. Je fusionne mon travail dans main
git log --oneline --graph -10       # 9. Je visualise l'historique
git restore <fichier>               # 10. J'annule une modification non voulue
```

---

## Diagnostiquer et réparer

| Problème | Solution |
| --- | --- |
| "J'ai commité sur la mauvaise branche" | `git reset --soft HEAD~1`, `git stash`, `git switch bonne-branche`, `git stash pop`, commit |
| "Je veux changer le message du dernier commit" | `git commit --amend -m "nouveau message"` |
| "Push rejeté (non-fast-forward)" | `git pull --rebase`, résoudre conflits, `git push` |
| "J'ai perdu un commit après un reset" | `git reflog`, trouver le SHA, `git cherry-pick <SHA>` |
| "Fichier sensible commité par erreur" | `git rm --cached fichier`, l'ajouter au `.gitignore`, commiter |
| "Je veux annuler un commit déjà poussé" | `git revert <SHA>` (ne pas utiliser reset sur du déjà poussé) |
