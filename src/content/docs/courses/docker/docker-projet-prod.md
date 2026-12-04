---
title: Projet Dockerisation et productivisation d'une application existante
date: 2025 / 2026
type: projet
sidebar:
  order: 203
description: Projet Dockerisation d'un Projet Multi-Composants pour une mise en production
---

## Enjeux du projet

Un environnement Docker ne se limite pas à savoir construire et lancer un conteneur.

La conteneurisation professionnelle repose sur trois grands axes :

1. **Construire correctement** : produire des images fiables, optimisées, reproductibles et traçables.
2. **Exécuter de manière sécurisée** : maîtriser les privilèges, les ressources, les réseaux et les données.
3. **Exploiter durablement** : superviser, diagnostiquer, maintenir et mettre à jour les applications.

Il faut pour cela être capable de :

- Construire des images optimisées et reproductibles
- Exploiter BuildKit et ses fonctionnalités avancées
- Assurer la traçabilité et l'intégrité des images
- Appliquer le moindre privilège et limiter la surface d'attaque
- Segmenter les communications entre services
- Garantir la persistance et la sauvegarde des données
- Décrire et administrer une stack multi-services
- Surveiller, diagnostiquer et résoudre les incidents
- Maîtriser les mises à jour et le cycle de vie des images

## Objectif général

À partir d'une application existante, vous devez concevoir et mettre en œuvre un environnement Docker permettant de la construire, de la déployer et de l'exploiter dans des conditions proches de celles attendues en production.

Il ne s'agit pas de développer une nouvelle application, mais de **rendre application déployable, reproductible, sécurisée et exploitable grâce à Docker**.

Votre travail devra couvrir l'ensemble du cycle de vie de l'application conteneurisée :

1. Construire des images fiables, optimisées et reproductibles.
2. Sécuriser l'exécution des conteneurs et leurs communications.
3. Organiser les services et leurs dépendances.
4. Garantir la persistance et la sauvegarde des données.
5. Superviser l'application et diagnostiquer les incidents.
6. Maîtriser les mises à jour et le cycle de vie des images.

## Contexte et périmètre

Les applications modernes sont rarement constituées d'un seul composant. Elles peuvent notamment comporter :

- Un front-end web.
- Une API ou un back-end.
- Une base de données.
- Un système de cache.
- Un service de traitement asynchrone.
- Un reverse proxy.

Vous devez identifier les composants nécessaires à votre application et définir leur organisation dans un environnement Docker.

Vous n'avez pas à introduire artificiellement des composants sans utilité pour votre projet. En revanche, votre architecture doit être suffisamment représentative pour mettre en œuvre les enjeux de communication, de sécurité, de configuration et d'exploitation abordés dans le cours.

**Périmètre obligatoire :** Docker Engine, Dockerfile, BuildKit, Docker Compose, Kubernetes (simple) et les outils d'exploitation associés.

## Travail demandé

### Analyser et concevoir l'architecture

Avant de dockeriser l'application, vous devez comprendre son fonctionnement et identifier les composants à conteneuriser.

**Travail à réaliser :**

- Présenter brièvement l'application et son objectif.
- Identifier les composants applicatifs et les dépendances externes.
- Identifier les dépendances nécessaires à la construction et à l'exécution de chaque composant.
- Identifier les données persistantes et les données temporaires.
- Identifier les ports et les communications nécessaires entre les composants.
- Déterminer les paramètres de configuration et les éventuels secrets.
- Définir les besoins de stockage, de sauvegarde et de supervision.

Produisez un schéma d'architecture représentant les composants, leurs responsabilités, leurs communications et les données qu'ils manipulent.

### Construire des images professionnelles

Vous devez créer les images Docker nécessaires à l'exécution de votre application.

Les Dockerfile doivent être conçus pour produire des images adaptées à un environnement de production, et non uniquement à un usage de développement.

**Exigences :**

- Créer un Dockerfile pour chaque composant devant être conteneurisé.
- Utiliser des builds multi-stage lorsque cela est pertinent.
- Séparer les dépendances de compilation des dépendances nécessaires à l'exécution.
- Utiliser des images de base adaptées et maîtriser leurs versions.
- Limiter le nombre de dépendances et la taille des images finales.
- Ajouter un fichier `.dockerignore` adapté au projet.
- Ne pas incorporer de fichiers inutiles, de caches de développement ou de secrets dans les images.
- Ajouter les métadonnées utiles aux images, notamment les informations d'identification du projet.
- Définir explicitement la commande de démarrage du conteneur.

