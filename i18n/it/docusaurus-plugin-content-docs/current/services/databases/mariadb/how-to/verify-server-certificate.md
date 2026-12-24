---
title: "Come verificare il certificato del server — MariaDB"
sidebar_label: "Come verificare il certificato del server"
sidebar_position: 6
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# Come verificare il certificato del server

Questa guida spiega come ottenere il certificato dell'autorità di certificazione (CA) di un cluster MariaDB e usarlo affinché i vostri client verifichino il server a cui si connettono. Una connessione cifrata senza questa verifica protegge il traffico, ma non garantisce che stiate parlando con il vostro cluster.

## Prerequisiti

- Un cluster **MariaDB** con lo stato **Ready** nel vostro progetto
- Il diritto di consultare questo cluster
- Per la scheda **API**: una chiave API del progetto (basta il diritto di lettura) e le variabili `HIKUBE_API`, `HIKUBE_API_KEY` e `PROJECT_ID` (vedere [Preparare l'ambiente](../../../../api/quick-start.md#environnement)); l'esempio usa `curl` e `jq`

## Passaggi

### 1. Scaricare il certificato CA

<Tabs groupId="interface">
<TabItem value="console" label="Console" default>

1. Aprite **DB & Messaging** → **MariaDB**, poi aprite il cluster.
2. Nella scheda **Connection**, la sezione **CA certificate** indica la data di scadenza.
3. Cliccate su **Download CA certificate**: il file `<nome>-ca.crt` viene salvato.

</TabItem>
<TabItem value="api" label="API">

```bash
curl -sS "$HIKUBE_API/mariadb/v1alpha1/projects/$PROJECT_ID/clusters/demomaria/ca-certificate" \
  -H "X-Hikube-Api-Key: $HIKUBE_API_KEY" | jq -r .pem > demomaria-ca.crt
```

La risposta contiene il certificato in formato PEM (`pem`) e, per ogni certificato, la data di scadenza (`expiresAt`) e l'impronta SHA-256 (`sha256Fingerprint`). Non contiene alcuna chiave privata.

</TabItem>
</Tabs>

:::note
Subito dopo la creazione del cluster, il certificato non è ancora disponibile: la console lo indica e l'API risponde `400` con il codice `110208`. Riprovate quando il cluster ha lo stato **Ready**.
:::

### 2. Configurare il client

Indicate il file come autorità attendibile e richiedete la verifica della sola CA:

```bash
mysql -h <host> -u <user> -p --ssl-mode=VERIFY_CA --ssl-ca=demomaria-ca.crt
```

L'indirizzo esterno del cluster è un indirizzo IP, che il certificato del server non nomina: verificate la CA (`verify-ca`), non il nome host (`verify-full`).

Per lo stesso motivo, il client `mariadb` fallisce sull'indirizzo IP non appena riceve un certificato CA: usate un client in grado di verificare la sola CA, come `mysql` (`--ssl-mode=VERIFY_CA`) o i connettori che offrono `sslMode=verify-ca`.

## Rinnovo

Il certificato CA è valido 3 anni e viene rinnovato automaticamente prima della scadenza. Le connessioni in corso non sono interessate, ma la copia salvata dal vostro client non è più accettata dalla sua data di scadenza.

:::tip
Scaricate di nuovo il certificato dopo il rinnovo e prima della data indicata: la console vi avvisa 14 giorni prima. Per automatizzare, leggete `expiresAt` nella risposta dell'API.
:::

## Verifica

Un certificato che non corrisponde al server fa fallire la connessione (`certificate verify failed`). Una connessione che riesce, o che fallisce solo all'autenticazione, conferma che il server è stato verificato.

## Per approfondire

- [Concetti MariaDB](../concepts.md)
- [Come riavviare un cluster](./restart-cluster.md)
