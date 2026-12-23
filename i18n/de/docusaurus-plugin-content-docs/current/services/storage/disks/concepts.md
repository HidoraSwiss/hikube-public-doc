---
sidebar_position: 2
title: "Konzepte — Disks"
sidebar_label: Konzepte
description: "Verstehen Sie Hikube-Disks: persistente Block-Volumes, Status, Quelle der Disk, Replikation, Verschlüsselung, Größe und Projektquota sowie die Limits."
---

# Konzepte — Disks

## Architektur

Eine Hikube-Disk ist ein **persistentes Block-Volume**, das zu einem **Projekt** gehört. Sie verbraucht das **Speicher**-Quota des Projekts und kann an eine virtuelle Maschine desselben Projekts angebunden werden.

```mermaid
stateDiagram-v2
    [*] --> EnCreation: Create disk
    EnCreation --> Telechargement: System-Disk (Image) oder Kopie
    EnCreation --> Pret: leere Disk
    Telechargement --> Pret: Image importiert oder Kopie abgeschlossen
    Pret --> EnCoursUtilisation: an eine VM angebunden
    EnCoursUtilisation --> Pret: getrennt (oder VM gelöscht)
    Pret --> [*]: Delete
    EnCreation --> Erreur
    Telechargement --> Erreur

    EnCreation: Creating
    Telechargement: Downloading (%)
    Pret: Ready
    EnCoursUtilisation: In Use
    Erreur: Error
```

---

## Terminologie

| Begriff | Beschreibung |
|-------|-------------|
| **Disk** | Persistentes Blockspeicher-Volume, verwaltet über das Menü **Infrastructure** → **Disks**. |
| **Empty Disk** | Rohe Daten-Disk, die in der VM formatiert und eingehängt wird (in der Liste als **Data Disk** angezeigt). |
| **System Disk** | Aus einem System-Image erstellte Disk, als Boot-Disk einer VM verwendbar. |
| **Copy of a disk** | Neue Disk mit dem Inhalt einer Disk des Projekts, die unverändert bleibt. |
| **Cloud-Image** | Betriebssystem-Image aus dem Hikube-Katalog, nach Betriebssystem und Version gewählt. |
| **Custom image** | ISO- oder QCOW2-Image, importiert von einer HTTPS-URL, die Sie angeben. |
| **Replikation** | Kopie der Daten der Disk auf mehrere Knoten, im synchronen oder asynchronen Modus. |
| **Encryption (LUKS)** | Verschlüsselung der Daten im Ruhezustand auf der Disk. |
| **Attached to** | VM, die die Disk aktuell nutzt. |

---

## Status

| Status | Bedeutung |
|--------|---------------|
| **Creating** | Die Disk wird bereitgestellt |
| **Downloading** | Das Image einer System-Disk wird importiert, oder der Inhalt einer anderen Disk wird kopiert; der Fortschritt wird in Prozent angezeigt |
| **Ready** | Die Disk ist bereitgestellt und an keine VM angebunden |
| **In Use** | Die Disk ist an eine VM angebunden |
| **Error** | Das Herunterladen des Images oder die Bereitstellung ist fehlgeschlagen |
| **Unknown** | Der Zustand der Disk konnte noch nicht ermittelt werden |

---

## Quelle der Disk

Der Schritt **Source** des Assistenten bietet drei Möglichkeiten:

- **Empty Disk**: „Raw storage space that can be formatted and mounted on a virtual machine.“
- **System Disk**: „A disk containing a pre-installed operating system.“ Sie wählen dann ein Image unter **OS Image / Source**:
  - ein **Cloud-Image** aus dem Katalog (Betriebssystem, dann **Version**);
  - oder **Custom Image**: eine **Image URL (ISO/QCOW2)**. Die URL muss HTTPS verwenden; private oder lokale IP-Adressen werden abgelehnt.
- **Copy of a disk**: „A new disk with the content of a disk of the project, which stays untouched.“ Siehe [Eine Disk kopieren](./how-to/copy-disk.md).

