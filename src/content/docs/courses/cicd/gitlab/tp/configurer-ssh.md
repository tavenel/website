---
license: © 2026 Tom Avenel under 󰵫  BY-SA 4.0
title: Configurer une clé SSH pour GitLab, GitHub et VS Code
type: cours
sidebar:
  order: 3
---

## Objectifs

À l'issue de ce laboratoire, vous serez capable de :

* Générer une paire de clés SSH sur Windows, Linux ou macOS.
* Ajouter une clé SSH à l'agent SSH local.
* Configurer VS Code pour utiliser SSH avec Git.
* Ajouter une clé publique sur GitLab ou GitHub.
* Vérifier le bon fonctionnement des connexions SSH.
* Cloner un dépôt Git via SSH.

## Prérequis

* Un compte GitLab ou GitHub.
* Git installé sur votre poste.
* VS Code installé.

## Concepts

`SSH` (_Secure Shell_) est un protocole de communication sécurisé utilisé pour accéder à des ordinateurs distants via un réseau. Il permet à un utilisateur de se connecter à un système distant de manière sécurisée, d'exécuter des commandes sur ce système et de transférer des fichiers entre les deux systèmes. Il est largement utilisé pour sécuriser les communications réseau et accéder à des services réseau distants de manière sécurisée. `SSH` permet aussi d'utiliser des tunnels (_port forwarding SSH_) pour sécuriser le trafic réseau d'un autre protocole à travers une connexion SSH chiffrée entre un client et un serveur.

Le protocole SSH supporte le chiffrement symétrique mais en pratique on utilise toujours un système de clés asymétriques :

