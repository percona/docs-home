---
date: 2026-12-07
description: >
  Percona Distribution for MySQL 9.7.4 using Percona Server for MySQL has been released on Monday, December 7, 2026.
authors: [alina-derkach-oaza]
categories:
  - MySQL
tags:
  - Percona Distribution for MySQL using Percona Server for MySQL
---

# Percona Distribution for MySQL 9.7.4 using Percona Server for MySQL has been released

<!-- more -->

[Percona Distribution for MySQL 9.7.4 using Percona Server for MySQL](https://docs.percona.com/percona-distribution-for-mysql/9.7/index.html){:target="_blank"} has been released on Monday, December 7, 2026.

Try it out using the [Installation guide](https://docs.percona.com/percona-distribution-for-mysql/9.7/installing.html){:target="_blank"}.

## Percona Server for MySQL 9.7.4-4

Percona Server for MySQL 9.7.4-4 introduces the following new features and improvements:

* Adds vector indexes as a [tech preview](https://docs.percona.com/percona-server/9.7/glossary.html#tech-preview){:target="_blank"} feature. A vector index speeds up similarity search on a `VECTOR` column, so queries such as `ORDER BY DISTANCE(...) LIMIT 10` stay fast on large tables. Percona Server for MySQL implements vector indexes in InnoDB with the Hierarchical Navigable Small World (HNSW) algorithm. The new `Innodb_hnsw_memory_used` status variable shows the memory that all vector index graphs use. Find more information in [Vector indexes](https://docs.percona.com/percona-server/9.7/vector-index.html){:target="_blank"}.

* Adds the [Keyring Encrypted File component](https://docs.percona.com/percona-server/9.7/use-percona-keyring-encrypted-file.html){:target="_blank"}.

* Adds improved MyRocks statistics that the query optimizer can use to choose better query plans.

* Adds support for proxied users with long group names or IDs in the OpenID Connect (OIDC) authentication plugin. The OIDC plugin also includes an installation script, so you do not need to install and configure the plugin manually.

* Adds support for regular expressions in Audit Log Filter component filters. The Audit Log Filter component also converts query text to UTF-8 instead of writing the text in the client character set, so JSON logs and `audit_log_read()` output no longer contain invalid UTF-8.

* Adds the `dropping table` and `after drop` thread states, so `DROP TABLE` operations no longer appear as `checking permissions`.

* Returns the snapshot GTID set in the OK packet of `START TRANSACTION WITH CONSISTENT SNAPSHOT` when you set `session_track_gtids` to `ALL_GTIDS`, so clients get the snapshot GTID set without an extra query.

* Improves performance under heavy concurrent workloads by reducing contention on internal block mutexes and by improving how InnoDB tracks read-write lock holders.

This release also includes all the features and bug fixes available in MySQL 9.7.4 Community Edition and applicable security fixes from the MySQL 9.7.4.1 Critical Security Patch Update (CSPU).

## Known issues and limitations

* Percona Distribution for MySQL 9.7.4 includes MySQL Shell 26.10.0. Starting with MySQL Shell 26.7, Oracle uses a single-version release model and has discontinued the MySQL Shell 8.4 and 9.7 release series. As a result, MySQL Shell 9.7.4 is not available. MySQL Shell 26.10.0 is backward compatible with all currently supported MySQL Server versions, including MySQL 9.7.

* In 9.7.x environments, the ProxySQL binlog reader can fail to initialize because it uses legacy commands, such as SHOW MASTER STATUS. Some internal counters also use outdated terminology. To address most terminology issues, enable the [terminology_use_previous](https://dev.mysql.com/doc/refman/9.7/en/replication-options-replica.html#sysvar_terminology_use_previous){:target="_blank"} system variable on the database server. This workaround addresses only terminology compatibility and may not fix all failures.

## Supplied components

Review each component’s release notes for What’s new, improvements, or bug fixes. The following is a list of the components supplied with the Percona Server for MySQL-based variation of the Percona Distribution for MySQL.

| Component           | Version   | Description                                |
| ------------------- | --------- | -------------------------------------------|
| Orchestrator        | [3.2.6-26](https://github.com/percona/orchestrator/releases/tag/v3.2.6-26.1){:target="_blank"}     | The replication topology manager for Percona Server for MySQL|
| ProxySQL            | [3.0.9](https://docs.percona.com/proxysql/3.0.9.html){:target="_blank"}     | A high performance, high-availability, protocol-aware proxy for MySQL|
| Percona Toolkit     | [3.7.2](https://docs.percona.com/percona-toolkit/release_notes.html#v3-7-2-released-2026-10-22){:target="_blank"}     | The set of scripts to simplify and optimize database operation. |
| Percona XtraBackup  | [9.7.2-3](https://docs.percona.com/percona-xtrabackup/9.7/release-notes/9.7.2-3.html){:target="_blank"}| An open-source hot backup utility for MySQL-based servers|
| MySQL Shell         | [26.10.0](https://dev.mysql.com/doc/relnotes/mysql-shell/26.10/en/news-26-10-0.html){:target="_blank"}    | An advanced client and code editor for MySQL Server|
| MySQL Router        | [9.7.4-4](https://dev.mysql.com/doc/relnotes/mysql-router/26.10/en/news-26-10-0.html){:target="_blank"}    | Lightweight middleware that provides transparent routing between your application and back-end MySQL servers|

Learn more in Percona Distribution for MySQL 9.7.4 using Percona Server for MySQL [release notes](https://docs.percona.com/percona-distribution-for-mysql/9.7/release-notes-ps-9.7.4.html){:target="_blank"}.
