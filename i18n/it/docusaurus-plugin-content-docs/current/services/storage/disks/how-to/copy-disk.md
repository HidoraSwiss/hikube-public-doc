---
title: "Come copiare un disco"
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# Come copiare un disco

Una **copia** è un nuovo disco con il contenuto di un disco dello stesso progetto, che resta intatto. Serve, ad esempio, per testare un aggiornamento su una copia dei dati, oppure per cifrare un disco in chiaro e cambiarne la replica, due opzioni fissate alla creazione.

## Prerequisiti

- Un **disco** nello stato **Ready**, oppure collegato a una VM **arrestata**
- Una quota di storage disponibile di almeno **il doppio della dimensione della copia**: durante la copia il disco occupa il doppio della sua dimensione, poi torna alla sua dimensione
- Per la scheda **API**: una chiave API `admin` del progetto e le variabili `HIKUBE_API`, `HIKUBE_API_KEY` e `PROJECT_ID` (vedere [Preparare l'ambiente](../../../../api/quick-start.md#environnement)); gli esempi usano `curl` e `jq`

## Cosa riprende la copia

| Elemento | Sulla copia |
|----------|-------------|
| **Contenuto** | Identico a quello del disco copiato |
| **Dimensione** | Almeno quella del disco copiato, più 1 GiB per cifrare la copia di un disco in chiaro |
| **Cifratura** | Imposta se il disco copiato è cifrato; a scelta in caso contrario |
| **Replica** | A scelta, qualunque sia quella del disco copiato |

## Passaggi

### 1. Arrestare la VM che utilizza il disco

Un disco montato da una VM avviata non può essere copiato. Se **Attached to** indica una VM, la arresti prima. Non è necessario scollegare il disco.

### 2. Creare la copia

<Tabs groupId="interface">
<TabItem value="console" label="Console" default>

1. Apra **Infrastructure** → **Disks**. Nel menu delle azioni del disco scelga **Copy**, oppure apra la sua pagina e faccia clic su **Copy disk**. La procedura guidata di creazione si apre con questo disco come origine.
2. Al passaggio **General**, inserisca il **Disk Name**.
3. Al passaggio **Source**, **Copy of a disk** è selezionato, con il **Disk to copy**. Un disco che per il momento non può essere copiato è disattivato, con il relativo motivo.
4. Al passaggio **Configuration**, adatti se necessario la dimensione, la replica e la cifratura. L'indicatore **Project usage while copying** conta il doppio della dimensione del disco.
5. Al passaggio **Summary**, controlli l'origine, quindi faccia clic su **Create disk**.

</TabItem>
<TabItem value="api" label="API">

Crei un disco indicando il disco da copiare in `data.disk.name`:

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

- `data.disk.name`: disco dello stesso progetto; non lo invii insieme a `data.image`;
- `size`: facoltativo; senza di esso, la copia assume la dimensione più piccola possibile;
- `encrypted`: `true` per cifrare la copia di un disco in chiaro; senza effetto se il disco copiato è già cifrato;
- `asyncReplication`: senza questo campo, la replica è sincrona.

</TabItem>
</Tabs>

### 3. Seguire la copia

<Tabs groupId="interface">
<TabItem value="console" label="Console" default>

Il disco passa per **Creating**, poi **Downloading** con l'avanzamento in percentuale, e infine **Ready**. L'elenco mostra **Copy of** seguito dal nome del disco copiato.

</TabItem>
<TabItem value="api" label="API">

```bash
curl -sS "$HIKUBE_API/disk/v1alpha1/projects/$PROJECT_ID/disks/data01copy" \
  -H "X-Hikube-Api-Key: $HIKUBE_API_KEY" | jq '{name, size, status, downloadProgress, data}'
```

`status` passa da `provisioning` a `downloading`, poi a `ready`.

</TabItem>
</Tabs>

:::warning VM arrestata durante la copia
La VM del disco copiato non può avviarsi finché la copia non è terminata (codice `20211` con l'API; la console mostra «Disk copy in progress»). La avvii una volta che la copia è nello stato **Ready**.
:::

## Utilizzare la copia

Colleghi la copia a una VM come qualsiasi disco dati (vedere [Collegare un disco a una VM](./attach-to-vm.md)).

:::note Copia di un disco di sistema
La console non propone una copia come **System Disk (Boot)**. Per avviare una nuova VM sulla copia di un disco di sistema, crei la VM con l'API: metta la copia per prima in `disks` e indichi in `image` l'immagine del disco di origine.
:::

## Copia rifiutata

| Motivo | Codice API | Azione |
|--------|------------|--------|
| Il disco è montato da una VM avviata | `30203` | Arresti la VM |
| Il disco non è pronto | `30204` | Attenda che sia **Ready** |
| Il disco è in fase di eliminazione | `30205` | Scelga un altro disco |
| Il disco è già in fase di copia | `30206` | Attenda la fine di questa copia: un disco si copia una volta alla volta |
| La quota di storage non è sufficiente | `30202` | Liberi storage o aumenti la quota: serve il doppio della dimensione della copia |
| La dimensione richiesta è troppo piccola | `30102` | Richieda almeno la dimensione del disco copiato, più 1 GiB per cifrare un disco in chiaro |

## Per approfondire

- [Concetti](../concepts.md)
- [Ridimensionare un disco](./resize.md)
- [Errori dell'API](../../../../api/errors.md)
