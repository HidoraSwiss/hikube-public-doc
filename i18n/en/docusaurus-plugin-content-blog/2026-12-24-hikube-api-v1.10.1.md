---
title: Hikube API v1.10.1
authors: [hikube]
tags: [release]
---

This patch release refuses to create a managed database when the quota of the project is not enough, instead of leaving it stuck while it is being created.

<!-- truncate -->

## Changed

- **Managed databases** — When you create a PostgreSQL, MariaDB, Redis, MongoDB or RabbitMQ cluster, the API checks that the CPU and memory quota of the project is enough. If not, it answers with a 400 error that says how much to raise the quota by, and nothing is created. New codes: 80207 (PostgreSQL), 110209 (MariaDB), 120209 (Redis), 140208 (RabbitMQ) and 150207 (MongoDB).

## Fixed

- **MariaDB, MongoDB and RabbitMQ** — The response to a cluster update now contains `preset` and `resources`, like reading the cluster. A change of size is therefore visible right away.

- **Managed databases** — Updating a cluster that is being deleted always returns code 10010. It could return another code, for example 80201 for a change from a single instance to a replicated cluster.
