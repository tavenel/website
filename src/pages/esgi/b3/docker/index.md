---
title:   Tom Avenel - B3 Conteneurs
layout: '@layouts/BaseLayout.astro'
---

#   Conteneurisation avancée

## Présentation du module

### 🎯 Objectifs du module

- Concevoir et optimiser des images Docker pour des environnements de production.
- Appliquer les bonnes pratiques de sécurité dans la construction et l'exécution des conteneurs.
- Mettre en œuvre une architecture multi-conteneurs en maîtrisant les mécanismes de réseau et de stockage.
- Déployer et configurer des applications multi-services avec Docker Compose.
- Exploiter, superviser et diagnostiquer un environnement conteneurisé.

### Contenu

- Rappels sur l'architecture Docker et audit d'une solution existante.
- Construction et optimisation avancées des images : multi-stage builds, BuildKit, cache et registries.
- Sécurité des conteneurs : utilisateurs, privilèges, isolation, secrets et analyse des vulnérabilités.
- Gestion avancée des réseaux et des mécanismes de stockage : segmentation, communication interconteneurs, volumes et persistance.
- Déploiement et administration d'applications multi-services avec Docker Compose.
- Exploitation et diagnostic : logs, monitoring, healthchecks et gestion des incidents.
- Validation et durcissement d'une architecture conteneurisée.

### Prérequis

- Utiliser les principales commandes Docker (run, build, exec, logs, ps, inspect).
- Écrire un Dockerfile simple.
- Construire et exécuter une image.
- Utiliser des volumes et des réseaux Docker simples.
- Comprendre le principe d'une application composée de plusieurs services.

### 📅 Déroulé

- Module de 9H
- Évaluation : Projet (soutenance)

## Rappels

- [Cheatsheet commandes Docker®, Dockerfile & Docker Compose](/docker/cheatsheet)
- [TP Introduction à l'usage de conteneurs Docker®](/docker/tp) : l'objectif de ce TP est de se familiariser avec les concepts de base de Docker® - installation du Docker® Engine, création d'images, récupération d'images existantes depuis le Docker® Hub, création de conteneur depuis une image.
- [TP Gestion de services applicatifs avec docker-compose](/docker/tp-docker_compose) : l'objectif de ce TP est d'utiliser une technologie de conteneurs pour isoler une application en plusieurs composants. L'application sera déployée automatiquement dans un environnement docker-compose.
- [TP Conteneurisation d'une application multi-composants](/docker/tp-app) : Comment conteneuriser une petite application fullstack afin de faciliter son déploiement.

## Documents de cours

- [🤓 Cours Docker avancé](/docker/cours)
- [  TP Build avec buildx et BuildKit](/docker/tp-buildkit) : l'objectif de ce TP est de découvrir BuildKit, un builder moderne pour Docker.
- [🤓 Cours d'initiation à Kubernetes](/k8s/cours-mini) et [🤓 Cheatsheet Kubernetes®](/k8s/cheatsheet)
- [󱃾  TP : Premiers pas avec Kubernetes](/k8s/tp-intro) : l'objectif de ce TP est de découvrir Kubernetes® à travers Minikube, une installation (très) simplifiée pour tester Kubernetes sur un seul serveur.
- [󱃾  TP Création de manifestes et déploiement d'une application containerisée avec kubectl](/k8s/tp-appli) : Exemple de création de manifestes et déploiement Kubernetes avec `kubectl` étape par étape, basé sur une mini-application à 2 services + 1 SGBDR containerisé.

## 🏆 Projet noté

Le but de ce projet est de productiviser une application multi-composants avec Docker.

- [📄 Sujet](/docker/projet-prod)

## 🚀 Pour aller plus loin

- 󱃾  Learn Kubernetes Basics: Tutoriels officiels pour débuter avec Kubernetes : <https://kubernetes.io/docs/tutorials/kubernetes-basics/>
- Voir les autres ressources du [  cours sur Docker](/docker) et du [󱃾  cours sur Kubernetes](/k8s).
