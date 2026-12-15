---
title: "Die Ressourcen eines Clusters ändern — MongoDB"
sidebar_label: "Die Ressourcen eines Clusters ändern"
sidebar_position: 2
---

# Die Ressourcen eines Clusters ändern

Diese Anleitung erklärt, wie Sie einen bestehenden MongoDB-Cluster über die [Hikube-Konsole](https://console.hikube.cloud) anpassen: Preset (CPU und Arbeitsspeicher), Disk-Größe, Anzahl der Replicas, Version und externer Zugriff.

## Voraussetzungen

- Ein bestehender **MongoDB**-Cluster in Ihrem Projekt
- Ausreichende Projekt-Quotas für die neue Konfiguration

## Was geändert werden kann

| Parameter | Nach der Erstellung änderbar |
|-----------|---------------------------|
| **MongoDB Version** | Ja, nur auf eine höhere Version |
| **Disk size (GB)** | Ja, nur Vergrößerung |
| **External access** | Ja |
| **Preset** | Ja, die Instanzen starten neu |
| **Number of replicas** | 2 bis 8 bei einem Cluster. Ein Standalone (1 Replica) bleibt einer: „The mode cannot be changed after creation“ |
| **Sharding** | Nein, die Option ist im Änderungsformular nicht enthalten |

Um von einem Standalone zu einem Cluster zu wechseln oder umgekehrt, erstellen Sie einen neuen Cluster oder [wenden Sie sich an den Support](mailto:support@hidora.io). Um die Topologie (Sharding) zu ändern, [wenden Sie sich an den Support](mailto:support@hidora.io).

## Schritte

### 1. Das Änderungsformular öffnen

1. Öffnen Sie **DB & Messaging** → **MongoDB**.
2. Öffnen Sie den Cluster und klicken Sie dann auf **Edit** (oder verwenden Sie **Actions** → **Edit** in der Liste).

Die Seite **Edit MongoDB cluster** zeigt die Karte **Cluster settings** und die Auswirkung auf die Quotas des Projekts an.

### 2. Die Parameter anpassen

- **Preset**: Wählen Sie die neue Größe (CPU und Arbeitsspeicher jedes Knotens).
- **Disk size (GB)**: Geben Sie die neue Kapazität ein, mindestens die aktuelle Größe. Ein kleinerer Wert zeigt „The disk size cannot be reduced: N GB minimum.“ an und wird nicht gespeichert.
- **MongoDB Version**: Wählen Sie die Zielversion. Das Formular bietet nur die aktuelle Version und höhere Versionen an.
- **Number of replicas**: Wählen Sie bei einem Cluster 2 bis 8 Knoten. Das Feld ist bei einem Standalone ausgegraut.
- **External access**: Aktivieren oder deaktivieren Sie die Erreichbarkeit im öffentlichen Internet.

:::tip
MongoDB unterstützt Major-Upgrades nur von einer Version zur nächsten (6.0 → 7.0 → 8.0). Das Formular bietet alle höheren Versionen an, auch einen Versionssprung: Überspringen Sie keine Version.
:::

Wenn Sie die Version oder das Preset ändern, erscheint die Warnung „The cluster instances will restart“: Die Änderung startet die Instanzen des Clusters beim Speichern neu. Eine aktualisierte Version kann nicht mehr herabgestuft werden. Planen Sie sie außerhalb von Spitzenlastzeiten.

### 3. Speichern

Klicken Sie auf **Save**. Die Meldung „Cluster updated“ bestätigt die Übernahme. Überschreitet die neue Konfiguration die Quotas des Projekts, bleibt die Schaltfläche inaktiv.

:::note
Die API wendet dieselben Regeln an: Eine niedrigere Version als die aktuelle wird mit dem Code `150203` abgelehnt, eine kleinere Disk-Größe als die aktuelle mit dem Code `150204`.
:::

## Überprüfung

Die Seite des Clusters zeigt die neuen Werte in den Karten **MongoDB Version**, **Replicas**, **Allocated Size** und **Preset** an. Prüfen Sie in `mongosh` den belegten Speicherplatz:

```javascript
db.stats({ scale: 1024 * 1024 })
```

## Weiterführende Informationen

- [MongoDB-Konzepte](../concepts.md): Replikation, Presets, Netzwerkzugriff
- [Sharding konfigurieren](./configure-sharding.md)
