---
date: 2026-12-15
description: >
  Percona XtraDB Cluster 8.4.13-13 has been released on Tuesday, December 15, 2026.
authors: [patrickbirch]
categories:
  - MySQL
tags:
  - Percona XtraDB Cluster
---

# Percona XtraDB Cluster 8.4.13-13 has been released

<!-- more -->

[Percona XtraDB Cluster 8.4.13-13](https://docs.percona.com/percona-xtradb-cluster/8.4/){:target="_blank"} has been released on Tuesday, December 15, 2026.

Try it out using the [Quickstart guide](https://docs.percona.com/percona-xtradb-cluster/8.4/quickstart-overview.html){:target="_blank"}.

This release is based on Percona Server for MySQL 8.4.13-13. It includes the security fixes from the MySQL 8.4.13.1 Critical Security Patch Update (CSPU).

## Percona XtraDB Cluster 8.4.13-13

!!! note "Change in `pxc_strict_mode` behavior"

    Percona XtraDB Cluster 8.4.11-11 enabled `sql_require_primary_key` when `pxc_strict_mode` was `ENFORCING` or `MASTER`. This change broke backward compatibility. Percona XtraDB Cluster 8.4.13-13 restores the behavior of 8.4.10-10.

Percona XtraDB Cluster 8.4.13-13 introduces the following improvements and bug fixes:

* Restores the previous behavior of `pxc_strict_mode`. When the mode is `ENFORCING` or `MASTER`, the server no longer enables `sql_require_primary_key`. You can set `sql_require_primary_key` to `OFF`. You can create or alter a table without a primary key, but you cannot run DML statements on this table.

* Fixes an invisible primary key that the server created after `sql_generate_invisible_primary_key` was set to `OFF` globally.

* Fixes a cluster failure caused by write statements in a session that held a backup lock. The backup lock comes from `LOCK TABLES FOR BACKUP` or `LOCK INSTANCE FOR BACKUP`. Before, the node could leave the cluster, or the session could hang and block writes on that node.

* Fixes the Clone State Snapshot Transfer (SST) method, `wsrep_sst_clone`, in the following cases:

  * `require_secure_transport` is set to `ON`.

  * `innodb_temp_tablespaces_dir` is outside the data directory.

  * The joiner node runs Ubuntu 24.04 and the data directory already contains `*.pem` files.

## Percona Server for MySQL 8.4.13-13

Percona Server for MySQL 8.4.13-13 introduces the following new features and improvements:

* Adds the Keyring Encrypted File component.

* Adds Password-Based Key Derivation Function 2 (PBKDF2) for password protection. This feature comes from Percona Server for MySQL 9.7.

* Adds improved MyRocks statistics. The query optimizer uses these statistics to choose better query plans.

* Adds support for proxied users with long group names or IDs in the OpenID Connect (OIDC) plugin. The plugin also includes an installation script.

* Adds regular expression support in Audit Log Filter component filters.

* Writes query text in UTF-8 in the Audit Log Filter component. JSON audit logs and `audit_log_read()` results no longer contain invalid characters.

* Adds the `dropping table` thread state. `DROP TABLE` no longer shows as `checking permissions`.

* Improves performance under heavy concurrent workloads. The server has less contention on internal block mutexes. InnoDB tracks read-write lock holders with less overhead.

* Includes InnoDB fixes from MySQL 8.4.13. The fixes cover stale Adaptive Hash Index data after a tablespace import. They also cover page reorganization errors that could lead to corruption after a crash.

Find the complete list of bug fixes and changes in the [MySQL 8.4.13 release notes :octicons-link-external-16:](https://dev.mysql.com/doc/relnotes/mysql/8.4/en/news-8-4-13.html){:target="_blank"} and the [MySQL 8.4.13.1 release notes :octicons-link-external-16:](https://dev.mysql.com/doc/relnotes/mysql/8.4/en/news-8-4-13-1.html){:target="_blank"}.

Learn more in Percona XtraDB Cluster 8.4.13-13 [release notes](https://docs.percona.com/percona-xtradb-cluster/8.4/release-notes/8.4.13-13.html){:target="_blank"}.
