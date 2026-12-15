---
title: "Die Konfiguration eines Clusters ändern"
---

# Die Konfiguration eines RabbitMQ-Clusters ändern

Diese Anleitung erklärt, welche Parameter eines RabbitMQ-Clusters nach seiner Erstellung in der [Hikube-Konsole](https://console.hikube.cloud) geändert werden können und wie Sie dabei vorgehen.

## Voraussetzungen

- Ein in Ihrem Projekt erstellter **RabbitMQ-Cluster**
- Eine ausreichende Projekt-Quota, wenn Sie das Preset, die Disk-Größe oder die Anzahl der Replicas erhöhen

## Änderbare Parameter

| Parameter | Nach der Erstellung änderbar | Hinweis |
|-----------|---------------------------|----------|
| **RabbitMQ Version** | Ja | Aktuelle Version und höhere Versionen aus 4.2, 4.1, 4.0, 3.13 |
| **Disk size (GB)** | Ja | Kapazität pro Knoten, nur Vergrößerung, im Rahmen der Speicher-Quota des Projekts |
| **External access** | Ja | Siehe [Externen Zugriff konfigurieren](./configure-external-access.md) |
| **Preset** | Ja | CPU und Arbeitsspeicher jedes Knotens; die Instanzen starten neu |
| **Number of replicas** | 2 bis 8 bei einem Cluster | Ein Standalone (1 Replica) bleibt einer: „The mode cannot be changed after creation“ |

## Schritte

### 1. Das Änderungsformular öffnen

1. Klicken Sie im Menü **DB & Messaging** → **RabbitMQ** auf den Cluster.
2. Klicken Sie auf **Edit**. Sie können auch in der Liste das Aktionsmenü des Clusters öffnen und **Edit** wählen.

Die Seite **Edit RabbitMQ cluster** zeigt die Karte **Cluster settings** an. Das Feld **Number of replicas** ist dort bei einem Standalone ausgegraut.

### 2. Die Parameter anpassen

- **RabbitMQ Version**: Wählen Sie die Zielversion aus. Das Formular bietet nur die aktuelle Version und höhere Versionen an.
- **Preset**: Wählen Sie die neue Größe (CPU und Arbeitsspeicher jedes Knotens).
- **Disk size (GB)**: Geben Sie die neue Kapazität pro Knoten ein. Die Größe kann nur erhöht werden: Ein kleinerer Wert zeigt „The disk size cannot be reduced: N GB minimum.“ an und wird nicht gespeichert.
- **Number of replicas**: Wählen Sie bei einem Cluster 2 bis 8 Knoten. Das Feld ist bei einem Standalone ausgegraut.
- **External access**: Aktivieren oder deaktivieren Sie den Schalter.

:::warning Versions- oder Preset-Wechsel
Wenn Sie die Version oder das Preset ändern, erscheint die Warnung „The cluster instances will restart“. Eine aktualisierte Version kann nicht mehr herabgestuft werden. Beim Versionswechsel werden die RabbitMQ-Knoten nacheinander neu erstellt: Mit nur einem Replica ist der Cluster während des Neustarts nicht verfügbar (etwa ein bis zwei Minuten), und die Clients müssen sich neu verbinden. Die Adressen in den Bereichen **Internal** und **External** ändern sich nicht. Testen Sie den Versionswechsel auf einem Nicht-Produktionscluster, bevor Sie ihn auf einen Produktionscluster anwenden, und prüfen Sie die Kompatibilität Ihrer Clients mit der Zielversion.
:::

### 3. Speichern

Klicken Sie auf **Save**. Die Meldung „Cluster updated“ bestätigt, dass die Parameter angewendet wurden, und die Konsole kehrt zur Detailseite zurück.

Lässt die Quota des Projekts die neue Konfiguration nicht zu, bleibt die Schaltfläche **Save** inaktiv.

:::note
Die API wendet dieselben Regeln an: Eine niedrigere Version als die aktuelle wird mit dem Code `140203` abgelehnt, eine kleinere Disk-Größe als die aktuelle mit dem Code `140204`.
:::

## Von einem Standalone zu einem Cluster wechseln

Der Modus wird bei der Erstellung festgelegt. Es gibt zwei Möglichkeiten:

- **Einen neuen Cluster erstellen** mit der gewünschten Konfiguration, die VHosts und Benutzer neu anlegen und dann Ihre Anwendungen umstellen;
- **Den Support kontaktieren**: Diese Änderung wird in der Konsole nicht angeboten; [wenden Sie sich an den Support](mailto:support@hidora.io).

:::warning Anzahl der Knoten verringern
Bevor Sie die Anzahl der Replicas eines RabbitMQ-Clusters verringern, [wenden Sie sich an den Support](mailto:support@hidora.io). Die entfernten Knoten können Queues hosten.
:::

## Überprüfung

Auf der Detailseite des Clusters zeigt der Abschnitt **General Information** die aktualisierte **Version** und **Volume Size** an, der Abschnitt **Connection** den Status des **External Access**.

## Weiterführende Informationen

- [Konzepte](../concepts.md): Bereitstellungsmodi und Presets
- [VHosts und Benutzer verwalten](./manage-vhosts-users.md)
