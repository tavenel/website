---
license: © 2026 Tom Avenel under 󰵫  BY-SA 4.0
title: TP – Intégrer la sécurité dans les pipelines GitLab CI/CD (DevSecOps)
type: cours
sidebar:
  order: 22
---

## Contexte professionnel

Historiquement, les contrôles de sécurité étaient réalisés en fin de projet, juste avant la mise en production.

Cette approche présente plusieurs limites :

* détection tardive des vulnérabilités ;
* coûts de correction élevés ;
* retards de livraison ;
* risques accrus pour l'entreprise.

L'approche **DevSecOps** vise à intégrer les contrôles de sécurité directement dans les pipelines CI/CD afin de détecter les problèmes le plus tôt possible.

Cette stratégie est souvent résumée par le principe _Shift Left Security_.

L'objectif est de rapprocher les activités de sécurité du cycle de développement.

GitLab propose plusieurs mécanismes permettant d'automatiser ces contrôles :

* SAST (analyse statique du code) ;
* Secret Detection ;
* Container Scanning ;
* Dependency Scanning ;
* DAST ;
* SBOM et Software Supply Chain Security.

Dans cet exercice, nous allons découvrir trois contrôles fondamentaux utilisés dans la plupart des pipelines DevSecOps.

## Objectifs pédagogiques

À l'issue de cet exercice, vous serez capable de :

* Comprendre le rôle du DevSecOps dans une chaîne CI/CD.
* Intégrer un contrôle SAST dans un pipeline.
* Détecter la présence de secrets dans un dépôt Git.
* Réaliser un scan de sécurité d'une image conteneur.
* Comprendre où GitLab centralise les vulnérabilités détectées.
* Mettre en place des politiques de blocage en fonction du niveau de risque.

## Compétences visées

* DevSecOps
* GitLab CI/CD
* Sécurité applicative
* Sécurité des conteneurs
* Secure Software Development Lifecycle (SSDLC)

## Pourquoi intégrer la sécurité dans la CI/CD ?

Chaque commit représente un risque potentiel :

* injection SQL ;
* fuite de secrets ;
* dépendance vulnérable ;
* bibliothèque compromise ;
* mauvaise configuration.

Détecter ces problèmes pendant le développement permet :

* de réduire le coût des corrections ;
* d'améliorer la qualité logicielle ;
* de renforcer la conformité réglementaire ;
* de sécuriser les mises en production.

## Partie 1 – Analyse statique du code (SAST)

### Objectif

Détecter les vulnérabilités directement dans le code source sans exécuter l'application.

### Configuration

Ajoutez le job suivant :

```yaml
include:
  - component: gitlab.com/components/sast/iac-sast@3.4.0
```

### Qu'est-ce que le SAST ?

Le **Static Application Security Testing** analyse sans exécuter l'application :

* le code source ;
* les fichiers de configuration ;
* certains modèles de conception applicative.

Vulnérabilités typiquement détectées :

* Injection SQL
* Command Injection
* Cross-Site Scripting (XSS)
* Désérialisation non sécurisée
* Utilisation d'API dangereuses
* Mauvaise gestion des données sensibles

Exemple de code vulnérable (injection SQL) détecté par un moteur SAST :

```python
query = "SELECT * FROM users WHERE id=" + user_input
```

```yaml
artifacts:
  when: always
```

garantit la publication du rapport même en cas d'échec du scan.

## Partie 2 – Détection de secrets

Les fuites de secrets constituent l'une des causes les plus fréquentes d'incident de sécurité : mots de passe de bases de données, clés AWS, jetons gitlab, clé privée SSH, … et peuvent provoquer des incidents allant d'un compromission de l'infrastructure à une fuite de données

### Objectif

Empêcher la divulgation accidentelle d'informations sensibles dans le dépôt Git.

### Configuration

```yaml
include:
  - component: $CI_SERVER_FQDN/components/secret-detection/secret-detection@2.3.0
```

### Bonnes pratiques

* Jamais de mot de passe ou de secret en clair dans un dépôt Git ;
* Toujours utiliser un méchanisme de protection :
  * Variables GitLab CI/CD ;
  * Vault ;
  * systèmes de gestion de secrets ;
  * variables protégées.

## Partie 3 – Analyse de sécurité des conteneurs

Même si votre code est sécurisé, l'image utilisée peut contenir des bibliothèques obsolètes ou vulnérables. Il est donc nécessaire d'auditer également l'environnement d'exécution du code, typiquement l'image qui créera un conteneur Docker.

Par exemple, une image `ubuntu:20.04` peut contenir plusieurs centaines de vulnérabilités si elle n'est pas régulièrement mise à jour.

### Objectif

Identifier les vulnérabilités présentes dans les images Docker utilisées par l'application.

### Configuration

```yaml
include:
  - component: $CI_SERVER_FQDN/components/container-scanning/container-scanning@5.2.0
```

## Cycle DevSecOps recommandé

```text
Commit
   ↓
SAST
   ↓
Secret Detection
   ↓
Dependency Scan
   ↓
Container Scan
   ↓
Tests
   ↓
Déploiement
```

Chaque étape réduit progressivement le risque.

## Bonnes pratiques professionnelles

* **Scanner régulièrement la sécurité** : à chaque Merge Request ou au moins avant chaque mise en production.
* **Ne jamais stocker de secrets dans Git**
* **Maintenir les images Docker à jour** et éviter le tag `latest`
* **Définir des seuils de criticité** pour chaque problème de sécurité rencontré, par exemple :

| Niveau   | Action               |
| -------- | -------------------- |
| Low      | Avertissement        |
| Medium   | Correction planifiée |
| High     | Blocage recommandé   |
| Critical | Blocage obligatoire  |

## Questions de validation

1. Quelle est la différence entre SAST et DAST ?
2. Où GitLab affiche-t-il les vulnérabilités détectées ?
3. Peut-on bloquer un pipeline lorsqu'une vulnérabilité critique est détectée ?

:::correction

1. **SAST** (Static Application Security Testing) analyse le code source sans l'exécuter : code source, fichiers de configuration, dépendance. **DAST** (Dynamic) teste l'application en cours d'exécution et vérifie les comportements observables, les interfaces exposées, …
2. Dans **Sécurisation> Rapport de vulnérabilités**. Les vulnérabilités apparaissent aussi dans les MR (onglet Sécurité).
3. Oui, avec `allow_failure: false` sur le job de scan. Le pipeline échouera si le job détecte une vulnérabilité critique et retourne un code d'erreur et le déploiement sera bloqué.

:::

## Aller plus loin

Dans un pipeline DevSecOps complet, il est recommandé d'ajouter :

* Dependency Scanning ;
* DAST ;
* License Compliance ;
* SBOM Generation ;
* Infrastructure as Code Scanning ;
* Signature et vérification des images OCI.

Ces contrôles permettent d'étendre la sécurité à l'ensemble de la chaîne logicielle.