**BuildKit et optimisation des builds**

Vous devez exploiter les fonctionnalités avancées de BuildKit (au moins une) permettant d'améliorer la construction des images, exemples :

- Cache de dépendances avec `RUN --mount=type=cache`.
- Montage de secrets pendant la construction avec `RUN --mount=type=secret`.
- Utilisation du cache externe.
- Optimisation des étapes de construction et de leur réutilisation.

Le choix doit être justifié. Si une fonctionnalité ne présente pas d'intérêt pour votre application, expliquez pourquoi.

**Reproductibilité et traçabilité**

Vous devez :

- Éviter les dépendances non maîtrisées ou les versions flottantes lorsque cela compromet la reproductibilité.
- Maîtriser la version des images de base et des dépendances.
- Définir une stratégie de nommage et de versionnement des images.
- Comprendre la différence entre un tag et un digest.
- Être capable d'identifier précisément l'image utilisée lors d'un déploiement.

Vous devez démontrer que la reconstruction d'une image après une modification de l'application produit une nouvelle version identifiable.

**Attendus :**

- Des Dockerfile lisibles et documentés lorsque nécessaire.
- Des images fonctionnelles et optimisées.
- Une démonstration de l'utilisation du cache de construction.
- Une justification des choix de versions et d'images de base.
- Une identification des images construites à l'aide de leur tag et de leur digest.

### Sécuriser les images et les conteneurs

Vous devez appliquer les principes de sécurité étudiés dans le cours afin de limiter les risques liés à l'exécution de votre application.

La sécurité doit être prise en compte dès la construction des images et dans leur configuration d'exécution.

**Exigences :**

- Exécuter les processus applicatifs avec un utilisateur non privilégié lorsque cela est possible.
- Ne pas utiliser de conteneur privilégié.
- Éviter d'exposer inutilement des ports ou des services.
- Ne pas monter le socket Docker dans les conteneurs applicatifs.
- Ne pas intégrer de mots de passe, clés API ou autres secrets dans les Dockerfile ou les images.
- Limiter les capacités Linux accordées aux conteneurs lorsque cela est pertinent.
- Configurer les systèmes de fichiers en lecture seule lorsque l'application le permet.
- Utiliser des espaces temporaires lorsque cela est adapté.
- Définir des limites de ressources cohérentes avec les besoins de l'application.
- Justifier les éventuelles exceptions aux restrictions de sécurité.

**Gestion des secrets**

Les secrets doivent être séparés de la configuration ordinaire.

Vous devez :

- Identifier les informations sensibles utilisées par votre application.
- Éviter leur versionnement dans le dépôt Git.
- Prévoir un mécanisme de fourniture des secrets à l'exécution.
- Fournir un fichier d'exemple de configuration sans valeur sensible.

Vous pouvez utiliser les secrets de Docker Compose ou un mécanisme externe. Vous devez expliquer les limites de la solution retenue, notamment en matière de stockage, de distribution et de contrôle des accès.

**Analyse de vulnérabilités**

Vous devez réaliser une analyse de sécurité des images produites à l'aide d'un outil tel que :

- Trivy.
- Grype.
- Docker Scout.

Votre rapport devra présenter les vulnérabilités détectées, leur niveau de criticité et les mesures prises ou envisagées. On ne demande pas de fixer tous les problèmes de sécurité rencontrés.

**Attendus :**

- Une configuration d'exécution sécurisée.
- Une justification des restrictions appliquées.
- Aucun secret réel dans le dépôt ou les images.
- Un rapport d'analyse des vulnérabilités.
- Une explication des risques résiduels.

### Organiser les réseaux et les communications

Les composants doivent communiquer uniquement avec les services dont ils ont besoin.

Vous devez concevoir une architecture réseau adaptée à votre application.

**Exigences :**

