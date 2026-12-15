---
title: "Comment copier un disque"
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# Comment copier un disque

Une **copie** est un nouveau disque avec le contenu d'un disque du même projet, qui reste intact. Elle sert par exemple à tester une mise à jour sur une copie des données, ou à chiffrer un disque en clair et à changer sa réplication, deux options fixées à la création.

## Prérequis

- Un **disque** au statut **Prêt**, ou attaché à une VM **arrêtée**
- Un quota de stockage disponible d'au moins **deux fois la taille de la copie** : le disque occupe le double de sa taille pendant la copie, puis revient à sa taille
- Pour l'onglet **API** : une clé d'API `admin` du projet et les variables `HIKUBE_API`, `HIKUBE_API_KEY` et `PROJECT_ID` (voir [Préparer l'environnement](../../../../api/quick-start.md#environnement)) ; les exemples utilisent `curl` et `jq`

## Ce que la copie reprend

| Élément | Sur la copie |
|---------|--------------|
| **Contenu** | Identique à celui du disque copié |
| **Taille** | Au moins celle du disque copié, plus 1 Gio pour chiffrer la copie d'un disque en clair |
| **Chiffrement** | Imposé si le disque copié est chiffré ; au choix sinon |
| **Réplication** | Au choix, quelle que soit celle du disque copié |

## Étapes

### 1. Arrêter la VM qui utilise le disque

Un disque monté par une VM démarrée ne peut pas être copié. Si **Attaché à** indique une VM, arrêtez-la d'abord. Il n'est pas nécessaire de détacher le disque.

### 2. Créer la copie

<Tabs groupId="interface">
<TabItem value="console" label="Console" default>

1. Ouvrez **Infrastructure** → **Disques**. Dans le menu d'actions du disque, choisissez **Copier**, ou ouvrez sa page et cliquez sur **Copier le disque**. L'assistant de création s'ouvre avec ce disque comme source.
2. À l'étape **Général**, saisissez le **Nom du disque**.
3. À l'étape **Source**, **Copie d'un disque** est sélectionné, avec le **Disque à copier**. Un disque qui ne peut pas être copié pour l'instant est grisé, avec la raison.
4. À l'étape **Configuration**, ajustez si besoin la taille, la réplication et le chiffrement. La jauge **Utilisation du projet pendant la copie** compte deux fois la taille du disque.
5. À l'étape **Vérification**, contrôlez la source, puis cliquez sur **Créer le disque**.

</TabItem>
<TabItem value="api" label="API">

Créez un disque en nommant le disque à copier dans `data.disk.name` :

```bash
curl -sS -X POST "$HIKUBE_API/disk/v1alpha1/projects/$PROJECT_ID/disks" \
  -H "X-Hikube-Api-Key: $HIKUBE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "data01copy",
    "asyncReplication": true,
    "data": {"disk": {"name": "data01"}}
  }'
```

- `data.disk.name` : disque du même projet ; ne l'envoyez pas avec `data.image` ;
- `size` : facultatif ; sans lui, la copie prend la plus petite taille possible ;
- `encrypted` : `true` pour chiffrer la copie d'un disque en clair ; sans effet si le disque copié est déjà chiffré ;
- `asyncReplication` : sans ce champ, la réplication est synchrone.

</TabItem>
</Tabs>

### 3. Suivre la copie

<Tabs groupId="interface">
<TabItem value="console" label="Console" default>

Le disque passe par **En création**, puis **Téléchargement** avec la progression en pourcentage, et enfin **Prêt**. La liste affiche **Copie de** suivi du nom du disque copié.

</TabItem>
<TabItem value="api" label="API">

```bash
curl -sS "$HIKUBE_API/disk/v1alpha1/projects/$PROJECT_ID/disks/data01copy" \
  -H "X-Hikube-Api-Key: $HIKUBE_API_KEY" | jq '{name, size, status, downloadProgress, data}'
```

`status` passe de `provisioning` à `downloading`, puis à `ready`.

</TabItem>
</Tabs>

:::warning VM arrêtée pendant la copie
La VM du disque copié ne peut pas démarrer tant que la copie n'est pas terminée (code `20211` avec l'API). Démarrez-la une fois la copie au statut **Prêt**.
:::

## Utiliser la copie

Attachez la copie à une VM comme n'importe quel disque de données (voir [Attacher un disque à une VM](./attach-to-vm.md)).

:::note Copie d'un disque système
La console ne propose pas une copie comme **Disque Système (Boot)**. Pour démarrer une nouvelle VM sur la copie d'un disque système, créez la VM avec l'API : placez la copie en premier dans `disks` et indiquez dans `image` l'image du disque d'origine.
:::

## Copie refusée

| Raison | Code API | Action |
|--------|----------|--------|
| Le disque est monté par une VM démarrée | `30203` | Arrêtez la VM |
| Le disque n'est pas prêt | `30204` | Attendez qu'il soit **Prêt** |
| Le disque est en cours de suppression | `30205` | Choisissez un autre disque |
| Le disque est déjà en cours de copie | `30206` | Attendez la fin de cette copie : un disque se copie une fois à la fois |
| Le quota de stockage ne suffit pas | `30202` | Libérez du stockage ou augmentez le quota : il faut deux fois la taille de la copie |
| La taille demandée est trop petite | `30102` | Demandez au moins la taille du disque copié, plus 1 Gio pour chiffrer un disque en clair |

## Pour aller plus loin

- [Concepts](../concepts.md)
- [Redimensionner un disque](./resize.md)
- [Codes d'erreur de l'API](../../../../api/errors.md)
