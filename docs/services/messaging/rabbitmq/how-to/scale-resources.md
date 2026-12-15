---
title: "Comment modifier la configuration d'un cluster"
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# Comment modifier la configuration d'un cluster RabbitMQ

Ce guide explique quels paramètres d'un cluster RabbitMQ peuvent être modifiés après sa création depuis la [console Hikube](https://console.hikube.cloud), et comment procéder.

## Prérequis

- Un **cluster RabbitMQ** créé dans votre projet
- Un quota de projet suffisant si vous augmentez la préconfiguration, la taille du disque ou le nombre de réplicas
- Pour l'onglet **API** : une clé d'API `admin` du projet et les variables `HIKUBE_API`, `HIKUBE_API_KEY` et `PROJECT_ID` (voir [Préparer l'environnement](../../../../api/quick-start.md#environnement)) ; les exemples utilisent `curl` et `jq`

## Paramètres modifiables

| Paramètre | Modifiable après création | Remarque |
|-----------|---------------------------|----------|
| **Version RabbitMQ** | Oui | Version actuelle et versions supérieures parmi 4.2, 4.1, 4.0, 3.13 |
| **Taille du disque (Go)** | Oui | Capacité par nœud, à la hausse uniquement, dans la limite du quota de stockage du projet |
| **Accès externe** | Oui | Voir [Configurer l'accès externe](./configure-external-access.md) |
| **Préconfiguration (Preset)** | Oui | CPU et mémoire de chaque nœud ; les instances redémarrent |
| **Nombre de réplicas** | De 2 à 8 pour un cluster | Un standalone (1 réplica) le reste : « Le mode ne peut pas être modifié après création » |

## Étapes

<Tabs groupId="interface">
<TabItem value="console" label="Console" default>

### 1. Ouvrir le formulaire de modification

1. Dans le menu **DB & Messaging** → **RabbitMQ**, cliquez sur le cluster.
2. Cliquez sur **Modifier**. Vous pouvez aussi ouvrir le menu d'actions du cluster dans la liste et choisir **Modifier**.

La page **Modifier RabbitMQ** affiche la carte **Paramètres du cluster**. Le champ **Nombre de réplicas** y est grisé sur un standalone.

### 2. Ajuster les paramètres

- **Version RabbitMQ** : sélectionnez la version cible. Le formulaire ne propose que la version actuelle et les versions supérieures.
- **Préconfiguration (Preset)** : choisissez la nouvelle taille (CPU et mémoire de chaque nœud).
- **Taille du disque (Go)** : saisissez la nouvelle capacité par nœud. La taille ne peut qu'augmenter : une valeur inférieure affiche « La taille du disque ne peut pas être réduite : N Go minimum. » et n'est pas enregistrée.
- **Nombre de réplicas** : sur un cluster, choisissez de 2 à 8 nœuds. Le champ est grisé sur un standalone.
- **Accès externe** : activez ou désactivez l'interrupteur.

:::warning Changement de version ou de préconfiguration
Quand vous changez la version ou la préconfiguration, l'avertissement « Les instances du cluster vont redémarrer » s'affiche. Une version mise à niveau ne peut plus être abaissée. Le changement de version recrée les nœuds RabbitMQ un par un : avec un seul réplica, le cluster est indisponible pendant le redémarrage (de l'ordre d'une à deux minutes) et les clients doivent se reconnecter. Les adresses des zones **Interne** et **Externe** ne changent pas. Testez le changement de version sur un cluster hors production avant de l'appliquer à un cluster de production, et vérifiez la compatibilité de vos clients avec la version cible.
:::

### 3. Enregistrer

Cliquez sur **Sauvegarder**. Le message « Cluster mis à jour » confirme que les paramètres ont été appliqués et la console revient à la page de détail.

Si le quota du projet ne permet pas la nouvelle configuration, le bouton **Sauvegarder** reste inactif.

</TabItem>
<TabItem value="api" label="API">

### 1. Lire la configuration actuelle

```bash
curl -sS "$HIKUBE_API/rabbitmq/v1alpha1/projects/$PROJECT_ID/clusters/rabbitdemo" \
  -H "X-Hikube-Api-Key: $HIKUBE_API_KEY" | jq '{version, size, external, replicas, preset}'
```

### 2. Envoyer la nouvelle configuration

`PATCH /rabbitmq/v1alpha1/projects/{projectId}/clusters/{name}` est une [mise à jour partielle](../../../../api/overview.md#mises-a-jour-partielles) : seuls les champs envoyés changent, et l'accès externe reste tel quel s'il est absent. Par exemple, pour passer en `s1.medium` avec un disque de 20 Go :

```bash
curl -sS -X PATCH "$HIKUBE_API/rabbitmq/v1alpha1/projects/$PROJECT_ID/clusters/rabbitdemo" \
  -H "X-Hikube-Api-Key: $HIKUBE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"preset": "s1.medium", "size": 20}'
```

- `version` : `v3.13`, `v4.0`, `v4.1` ou `v4.2` ; une version inférieure à la version actuelle est refusée (code `140203`) ;
- `preset` : une préconfiguration de `GET /rabbitmq/v1alpha1/presets` ; un changement redémarre les instances ;
- `size` : taille du disque de chaque nœud, en Go ; comme dans la console, elle ne peut qu'augmenter : une taille inférieure est refusée (code `140204`) ;
- `replicas` : de `2` à `8` pour un cluster ; l'API refuse de passer d'un nœud unique à plusieurs nœuds, ou l'inverse (code `140201`).

La réponse décrit le cluster mis à jour. Le changement de version ou de préconfiguration a les mêmes effets que depuis la console (voir l'avertissement de l'onglet **Console**).

</TabItem>
</Tabs>

## Passer d'un standalone à un cluster

Le mode est fixé à la création. Deux possibilités :

- **Créer un nouveau cluster** avec la configuration voulue, recréer les vhosts et utilisateurs, puis basculer vos applications ;
- **Contacter le support** : ce changement n'est pas proposé dans la console ; [contactez le support](mailto:support@hidora.io).

:::warning Réduire le nombre de nœuds
Avant de réduire le nombre de réplicas d'un cluster RabbitMQ, [contactez le support](mailto:support@hidora.io). Les nœuds retirés peuvent héberger des queues.
:::

## Vérification

Sur la page de détail du cluster, la section **Informations générales** affiche la **Version** et la **Taille du volume** mises à jour, et la section **Connexion** l'état de l'**Accès externe**.

## Pour aller plus loin

- [Concepts](../concepts.md) : modes de déploiement et préconfigurations
- [Gérer les vhosts et utilisateurs](./manage-vhosts-users.md)
