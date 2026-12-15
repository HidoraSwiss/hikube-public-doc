---
title: "Die Ressourcen eines Clusters ändern — MariaDB"
sidebar_label: "Die Ressourcen eines Clusters ändern"
sidebar_position: 2
---

# Die Ressourcen eines Clusters ändern

Diese Anleitung erklärt, wie Sie einen bestehenden MariaDB-Cluster in der [Hikube-Konsole](https://console.hikube.cloud) anpassen: Preset (CPU und Arbeitsspeicher), Disk-Größe, Anzahl der Replicas, Version und externer Zugriff.

## Voraussetzungen

- Ein bestehender **MariaDB**-Cluster in Ihrem Projekt
- Ausreichende Projekt-Quotas für die neue Konfiguration

## Was geändert werden kann

| Parameter | Nach der Erstellung änderbar |
|-----------|---------------------------|
| **MariaDB Version** | Ja, nur auf eine höhere Version |
| **Disk size (GB)** | Ja, nur Vergrößerung |
| **External access** | Ja |
| **Preset** | Ja, die Instanzen starten neu |
| **Number of replicas** | 2 bis 8 bei einem Cluster. Ein Standalone (1 Replica) bleibt einer: „The mode cannot be changed after creation“ |

Um von einem Standalone zu einem Cluster zu wechseln oder umgekehrt, erstellen Sie einen neuen Cluster oder [wenden Sie sich an den Support](mailto:support@hidora.io).

## Schritte

### 1. Das Änderungsformular öffnen

1. Öffnen Sie **DB & Messaging** → **MariaDB**.
2. Öffnen Sie den Cluster und klicken Sie dann auf **Edit** (oder verwenden Sie in der Liste **Actions** → **Edit**).

Die Seite **Edit MariaDB cluster** zeigt die Karte **Cluster settings** und die Auswirkung auf die Quotas des Projekts an.

### 2. Die Parameter anpassen

- **Preset**: Wählen Sie die neue Größe (CPU und Arbeitsspeicher jedes Knotens).
- **Disk size (GB)**: Geben Sie die neue Kapazität ein, mindestens die aktuelle Größe. Ein kleinerer Wert zeigt „The disk size cannot be reduced: N GB minimum.“ an und wird nicht gespeichert.
- **MariaDB Version**: Wählen Sie die Zielversion aus. Das Formular bietet nur die aktuelle Version und höhere Versionen an: MariaDB unterstützt kein Downgrade.
- **Number of replicas**: Wählen Sie bei einem Cluster 2 bis 8 Knoten. Das Feld ist bei einem Standalone ausgegraut.
- **External access**: Aktivieren oder deaktivieren Sie die Verfügbarkeit im öffentlichen Internet.

Wenn Sie die Version oder das Preset ändern, erscheint die Warnung „The cluster instances will restart“: Die Änderung startet die Instanzen des Clusters beim Speichern neu. Eine aktualisierte Version kann nicht mehr herabgestuft werden. Planen Sie sie außerhalb von Spitzenlastzeiten.

### 3. Speichern

Klicken Sie auf **Save**. Die Meldung „Cluster updated“ bestätigt die Übernahme. Überschreitet die neue Konfiguration die Quotas des Projekts, bleibt die Schaltfläche inaktiv.

:::note
Die API wendet dieselben Regeln an: Eine niedrigere Version als die aktuelle wird mit dem Code `110203` abgelehnt, eine kleinere Disk-Größe als die aktuelle mit dem Code `110204`.
:::

:::tip
Vergrößern Sie die Disk, bevor sie voll ist. So messen Sie den belegten Speicherplatz pro Datenbank:

```sql
SELECT table_schema, ROUND(SUM(data_length + index_length) / 1024 / 1024, 1) AS size_mb
FROM information_schema.tables
GROUP BY table_schema;
```
:::

## Überprüfung

Die Seite des Clusters zeigt die neuen Werte in den Karten **MariaDB Version**, **Replicas**, **Allocated Size** und **Preset** an, und den Status des **External Access** in der Karte **Connection and network**.

## Weiterführende Informationen

- [MariaDB-Konzepte](../concepts.md): Replikation, Presets, Netzwerkzugriff
- [Benutzer und Datenbanken verwalten](./manage-users-databases.md)
