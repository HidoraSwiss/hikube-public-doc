---
title: Hikube API v1.7.2
authors: [hikube]
tags: [release]
---

Diese Korrekturversion listet die an ein Subnetz angeschlossenen Instanzen mit ihrer Adresse auf. Backup-Pläne bleiben während Wartungsarbeiten an der Plattform erhalten, und die Beschreibung des Felds `status` nennt die abgeschlossene Liste seiner Werte.

<!-- truncate -->

## Hinzugefügt

- **Netzwerk** — `GET /network/v1alpha1/projects/{projectId}/vpcs/{vpcName}/subnets/{subnetName}/members` listet die Mitglieder eines Subnetzes auf: für jede angeschlossene Instanz ihre Kennung, ihren Namen und ihre IPv4-Adresse in diesem Subnetz. Die Adresse bleibt leer, solange die Instanz gestoppt ist oder startet. Die Liste ist paginiert (standardmäßig 100 Einträge, höchstens 500) und nach Namen sortiert.

## Geändert

Diese Änderungen betreffen ein bestehendes Verhalten der API.

- **Ressourcenstatus** — Das Feld `status` von Buckets, Festplatten, Instanzen, Kubernetes-Clustern, verwalteten Datenbanken, VPCs und Projekten nennt nun die abgeschlossene Liste seiner Werte in der OpenAPI-Beschreibung. Die Werte ändern sich nicht. Ein neuer Wert wird im Changelog angekündigt, bevor er zurückgegeben wird.

## Behoben

- **Backups** — Ein Backup-Plan konnte während Wartungsarbeiten an der Plattform verschwinden. Pläne bleiben nun erhalten.

- **VM-Instanzen** — Eine Instanz, deren virtuelle Maschine noch nicht lesbar ist, gibt den Status `unknown` statt einer leeren Zeichenkette zurück.

- **Autorisierung** — Eine fehlerhafte Projekt- oder Organisationskennung wird mit einem 403-Fehler statt einem 500-Fehler abgelehnt. Ohne Rechte an einer gesperrten Organisation ist die Antwort nun derselbe 403-Fehler wie für eine unbekannte Organisation.
