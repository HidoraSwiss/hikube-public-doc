---
title: Hikube Console v1.6.0
authors: [hikube]
tags: [release]
---

Questa versione permette di copiare un disco dalla console, mostra il consumo del mese calcolato dalla piattaforma e visualizza gli indirizzi pubblici dei cluster Kubernetes.

<!-- truncate -->

## Aggiunto

- **Dischi** — La procedura guidata di creazione propone una nuova sorgente, **Copy of a disk**, che crea un disco con il contenuto di un disco del progetto senza modificare quest'ultimo. La dimensione è precompilata con quella della sorgente, che ne è il minimo; la cifratura è imposta quando la sorgente è cifrata. Un disco montato da un'istanza avviata, o già in fase di copia, resta visibile nell'elenco, disattivato, con il motivo. L'azione **Copy** nell'elenco dei dischi, e **Copy disk** nella pagina di un disco, aprono la procedura su quel disco. Una copia mostra **Copy of** seguito dal nome della sua sorgente.

- **Istanze VM** — Una VM con un disco in fase di copia non può avviarsi: la console lo spiega, indicando il disco e la sua copia, e invita a riprovare una volta terminata la copia.

- **Kubernetes** — La pagina di un cluster mostra i suoi **Public IPs**: l'indirizzo di ogni Service LoadBalancer, con le sue porte, copiabile con un clic.

## Modificato

- **Dashboard** — Il consumo del mese è ora calcolato dalla piattaforma, al prezzo di catalogo, invece di essere stimato dalla console. Ogni disco è conteggiato una sola volta, e gli importi seguono il formato della lingua scelta.

- **Creazione di risorse** — I prezzi mostrati nelle procedure guidate di creazione seguono il formato della lingua scelta. La stima del costo di un disco non include più la licenza Windows, fatturata con l'istanza.

- **Intestazione** — Un collegamento **Documentation** apre questa documentazione nella lingua della console, accanto al collegamento al supporto. Tema, lingua e valuta di fatturazione si impostano ora dal menu dell'account. Il pulsante per l'invio di commenti è stato rimosso: il supporto resta raggiungibile dall'intestazione.

- **Organizzazioni e progetti** — I membri di un'organizzazione e di un progetto sono ordinati per indirizzo e-mail.