- Créer des réseaux Docker dédiés.
- Séparer les flux lorsque l'architecture le justifie.
- Utiliser la résolution DNS interne de Docker pour communiquer entre services.
- N'exposer sur l'hôte que les ports nécessaires.
- Éviter d'exposer directement les services internes, notamment les bases de données.
- Justifier les règles de communication entre les composants.
- Vérifier que les services peuvent communiquer conformément à l'architecture prévue.

Lorsque votre application comporte plusieurs niveaux, vous devez notamment étudier la séparation entre les services exposés et les services internes.

Vous pouvez intégrer un reverse proxy si cela présente un intérêt pour votre application. Dans ce cas, vous préciserez son rôle dans le routage.

**Attendus :**

- Un schéma des réseaux Docker.
- Une configuration réseau dans Docker Compose.
- Une démonstration des communications nécessaires.
- Une vérification de l'absence d'exposition injustifiée des services internes.

### Gérer les données et leur persistance

Les données importantes ne doivent pas dépendre de la durée de vie d'un conteneur.

Vous devez distinguer les données persistantes, les fichiers de configuration et les données temporaires.

**Exigences :**

- Utiliser des volumes Docker pour les données persistantes lorsque cela est adapté.
- Utiliser les bind mounts principalement pour les besoins de développement ou les cas où ils sont justifiés.
- Identifier les données qui peuvent être supprimées sans conséquence.
- Configurer correctement les permissions et les propriétaires des fichiers.
- Vérifier que les données persistent après la suppression et la recréation des conteneurs.
- Définir une stratégie de sauvegarde.

**Attendus :**

- Une configuration de stockage explicite.
- Une démonstration de persistance après recréation des conteneurs.
- Une sauvegarde exploitable.
- Une justification des choix de stockage.

### Orchestrer l'application avec Docker Compose

L'ensemble des composants doit pouvoir être démarré et administré à partir d'une configuration Docker Compose.

Le fichier Compose constitue le point d'entrée de votre environnement.

**Exigences :**

- Décrire l'ensemble des services nécessaires.
- Déclarer explicitement les réseaux et les volumes.
- Gérer les paramètres de configuration sans les incorporer aux images.
- Prévoir un mécanisme de gestion des secrets.
- Définir des healthchecks pertinents.
- Gérer les dépendances entre services lorsque cela est nécessaire.
- Utiliser les conditions de dépendance adaptées, notamment l'attente de l'état sain d'un service lorsque cela est pertinent.
- Définir des politiques de redémarrage cohérentes.
- Définir des limites de ressources adaptées.
- Utiliser des profils ou des fichiers de surcharge lorsque cela améliore la séparation entre les environnements.
- Prévoir une configuration reproductible pour le démarrage de l'application.

Votre application doit pouvoir être démarrée à partir d'un environnement vierge, sans manipulation manuelle non documentée.

Vous devez également maîtriser les opérations d'administration :

- Démarrer et arrêter la stack.
- Reconstruire les images.
- Recréer un service après une modification.
- Consulter l'état des services.
- Vérifier les healthchecks.
- Supprimer les conteneurs sans supprimer accidentellement les données persistantes.

**Attendus :**

- Un fichier Compose principal fonctionnel.
- Une configuration d'environnement d'exemple.
- Des healthchecks adaptés.
- Des politiques de redémarrage et des limites de ressources justifiées.
- Une procédure de démarrage et d'arrêt reproductible.

### Superviser, diagnostiquer et exploiter l'application

Une application productivisée doit pouvoir être observée et diagnostiquée.

Vous devez mettre en place les mécanismes permettant de détecter les dysfonctionnements et d'en rechercher les causes.

**Journalisation**

- Les applications doivent produire des journaux exploitables.
- Privilégier la sortie standard et la sortie d'erreur pour les logs applicatifs.
- Définir une stratégie de gestion et de rotation des logs.
- Savoir consulter les logs d'un service et les exploiter lors d'un incident.

Vous pouvez étudier une centralisation des journaux avec des outils tels que Loki, Fluentd ou la stack ELK/OpenSearch.

**Supervision**

Vous devez identifier au minimum les indicateurs permettant de suivre :

- L'état des conteneurs.
- La consommation CPU.
- La consommation mémoire.
- L'état de santé des services.
- Les erreurs applicatives.

