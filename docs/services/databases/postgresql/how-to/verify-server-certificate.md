---
title: "Comment vérifier le certificat du serveur — PostgreSQL"
sidebar_label: "Comment vérifier le certificat du serveur"
sidebar_position: 6
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# Comment vérifier le certificat du serveur

Ce guide explique comment récupérer le certificat de l'autorité de certification (CA) d'un cluster PostgreSQL et l'utiliser pour que vos clients vérifient le serveur auquel ils se connectent. Une connexion chiffrée sans cette vérification protège le trafic, mais ne garantit pas que vous parlez bien à votre cluster.

## Prérequis

- Un cluster **PostgreSQL** au statut **Prêt** dans votre projet
- Le droit de consulter ce cluster
- Pour l'onglet **API** : une clé d'API du projet (le droit de lecture suffit) et les variables `HIKUBE_API`, `HIKUBE_API_KEY` et `PROJECT_ID` (voir [Préparer l'environnement](../../../../api/quick-start.md#environnement)) ; l'exemple utilise `curl` et `jq`

## Étapes

### 1. Télécharger le certificat CA

<Tabs groupId="interface">
<TabItem value="console" label="Console" default>

1. Ouvrez **DB & Messaging** → **PostgreSQL**, puis ouvrez le cluster.
2. Dans la carte **Connexion**, la section **Certificat CA** indique sa date d'expiration.
3. Cliquez sur **Télécharger le certificat CA** : le fichier `<nom>-ca.crt` est enregistré.

</TabItem>
<TabItem value="api" label="API">

```bash
curl -sS "$HIKUBE_API/postgres/v1alpha1/projects/$PROJECT_ID/clusters/demopg/ca-certificate" \
  -H "X-Hikube-Api-Key: $HIKUBE_API_KEY" | jq -r .pem > demopg-ca.crt
```

La réponse contient le certificat au format PEM (`pem`) et, pour chaque certificat, sa date d'expiration (`expiresAt`) et son empreinte SHA-256 (`sha256Fingerprint`). Elle ne contient aucune clé privée.

</TabItem>
</Tabs>

:::note
Juste après la création du cluster, le certificat n'est pas encore disponible : la console l'indique, et l'API répond `400` avec le code `80206`. Réessayez une fois le cluster au statut **Prêt**.
:::

### 2. Configurer le client

Indiquez le fichier comme autorité de confiance et demandez la vérification de la CA :

```bash
psql "host=<hôte> port=5432 dbname=<base> user=<utilisateur> sslmode=verify-ca sslrootcert=demopg-ca.crt"
```

L'adresse externe du cluster est une adresse IP, que le certificat du serveur ne nomme pas : vérifiez la CA (`verify-ca`), pas le nom d'hôte (`verify-full`).

## Renouvellement

Le certificat CA est valable 90 jours et renouvelé automatiquement avant son expiration. Les connexions en cours ne sont pas affectées, mais la copie enregistrée par votre client cesse d'être acceptée à sa date d'expiration.

:::tip
Téléchargez à nouveau le certificat après son renouvellement et avant la date affichée : la console vous alerte 14 jours avant l'échéance. Pour automatiser, lisez `expiresAt` dans la réponse de l'API.
:::

## Vérification

Un certificat qui ne correspond pas au serveur fait échouer la connexion (`certificate verify failed`). Une connexion qui aboutit, ou qui n'échoue qu'à l'authentification, confirme que le serveur a été vérifié.

## Pour aller plus loin

- [Concepts PostgreSQL](../concepts.md)
- [Comment redémarrer un cluster](./restart-cluster.md)
