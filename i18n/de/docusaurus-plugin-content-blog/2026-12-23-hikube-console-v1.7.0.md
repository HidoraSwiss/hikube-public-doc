---
title: Hikube Console v1.7.0
authors: [hikube]
tags: [release]
---

Mit dieser Version lassen sich verwaltete Datenbanken und Kubernetes-Cluster im Ruhezustand verschlüsseln und die Windows-Lizenz einer Disk wählen. Die Konsole erklärt außerdem, warum ein Kubernetes-Cluster nicht bereit ist.

<!-- truncate -->

## Hinzugefügt

- **Datenbanken und Kubernetes** — Die Option **Enable encryption at rest (LUKS)** der Erstellungsassistenten verschlüsselt die Daten einer PostgreSQL-, MariaDB-, MongoDB-, Redis- oder RabbitMQ-Datenbank. Bei einem Kubernetes-Cluster verschlüsselt sie die Disks der Knoten und standardmäßig die Volumes, die ohne Speicherklasse erstellt werden. Sie lässt sich nach der Erstellung nicht mehr ändern.

- **Disks** — Bei einem eigenen Image fragt der Assistent nach dem **Image system**, Linux oder Windows, und dann nach der **Windows licence**: **Hikube licence** oder **Your own licence**. System und Lizenz einer Disk werden danach auf ihrer Seite angezeigt.

- **Kubernetes** — Ist ein Cluster nicht bereit, nennen die Liste und die Seite des Clusters die Ursache, zum Beispiel **Waiting for nodes** oder **Quota reached**, und was zu tun ist.

## Geändert

- **Kubernetes** — Angezeigt wird die Anzahl der Knoten, die dem Cluster tatsächlich beigetreten sind, mit dem Autoscaling-Bereich, statt der Summe der Mindestwerte.

## Behoben

- **Lesbarkeit** — Zu blasse Texte im hellen Design sind besser lesbar: im Dashboard, in der Seitenleiste und in den Menüs.

- **Erstellung von Ressourcen** — Die Erstellungsseiten scrollen nicht mehr ins Leere unterhalb ihres Inhalts.
