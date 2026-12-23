---
title: Hikube API v1.10.0
authors: [hikube]
tags: [release]
---

In dieser Version richtet sich die Windows-Lizenz einer Instanz nach der ihrer Systemdisk. Die mit v1.9.0 angekündigten Änderungen für Windows-Instanzen aus einem eigenen Image treten in Kraft.

<!-- truncate -->

## Hinzugefügt

- **VM-Instanzen** — Die Antworten enthalten `windowsLicense`: `hikube` für die von Hikube bereitgestellte Lizenz, `byol` für Ihre eigene Lizenz oder ein Windows, dessen Lizenz nie angegeben wurde, sonst leer.

## Geändert

- **VM-Instanzen** — Eine Instanz, die auf einer importierten und als `hikube` angegebenen Windows-Disk erstellt wird, nutzt die von Hikube bereitgestellte Lizenz, die pro vCPU abgerechnet wird. Mit `byol` oder ohne Angabe wird die Lizenz nicht abgerechnet.

- **VM-Instanzen** — Der Austausch der Systemdisk einer gestoppten Instanz kann beim nächsten Start ihre Lizenz und damit ihre Abrechnung ändern. Eine Linux-Disk anstelle einer Windows-Disk beendet die Lizenz.

- **VM-Instanzen** — Gibt eine Erstellung sowohl ein Image als auch eine vorhandene Systemdisk an, bestimmt die Disk die Lizenz.

- **VM-Instanzen** — Neue importierte Windows-Instanzen haben ein TPM und persistente UEFI-Variablen, wie die des Katalogs.

- **VM-Instanzen** — Bei der Aktualisierung einer Instanz wird ein für sie zu kleiner Instanztyp mit dem neuen Code 20118 abgelehnt. Die Meldung nennt das Minimum.

## Behoben

- **VM-Instanzen** — Nach dem Austausch der Systemdisk einer Windows-Instanz gibt die API das von Hikube generierte Initialisierungsskript nicht mehr zurück.

:::note Bestehende Instanzen
Diese Version ändert weder die Lizenz noch die Abrechnung bereits erstellter Instanzen.
:::

:::tip Sie verwenden Ihre eigene Lizenz?
Senden Sie beim Erstellen der Disk `byol` in `windowsLicense`. Eine Disk aus einem eigenen Windows-Image ohne dieses Feld zu erstellen, wird vorerst weiterhin akzeptiert und in einer kommenden Version abgelehnt.
:::
