---
title: Hikube API v1.9.0
authors: [hikube]
tags: [release]
---

Questa versione permette di dichiarare la licenza Windows di un disco, di cifrare a riposo i database gestiti e i cluster Kubernetes, e segnala un cluster Kubernetes come pronto solo quando i suoi nodi lo hanno raggiunto. Annuncia inoltre modifiche in arrivo per le istanze Windows create da un'immagine personalizzata.

<!-- truncate -->

## Aggiunto

- **Dischi** — `POST /disk/v1alpha1/projects/{projectId}/disks` accetta `windowsLicense` per un disco creato da un'immagine Windows personalizzata: `hikube` per la licenza fornita da Hikube, `byol` se possedete una vostra licenza. Un'immagine Windows del catalogo è sempre `hikube`. Una copia mantiene la licenza della sua sorgente. Nuovo codice di errore: 30110 (valore sconosciuto, disco non Windows, o `byol` su un'immagine del catalogo).

- **Dischi** — Le risposte contengono `os` (`linux`, `windows`, o vuoto per un disco dati) e `windowsLicense`. Un disco Windows la cui licenza non è mai stata dichiarata risulta `hikube`; questo non cambia nulla nella sua fatturazione.

- **Database** — PostgreSQL, MariaDB, MongoDB, Redis e RabbitMQ accettano `encrypted` alla creazione, per cifrare a riposo il loro storage. La scelta è definitiva: inviarlo in un aggiornamento restituisce un errore.

- **Kubernetes** — `encrypted`, alla creazione di un cluster, cifra a riposo i dischi dei suoi nodi e, per impostazione predefinita, i volumi creati senza classe di storage. La scelta è definitiva (codice 70210 in aggiornamento).

- **Kubernetes** — Ogni gruppo di nodi restituisce `joinedNodes`, il numero di nodi che hanno raggiunto il cluster. Da leggere solo quando `joinedNodesKnown` vale `true`.

## Modificato

- **Kubernetes** — Un cluster è `ready` solo quando ogni gruppo ha raggiunto il numero minimo di nodi e i suoi componenti essenziali sono installati. Prima è `provisioning`, poi `error` se la situazione persiste. `statusDetail.reason` ne indica la causa: `nodes_not_joined`, `nodes_replacing` o `addon_failed`. Un cluster senza alcun nodo, finora indicato come `ready`, non lo è quindi più.

## Corretto

- **Fatturazione** — Il consumo di un progetto poteva essere sottostimato quando la dimensione di una risorsa era cambiata durante il mese. Ora è calcolato giorno per giorno.

- **Backup** — Un'istanza ripristinata può di nuovo essere modificata dopo il ripristino. La correzione si applica ai ripristini avviati a partire da questa versione.

- **Istanze VM** — Un'istanza che si avvia per la prima volta non è più indicata come `stopped` per un breve istante.

## Deprecato

- **Dischi** — Creare un disco da un'immagine Windows personalizzata senza `windowsLicense` è ancora accettato per ora, e sarà rifiutato in una prossima versione. Inviate fin d'ora `hikube` o `byol`.

:::warning Modifiche in arrivo per le istanze Windows
In una prossima versione, la licenza di un'istanza seguirà quella del suo disco di sistema:

- un'istanza avviata su un disco importato e dichiarato `hikube` userà la licenza fornita da Hikube, che sarà fatturata. Con `byol`, o senza dichiarazione, non lo sarà;
- sostituire il disco di sistema di un'istanza arrestata potrà cambiarne la licenza, quindi la fatturazione, all'avvio successivo;
- quando una creazione indica sia un'immagine sia un disco di sistema esistente, sarà il disco a decidere la licenza, non più l'immagine;
- le istanze Windows importate riceveranno un TPM e variabili UEFI persistenti, come quelle del catalogo;
- un tipo di istanza troppo piccolo per Windows sarà rifiutato in aggiornamento.

Se usate una vostra licenza, dichiarate `byol` alla creazione dei vostri dischi.
:::
