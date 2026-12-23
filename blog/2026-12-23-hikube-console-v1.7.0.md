---
title: Hikube Console v1.7.0
authors: [hikube]
tags: [release]
---

Cette version permet de chiffrer au repos les bases de données managées et les clusters Kubernetes, de choisir la licence Windows d'un disque, et explique pourquoi un cluster Kubernetes n'est pas prêt.

<!-- truncate -->

## Ajouté

- **Bases de données et Kubernetes** — L'option **Activer le chiffrement au repos (LUKS)** des assistants de création chiffre les données d'une base PostgreSQL, MariaDB, MongoDB, Redis ou RabbitMQ. Pour un cluster Kubernetes, elle chiffre les disques des nœuds et, par défaut, les volumes créés sans classe de stockage. Elle ne peut pas être modifiée après la création.

- **Disques** — Pour une image personnalisée, l'assistant demande le **Système de l'image**, Linux ou Windows, puis la **Licence Windows** : **Licence Hikube** ou **Votre propre licence**. Le système et la licence d'un disque s'affichent ensuite sur sa page.

- **Kubernetes** — Quand un cluster n'est pas prêt, la liste et la page du cluster en donnent la cause, par exemple **Nœuds en attente** ou **Quota atteint**, et la marche à suivre.

## Modifié

- **Kubernetes** — Le nombre de nœuds affiché est celui des nœuds qui ont réellement rejoint le cluster, avec la plage d'autoscaling, au lieu de la somme des minimums.

## Corrigé

- **Lisibilité** — Les textes trop pâles du thème clair sont plus lisibles, sur le tableau de bord, dans la barre latérale et dans les menus.

- **Création de ressources** — Les pages de création ne défilent plus dans le vide sous leur contenu.
