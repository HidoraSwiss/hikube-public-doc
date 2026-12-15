---
title: Hikube API v1.8.0
authors: [hikube]
tags: [release]
---

Cette version permet de créer un disque comme copie d'un disque du projet, de lire la consommation valorisée d'un projet sur un mois, et de connaître les adresses publiques d'un cluster Kubernetes. Les listes de ressources peuvent désormais être lues page par page.

<!-- truncate -->

## Ajouté

- **Disques** — `POST /disk/v1alpha1/projects/{projectId}/disks` accepte `data.disk.name` pour créer un disque comme copie d'un disque du même projet, à la place de `data.image`. La copie garde le système d'exploitation et le chiffrement de sa source ; son mode de réplication est celui demandé. Elle peut être plus grande que sa source, jamais plus petite : sans `size`, elle prend la taille de la source (plus 1 Gio pour chiffrer la copie d'un disque en clair). Pendant la copie, le disque est `provisioning` puis `downloading` avec `downloadProgress`, et il occupe deux fois sa taille du quota de stockage du projet. Nouveaux codes d'erreur : 30106 (image et disque envoyés ensemble, ou nom invalide), 30107 (disque source introuvable dans le projet), 30203 (disque source monté par une instance démarrée : l'arrêter d'abord), 30204 (disque source pas prêt), 30205 (disque source en cours de suppression), 30206 (disque source déjà en cours de copie).

- **Instances VM** — Une instance ne démarre pas tant qu'un de ses disques est en cours de copie : la création, le démarrage et le redémarrage renvoient le code 20211, et réussissent une fois la copie prête.

- **Facturation** — `GET /billing/v1alpha1/projects/{projectId}/usage?currency=CHF&period=2026-12` renvoie la consommation d'un projet au prix du catalogue sur un mois calendaire (UTC) : un total, un montant par catégorie (instances, bases de données, Kubernetes, GPU, licences, réseau, stockage bloc, stockage objet) et une ligne par ressource. Pour le mois en cours, la réponse donne aussi une projection à la fin du mois au rythme de la dernière heure. Ce n'est pas une facture : aucun forfait, remise ni frais n'est appliqué. `currency` vaut `CHF` ou `EUR` ; `period` est vide pour le mois en cours, et couvre au plus les 12 derniers mois, à partir de novembre 2026. Nouveaux codes d'erreur : 170101 (période invalide) et 170500 (consommation momentanément indisponible).

- **Kubernetes** — Un cluster renvoie `loadBalancers` : une entrée par Service de type LoadBalancer créé dans le cluster, avec son adresse IPv4 publique, son namespace, son nom et ses ports. Une adresse reste la même tant que son Service existe.

- **Pagination** — Les listes de clusters Kubernetes, de buckets et de leurs utilisateurs, de VPC et de sous-réseaux, de bases managées (PostgreSQL, MariaDB, MongoDB, Redis, RabbitMQ) et de leurs utilisateurs, bases et vhosts acceptent `pageSize` (500 au plus) et `pageToken`, et renvoient `nextPageToken`. Sans aucun de ces paramètres, la liste entière est renvoyée comme avant.

## Modifié

- **Facturation** — Les prix du stockage objet s'entendent par gigaoctet décimal (10⁹ octets) stocké, ceux des licences par vCPU de l'instance. Les montants ne changent pas : seules les descriptions sont précisées.

## Retiré

- **Instances VM** — L'image openSUSE Leap 15.6, en fin de vie, n'est plus proposée à la création. Les instances existantes continuent de fonctionner. Utiliser openSUSE Leap 16.0 pour les nouvelles instances.
