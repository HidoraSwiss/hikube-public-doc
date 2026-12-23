---
title: Hikube API v1.10.0
authors: [hikube]
tags: [release]
---

In questa versione, la licenza Windows di un'istanza segue quella del suo disco di sistema. Le modifiche annunciate con la v1.9.0 per le istanze Windows create da un'immagine personalizzata entrano in vigore.

<!-- truncate -->

## Aggiunto

- **Istanze VM** — Le risposte contengono `windowsLicense`: `hikube` per la licenza fornita da Hikube, `byol` per la propria licenza o un Windows la cui licenza non è mai stata dichiarata, vuoto negli altri casi.

## Modificato

- **Istanze VM** — Un'istanza creata su un disco Windows importato e dichiarato `hikube` usa la licenza fornita da Hikube, fatturata per vCPU. Con `byol`, o senza dichiarazione, la licenza non è fatturata.

- **Istanze VM** — Sostituire il disco di sistema di un'istanza arrestata può cambiarne la licenza, quindi la fatturazione, all'avvio successivo. Un disco Linux al posto di un disco Windows pone fine alla licenza.

- **Istanze VM** — Quando una creazione indica sia un'immagine sia un disco di sistema esistente, è il disco a decidere la licenza.

- **Istanze VM** — Le nuove istanze Windows importate hanno un TPM e variabili UEFI persistenti, come quelle del catalogo.

- **Istanze VM** — Alla modifica di un'istanza, un tipo di istanza troppo piccolo per essa è rifiutato con il nuovo codice 20118. Il messaggio indica il minimo.

## Corretto

- **Istanze VM** — Dopo la sostituzione del disco di sistema di un'istanza Windows, l'API non restituisce più lo script di inizializzazione generato da Hikube.

:::note Istanze esistenti
Questa versione non cambia né la licenza né la fatturazione delle istanze già create.
:::

:::tip Usa una propria licenza?
Invii `byol` in `windowsLicense` alla creazione del disco. Creare un disco da un'immagine Windows personalizzata senza questo campo resta accettato per ora, e sarà rifiutato in una prossima versione.
:::
