---
title: "Windows auf einer VM aktivieren"
description: "Die Aktivierung von Windows auf einer Hikube-VM prüfen, Windows mit der Hikube licence aus Ihrem eigenen Image aktivieren oder Ihre eigene Lizenz verwenden."
---

# Windows auf einer VM aktivieren

Was zu tun ist, hängt vom Image und von der Lizenz der System-Disk ab:

| System-Disk | Aktivierung |
|-------------|-------------|
| Windows-Image aus dem Katalog | Automatisch, nichts zu tun |
| Ihr Image, **Hikube licence** | Über den Aktivierungsdienst von Hikube, einmalig einzurichten |
| Ihr Image, **Your own licence** | Mit Ihrem Schlüssel |

Die Lizenz der System-Disk bestimmt auch die Abrechnung: siehe [Windows-Lizenz](../concepts.md#windows-lizenz).

Führen Sie die Befehle dieser Seite in der VM aus, in einer als Administrator geöffneten Eingabeaufforderung.

## Die Aktivierung prüfen

```bat
cscript //nologo C:\Windows\System32\slmgr.vbs /dlv
```

**Erwartetes Ergebnis:** Die Zeile **License Status** zeigt **Licensed** an.

Auf einer neuen VM kann die Aktivierung einige Stunden dauern: Windows versucht es alle 2 Stunden selbst erneut. Nach der Aktivierung erneuert Windows sie automatisch, solange die VM läuft.

## Ihr Image mit der Hikube licence aktivieren

### Voraussetzungen

- Eine als **Hikube licence** angegebene System-Disk
- Eine Volumenedition von Windows Server. Eine Evaluierungsversion lässt sich nicht aktivieren: Konvertieren Sie sie zuerst

### Schritte

1. Suchen Sie den öffentlichen Schlüssel Ihrer Edition in der [Liste von Microsoft](https://learn.microsoft.com/windows-server/get-started/kms-client-activation-keys). Dieser Schlüssel ist keine Lizenz: Er weist Windows an, sich bei einem Aktivierungsdienst zu aktivieren.
2. Installieren Sie ihn und geben Sie die Adresse des Hikube-Dienstes an:

```bat
cscript //nologo C:\Windows\System32\slmgr.vbs /ipk <öffentlicher-Schlüssel-Ihrer-Edition>
cscript //nologo C:\Windows\System32\slmgr.vbs /skms kms.hikube.cloud:1688
cscript //nologo C:\Windows\System32\slmgr.vbs /ato
```

3. [Prüfen Sie die Aktivierung](#die-aktivierung-prüfen).

`kms.hikube.cloud` antwortet nur Hikube-VMs unter Hikube licence.

## Ihre eigene Lizenz verwenden

Die System-Disk muss bei der Erstellung als **Your own licence** angegeben werden. Hikube rechnet die Lizenz dann nicht ab, und die VM hat keinen Zugriff auf den Aktivierungsdienst von Hikube.

```bat
cscript //nologo C:\Windows\System32\slmgr.vbs /ipk <Ihr-Schlüssel>
cscript //nologo C:\Windows\System32\slmgr.vbs /ato
```

Die VM muss das Internet oder Ihren eigenen Aktivierungsserver erreichen können.

:::note Images aus dem Katalog
Die Windows-Images aus dem Katalog stehen immer unter Hikube licence. Um Ihre Lizenz zu verwenden, [erstellen Sie eine Disk aus Ihrem Image](../../storage/disks/how-to/create-from-image.md).
:::

## Windows wird nicht aktiviert

| Symptom | Wahrscheinliche Ursache | Lösung |
|---------|-------------------------|--------|
| Fehler `0xC004F074` oder keine Antwort | Die VM erreicht den Aktivierungsdienst nicht | Prüfen Sie, ob die System-Disk unter **Hikube licence** steht und die Adresse `kms.hikube.cloud:1688` lautet |
| Derselbe Fehler auf einer mit einem VPC verbundenen VM | Die Standardroute von Windows führt über das VPC | Leiten Sie die Standardroute über die Schnittstelle des Standardnetzwerks |
| Fehler `0xC004F038` | Der Aktivierungsdienst kann noch nicht antworten | [Wenden Sie sich an den Support](mailto:support@hidora.io) |

## Weiterführende Informationen

- [Eine Windows-VM erstellen](./install-windows-vm.md)
- [Windows-Lizenz einer Disk](../../storage/disks/concepts.md#windows-lizenz)
