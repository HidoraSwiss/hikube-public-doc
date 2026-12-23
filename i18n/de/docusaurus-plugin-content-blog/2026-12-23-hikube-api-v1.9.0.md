---
title: Hikube API v1.9.0
authors: [hikube]
tags: [release]
---

Mit dieser Version lässt sich die Windows-Lizenz einer Disk angeben, verwaltete Datenbanken und Kubernetes-Cluster können im Ruhezustand verschlüsselt werden, und ein Kubernetes-Cluster gilt erst als bereit, wenn seine Knoten beigetreten sind. Sie kündigt außerdem Änderungen für Windows-Instanzen aus einem eigenen Image an.

<!-- truncate -->

## Hinzugefügt

- **Disks** — `POST /disk/v1alpha1/projects/{projectId}/disks` akzeptiert `windowsLicense` für eine Disk aus einem eigenen Windows-Image: `hikube` für die von Hikube bereitgestellte Lizenz, `byol`, wenn Sie eine eigene Lizenz besitzen. Ein Windows-Image aus dem Katalog ist immer `hikube`. Eine Kopie behält die Lizenz ihrer Quelle. Neuer Fehlercode: 30110 (unbekannter Wert, Disk ohne Windows oder `byol` bei einem Katalog-Image).

- **Disks** — Die Antworten enthalten `os` (`linux`, `windows` oder leer bei einer Datendisk) und `windowsLicense`. Eine Windows-Disk, deren Lizenz nie angegeben wurde, zeigt `hikube`; an ihrer Abrechnung ändert das nichts.

- **Datenbanken** — PostgreSQL, MariaDB, MongoDB, Redis und RabbitMQ akzeptieren `encrypted` bei der Erstellung, um ihren Speicher im Ruhezustand zu verschlüsseln. Die Wahl ist endgültig: In einer Aktualisierung führt das Feld zu einem Fehler.

- **Kubernetes** — `encrypted` verschlüsselt bei der Erstellung eines Clusters die Disks seiner Knoten im Ruhezustand und standardmäßig auch die Volumes, die ohne Speicherklasse erstellt werden. Die Wahl ist endgültig (Code 70210 bei einer Aktualisierung).

- **Kubernetes** — Jede Knotengruppe liefert `joinedNodes`, die Anzahl der Knoten, die dem Cluster beigetreten sind. Der Wert gilt nur, wenn `joinedNodesKnown` `true` ist.

## Geändert

- **Kubernetes** — Ein Cluster ist erst `ready`, wenn jede Gruppe ihre Mindestanzahl an Knoten erreicht hat und seine wesentlichen Komponenten installiert sind. Bis dahin ist er `provisioning`, danach `error`, wenn der Zustand anhält. `statusDetail.reason` nennt die Ursache: `nodes_not_joined`, `nodes_replacing` oder `addon_failed`. Ein Cluster ohne Knoten, der bisher als `ready` galt, ist es damit nicht mehr.

## Behoben

- **Abrechnung** — Der Verbrauch eines Projekts konnte zu niedrig ausfallen, wenn sich die Größe einer Ressource im Laufe des Monats geändert hatte. Er wird jetzt Tag für Tag berechnet.

- **Backups** — Eine wiederhergestellte Instanz kann nach der Wiederherstellung wieder geändert werden. Die Korrektur gilt für Wiederherstellungen, die ab dieser Version gestartet werden.

- **VM-Instanzen** — Eine Instanz, die zum ersten Mal startet, wird nicht mehr für einen kurzen Moment als `stopped` gemeldet.

## Veraltet

- **Disks** — Eine Disk aus einem eigenen Windows-Image ohne `windowsLicense` zu erstellen wird vorerst noch akzeptiert und in einer kommenden Version abgelehnt. Senden Sie ab sofort `hikube` oder `byol`.

:::warning Kommende Änderungen für Windows-Instanzen
In einer kommenden Version richtet sich die Lizenz einer Instanz nach der ihrer Systemdisk:

- eine Instanz, die auf einer importierten und als `hikube` angegebenen Disk startet, nutzt die von Hikube bereitgestellte Lizenz, die dann abgerechnet wird. Mit `byol` oder ohne Angabe ist das nicht der Fall;
- der Austausch der Systemdisk einer gestoppten Instanz kann beim nächsten Start ihre Lizenz und damit ihre Abrechnung ändern;
- gibt eine Erstellung sowohl ein Image als auch eine vorhandene Systemdisk an, bestimmt die Disk die Lizenz und nicht mehr das Image;
- importierte Windows-Instanzen erhalten ein TPM und persistente UEFI-Variablen, wie die des Katalogs;
- ein für Windows zu kleiner Instanztyp wird bei der Aktualisierung abgelehnt.

Wenn Sie eine eigene Lizenz verwenden, geben Sie beim Erstellen Ihrer Disks `byol` an.
:::