:::note Mindestgröße je nach Image
Eine System-Disk muss für Oracle Linux mindestens **40 GB** und für Windows Server mindestens **28 GB** groß sein; für die übrigen Images genügen 20 GB. Die Konsole hebt die Größe bei der Wahl des Images auf dieses Minimum an. Die Windows-Lizenz ist nicht in den geschätzten Kosten der Disk enthalten: siehe [Windows-Lizenz](#windows-lizenz).
:::

---

## Replikation

| Modus | Bezeichnung | Verhalten | RTO | RPO |
|------|---------|--------------|-----|-----|
| Asynchron | **Asynchronous Replication** (Recommended) | Verzögerte Replikation: Bei einem gleichzeitigen Ausfall mehrerer Knoten kann eine geringe Menge kürzlich geschriebener Daten verloren gehen | < 5 min | < 5 min |
| Synchron | **Synchronous Replication** | Echtzeit-Replikation über mehrere Knoten: minimaler Datenverlust bei einem Ausfall | < 5 min | < 1 min |

Die **Asynchronous Replication** ist standardmäßig ausgewählt.

---

## Verschlüsselung

Der Schalter **Disk Encryption** aktiviert die **LUKS**-Verschlüsselung der Daten im Ruhezustand. Eine verschlüsselte Disk ist in der Liste mit dem Badge **Encrypted** gekennzeichnet und verwendet einen eigenen Tarif.

:::warning Bei der Erstellung festgelegte Optionen
Quelle, Replikation und Verschlüsselung werden bei der Erstellung gewählt. Danach kann nur noch die **Größe** einer Disk geändert werden, und zwar nur nach oben. Um die Replikation zu ändern oder vorhandene Daten zu verschlüsseln, [kopieren Sie die Disk](./how-to/copy-disk.md) mit den gewünschten Optionen.
:::

---

## Windows-Lizenz

Eine Windows-System-Disk hat eine Lizenz, die bei der Erstellung gewählt wird:

| Quelle der Disk | Lizenz |
|-----------------|--------|
| Windows-Image aus dem Katalog | **Hikube licence**, ohne Auswahl |
| Eigenes Windows-Image | Zur Wahl: **Hikube licence** oder **Your own licence** |
| Kopie einer Windows-Disk | Die der kopierten Disk |

- **Hikube licence**: Hikube stellt die Lizenz bereit. Sie wird pro vCPU der VM abgerechnet, die von der Disk startet.
- **Your own licence**: Sie erklären, eine Lizenz für dieses Windows zu besitzen. Hikube rechnet sie nicht ab.

Die Seite der Disk zeigt **System** und **Windows licence** an. Diese Wahl lässt sich in der Konsole nicht ändern: [Wenden Sie sich dafür an den Support](mailto:support@hidora.io).

:::note Importierte Disks
Eine Disk, die vor der Einführung dieser Auswahl importiert wurde, erscheint mit **Hikube licence**. Sie wird aber nicht abgerechnet, solange niemand sie angegeben hat. Um sie anzugeben, [wenden Sie sich an den Support](mailto:support@hidora.io).
:::

Die Lizenz der System-Disk ist auch die der VM: siehe [Windows-Lizenz einer VM](../../compute/concepts.md#windows-lizenz).

---

## Größe und Quota

- Mindestgröße: **20 GB**; für eine System-Disk 40 GB mit Oracle Linux und 28 GB mit Windows Server.
- Die Größe ist durch das **Speicher-Quota** des Projekts begrenzt; der Assistent zeigt die Anzeige **Estimated project usage** an.
- Eine Disk kann **vergrößert**, niemals verkleinert werden (siehe [Die Größe einer Disk ändern](./how-to/resize.md)).

---

## Preisgestaltung

Der Assistent zeigt **Estimated Cost** an: den Tarif pro GB und Monat und die monatlichen Kosten der Disk. Der Tarif hängt von der Verschlüsselung ab. Die Windows-Lizenz ist nicht enthalten: Sie wird pro vCPU der VM abgerechnet, die von der Disk startet.

---

## Einschränkungen

| Parameter | Wert |
|-----------|--------|
| Name der Disk | 3 bis 16 Zeichen: Kleinbuchstaben, Ziffern und Bindestriche; beginnt mit einem Buchstaben, endet mit einem Buchstaben oder einer Ziffer |
| Größe | Ab 20 GB, im Rahmen des Speicher-Quotas des Projekts |
| Anbindung | Jeweils nur eine VM |
| Verkleinerung | Nicht unterstützt |

---

## Weiterführende Informationen

- [Schnellstart](./quick-start.md): eine Disk erstellen und in einer VM verwenden
- [Eine Disk an eine VM anbinden](./how-to/attach-to-vm.md)
- [System-Disk aus einem Image erstellen](./how-to/create-from-image.md)
- [Eine Disk kopieren](./how-to/copy-disk.md)
