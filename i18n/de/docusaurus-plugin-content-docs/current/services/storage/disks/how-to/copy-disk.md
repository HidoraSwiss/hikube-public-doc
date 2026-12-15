---
title: "Eine Disk kopieren"
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# Eine Disk kopieren

Eine **Kopie** ist eine neue Disk mit dem Inhalt einer Disk desselben Projekts, die unverändert bleibt. Sie dient zum Beispiel dazu, ein Update an einer Kopie der Daten zu testen oder eine unverschlüsselte Disk zu verschlüsseln und ihre Replikation zu ändern: zwei Optionen, die bei der Erstellung festgelegt werden.

## Voraussetzungen

- Eine **Disk** mit dem Status **Ready** oder an eine **gestoppte** VM angebunden
- Ein verfügbares Speicher-Quota von mindestens dem **Doppelten der Größe der Kopie**: Die Disk belegt während der Kopie das Doppelte ihrer Größe und kehrt danach zu ihrer Größe zurück
- Für den Tab **API**: ein `admin`-API-Schlüssel des Projekts und die Variablen `HIKUBE_API`, `HIKUBE_API_KEY` und `PROJECT_ID` (siehe [Die Umgebung vorbereiten](../../../../api/quick-start.md#environnement)); die Beispiele verwenden `curl` und `jq`

## Was die Kopie übernimmt

| Element | Auf der Kopie |
|---------|---------------|
| **Inhalt** | Identisch mit dem der kopierten Disk |
| **Größe** | Mindestens die der kopierten Disk, plus 1 GiB, um die Kopie einer unverschlüsselten Disk zu verschlüsseln |
| **Verschlüsselung** | Vorgegeben, wenn die kopierte Disk verschlüsselt ist; sonst nach Wahl |
| **Replikation** | Nach Wahl, unabhängig von der der kopierten Disk |

## Schritte

### 1. Die VM stoppen, die die Disk verwendet

Eine Disk, die von einer gestarteten VM eingehängt ist, kann nicht kopiert werden. Zeigt **Attached to** eine VM an, stoppen Sie sie zuerst. Die Disk muss nicht getrennt werden.

### 2. Die Kopie erstellen

<Tabs groupId="interface">
<TabItem value="console" label="Console" default>

1. Öffnen Sie **Infrastructure** → **Disks**. Wählen Sie im Aktionsmenü der Disk **Copy**, oder öffnen Sie ihre Seite und klicken Sie auf **Copy disk**. Der Erstellungsassistent öffnet sich mit dieser Disk als Quelle.
2. Geben Sie im Schritt **General** den **Disk Name** ein.
3. Im Schritt **Source** ist **Copy of a disk** ausgewählt, mit der **Disk to copy**. Eine Disk, die momentan nicht kopiert werden kann, ist ausgegraut, mit der Begründung.
4. Passen Sie im Schritt **Configuration** bei Bedarf Größe, Replikation und Verschlüsselung an. Die Anzeige **Project usage while copying** zählt die doppelte Größe der Disk.
5. Prüfen Sie im Schritt **Summary** die Quelle und klicken Sie dann auf **Create disk**.

</TabItem>
<TabItem value="api" label="API">

Erstellen Sie eine Disk und geben Sie die zu kopierende Disk in `data.disk.name` an:

```bash
curl -sS -X POST "$HIKUBE_API/disk/v1alpha1/projects/$PROJECT_ID/disks" \
  -H "X-Hikube-Api-Key: $HIKUBE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "data01copy",
    "asyncReplication": true,
    "data": {"disk": {"name": "data01"}}
  }'
```

- `data.disk.name`: Disk desselben Projekts; senden Sie das Feld nicht zusammen mit `data.image`;
- `size`: optional; ohne dieses Feld hat die Kopie die kleinstmögliche Größe;
- `encrypted`: `true`, um die Kopie einer unverschlüsselten Disk zu verschlüsseln; ohne Wirkung, wenn die kopierte Disk bereits verschlüsselt ist;
- `asyncReplication`: ohne dieses Feld ist die Replikation synchron.

</TabItem>
</Tabs>

### 3. Die Kopie verfolgen

<Tabs groupId="interface">
<TabItem value="console" label="Console" default>

Die Disk durchläuft **Creating**, dann **Downloading** mit dem Fortschritt in Prozent und schließlich **Ready**. Die Liste zeigt **Copy of** gefolgt vom Namen der kopierten Disk an.

</TabItem>
<TabItem value="api" label="API">

```bash
curl -sS "$HIKUBE_API/disk/v1alpha1/projects/$PROJECT_ID/disks/data01copy" \
  -H "X-Hikube-Api-Key: $HIKUBE_API_KEY" | jq '{name, size, status, downloadProgress, data}'
```

`status` wechselt von `provisioning` zu `downloading` und dann zu `ready`.

</TabItem>
</Tabs>

:::warning Gestoppte VM während der Kopie
Die VM der kopierten Disk kann erst starten, wenn die Kopie abgeschlossen ist (Code `20211` bei der API). Starten Sie sie, sobald die Kopie den Status **Ready** hat.
:::

## Die Kopie verwenden

Binden Sie die Kopie wie jede Daten-Disk an eine VM an (siehe [Eine Disk an eine VM anbinden](./attach-to-vm.md)).

:::note Kopie einer System-Disk
Die Konsole bietet eine Kopie nicht als **System Disk (Boot)** an. Um eine neue VM von der Kopie einer System-Disk zu starten, erstellen Sie die VM über die API: Setzen Sie die Kopie an die erste Stelle in `disks` und geben Sie in `image` das Image der ursprünglichen Disk an.
:::

## Kopie abgelehnt

| Grund | API-Code | Maßnahme |
|-------|----------|----------|
| Die Disk ist von einer gestarteten VM eingehängt | `30203` | Stoppen Sie die VM |
| Die Disk ist nicht bereit | `30204` | Warten Sie, bis sie **Ready** ist |
| Die Disk wird gerade gelöscht | `30205` | Wählen Sie eine andere Disk |
| Die Disk wird bereits kopiert | `30206` | Warten Sie das Ende dieser Kopie ab: Es kann immer nur eine Kopie einer Disk laufen |
| Das Speicher-Quota reicht nicht aus | `30202` | Geben Sie Speicher frei oder erhöhen Sie das Quota: Erforderlich ist das Doppelte der Größe der Kopie |
| Die angeforderte Größe ist zu klein | `30102` | Fordern Sie mindestens die Größe der kopierten Disk an, plus 1 GiB, um eine unverschlüsselte Disk zu verschlüsseln |

## Weiterführende Informationen

- [Konzepte](../concepts.md)
- [Die Größe einer Disk ändern](./resize.md)
- [Fehlercodes der API](../../../../api/errors.md)
