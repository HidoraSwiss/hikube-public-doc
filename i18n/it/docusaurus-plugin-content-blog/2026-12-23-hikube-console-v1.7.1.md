---
title: Hikube Console v1.7.1
authors: [hikube]
tags: [release]
---

La console mostra la licenza Windows di ogni VM e avvisa quando il cambio del disco di sistema ne modifica la fatturazione.

<!-- truncate -->

## Aggiunto

- **Istanze VM** — La pagina di una VM Windows mostra la sua licenza: **Hikube licence**, **Your own licence** o **Not billed**. Vedere [Licenza Windows](/services/compute/concepts/#licenza-windows).

- **Istanze VM** — Prima di sostituire il disco di sistema di una VM, il riepilogo indica se la licenza Windows inizia o smette di essere fatturata al prossimo avvio.

## Modificato

- **Istanze VM** — Per una VM creata su un disco esistente, il costo stimato tiene conto della licenza Windows di quel disco. Quando la console non può confermare questa licenza, la esclude dall'importo e lo segnala.

- **Istanze VM** — La procedura guidata non propone più uno script cloud-init per una VM creata su un disco Windows esistente.

- **Istanze VM** — Quando un tipo di istanza è troppo piccolo per una VM, il messaggio di errore indica il minimo di vCPU e memoria.

## Corretto

- **Messaggi di errore** — I banner di errore sono di nuovo leggibili nel tema chiaro.

- **Chiavi SSH** — Il messaggio mostrato per una chiave SSH non valida indica il formato atteso.

- **Dischi** — L'URL di un'immagine personalizzata non viene più segnalato come errore prima di essere inserito.
