---
sidebar_position: 6
title: "FAQ — Dischi"
sidebar_label: FAQ
description: "Risposte alle domande sui dischi Hikube: differenza con un bucket S3, collegamento alle VM, riduzione della dimensione, scelta della replica ed eliminazione."
---

# FAQ — Dischi

### Qual è la differenza tra un disco e un bucket S3?

Un **disco** è un volume a blocchi collegato a una sola VM, che il sistema operativo formatta e monta come un disco locale. Un [bucket S3](../buckets/overview.md) è uno storage a oggetti accessibile tramite API HTTPS da qualsiasi applicazione, senza essere collegato a una macchina.

---

### Posso creare un disco direttamente dalla procedura guidata della VM?

Sì. Al passaggio **Storage** della procedura guidata di creazione della VM, ogni volume in modalità **New** crea un disco. Questi dischi compaiono poi in **Infrastructure** → **Disks**, come quelli creati dal menu **Disks**.

---

### Un disco può essere collegato a più VM?

No. Un disco è collegato a una sola VM alla volta. Per spostarlo, lo scolleghi dalla prima VM, quindi lo colleghi alla seconda (vedere [Collegare un disco a una VM](./how-to/attach-to-vm.md)).

---

### Cosa succede ai dischi quando elimino una VM?

Vengono **scollegati** e conservati, insieme ai loro dati. Restano nell'elenco **Storage Disks** in stato **Ready** e continuano a consumare la quota di storage del progetto fino alla loro eliminazione.

---

### È possibile ridurre la dimensione di un disco?

No. «Size reduction is not supported»: un disco può soltanto essere ingrandito. Per ridurre lo spazio utilizzato, crei un disco più piccolo, vi copi i dati dalla VM, quindi elimini quello precedente. Tramite l'API, una riduzione viene rifiutata con il codice `30200`, anche quando passa per l'aggiornamento di una VM.

---

### È possibile attivare la cifratura o cambiare la replica dopo la creazione?

No. La cifratura e il tipo di replica si scelgono alla creazione; in seguito è modificabile solo la dimensione. Per cambiare la replica o cifrare un disco in chiaro, crei una copia del disco con le opzioni desiderate (vedere [Copiare un disco](./how-to/copy-disk.md)). La copia di un disco cifrato resta cifrata.

---

### È possibile copiare un disco?

Sì. L'origine **Copy of a disk** crea un nuovo disco con il contenuto di un disco dello stesso progetto. Il disco copiato deve essere **Ready** oppure collegato a una VM arrestata, e la copia occupa il doppio della sua dimensione della quota di storage finché non è terminata. Vedere [Copiare un disco](./how-to/copy-disk.md).

---

### Quale replica scegliere?

- **Asynchronous Replication** (consigliata): adatta alla maggior parte dei carichi di lavoro. RPO < 5 min.
- **Synchronous Replication**: per i dati la cui perdita deve essere minima. RPO < 1 min.

In entrambi i casi, il RTO è inferiore a 5 minuti.

---

### Qual è la dimensione minima di un disco di sistema?

Dipende dall'immagine: 40 GB per Oracle Linux, 28 GB per Windows Server, 20 GB per le altre immagini. La console applica automaticamente questo minimo quando seleziona l'immagine («This image needs a disk of at least … GB»).

---

### Come viene fatturato un disco?

La procedura guidata mostra un **Estimated Cost**: una tariffa per GB al mese e il costo mensile corrispondente alla dimensione scelta. La tariffa dipende dalla cifratura. Non comprende la licenza Windows, fatturata per vCPU della VM che si avvia dal disco.

---

### Perché non riesco a eliminare il mio disco?

La console rifiuta l'eliminazione di un disco che una VM usa ancora:

- disco collegato a una VM: «The disk cannot be deleted as it is in use.» dalla pagina del disco, oppure un messaggio equivalente dall'elenco **Storage Disks**. Lo scolleghi prima dalla pagina di modifica della VM;
- disco scollegato che la VM usa ancora: «This disk was detached, but its VM still uses it until its next restart. Restart the VM, then try again.» Un disco scollegato resta in uso dalla VM fino al suo successivo riavvio.

Riavvii la VM, quindi attenda qualche minuto prima di eliminare il disco: un'eliminazione troppo rapida può lasciare lo spazio occupato nella sua quota. Tramite l'API, questi rifiuti riportano i codici `30007` (disco collegato) e `30201` (disco scollegato, ancora in uso fino al riavvio della VM).
