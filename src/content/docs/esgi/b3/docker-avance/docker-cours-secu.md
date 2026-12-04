---
title: Sécurité avancée des conteneurs
description: Sécurité avancée des conteneurs
type: cours
sidebar:
  order: 4
tags:
- docker
- secu
license: © 2026 Tom Avenel under 󰵫  BY-SA 4.0
---
## Limites de l'isolation

Un conteneur n'est pas une machine virtuelle.

Il repose sur des mécanismes du noyau Linux, notamment :

- Namespaces : isolation des ressources.
- Cgroups : contrôle et limitation des ressources.
- Capabilities : découpage des privilèges root.
- Seccomp : filtrage des appels système.
- LSM : contrôle d'accès obligatoire, notamment AppArmor et SELinux.

L'isolation des conteneurs ne constitue donc pas une frontière de sécurité absolue.

Une vulnérabilité du noyau ou une mauvaise configuration du moteur de conteneurs peut avoir des conséquences sur l'hôte.

## Principaux risques

| Risque | Conséquence possible |
|---|---|
| Conteneur exécuté en root | Privilèges excessifs |
| Mode privileged | Accès étendu aux ressources de l'hôte |
| Montage du socket Docker | Contrôle potentiel du daemon |
| Capabilities excessives | Opérations système non nécessaires |
| Image vulnérable | Exploitation d'une faille logicielle |
| Secrets intégrés à l'image | Exposition de données sensibles |
| Système de fichiers modifiable | Persistance ou modification de fichiers |

## Socket Docker


L'accès au socket Docker permet de communiquer avec le daemon de l'hôte qui possède généralement des privilèges élevés : créer un conteneur privilégié, monter des répertoires sensibles, …

```bash
docker run \
  -v /var/run/docker.sock:/var/run/docker.sock \
  docker:cli
```

:::caution
Donner accès au socket Docker revient à donner un contrôle très important sur l'environnement Docker, et potentiellement sur l'hôte.
:::

Cas d'utilisation légitimes :

- Agents de déploiement.
- Outils de supervision Docker.
- Outils de gestion de conteneurs.
- Certains environnements CI/CD.

## Linux capabilities

Historiquement, Linux distinguait principalement deux catégories de privilèges :

- Utilisateur root.
- Utilisateur non privilégié.

Les capabilities permettent de découper les privilèges associés à root en droits distincts.

Exemples :

| Capability | Fonction |
|---|---|
| `CAP_NET_ADMIN` | Administration réseau |
| `CAP_NET_BIND_SERVICE` | Utilisation de ports privilégiés |
| `CAP_SYS_ADMIN` | Ensemble très large d'opérations d'administration |
| `CAP_CHOWN` | Modification du propriétaire de fichiers |
| `CAP_SETUID` | Modification des identifiants utilisateur |
| `CAP_SYS_PTRACE` | Inspection et contrôle de processus |

Docker attribue un ensemble de capabilities par défaut à ses conteneurs.

Il est possible de réduire cet ensemble.

Exemple :

```bash
docker run \
  --cap-drop=ALL \
  --cap-add=NET_BIND_SERVICE \
  nginx
```

Le conteneur ne conserve ici que la capability nécessaire pour utiliser un port privilégié.

Il est également possible de supprimer certaines capabilities :

```bash
docker run \
  --cap-drop=NET_RAW \
  nginx
```

Le principe est celui du moindre privilège : ne donner que les droits nécessaires au fonctionnement de l'application.

## Seccomp : filtrer les appels système

Les applications conteneurisées exécutent des appels système Linux (`syscalls`) pour interagir avec le noyau.

Seccomp permet de filtrer ces appels via un profil :

- Autoriser certains appels.
- Bloquer certains appels.
- Retourner une erreur.
- Terminer le processus en cas d'appel interdit.

Il est possible de fournir un profil personnalisé à la création du conteneur :

```bash
docker run \
  --security-opt seccomp=./seccomp-profile.json \
  nginx
```

Le filtrage permet de réduire la surface d'attaque du noyau.

## AppArmor et SELinux

AppArmor et SELinux sont des mécanismes de sécurité du noyau Linux fondés sur des politiques de contrôle d'accès.

Ils permettent notamment de limiter les ressources auxquelles un processus peut accéder :

- Interdire l'accès à certains fichiers.
- Limiter l'accès à certains répertoires.
- Restreindre certaines opérations système.
- Appliquer des règles indépendamment des permissions Unix classiques.
- …

