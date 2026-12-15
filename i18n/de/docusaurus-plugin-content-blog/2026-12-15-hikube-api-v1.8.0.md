---
title: Hikube API v1.8.0
authors: [hikube]
tags: [release]
---

Diese Version erstellt eine Disk als Kopie einer Disk des Projekts, liefert den bewerteten Verbrauch eines Projekts über einen Monat und gibt die öffentlichen Adressen eines Kubernetes-Clusters an. Ressourcenlisten können jetzt seitenweise gelesen werden.

<!-- truncate -->

## Hinzugefügt

- **Disks** — `POST /disk/v1alpha1/projects/{projectId}/disks` akzeptiert `data.disk.name`, um eine Disk als Kopie einer Disk desselben Projekts zu erstellen, anstelle von `data.image`. Die Kopie behält das Betriebssystem und die Verschlüsselung ihrer Quelle; ihr Replikationsmodus ist der angeforderte. Sie kann größer als ihre Quelle sein, nie kleiner: ohne `size` übernimmt sie die Größe der Quelle (plus 1 GiB, um die Kopie einer unverschlüsselten Disk zu verschlüsseln). Während des Kopierens ist die Disk `provisioning`, dann `downloading` mit `downloadProgress`, und sie belegt das Doppelte ihrer Größe im Speicherkontingent des Projekts. Neue Fehlercodes: 30106 (Image und Disk zusammen gesendet oder ungültiger Name), 30107 (Quelldisk im Projekt nicht gefunden), 30203 (Quelldisk von einer laufenden Instanz eingebunden: diese zuerst stoppen), 30204 (Quelldisk nicht bereit), 30205 (Quelldisk wird gelöscht), 30206 (Quelldisk wird bereits kopiert).

- **VM-Instanzen** — Eine Instanz startet nicht, solange eine ihrer Disks kopiert wird: Erstellen, Starten und Neustarten liefern den Code 20211 und gelingen, sobald die Kopie bereit ist.

- **Abrechnung** — `GET /billing/v1alpha1/projects/{projectId}/usage?currency=CHF&period=2026-12` liefert den Verbrauch eines Projekts zum Katalogpreis über einen Kalendermonat (UTC): eine Summe, einen Betrag pro Kategorie (Instanzen, Datenbanken, Kubernetes, GPU, Lizenzen, Netzwerk, Blockspeicher, Objektspeicher) und eine Zeile pro Ressource. Für den laufenden Monat enthält die Antwort zusätzlich eine Hochrechnung auf das Monatsende im Tempo der letzten Stunde. Es ist keine Rechnung: Es werden weder Tarif, Rabatt noch Gebühren angewendet. `currency` ist `CHF` oder `EUR`; `period` ist für den laufenden Monat leer und umfasst höchstens die letzten 12 Monate, ab November 2026. Neue Fehlercodes: 170101 (ungültiger Zeitraum) und 170500 (Verbrauch vorübergehend nicht verfügbar).

- **Kubernetes** — Ein Cluster liefert `loadBalancers`: einen Eintrag pro im Cluster erstelltem Service vom Typ LoadBalancer, mit seiner öffentlichen IPv4-Adresse, seinem Namespace, seinem Namen und seinen Ports. Eine Adresse bleibt gleich, solange ihr Service besteht.

- **Paginierung** — Die Listen der Kubernetes-Cluster, Buckets und ihrer Benutzer, VPCs und Subnetze, verwalteten Datenbanken (PostgreSQL, MariaDB, MongoDB, Redis, RabbitMQ) und ihrer Benutzer, Datenbanken und vhosts akzeptieren `pageSize` (höchstens 500) und `pageToken` und liefern `nextPageToken`. Ohne diese Parameter wird wie bisher die ganze Liste geliefert.

## Geändert

- **Abrechnung** — Objektspeicherpreise gelten pro gespeichertem dezimalem Gigabyte (10⁹ Byte), Lizenzpreise pro vCPU der Instanz. Die Beträge ändern sich nicht: Nur die Beschreibungen werden präzisiert.

## Entfernt

- **VM-Instanzen** — Das Image openSUSE Leap 15.6 hat sein Lebensende erreicht und wird für neue Instanzen nicht mehr angeboten. Bestehende Instanzen laufen weiter. Für neue Instanzen openSUSE Leap 16.0 verwenden.
