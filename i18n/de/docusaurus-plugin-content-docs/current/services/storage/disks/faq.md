---
sidebar_position: 6
title: "FAQ — Disks"
sidebar_label: FAQ
description: "Antworten auf Fragen zu Hikube-Disks: Unterschied zu einem S3-Bucket, Anhängen an VMs, Verkleinern, Wahl der Replikation und Löschen einer Disk."
---

# FAQ — Disks

### Was ist der Unterschied zwischen einer Disk und einem S3-Bucket?

Eine **Disk** ist ein Block-Volume, das an eine einzige VM angebunden ist und vom Betriebssystem wie eine lokale Disk formatiert und eingehängt wird. Ein [S3-Bucket](../buckets/overview.md) ist ein Objektspeicher, auf den jede Anwendung per HTTPS-API zugreifen kann, ohne an eine Maschine angebunden zu sein.

---

### Kann ich eine Disk direkt im VM-Assistenten erstellen?

Ja. Im Schritt **Storage** des VM-Erstellungsassistenten erstellt jedes Volume im Modus **New** eine Disk. Diese Disks erscheinen anschließend unter **Infrastructure** → **Disks**, wie die im Menü **Disks** erstellten.

---

### Kann eine Disk an mehrere VMs angebunden werden?

Nein. Eine Disk ist jeweils an eine einzige VM angebunden. Um sie zu verschieben, trennen Sie sie von der ersten VM und binden Sie sie dann an die zweite an (siehe [Eine Disk an eine VM anbinden](./how-to/attach-to-vm.md)).

---

### Was passiert mit den Disks, wenn ich eine VM lösche?

Sie werden **getrennt** und mit ihren Daten aufbewahrt. Sie bleiben in der Liste **Storage Disks** im Status **Ready** und verbrauchen weiterhin das Speicher-Quota des Projekts, bis sie gelöscht werden.

---

### Kann man die Größe einer Disk verringern?

Nein. „Size reduction is not supported“: Eine Disk kann nur vergrößert werden. Um den belegten Platz zu verringern, erstellen Sie eine kleinere Disk, kopieren Sie die Daten aus der VM darauf und löschen Sie dann die alte. Über die API wird eine Verkleinerung mit dem Code `30200` abgelehnt, auch wenn sie über die Aktualisierung einer VM erfolgt.

---

### Kann man die Verschlüsselung aktivieren oder die Replikation nach der Erstellung ändern?

Nein. Verschlüsselung und Replikationstyp werden bei der Erstellung gewählt; danach ist nur die Größe änderbar. Um die Replikation zu ändern oder eine unverschlüsselte Disk zu verschlüsseln, erstellen Sie eine Kopie der Disk mit den gewünschten Optionen (siehe [Eine Disk kopieren](./how-to/copy-disk.md)). Die Kopie einer verschlüsselten Disk bleibt verschlüsselt.

---

### Kann man eine Disk kopieren?

Ja. Die Quelle **Copy of a disk** erstellt eine neue Disk mit dem Inhalt einer Disk desselben Projekts. Die kopierte Disk muss **Ready** oder an eine gestoppte VM angebunden sein, und die Kopie belegt das Doppelte ihrer Größe des Speicher-Quotas, bis sie abgeschlossen ist. Siehe [Eine Disk kopieren](./how-to/copy-disk.md).

---

### Welche Replikation soll ich wählen?

- **Asynchronous Replication** (empfohlen): eignet sich für die meisten Workloads. RPO < 5 min.
- **Synchronous Replication**: für Daten, deren Verlust minimal sein muss. RPO < 1 min.

In beiden Fällen liegt das RTO unter 5 Minuten.

---

### Wie groß muss eine System-Disk mindestens sein?

Das hängt vom Image ab: 40 GB für Oracle Linux, 28 GB für Windows Server, 20 GB für die übrigen Images. Die Konsole wendet dieses Minimum automatisch an, wenn Sie das Image auswählen („This image needs a disk of at least … GB“).

---

### Wie wird eine Disk abgerechnet?

Der Assistent zeigt **Estimated Cost** an: einen Tarif pro GB und Monat und die monatlichen Kosten für die gewählte Größe. Der Tarif hängt von der Verschlüsselung ab. Die Windows-Lizenz ist nicht enthalten: Sie wird pro vCPU der VM abgerechnet, die von der Disk startet.

---

### Warum kann ich meine Disk nicht löschen?

Die Konsole lehnt das Löschen einer Disk ab, die eine VM noch verwendet:

- An eine VM angebundene Disk: „The disk cannot be deleted as it is in use.“ auf der Seite der Disk oder eine gleichwertige Meldung in der Liste **Storage Disks**. Trennen Sie sie zuerst auf der Bearbeitungsseite der VM;
- Getrennte Disk, die die VM noch verwendet: „This disk was detached, but its VM still uses it until its next restart. Restart the VM, then try again.“ Eine getrennte Disk wird von der VM bis zu ihrem nächsten Neustart weiter verwendet.

Starten Sie die VM neu und warten Sie dann einige Minuten, bevor Sie die Disk löschen: Ein zu schnelles Löschen kann dazu führen, dass der Speicherplatz in Ihrem Quota belegt bleibt. Über die API tragen diese Ablehnungen die Codes `30007` (Disk angebunden) und `30201` (Disk getrennt, bis zum Neustart der VM noch in Verwendung).
