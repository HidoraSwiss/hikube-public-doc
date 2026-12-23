---
title: Hikube API v1.9.0
authors: [hikube]
tags: [release]
---

Cette version permet de déclarer la licence Windows d'un disque, de chiffrer au repos les bases de données managées et les clusters Kubernetes, et d'annoncer un cluster Kubernetes prêt seulement quand ses nœuds l'ont rejoint. Elle annonce aussi des changements à venir pour les instances Windows créées depuis une image personnalisée.

<!-- truncate -->

## Ajouté

- **Disques** — `POST /disk/v1alpha1/projects/{projectId}/disks` accepte `windowsLicense` pour un disque créé depuis une image personnalisée Windows : `hikube` pour la licence fournie par Hikube, `byol` si vous détenez votre propre licence. Une image Windows du catalogue est toujours `hikube`. Une copie garde la licence de sa source. Nouveau code d'erreur : 30110 (valeur inconnue, disque qui n'est pas Windows, ou `byol` sur une image du catalogue).

- **Disques** — Les réponses contiennent `os` (`linux`, `windows`, ou vide pour un disque de données) et `windowsLicense`. Un disque Windows dont la licence n'a jamais été déclarée se lit `hikube` ; cela ne change rien à sa facturation.

- **Bases de données** — PostgreSQL, MariaDB, MongoDB, Redis et RabbitMQ acceptent `encrypted` à la création, pour chiffrer leur stockage au repos. Le choix est définitif : l'envoyer dans une mise à jour renvoie une erreur.

- **Kubernetes** — `encrypted`, à la création d'un cluster, chiffre au repos les disques de ses nœuds et, par défaut, les volumes créés sans classe de stockage. Le choix est définitif (code 70210 en mise à jour).

- **Kubernetes** — Chaque groupe de nœuds renvoie `joinedNodes`, le nombre de nœuds qui ont rejoint le cluster. À lire seulement quand `joinedNodesKnown` vaut `true`.

## Modifié

- **Kubernetes** — Un cluster n'est `ready` qu'une fois le nombre minimum de nœuds de chaque groupe atteint et ses composants essentiels installés. Avant cela, il est `provisioning`, puis `error` si la situation dure. `statusDetail.reason` en donne la cause : `nodes_not_joined`, `nodes_replacing` ou `addon_failed`. Un cluster sans aucun nœud, jusqu'ici annoncé `ready`, ne l'est donc plus.

## Corrigé

- **Facturation** — La consommation d'un projet pouvait être sous-estimée quand la taille d'une ressource avait changé pendant le mois. Elle est désormais calculée jour par jour.

- **Sauvegardes** — Une instance restaurée peut de nouveau être modifiée après la restauration. La correction s'applique aux restaurations lancées à partir de cette version.

- **Instances VM** — Une instance qui démarre pour la première fois n'est plus annoncée `stopped` pendant un court instant.

## Déprécié

- **Disques** — Créer un disque depuis une image personnalisée Windows sans `windowsLicense` reste accepté pour l'instant, et sera refusé dans une prochaine version. Envoyez dès maintenant `hikube` ou `byol`.

:::warning Changements à venir pour les instances Windows
Dans une prochaine version, la licence d'une instance suivra celle de son disque système :

- une instance démarrée sur un disque importé et déclaré `hikube` utilisera la licence fournie par Hikube, et celle-ci sera facturée. Avec `byol`, ou sans déclaration, elle ne le sera pas ;
- remplacer le disque système d'une instance arrêtée pourra changer sa licence, donc sa facturation, au démarrage suivant ;
- quand une création indique à la fois une image et un disque système existant, c'est le disque qui décidera de la licence, et non plus l'image ;
- les instances Windows importées recevront une puce TPM et des variables UEFI persistantes, comme celles du catalogue ;
- un type d'instance trop petit pour Windows sera refusé à la mise à jour.

Si vous utilisez votre propre licence, déclarez `byol` à la création de vos disques.
:::
