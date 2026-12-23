---
title: Hikube API v1.10.0
authors: [hikube]
tags: [release]
---

Dans cette version, la licence Windows d'une instance suit celle de son disque système. Les changements annoncés avec la v1.9.0 pour les instances Windows créées depuis une image personnalisée prennent effet.

<!-- truncate -->

## Ajouté

- **Instances VM** — Les réponses contiennent `windowsLicense` : `hikube` pour la licence fournie par Hikube, `byol` pour votre propre licence ou un Windows dont la licence n'a jamais été déclarée, vide sinon.

## Modifié

- **Instances VM** — Une instance créée sur un disque Windows importé et déclaré `hikube` utilise la licence fournie par Hikube, facturée par vCPU. Avec `byol`, ou sans déclaration, la licence n'est pas facturée.

- **Instances VM** — Remplacer le disque système d'une instance arrêtée peut changer sa licence, donc sa facturation, au démarrage suivant. Un disque Linux à la place d'un disque Windows met fin à la licence.

- **Instances VM** — Quand une création indique à la fois une image et un disque système existant, c'est le disque qui décide de la licence.

- **Instances VM** — Les nouvelles instances Windows importées ont une puce TPM et des variables UEFI persistantes, comme celles du catalogue.

- **Instances VM** — À la modification d'une instance, un type d'instance trop petit pour elle est refusé avec le nouveau code 20118. Le message donne le minimum.

## Corrigé

- **Instances VM** — Après le remplacement du disque système d'une instance Windows, le script d'initialisation généré par Hikube n'est plus renvoyé par l'API.

:::note Instances existantes
Cette version ne change ni la licence ni la facturation des instances déjà créées.
:::

:::tip Vous utilisez votre propre licence ?
Envoyez `byol` dans `windowsLicense` à la création du disque. Créer un disque depuis une image personnalisée Windows sans ce champ reste accepté pour l'instant, et sera refusé dans une prochaine version.
:::
