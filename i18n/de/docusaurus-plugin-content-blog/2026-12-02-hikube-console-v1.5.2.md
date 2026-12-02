---
title: Hikube-Konsole v1.5.2
authors: [hikube]
tags: [release]
---

Die Konsole begleitet die API v1.7.2. Die Größe eines MariaDB-, MongoDB- oder RabbitMQ-Clusters lässt sich auf seiner Bearbeitungsseite ändern, ein Projektwechsel behält den geöffneten Bereich bei, und die Barrierefreiheit wird weiter verbessert.

<!-- truncate -->

## Hinzugefügt

- **MariaDB, MongoDB, RabbitMQ** — Die Größe eines Clusters lässt sich auf seiner Bearbeitungsseite ändern, wie bei PostgreSQL und Redis. Der Cluster startet neu, um seine neue Größe zu übernehmen.

## Geändert

Diese Änderungen betreffen ein bestehendes Verhalten der Konsole.

- **Navigation** — Ein Projektwechsel behält den geöffneten Bereich bei: Von der Liste der VM-Instanzen gelangt man zur Liste der VM-Instanzen des neuen Projekts. Von der Seite einer Ressource oder einem Formular gelangt man zur Liste ihres Bereichs.

- **Barrierefreiheit** — Die Überschriften jeder Seite folgen einer einheitlichen Hierarchie. Auswahlkarten, etwa die Instanztypen, beruhen auf nativen Optionsfeldern und Kontrollkästchen. Das fokussierte Element in einem Menü oder einer Auswahlliste trägt einen kontrastreichen Rahmen. Ein abgelehnter Instanztyp in einem Assistenten wird angesagt und erhält den Fokus.

- **Backups** — Auf schmalen Bildschirmen werden die Tabellen Aktivität, Schutz, Archive und Wiederherstellungen gestapelt dargestellt, mit ihrer Sortierung und Auswahl.

- **Design** — Das Grün der Konsole entspricht nun genau dem Grün der Marke.

- **Leistung** — Jeder Bereich lädt nur seine eigenen Texte, was die Seiten leichter macht.

## Behoben

- **Backups** — Der Name eines Plans wird bei der Eingabe geprüft, mit einer Meldung, die sagt, was erlaubt ist. Ein monatlicher Plan wird über einen Cron-Ausdruck geplant, dessen Tab ein Beispiel gibt.

- **VM-Instanzen** — Der Hinweis „Neustart erforderlich“ erscheint nicht mehr bei einer gestoppten Instanz: Sie übernimmt die Änderung beim nächsten Start.

- **Design** — Das dunkle Design bleibt beim Sprachwechsel erhalten.
