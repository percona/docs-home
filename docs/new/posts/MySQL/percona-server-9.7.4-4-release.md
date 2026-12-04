---
date: 2026-12-10
description: >
  Percona Server for MySQL 9.7.4-4 has been released on Thursday, December 10, 2026.
authors: [alina-derkach-oaza]
categories:
  - MySQL
tags:
  - Percona Server for MySQL
---

# Percona Server for MySQL 9.7.4-4 has been released

<!-- more -->

[Percona Server for MySQL 9.7.4-4](https://docs.percona.com/percona-server/9.7/index.html){:target="_blank"} has been released on Thursday, December 10, 2026.

Try it out using the [Quickstart guide](https://docs.percona.com/percona-server/9.7/quickstart-overview.html){:target="_blank"}.

Percona Server for MySQL 9.7.4-4 includes enhancements and bug fixes from MySQL 9.7.4. It also includes the security fixes from the MySQL 9.7.4.1 Critical Security Patch Update (CSPU).

## Percona Server for MySQL 9.7.4-4

Percona Server for MySQL 9.7.4-4 introduces the following new features and improvements:

* Adds vector indexes as a tech preview feature. A vector index speeds up similarity search on a `VECTOR` column. Percona Server for MySQL uses the Hierarchical Navigable Small World (HNSW) algorithm in InnoDB. Find more information in [Vector indexes](https://docs.percona.com/percona-server/9.7/vector-index.html){:target="_blank"}.

* Adds the `Innodb_hnsw_memory_used` status variable. This variable shows the memory that all HNSW vector index graphs use.

* Fixes several vector index problems. A search with `LIMIT n` could return fewer than `n` rows. A failed `INSERT` could mark the index as corrupt after a restart. Percona XtraBackup could create a backup that failed during `--prepare`.

* Adds the [Keyring Encrypted File component](https://docs.percona.com/percona-server/9.7/use-percona-keyring-encrypted-file.html){:target="_blank"} (`component_percona_keyring_encrypted_file`).

* Adds support for proxied users with long group names or IDs in the OpenID Connect (OIDC) plugin. The plugin also includes an installation script. Find more information in [OpenID Connect authentication](https://docs.percona.com/percona-server/9.7/openid-connect-authentication.html){:target="_blank"}.

* Adds improved MyRocks statistics. The query optimizer uses these statistics to choose better query plans.

* Adds regular expression support in Audit Log Filter component filters. One pattern can match many tables or users.

* Writes query text in UTF-8 in the Audit Log Filter component. JSON audit logs and `audit_log_read()` results no longer contain invalid characters.

* Improves performance under heavy concurrent workloads. The server has less contention on internal block mutexes. InnoDB tracks read-write lock holders with less overhead.

* Adds the `dropping table` and `after drop` thread states. `DROP TABLE` no longer shows as `checking permissions`. Find more information in [Thread states](https://docs.percona.com/percona-server/9.7/thread-states.html){:target="_blank"}.

* Returns the snapshot Global Transaction Identifier (GTID) set in the response to `START TRANSACTION WITH CONSISTENT SNAPSHOT`. Set `session_track_gtids` to `ALL_GTIDS` to enable this behavior. Change data capture (CDC) tools get the `Binlog_snapshot_gtid_executed` value without an extra query.

* Includes InnoDB fixes from MySQL 9.7.4. The fixes cover stale Adaptive Hash Index data after a tablespace import. They also cover page reorganization errors that could lead to corruption after a crash.

* Fixes other issues in the LDAP plugin, the audit log, replication, and OpenTelemetry metrics.

Find the complete list of bug fixes and changes in the [MySQL 9.7.4 release notes :octicons-link-external-16:](https://dev.mysql.com/doc/relnotes/mysql/9.7/en/news-9-7-4.html){:target="_blank"} and the [MySQL 9.7.4.1 release notes :octicons-link-external-16:](https://dev.mysql.com/doc/relnotes/mysql/9.7/en/news-9-7-4-1.html){:target="_blank"}.

Learn more in Percona Server for MySQL 9.7.4-4 [release notes](https://docs.percona.com/percona-server/9.7/release-notes/9.7.4-4.html){:target="_blank"}.
