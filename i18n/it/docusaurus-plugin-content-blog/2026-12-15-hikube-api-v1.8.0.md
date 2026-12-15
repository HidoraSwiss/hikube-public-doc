---
title: Hikube API v1.8.0
authors: [hikube]
tags: [release]
---

Questa versione permette di creare un disco come copia di un disco del progetto, restituisce il consumo valorizzato di un progetto su un mese e fornisce gli indirizzi pubblici di un cluster Kubernetes. Gli elenchi di risorse possono ora essere letti pagina per pagina.

<!-- truncate -->

## Aggiunto

- **Dischi** — `POST /disk/v1alpha1/projects/{projectId}/disks` accetta `data.disk.name` per creare un disco come copia di un disco dello stesso progetto, al posto di `data.image`. La copia mantiene il sistema operativo e la cifratura della sua sorgente; la modalità di replica è quella richiesta. Può essere più grande della sorgente, mai più piccola: senza `size`, prende la dimensione della sorgente (più 1 GiB per cifrare la copia di un disco in chiaro). Durante la copia, il disco è `provisioning`, poi `downloading` con `downloadProgress`, e occupa il doppio della sua dimensione nella quota di storage del progetto. Nuovi codici di errore: 30106 (immagine e disco inviati insieme, o nome non valido), 30107 (disco sorgente non trovato nel progetto), 30203 (disco sorgente montato da un'istanza avviata: arrestarla prima), 30204 (disco sorgente non pronto), 30205 (disco sorgente in fase di eliminazione), 30206 (disco sorgente già in fase di copia).

- **Istanze VM** — Un'istanza non si avvia finché uno dei suoi dischi è in fase di copia: creazione, avvio e riavvio restituiscono il codice 20211, e riescono una volta pronta la copia.

- **Fatturazione** — `GET /billing/v1alpha1/projects/{projectId}/usage?currency=CHF&period=2026-12` restituisce il consumo di un progetto al prezzo di catalogo su un mese di calendario (UTC): un totale, un importo per categoria (istanze, database, Kubernetes, GPU, licenze, rete, storage a blocchi, storage a oggetti) e una riga per risorsa. Per il mese in corso, la risposta fornisce anche una proiezione a fine mese al ritmo dell'ultima ora. Non è una fattura: non si applica alcun piano, sconto né costo. `currency` vale `CHF` o `EUR`; `period` è vuoto per il mese in corso e copre al massimo gli ultimi 12 mesi, a partire da novembre 2026. Nuovi codici di errore: 170101 (periodo non valido) e 170500 (consumo momentaneamente non disponibile).

- **Kubernetes** — Un cluster restituisce `loadBalancers`: una voce per ogni Service di tipo LoadBalancer creato nel cluster, con il suo indirizzo IPv4 pubblico, il suo namespace, il suo nome e le sue porte. Un indirizzo resta lo stesso finché il suo Service esiste.

- **Paginazione** — Gli elenchi di cluster Kubernetes, bucket e relativi utenti, VPC e sottoreti, database gestiti (PostgreSQL, MariaDB, MongoDB, Redis, RabbitMQ) e relativi utenti, database e vhost accettano `pageSize` (al massimo 500) e `pageToken`, e restituiscono `nextPageToken`. Senza nessuno di questi parametri, l'elenco completo viene restituito come prima.

## Modificato

- **Fatturazione** — I prezzi dello storage a oggetti si intendono per gigabyte decimale (10⁹ byte) archiviato, quelli delle licenze per vCPU dell'istanza. Gli importi non cambiano: sono precisate solo le descrizioni.

## Rimosso

- **Istanze VM** — L'immagine openSUSE Leap 15.6, a fine vita, non è più proposta per le nuove istanze. Le istanze esistenti continuano a funzionare. Usare openSUSE Leap 16.0 per le nuove istanze.
