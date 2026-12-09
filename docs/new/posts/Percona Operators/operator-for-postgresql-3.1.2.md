---
date: 2026-12-22
description: >
  Percona Operator for PostgreSQL 3.1.2 has been released on December 22, 2026.
authors: [nastena1606]
categories:
  - Percona Operators
tags:
  - Percona Operator for PostgreSQL
---

# Percona Operator for PostgreSQL 3.1.2 has been released

<!-- more -->

[Percona Operator for PostgreSQL](https://docs.percona.com/percona-operator-for-postgresql/3.1.2/){:target="_blank"} 3.1.2 has been released on December 22, 2026.

Try it out using the [Quickstart guide](https://docs.percona.com/percona-operator-for-postgresql/3.1.2/quickstart.html){:target="_blank"}.

This release updates pgBouncer to 1.26.2, makes PostgreSQL 19 Community generally available, and keeps write-ahead log (WAL) segments when a backup archive push fails.

What's new:

* **Close pgBouncer security issues.** This release ships pgBouncer 1.26.2. That version fixes 10 security issues, CVE-2026-145678 through CVE-2026-145687, including authentication bypasses that an unauthenticated client can use. Percona Distribution uses pgBouncer 1.26.2-6. Community images use pgBouncer 1.26.2-42. Upgrade the Operator to pick up the new image. You do not need to change the cluster configuration. See the [pgBouncer changelog](https://www.pgbouncer.org/changelog.html){:target="_blank"} for the full list of fixes.

* **Deploy PostgreSQL 19 Community on Kubernetes.** PostgreSQL 19 Community is generally available. Community PostgreSQL 19 images ship on UBI 9. The published community tags are for evaluation. For production, build, sign, and use your own images. See the [deployment guide](https://docs.percona.com/percona-operator-for-postgresql/3.1.2/install-community.html){:target="_blank"}.

* **Keep WAL when the backup repository is unavailable.** Starting with version 3.1.2, a failed pgBackRest archive push is treated as a failure. PostgreSQL keeps the WAL segment and retries the push. The Operator applies the new archive command with a configuration reload. Pods do not restart. If the repository was unavailable on version 3.1.1 or earlier, take a new full backup after you upgrade.

Learn more in the Percona Operator for PostgreSQL 3.1.2 [release notes](https://docs.percona.com/percona-operator-for-postgresql/3.1.2/ReleaseNotes/Kubernetes-Operator-for-PostgreSQL-RN3.1.2.html){:target="_blank"}.
