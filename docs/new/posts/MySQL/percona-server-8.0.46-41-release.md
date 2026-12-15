---
date: 2026-12-14
description: >
  Percona Server for MySQL 8.0.46-41 has been released on Monday, December 14, 2026.
authors: [patrickbirch]
categories:
  - MySQL
tags:
  - Percona Server for MySQL
---

# Percona Server for MySQL 8.0.46-41 has been released

<!-- more -->

[Percona Server for MySQL 8.0.46-41](https://docs.percona.com/percona-server/8.0/){:target="_blank"} has been released on Monday, December 14, 2026.

Try it out using the [Quickstart guide](https://docs.percona.com/percona-server/8.0/quickstart-overview.html){:target="_blank"}.

This release is part of Percona’s [MySQL 8.0 Post-EOL Support](https://www.percona.com/mysql-8-0-eol-support/){:target="_blank"} program. The program provides critical updates and ensures stability for businesses relying on MySQL 8.0 beyond the official EOL.

Paying customers can access the full release, including pre-compiled binaries, through the private repository. Community members can build the release from publicly available source code, which is released quarterly.

Upgrading to MySQL 8.4 is recommended, but support for MySQL 8.0 will continue.

Percona Server for MySQL 8.0.46-41 builds on MySQL 8.0.46 Community Edition, adding enterprise-grade features and security enhancements from Percona.

## Percona Server for MySQL 8.0.46-41

Percona Server for MySQL 8.0.46-41 fixes the following issues:

* The audit log functions check the `AUDIT_ADMIN` privilege. Before this fix, any authenticated account could call `audit_log_read()`, `audit_log_read_bookmark()`, `audit_log_encryption_password_get()`, and `audit_log_encryption_password_set()`.

* Changing `innodb_redo_log_encrypt` no longer exposes previously encrypted redo data as plaintext.

* A failed page reorganization no longer leaves a page in the buffer pool without redo data. This issue could break crash recovery.

* The server builds Classless Inter-Domain Routing (CIDR) host masks correctly. Before this fix, the server could select the wrong account among overlapping CIDR host entries.

* The server no longer exits in several cases. The cases include a table rebuild with a functional index, a column rename in a self-referencing foreign key, and nested `IN` subqueries.

* Point lookups no longer return rows from a discarded tablespace after you import an older tablespace image.

* Replication threads appear in `performance_schema.processlist` after a replica restart. The crash-safe binary log and relay log index files no longer keep stale entries after a purge.

* An error in one row of a multi-row statement no longer undoes full-text index changes of earlier rows.

* The server, the client programs, and `mysqlbinlog` handle malformed packets, malformed events, and oversized values safely. They no longer read or write outside their buffers.

* Bundled libraries are updated: libtirpc to version 1.3.7 and libevent to version 2.1.13.

Find the complete list of bug fixes and changes in the [MySQL 8.0.46 release notes :octicons-link-external-16:](https://dev.mysql.com/doc/relnotes/mysql/8.0/en/news-8-0-46.html){:target="_blank"}.

Learn more in Percona Server for MySQL 8.0.46-41 [release notes](https://docs.percona.com/percona-server/8.0/release-notes/8.0.46-41.html){:target="_blank"}.
