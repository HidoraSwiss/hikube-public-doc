---
title: Hikube Console v1.7.0
authors: [hikube]
tags: [release]
---

Questa versione permette di cifrare a riposo i database gestiti e i cluster Kubernetes, di scegliere la licenza Windows di un disco, e spiega perché un cluster Kubernetes non è pronto.

<!-- truncate -->

## Aggiunto

- **Database e Kubernetes** — L'opzione **Enable encryption at rest (LUKS)** delle procedure guidate di creazione cifra i dati di un database PostgreSQL, MariaDB, MongoDB, Redis o RabbitMQ. Per un cluster Kubernetes, cifra i dischi dei nodi e, per impostazione predefinita, i volumi creati senza classe di storage. Non può essere modificata dopo la creazione.

- **Dischi** — Per un'immagine personalizzata, la procedura guidata chiede l'**Image system**, Linux o Windows, poi la **Windows licence**: **Hikube licence** o **Your own licence**. Il sistema e la licenza di un disco sono poi mostrati nella sua pagina.

- **Kubernetes** — Quando un cluster non è pronto, l'elenco e la pagina del cluster ne indicano la causa, per esempio **Waiting for nodes** o **Quota reached**, e cosa fare.

## Modificato

- **Kubernetes** — Il numero di nodi mostrato è quello dei nodi che hanno realmente raggiunto il cluster, con l'intervallo di autoscaling, invece della somma dei minimi.

## Corretto

- **Leggibilità** — I testi troppo chiari del tema chiaro sono più leggibili, nella dashboard, nella barra laterale e nei menu.

- **Creazione di risorse** — Le pagine di creazione non scorrono più nel vuoto sotto il loro contenuto.