Les outils Docker natifs, notamment `docker stats`, peuvent être utilisés. Il n'est pas demandé d'utiliser une solution complète avec Prometheus, Grafana ou cAdvisor.

**Gestion des processus**

Vous devez vérifier que les processus applicatifs sont correctement gérés dans les conteneurs.

Vous devez notamment prendre en compte :

- Le fonctionnement du processus PID 1.
- La transmission des signaux.
- La gestion de l'arrêt propre de l'application.
- Les délais d'arrêt et le comportement en cas d'arrêt forcé.

**Diagnostic d'incident**

Vous devez préparer et réaliser au moins un scénario d'incident reproductible.

Exemples :

- Un service dépendant est indisponible.
- Une variable d'environnement nécessaire est absente.
- Un problème de résolution DNS empêche une communication.
- Un volume présente des permissions incorrectes.
- Un conteneur dépasse une limite de ressources.
- Un healthcheck échoue.

Pour cet incident, vous devrez démontrer votre démarche de diagnostic et la résolution du problème.

Vous devrez notamment savoir utiliser les commandes adaptées, telles que :

- `docker ps`
- `docker logs`
- `docker inspect`
- `docker stats`
- `docker network inspect`
- `docker exec`
- `docker volume inspect`

**Attendus :**

- Des logs exploitables.
- Des healthchecks fonctionnels.
- Des indicateurs de supervision pertinents.
- Un scénario d'incident documenté.
- Une démonstration de diagnostic et de résolution.

### Maîtriser le cycle de vie des images et de l'application

La productivisation ne s'arrête pas au premier déploiement.

Vous devez définir comment votre application et ses images seront maintenues dans le temps.

**Exigences :**

- Définir une stratégie de versionnement des images.
- Éviter l'utilisation de tags flottants tels que `latest` comme seule référence de déploiement.
- Expliquer comment reconstruire une image après une modification du code ou des dépendances.
- Prévoir une procédure de mise à jour des images de base et des dépendances.
- Réaliser une nouvelle construction après une modification de l'application.
- Vérifier que les données persistantes sont conservées lors d'une mise à jour.
- Définir une procédure de retour à une version précédente lorsque cela est possible.
- Expliquer comment les vulnérabilités détectées seront prises en compte dans les mises à jour.

Vous devez notamment démontrer qu'une modification de l'application peut être déployée sans reconstruire manuellement l'ensemble de l'environnement ni perdre les données persistantes.

**Bonus: Traçabilité et intégrité**

Le but est de produire un inventaire des composants et des images utilisées.

Lorsque cela est possible avec les outils retenus, vous pourrez compléter cet inventaire par :

- Un SBOM (Software Bill of Materials).
- Des attestations de provenance de build.
- Une signature d'image.
- Une vérification de l'intégrité de l'image avant son utilisation.

Des outils tels que Syft, Trivy, BuildKit et Cosign peuvent être utilisés.

**Attendus :**

- Une stratégie de versionnement.
- Une procédure de mise à jour.
- Une démonstration de reconstruction et de redéploiement.
- Une procédure de retour arrière documentée.
- Un SBOM ou un inventaire équivalent des composants.

### **Bonus : Orchestrer l'application sur Kubernetes**

À partir de votre application dockerisée et fonctionnelle avec Docker Compose, vous pouvez réaliser un déploiement Kubernetes afin de découvrir les différences entre l'orchestration avec Compose et celle avec Kubernetes.

**Travail demandé :**

- Créer les manifestes Kubernetes nécessaires au déploiement de votre application :
  - `Deployment` pour les composants applicatifs ;
  - `Service` pour permettre les communications entre les composants ;
  - `ConfigMap` pour les paramètres de configuration non sensibles ;
  - `Secret` pour les informations sensibles ;
  - `PersistentVolumeClaim` pour les données persistantes lorsque nécessaire.
