---
title: "Comment modifier les ressources d'un cluster Redis"
sidebar_position: 2
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# Comment modifier les ressources d'un cluster Redis

Ce guide explique comment ajuster un cluster Redis existant depuis la [console Hikube](https://console.hikube.cloud) : préconfiguration (CPU et mémoire), taille du volume, nombre de réplicas, version, accès externe et authentification.

## Prérequis

- Un cluster **Redis** existant dans votre projet
- Des quotas de projet suffisants pour la nouvelle configuration
- Pour l'onglet **API** : une clé d'API `admin` du projet et les variables `HIKUBE_API`, `HIKUBE_API_KEY` et `PROJECT_ID` (voir [Préparer l'environnement](../../../../api/quick-start.md#environnement)) ; les exemples utilisent `curl` et `jq`

## Ce qui est modifiable

| Paramètre | Modifiable après création |
|-----------|---------------------------|
| **Version Redis** | Oui, vers une version supérieure uniquement |
| **Préconfiguration** | Oui |
| **Taille du volume (Go)** | Oui, à la hausse uniquement |
| **Accès externe** | Oui |
| **Authentification requise** | Oui |
| **Nombre de réplicas** | De 2 à 8 pour un cluster. Un standalone (1 réplica) le reste : « Le mode ne peut pas être modifié après création » |

Pour passer d'un standalone à un cluster, ou l'inverse, créez un nouveau cluster ou [contactez le support](mailto:support@hidora.io).

## Étapes

<Tabs groupId="interface">
<TabItem value="console" label="Console" default>

### 1. Ouvrir le formulaire de modification

1. Ouvrez **DB & Messaging** → **Redis**.
2. Ouvrez le cluster, puis cliquez sur **Modifier** (ou utilisez **Actions** → **Modifier** dans la liste).

La page **Modifier le cluster** affiche la carte **Paramètres du cluster** et l'impact sur les quotas du projet, qui compte aussi les trois sentinelles à la taille de la préconfiguration.

### 2. Ajuster les paramètres

- **Préconfiguration** : choisissez un preset supérieur si la mémoire est saturée. La mémoire du preset borne le volume de données que Redis peut garder en mémoire. Un cluster créé avec un ancien preset (`small`, `medium`…) le conserve tant que vous n'en choisissez pas un autre.
- **Taille du volume (Go)** : « La taille de stockage allouée à chaque nœud du cluster ». Saisissez une taille au moins égale à la taille actuelle.
- **Version Redis** : `8 (Latest)` ou `7`. Le formulaire propose les deux versions, mais seule la version actuelle ou une version supérieure est acceptée : sur un cluster en `8`, ne choisissez pas `7`.
- **Nombre de réplicas** : sur un cluster, choisissez de 2 à 8 nœuds. Le champ est grisé sur un standalone.
- **Accès externe** : « Autoriser l'accès au cluster depuis l'extérieur du réseau privé ».
- **Authentification requise** : « Activer la protection par mot de passe ».

### 3. Enregistrer

Cliquez sur **Enregistrer les modifications**. Le message « Modifications enregistrées » confirme la prise en compte.

Une version inférieure ou une taille de volume réduite est refusée : la console affiche « Une erreur est survenue lors de la mise à jour du cluster. », suivi de la raison renvoyée par l'API (codes `120203` pour la version, `120204` pour le volume).

Un changement de l'**Authentification requise** ne s'applique aux serveurs Redis qu'après un redémarrage du cluster. Après l'enregistrement, la console propose de redémarrer : confirmez avec **Redémarrer**, ou cliquez sur **Plus tard** et redémarrez depuis le bandeau **Redémarrage requis** de la page du cluster. Voir [Redémarrer un cluster](./restart-cluster.md).

:::warning
Désactiver l'authentification sur un cluster exposé au réseau public rend vos données accessibles à quiconque connaît l'adresse. Conservez l'authentification activée.
:::

</TabItem>
<TabItem value="api" label="API">

### 1. Lire la configuration actuelle

```bash
curl -sS "$HIKUBE_API/redis/v1alpha1/projects/$PROJECT_ID/clusters/democache" \
  -H "X-Hikube-Api-Key: $HIKUBE_API_KEY" | jq '{version, preset, size, replicas, external, authEnabled}'
```

### 2. Envoyer la nouvelle configuration

`PATCH /redis/v1alpha1/projects/{projectId}/clusters/{name}` est une [mise à jour partielle](../../../../api/overview.md#mises-a-jour-partielles) : seuls les champs envoyés changent, et l'accès externe comme l'authentification restent tels quels s'ils sont absents. Par exemple, pour passer en `s1.medium` avec un volume de 20 Go :

```bash
curl -sS -X PATCH "$HIKUBE_API/redis/v1alpha1/projects/$PROJECT_ID/clusters/democache" \
  -H "X-Hikube-Api-Key: $HIKUBE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"preset": "s1.medium", "size": 20}'
```

- `version` : `v7` ou `v8` ;
- `preset` : une préconfiguration proposée par `GET /redis/v1alpha1/presets`, qui donne aussi son CPU et sa mémoire ;
- `size` : taille du volume de chaque nœud, en Go ;
- `replicas` : de `2` à `8` pour un cluster ; l'API refuse de passer d'un nœud unique au mode cluster, ou l'inverse (code `120201`).

La réponse décrit le cluster mis à jour. Un changement de `authEnabled` ne s'applique aux serveurs qu'après un redémarrage : `restartRequired` vaut `true` jusqu'à l'appel de `POST /redis/v1alpha1/projects/{projectId}/clusters/{name}/restart` (voir [Redémarrer un cluster](./restart-cluster.md)).

:::warning
Désactiver l'authentification sur un cluster exposé au réseau public rend vos données accessibles à quiconque connaît l'adresse. Conservez `"authEnabled": true`.
:::

</TabItem>
</Tabs>

## Vérification

- La page du cluster, section **Général**, affiche la nouvelle **Version** et la nouvelle **Taille**.
- Depuis un client, contrôlez la mémoire disponible :

```bash
redis-cli -h <hôte> -p 6379 INFO memory | grep -E 'used_memory_human|maxmemory_human'
```

## Pour aller plus loin

- [Configurer la haute disponibilité](./configure-ha.md)
- [Renouveler le mot de passe](./rotate-password.md)
- [Redémarrer un cluster](./restart-cluster.md)
