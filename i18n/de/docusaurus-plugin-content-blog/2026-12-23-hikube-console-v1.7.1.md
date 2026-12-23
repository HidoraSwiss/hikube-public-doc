---
title: Hikube Console v1.7.1
authors: [hikube]
tags: [release]
---

Die Konsole zeigt die Windows-Lizenz jeder VM an und weist darauf hin, wenn ein Wechsel der System-Disk die Abrechnung ändert.

<!-- truncate -->

## Hinzugefügt

- **VM-Instanzen** — Die Seite einer Windows-VM zeigt ihre Lizenz an: **Hikube licence**, **Your own licence** oder **Not billed**. Siehe [Windows-Lizenz](/services/compute/concepts/#windows-lizenz).

- **VM-Instanzen** — Bevor Sie die System-Disk einer VM ersetzen, zeigt die Zusammenfassung an, ob die Windows-Lizenz ab dem nächsten Start abgerechnet wird oder nicht mehr.

## Geändert

- **VM-Instanzen** — Bei einer VM auf einer vorhandenen Disk berücksichtigt die Kostenschätzung die Windows-Lizenz dieser Disk. Kann die Konsole diese Lizenz nicht bestätigen, rechnet sie sie nicht ein und weist darauf hin.

- **VM-Instanzen** — Der Assistent bietet für eine VM auf einer vorhandenen Windows-Disk kein cloud-init-Skript mehr an.

- **VM-Instanzen** — Ist ein Instanztyp zu klein für eine VM, nennt die Fehlermeldung das Minimum an vCPU und Arbeitsspeicher.

## Behoben

- **Fehlermeldungen** — Fehlerbanner sind im hellen Design wieder lesbar.

- **SSH-Schlüssel** — Die Meldung bei einem ungültigen SSH-Schlüssel nennt das erwartete Format.

- **Disks** — Die URL eines eigenen Images wird nicht mehr als Fehler gemeldet, bevor Sie sie eingegeben haben.
