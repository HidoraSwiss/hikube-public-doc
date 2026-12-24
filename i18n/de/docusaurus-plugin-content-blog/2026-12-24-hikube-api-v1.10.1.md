---
title: Hikube API v1.10.1
authors: [hikube]
tags: [release]
---

Diese Korrekturversion lehnt die Erstellung einer verwalteten Datenbank ab, wenn das Kontingent des Projekts nicht ausreicht, statt sie während der Erstellung blockiert zu lassen.

<!-- truncate -->

## Geändert

- **Verwaltete Datenbanken** — Beim Erstellen eines PostgreSQL-, MariaDB-, Redis-, MongoDB- oder RabbitMQ-Clusters prüft die API, ob das CPU- und Arbeitsspeicherkontingent des Projekts ausreicht. Andernfalls antwortet sie mit einem 400-Fehler, der angibt, um wie viel das Kontingent zu erhöhen ist, und es wird nichts erstellt. Neue Codes: 80207 (PostgreSQL), 110209 (MariaDB), 120209 (Redis), 140208 (RabbitMQ) und 150207 (MongoDB).

## Behoben

- **MariaDB, MongoDB und RabbitMQ** — Die Antwort auf die Änderung eines Clusters enthält nun `preset` und `resources`, wie beim Lesen des Clusters. Eine Größenänderung ist damit sofort sichtbar.

- **Verwaltete Datenbanken** — Die Änderung eines Clusters, der gerade gelöscht wird, gibt nun immer den Code 10010 zurück. Bisher war auch ein anderer Code möglich, zum Beispiel 80201 beim Wechsel von einer Einzelinstanz zu einem replizierten Cluster.