* Chaque tiers possède 2 clés : une clé _privée_ (jamais échangée) et une clé _publique_ (à transmettre à n'importe qui)
  * la clé publique est l'identité de la personne
  * la clé privée est le secret
* La clé privée, gardée **secrète**, est stockée sur la machine cliente ;
* La clé publique est partagée et stockée sur le serveur pour autoriser la connexion : la clé est publique mais le secret réside dans le fait d'accepter ou non cette clé publique
* Lors d'une connexion SSH, on partage la clé publique de chaque tiers et on utilise localement sa clé publique pour générer une nouvelle clé secrète unique et temporaire pour la connexion courante. Cette clé est chiffrée avec chacune des clés des parties, ainsi personne ne peut la déchiffer.

:::caution

En résumé :

* La clé publique est… publique, vous pouvez la distribuer largement : libre à chacun ensuite d'accepter ou non votre connexion
* La clé privée est… **privée!!** - **on ne partage ABSOLUMENT JAMAIS une clé privée** (elle ne sort donc **JAMAIS** de la machine locale).

:::

Dans le TP, le développeur (sur sa machine cliente) générera une paire de clés SSH et ajoutera la clé publique sur le serveur Git, ce qui autorisera la connexion sans mot de passe pour cet utilisateur.

### Processus

Voici un schéma simplifié du processus :

1. Génération de la clé : on génère une paire de clés (privée et publique) dans le répertoire `~user_local/.ssh` de `user_local` sur la machine cliente.
2. Copie de la clé publique : la clé publique est copiée dans le fichier `~user_remote/.ssh/authorized_keys` de `user_remote` sur le serveur :

* depuis la ligne de commande pour un serveur Git géré par l'entreprise
* depuis l'interface graphique de GitLab ou GitHub si ces forges logicielles sont utilisées.

1. Connexion SSH : lors de la connexion de `user_local@machine_cliente` vers `user_remote@remote_server`, `user_local` utilise sa clé pour s'authentifier sur le serveur en tant que `user_remote@machine_remote`. Le serveur vérifie la clé publique pour authentifier l'utilisateur, autorisant l'accès si la clé est correcte.

## Vérification de l'installation

### Vérifier Git

Ouvrez un terminal.

```bash
git --version
```

Résultat attendu :

```text
git version 2.x.x
```

### Vérifier OpenSSH

Lancer un shell classique sur Linux / MacOS, ou PowerShell sous Windows et tapez :

```bash
ssh -V
```

Résultat attendu :

```text
OpenSSH_x.x
```

## Génération d'une clé SSH

SSH nécessite un couple de clés publiques / privées pouvant utiliser différents alorightmes de chiffrement. Nous allons créer une clé moderne de type Ed25519 (robuste aux attaques par déchiffrement quantique), ce qui est la recommandation actuelle en production.

### Linux / macOS

```bash
ssh-keygen -t ed25519 -C "prenom.nom@example.com"
```

Lorsque le système demande l'emplacement :

```text
Enter file in which to save the key:
```

Valider avec Entrée.

Lorsque le système demande une passphrase :

```text
Enter passphrase:
```

Saisir une phrase secrète ou laisser vide. La passphrase sert uniquement à sécuriser la clé sur sa machine locale, elle ne servira plus dans la suite du protocole.

### Windows

Ouvrir PowerShell :

```powershell
ssh-keygen -t ed25519 -C "prenom.nom@example.com"
```

Valider les choix proposés.

### Vérification

Le répertoire `.ssh` situé dans le dossier de l'utilisateur doit contenir la clé :

#### Linux / macOS

```bash
ls ~/.ssh
```

#### Windows

```powershell
dir $HOME\.ssh
```

Résultat attendu :

```text
id_ed25519     # clé privée
id_ed25519.pub # clé publique
```

## Démarrer l'agent SSH (optionnel)

Cette étape n'est pas obligatoire, mais elle permet d'activer un agent SSH qui enregistrera la clé à utiliser et, si besoin, pourra mettre en cache la passphrase pour éviter de devoir déchiffrer de nouveau la clé à chaque échange avec le serveur, ce qui serait fastidieux.

### Linux

```bash
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519
```

### macOS

```bash
eval "$(ssh-agent -s)"
ssh-add --apple-use-keychain ~/.ssh/id_ed25519
```

### Windows

Démarrer le service :

```powershell
Get-Service ssh-agent
```

Si nécessaire :

```powershell
Set-Service -Name ssh-agent -StartupType Automatic
Start-Service ssh-agent
```

Ajouter la clé :

```powershell
ssh-add $HOME\.ssh\id_ed25519
```

## Récupération de la clé publique

Afficher la clé publique :

### Linux / macOS

```bash
cat ~/.ssh/id_ed25519.pub
```

### Windows

```powershell
type $HOME\.ssh\id_ed25519.pub
```

Copier intégralement le contenu.

Une clé publique ressemble à l'exemple ci-dessous :

```text
ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAA... prenom.nom@example.com
```

## Ajout de la clé dans GitLab ou GitHub

Si vous utilisez GitLab : connectez-vous à GitLab et accédez au menu :

```text
Avatar
 └── Preferences
      └── Accès
           └── Clés SSH
                └── Ajouter une nouvelle clé
```

Si vous utilisez GitHub, connectez-vous à GitHub et accédez au menu :

```text
Avatar
 └── Preferences
      └── SSH and GPG keys
           └── New SSH key
```

Coller la clé publique, ajoutez un titre descriptif (exemple : "Poste de travail"), et une expiration si besoin.

:::caution

Une clé SSH est strictement personnelle et ne doit pas être partagée entre les développeurs !

:::

### Test de connexion

Exécuter :

```bash
ssh -T git@gitlab.com
# ou
ssh -T git@github.com
```

Résultat attendu :

```text
Welcome to GitLab, @…!
# ou
Hi …! You've successfully authenticated.
```

## Intégration dans VS Code

### Vérifier le terminal intégré

Ouvrir :

```text
Terminal
 └── New Terminal
```

Tester :

```bash
ssh -T git@gitlab.com
# ou
ssh -T git@github.com
```

La commande doit fonctionner.

### Configuration de Git

Si Git ne fonctionne pas dans VS Code : accéder aux paramètres Git :

```text
File
 └── Preferences
      └── Settings
```

Rechercher et ajouter le chemin vers le programme Git installé sur votre machine:

```text
git.path
```

Pour plus d'information sur la configuration de Git dans VSCode, voir la documentation officielle : <https://code.visualstudio.com/docs/sourcecontrol/overview>.

## Clonage d'un dépôt via SSH

### GitLab

Récupérer l'URL SSH (remplacer namespace et projet par le (sous-)groupe et le projet de votre projet à cloner) :

```text
git@gitlab.com:namespace/projet.git
```

Cloner :

```bash
git clone git@gitlab.com:namespace/projet.git
```

### GitHub

Récupérer l'URL SSH (remplacer organisation et projet par l'URL de votre projet à cloner) :

```text
git@github.com:organisation/projet.git
```

Cloner :

```bash
git clone git@github.com:organisation/projet.git
```

## Configuration SSH avancée (optionnel)

Si vous utilisez plusieurs clés SSH, il peut être utile d'appliquer une configuration SSH pour injecter automatiquement la bonne clé lors d'une interaction avec GitHub / GitLab. Créer le fichier :

```text
~/.ssh/config
```

Exemple :

```text
Host gitlab.com
    HostName gitlab.com
    User git
    IdentityFile ~/.ssh/id_ed25519

Host github.com
    HostName github.com
    User git
    IdentityFile ~/.ssh/id_ed25519
```

Tester :

```bash
ssh -T git@gitlab.com
ssh -T git@github.com
```
