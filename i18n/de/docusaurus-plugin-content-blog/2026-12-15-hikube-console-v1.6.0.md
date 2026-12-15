---
title: Hikube Console v1.6.0
authors: [hikube]
tags: [release]
---

Diese Version kopiert eine Disk aus der Konsole, zeigt den von der Plattform berechneten Monatsverbrauch und die öffentlichen Adressen von Kubernetes-Clustern an.

<!-- truncate -->

## Hinzugefügt

- **Disks** — Der Erstellungsassistent bietet eine neue Quelle, **Copy of a disk**, die eine Disk mit dem Inhalt einer Disk des Projekts erstellt, ohne diese zu verändern. Die Größe ist mit der Größe der Quelle vorausgefüllt, die zugleich das Minimum ist; die Verschlüsselung ist vorgegeben, wenn die Quelle verschlüsselt ist. Eine Disk, die von einer laufenden Instanz eingebunden ist oder bereits kopiert wird, bleibt in der Liste sichtbar, ausgegraut, mit dem Grund. Die Aktion **Copy** in der Disk-Liste und **Copy disk** auf der Seite einer Disk öffnen den Assistenten für diese Disk. Eine Kopie zeigt **Copy of**, gefolgt vom Namen ihrer Quelle.

- **VM-Instanzen** — Eine VM, deren Disk gerade kopiert wird, kann nicht starten: Die Konsole erklärt dies, nennt die Disk und ihre Kopie und bittet, es nach Abschluss der Kopie erneut zu versuchen.

- **Kubernetes** — Die Seite eines Clusters zeigt seine **Public IPs**: die Adresse jedes LoadBalancer-Service mit seinen Ports, mit einem Klick kopierbar.

## Geändert

- **Dashboard** — Der Monatsverbrauch wird nun von der Plattform zum Katalogpreis berechnet, statt von der Konsole geschätzt zu werden. Jede Disk wird nur einmal gezählt, und die Beträge folgen dem Format Ihrer Sprache.

- **Ressourcen erstellen** — Die Preise in den Erstellungsassistenten folgen dem Format Ihrer Sprache. Die Kostenschätzung einer Disk enthält nicht mehr die Windows-Lizenz, die mit der Instanz abgerechnet wird.

- **Kopfzeile** — Ein Link **Documentation** öffnet diese Dokumentation in der Sprache der Konsole, neben dem Link zum Support. Design, Sprache und Abrechnungswährung werden nun im Kontomenü eingestellt. Die Feedback-Schaltfläche wurde entfernt: Der Support bleibt über die Kopfzeile erreichbar.

- **Organisationen und Projekte** — Die Mitglieder einer Organisation und eines Projekts sind nach E-Mail-Adresse sortiert.
