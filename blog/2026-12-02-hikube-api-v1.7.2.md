---
title: Hikube API v1.7.2
authors: [hikube]
tags: [release]
---

Cette version corrective liste les instances attachées à un sous-réseau, avec leur adresse. Les plans de sauvegarde restent en place pendant les opérations de maintenance de la plateforme, et la description du champ `status` donne la liste fermée de ses valeurs.

<!-- truncate -->

## Ajouté

- **Réseau** — `GET /network/v1alpha1/projects/{projectId}/vpcs/{vpcName}/subnets/{subnetName}/members` liste les membres d'un sous-réseau : pour chaque instance attachée, son identifiant, son nom et son adresse IPv4 sur ce sous-réseau. L'adresse reste vide tant que l'instance est arrêtée ou démarre. La liste est paginée (100 éléments par défaut, 500 au plus) et triée par nom.

## Modifié

Ces changements modifient un comportement existant de l'API.

- **Statut des ressources** — Le champ `status` des buckets, disques, instances, clusters Kubernetes, bases managées, VPC et projets déclare désormais la liste fermée de ses valeurs dans la description OpenAPI. Les valeurs ne changent pas. Une nouvelle valeur sera annoncée dans le changelog avant d'être renvoyée.

## Corrigé

- **Sauvegardes** — Un plan de sauvegarde pouvait disparaître pendant une opération de maintenance de la plateforme. Les plans restent désormais en place.

- **Instances VM** — Une instance dont la machine virtuelle n'est pas encore lisible renvoie le statut `unknown` au lieu d'une chaîne vide.

- **Autorisation** — Un identifiant de projet ou d'organisation mal formé est refusé avec une erreur 403 au lieu d'une erreur 500. Sans droit sur une organisation suspendue, la réponse est désormais la même erreur 403 que pour une organisation inconnue.
