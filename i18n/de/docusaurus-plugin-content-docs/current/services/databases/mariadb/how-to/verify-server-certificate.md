---
title: "Server-Zertifikat überprüfen — MariaDB"
sidebar_label: "Server-Zertifikat überprüfen"
sidebar_position: 6
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# Server-Zertifikat überprüfen

Diese Anleitung erklärt, wie Sie das Zertifikat der Zertifizierungsstelle (CA) eines MariaDB-Clusters abrufen und so einsetzen, dass Ihre Clients den Server überprüfen, mit dem sie sich verbinden. Eine verschlüsselte Verbindung ohne diese Prüfung schützt den Datenverkehr, garantiert aber nicht, dass Sie mit Ihrem Cluster sprechen.

## Voraussetzungen

- Ein **MariaDB**-Cluster mit dem Status **Ready** in Ihrem Projekt
- Das Recht, diesen Cluster anzuzeigen
- Für den Tab **API**: ein API-Schlüssel des Projekts (Leserecht genügt) und die Variablen `HIKUBE_API`, `HIKUBE_API_KEY` und `PROJECT_ID` (siehe [Umgebung vorbereiten](../../../../api/quick-start.md#environnement)); das Beispiel verwendet `curl` und `jq`

## Schritte

### 1. CA-Zertifikat herunterladen

<Tabs groupId="interface">
<TabItem value="console" label="Console" default>

1. Öffnen Sie **DB & Messaging** → **MariaDB** und dann den Cluster.
2. In der Karte **Connection** zeigt der Abschnitt **CA certificate** das Ablaufdatum an.
3. Klicken Sie auf **Download CA certificate**: Die Datei `<name>-ca.crt` wird gespeichert.

</TabItem>
<TabItem value="api" label="API">

```bash
curl -sS "$HIKUBE_API/mariadb/v1alpha1/projects/$PROJECT_ID/clusters/demomaria/ca-certificate" \
  -H "X-Hikube-Api-Key: $HIKUBE_API_KEY" | jq -r .pem > demomaria-ca.crt
```

Die Antwort enthält das Zertifikat im PEM-Format (`pem`) und für jedes Zertifikat das Ablaufdatum (`expiresAt`) und den SHA-256-Fingerabdruck (`sha256Fingerprint`). Sie enthält keinen privaten Schlüssel.

</TabItem>
</Tabs>

:::note
Direkt nach dem Anlegen des Clusters ist das Zertifikat noch nicht verfügbar: Die Konsole zeigt dies an, und die API antwortet mit `400` und dem Code `110208`. Versuchen Sie es erneut, sobald der Cluster den Status **Ready** hat.
:::

### 2. Client konfigurieren

Geben Sie die Datei als vertrauenswürdige Stelle an und verlangen Sie nur die Prüfung der CA:

```bash
mysql -h <host> -u <user> -p --ssl-mode=VERIFY_CA --ssl-ca=demomaria-ca.crt
```

Die externe Adresse des Clusters ist eine IP-Adresse, die im Server-Zertifikat nicht genannt ist: Prüfen Sie die CA (`verify-ca`), nicht den Hostnamen (`verify-full`).

Aus demselben Grund scheitert der Client `mariadb` an der IP-Adresse, sobald ihm ein CA-Zertifikat übergeben wird: Verwenden Sie einen Client, der nur die CA prüfen kann, etwa `mysql` (`--ssl-mode=VERIFY_CA`) oder Konnektoren mit `sslMode=verify-ca`.

## Erneuerung

Das CA-Zertifikat ist 3 Jahre gültig und wird vor Ablauf automatisch erneuert. Bestehende Verbindungen sind nicht betroffen, aber die von Ihrem Client gespeicherte Kopie wird ab ihrem Ablaufdatum nicht mehr akzeptiert.

:::tip
Laden Sie das Zertifikat nach der Erneuerung und vor dem angezeigten Datum erneut herunter: Die Konsole warnt 14 Tage vorher. Zur Automatisierung lesen Sie `expiresAt` in der API-Antwort.
:::

## Überprüfung

Ein Zertifikat, das nicht zum Server passt, lässt die Verbindung scheitern (`certificate verify failed`). Eine erfolgreiche Verbindung, oder eine, die erst bei der Anmeldung scheitert, bestätigt, dass der Server überprüft wurde.

## Weiterführend

- [MariaDB-Konzepte](../concepts.md)
- [Cluster neu starten](./restart-cluster.md)