- Configurer les variables d'environnement et les montages de volumes.
- Définir les sondes de disponibilité et de vivacité (`readinessProbe` et `livenessProbe`).
- Définir des demandes et limites de ressources CPU et mémoire (`requests` et `limits`).
- Configurer l'exposition de l'application à l'extérieur du cluster à l'aide d'un `Service` de type `NodePort` (hors scope : utiliser un `Ingress` ou une `Gateway`).
- Déployer l'application sur un cluster local (par exemple, Docker Desktop).
- Vérifier le bon fonctionnement de l'application et la communication entre les composants.
- Démontrer la persistance des données après la suppression et la recréation d'un Pod.
- Consulter les logs et l'état des ressources Kubernetes.
- Documenter les commandes permettant de déployer, vérifier et supprimer l'application.

**Livrables supplémentaires :**

- Un répertoire `k8s/` contenant les manifestes YAML.
- Une documentation décrivant la procédure de déploiement.
- Un schéma de l'architecture Kubernetes.
- Une courte comparaison entre Docker Compose et Kubernetes : gestion des services, réseau, stockage, configuration, supervision et mécanismes de redémarrage.

**Critère de validation :** l'application doit être accessible et fonctionnelle sur le cluster Kubernetes, avec ses données persistantes et ses composants correctement configurés.

## Livrables attendus

Le rendu doit permettre à une personne extérieure de comprendre, construire, démarrer, administrer et maintenir votre application sans avoir à deviner les étapes nécessaires.

Vous devez fournir un dépôt Git contenant au minimum :

| Livrable | Contenu attendu |
|---|---|
| `README.md` | Présentation de l'application, architecture, prérequis, procédure de démarrage et d'administration |
| Schéma d'architecture | Composants, communications, réseaux et stockage |
| `Dockerfile` | Un Dockerfile par composant conteneurisé |
| `.dockerignore` | Exclusion des fichiers inutiles à la construction |
| `compose.yaml` | Définition des services, réseaux, volumes et paramètres d'exécution |
| `.env.example` | Exemple de configuration sans secret réel |
| `k8s/` | Répertoire de manifests Kubernetes |
| Scripts éventuels | Construction, sauvegarde, restauration ou opérations répétitives |
| Rapport de sécurité | Résultats du scan de vulnérabilités et mesures prises |
| SBOM ou inventaire (bonus) | Composants et dépendances présents dans les images |
| Documentation d'exploitation | Logs, supervision, diagnostic, sauvegarde, restauration et mise à jour |

Les fichiers de configuration, scripts et documentations doivent être versionnés dans le dépôt.

Les données sensibles, les fichiers `.env` contenant des valeurs réelles, les sauvegardes contenant des données confidentielles et les artefacts inutiles ne doivent pas être intégrés au dépôt.

## Critères de validation

Le projet sera considéré comme fonctionnel si une personne disposant de Docker et de Docker Compose / Kubernetes peut, à partir du dépôt :

1. Comprendre l'architecture de l'application.
2. Construire les images.
3. Démarrer l'ensemble des services avec une commande documentée.
4. Utiliser l'application.
5. Vérifier l'état de santé des services.
6. Vérifier les communications entre composants.
7. Constater la persistance des données après recréation des conteneurs.
8. Réaliser une sauvegarde et restaurer les données.
9. Consulter les logs et les indicateurs de fonctionnement.
10. Diagnostiquer et résoudre un incident documenté.
11. Mettre à jour l'application sans perte des données persistantes.

La simple présence de Dockerfile et d'un fichier Compose ne suffit donc pas à valider le projet. Les fonctionnalités annoncées doivent être testées et démontrées.

Il est recommandé de ne pas attendre la fin du projet pour intégrer les exigences de sécurité et d'exploitation.

La validation technique prime sur la quantité de fichiers produits. Une fonctionnalité simple, correctement configurée, justifiée et démontrée sera mieux valorisée qu'une configuration complexe dont le fonctionnement n'est pas maîtrisé.

## Démonstration finale

Vous devrez être en mesure de présenter votre réalisation et de démontrer son fonctionnement.

La démonstration devra notamment couvrir :

- La construction des images et l'utilisation du cache.
- Le démarrage de l'application avec Docker Compose.
- L'architecture réseau et les communications entre services.
- Les mesures de sécurité appliquées.
- La persistance des données.
- La consultation des logs et des indicateurs de supervision.
- Le diagnostic d'un incident.
- La mise à jour de l'application sans perte de données.

Vous devrez être capables de justifier vos choix techniques et d'expliquer les compromis réalisés.

