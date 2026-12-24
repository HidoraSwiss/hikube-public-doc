---
title: Hikube API v1.10.1
authors: [hikube]
tags: [release]
---

Questa versione correttiva rifiuta la creazione di un database gestito quando la quota del progetto non basta, invece di lasciarlo bloccato in fase di creazione.

<!-- truncate -->

## Modificato

- **Database gestiti** — Alla creazione di un cluster PostgreSQL, MariaDB, Redis, MongoDB o RabbitMQ, l'API verifica che la quota di CPU e memoria del progetto sia sufficiente. In caso contrario risponde con un errore 400 che indica di quanto aumentare la quota, e non viene creato nulla. Nuovi codici: 80207 (PostgreSQL), 110209 (MariaDB), 120209 (Redis), 140208 (RabbitMQ) e 150207 (MongoDB).

## Corretto

- **MariaDB, MongoDB e RabbitMQ** — La risposta alla modifica di un cluster contiene ora `preset` e `resources`, come la lettura del cluster. Un cambio di dimensione è quindi visibile subito.

- **Database gestiti** — La modifica di un cluster in fase di eliminazione restituisce sempre il codice 10010. Poteva restituire un altro codice, ad esempio 80201 per il passaggio da un'istanza singola a un cluster replicato.
