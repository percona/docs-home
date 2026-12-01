---
date: 2026-12-01
description: >
  Percona Operator for PostgreSQL 3.1.1 has been released on December 1, 2026.
authors: [nastena1606]
categories:
  - Percona Operators
tags:
  - Percona Operator for PostgreSQL
---

# Percona Operator for PostgreSQL 3.1.1 has been released

<!-- more -->

[Percona Operator for PostgreSQL](https://docs.percona.com/percona-operator-for-postgresql/3.1.1/){:target="_blank"} 3.1.1 has been released on December 1, 2026.

Try it out using the [Quickstart guide](https://docs.percona.com/percona-operator-for-postgresql/3.1.1/quickstart.html){:target="_blank"}.

This release lets you run PostgreSQL 19 on Kubernetes with Percona Distribution for PostgreSQL. Pause and resume operations work with PgBouncer 1.26. It also ships rebuilt images with security fixes.

New features and improvements introduced by this release include:

* **Run PostgreSQL 19 on Kubernetes.** Deploy Percona Distribution for PostgreSQL 19.0.1 and use the current major version for new clusters. Day-to-day maintenance gets easier: you can reclaim table bloat while the database stays open, adjust a query plan without shipping an application change, and turn logical replication on without a restart. Read what changed in the [Percona Distribution for PostgreSQL 19.0.1 release notes](https://docs.percona.com/postgresql/19/release-notes/release-notes-v19.0.1.html){:target="_blank"}. The [certified images](https://docs.percona.com/percona-operator-for-postgresql/3.1.1/images.html){:target="_blank"} list the PostgreSQL 19 tags.

* **Upgrade PgBouncer without breaking maintenance.** Pause and resume operations work with PgBouncer 1.26, so a restart or a switchover that pauses the pooler completes instead of failing. You don't change any configuration.

This release also includes fixes for security vulnerabilities, including CVE-2026-111943 and CVE-2026-114406, and updated images for Percona Distribution for PostgreSQL.

Learn more in the Percona Operator for PostgreSQL 3.1.1 [release notes](https://docs.percona.com/percona-operator-for-postgresql/3.1.1/ReleaseNotes/Kubernetes-Operator-for-PostgreSQL-RN3.1.1.html){:target="_blank"}.