Docker peut exploiter ces mécanismes pour renforcer l'isolation des conteneurs.

Exemple AppArmor :

```bash
docker run \
  --security-opt apparmor=docker-default \
  nginx
```

La disponibilité et le profil appliqué dépendent de la configuration de l'hôte.

## User namespaces

Un user namespace permet de fournir une représentation différente des identifiants utilisateurs à l'intérieur d'un conteneur.

Par exemple :

```text
Hôte                    Conteneur

UID 100000  <-------->  UID 0
UID 100001  <-------->  UID 1
UID 100002  <-------->  UID 2
```

Un processus exécuté en root dans le conteneur peut ainsi correspondre à un utilisateur non privilégié sur l'hôte.

Cela réduit les conséquences potentielles d'une compromission du conteneur.

:::caution
Un problème fréquent est le décalage entre les permissions du système de fichiers de l'hôte (ex: UID = 100000) et celles du conteneur (ex: processus lancé avec UID = 0).
:::

## Rootless Docker

Rootless Docker permet d'exécuter le daemon Docker et les conteneurs sans privilèges root sur l'hôte :

- **User namespace** : le daemon peut fonctionner en root, mais les utilisateurs des conteneurs sont remappés.
- **Rootless Docker** : le daemon lui-même fonctionne avec les privilèges d'un utilisateur non privilégié.

Attention, certaines fonctionnalités réseau et certaines opérations système ne sont pas disponibles.

## Système de fichiers en lecture seule

Par défaut, le système de fichiers du conteneur (dernier layer au-dessus de l'image) est en R/W.

```bash
docker run \
  --read-only \
  nginx
```

Certaines applications ont toutefois besoin de répertoires temporaires ou de fichiers modifiables, on peut leur fournir des espaces temporaires :

```bash
docker run \
  --read-only \
  --tmpfs /tmp \
  --tmpfs /var/cache/nginx \
  nginx
```

## Gestion des secrets

Il faut distinguer trois phases :

1. Construction de l'image.
2. Distribution de l'image.
3. Exécution du conteneur.

:::caution
Un secret ne doit pas être intégré à une image, **même temporairement dans une couche intermédiaire** (problème de cache des layers).
:::

### Variables d'environnement

Exemple :

```bash
docker run \
  -e DB_PASSWORD=secret \
  mon-app
```

Cette méthode est simple mais présente des limites :

- Les variables peuvent être accessibles via l'inspection du conteneur.
- Elles peuvent être exposées dans certains journaux ou outils de diagnostic.
- Elles peuvent être récupérées par des processus ayant les permissions suffisantes.

Les variables d'environnement sont donc à éviter pour les secrets lorsque des mécanismes plus adaptés sont disponibles.

### Secrets Docker Compose

Compose permet de déclarer des secrets :

```yaml
services:
  app:
    image: mon-app
    secrets:
      - db_password

secrets:
  db_password:
    file: ./secrets/db_password.txt
```

Le secret est accessible dans le conteneur sous :

```text
/run/secrets/db_password
```

L'application peut alors lire le contenu du fichier.

Cette approche évite d'inscrire directement le secret dans la configuration du service.

:::caution
Attention : les fichiers de secrets Docker Compose ne sont pas automatiquement chiffrés (contrairement à Docker Swarm) : il faut donc protéger les fichiers sources et les permissions de l'hôte.
:::

### Gestionnaires de secrets externes

Dans un environnement professionnel, on peut centraliser les secrets dans un gestionnaire spécialisé :

- HashiCorp Vault.
- AWS Secrets Manager.
- Azure Key Vault.
- Google Secret Manager.

## Scanner les vulnérabilités

Une image peut contenir des bibliothèques vulnérables sans que le développeur en ait connaissance.

Un scanner analyse les composants de l'image et les compare à des bases de vulnérabilités connues : `Docker Scout`, `Trivy`, `Grype`, …

## Ressources documentaires sécurité et supply chain

- Open Container Initiative : <https://opencontainers.org/>
- OWASP Container Security : <https://owasp.org/www-project-docker-top-10/>
- Trivy : <https://trivy.dev/>
- Syft : <https://github.com/anchore/syft>
- Cosign : <https://docs.sigstore.dev/cosign/>
- SPDX : <https://spdx.dev/>
- CycloneDX : <https://cyclonedx.org/>
