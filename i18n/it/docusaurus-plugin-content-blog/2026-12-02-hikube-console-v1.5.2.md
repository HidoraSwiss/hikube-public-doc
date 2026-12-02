---
title: Console Hikube v1.5.2
authors: [hikube]
tags: [release]
---

La console accompagna l'API v1.7.2. La dimensione di un cluster MariaDB, MongoDB o RabbitMQ si cambia dalla sua pagina di modifica, cambiare progetto mantiene la sezione aperta, e l'accessibilità migliora ancora.

<!-- truncate -->

## Aggiunto

- **MariaDB, MongoDB, RabbitMQ** — La dimensione di un cluster si cambia dalla sua pagina di modifica, come per PostgreSQL e Redis. Il cluster si riavvia per adottare la nuova dimensione.

## Modificato

Queste modifiche cambiano un comportamento esistente della console.

- **Navigazione** — Cambiare progetto mantiene la sezione aperta: dall'elenco delle istanze VM si arriva all'elenco delle istanze VM del nuovo progetto. Dalla pagina di una risorsa o da un modulo si arriva all'elenco della sua sezione.

- **Accessibilità** — I titoli di ogni pagina seguono una gerarchia coerente. Le schede di scelta, come i tipi di istanza, si basano su pulsanti di opzione e caselle di controllo nativi. L'elemento con il focus in un menu o in un elenco a discesa ha un contorno ben contrastato. Un tipo di istanza rifiutato in una procedura guidata viene annunciato e riceve il focus.

- **Backup** — Su uno schermo stretto, le tabelle Attività, Protezione, Archivi e Ripristini passano a una disposizione impilata, mantenendo ordinamento e selezione.

- **Tema** — Il verde della console corrisponde ora esattamente a quello del marchio.

- **Prestazioni** — Ogni sezione carica solo i propri testi, il che alleggerisce le pagine.

## Corretto

- **Backup** — Il nome di un piano viene verificato durante la digitazione, con un messaggio che indica cosa è accettato. Un piano mensile si programma con un'espressione cron, la cui scheda fornisce un esempio.

- **Istanze VM** — L'indicazione «Riavvio richiesto» non compare più su un'istanza arrestata: adotterà la modifica al prossimo avvio.

- **Tema** — Il tema scuro viene mantenuto quando cambia la lingua.
