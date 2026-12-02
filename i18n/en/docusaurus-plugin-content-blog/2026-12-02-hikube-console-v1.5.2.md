---
title: Hikube Console v1.5.2
authors: [hikube]
tags: [release]
---

The console accompanies API v1.7.2. The size of a MariaDB, MongoDB or RabbitMQ cluster can be changed from its edit page, switching projects keeps the open section, and accessibility improves further.

<!-- truncate -->

## Added

- **MariaDB, MongoDB, RabbitMQ** — The size of a cluster can be changed from its edit page, as for PostgreSQL and Redis. The cluster restarts to take its new size.

## Changed

These changes modify an existing behavior of the console.

- **Navigation** — Switching projects keeps the open section: from the list of VM instances, you land on the list of VM instances of the new project. From a resource page or a form, you land on the list of its section.

- **Accessibility** — The headings of each page follow a consistent hierarchy. Choice cards, such as instance types, are built on native radio buttons and checkboxes. The focused item in a menu or a drop-down list has a high-contrast outline. A rejected instance type in a wizard is announced and receives focus.

- **Backups** — On a narrow screen, the Activity, Protection, Archives and Restores tables switch to a stacked layout, keeping their sorting and selection.

- **Theme** — The console green now matches the brand green exactly.

- **Performance** — Each section loads only its own texts, which makes pages lighter.

## Fixed

- **Backups** — The name of a plan is checked while typing, with a message that says what is accepted. A monthly plan is scheduled with a cron expression, and its tab gives an example.

- **VM instances** — The "Restart required" indication no longer shows on a stopped instance: it will take the change at its next start.

- **Theme** — The dark theme is kept when the language changes.
