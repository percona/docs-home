---
date: 2026-12-17
description: >
  Percona XtraDB Cluster 9.7.4-4 has been released on December 17, 2026.
authors: [alina-derkach-oaza]
categories:
  - MySQL
tags:
  - Percona XtraDB Cluster
---

# Percona XtraDB Cluster 9.7.4-4 has been released

<!-- more -->

[Percona XtraDB Cluster 9.7.4-4](https://docs.percona.com/percona-xtradb-cluster/9.7/){:target="_blank"} has been released on December 17, 2026.

Try it out using the [Quickstart guide](https://docs.percona.com/percona-xtradb-cluster/9.7/quickstart-overview.html){:target="_blank"}.

Percona XtraDB Cluster 9.7.4-4 is based on [Percona Server for MySQL 9.7.4-4 :octicons-link-external-16:](https://www.percona.com/mysql/software) that includes all the features and bug fixes available in the MySQL 9.7.4 Community edition and applicable security fixes from MySQL 9.7.4.1 Critical Security Patch Update (CSPU) notice in addition to enterprise-grade features developed by Percona.

## Percona XtraDB Cluster 9.7.4-4

Percona XtraDB Cluster 9.7.4-4 includes the following changes:

* Reverts the behavior of `pxc_strict_mode` set to `ENFORCING` or `MASTER` to the behavior before Percona XtraDB Cluster 9.7.2-2. Percona XtraDB Cluster no longer changes `sql_require_primary_key` in these modes. You can again create or alter a table without a primary key, but the server still denies DML statements that write to that table.

* Sets `TimeoutStartSec` to 300 seconds in the `mysql@.service` systemd unit, so bootstrap no longer fails with a timeout after the systemd default of 90 seconds when the gcache is large.

* Changes the `ER_PXC_GR_INIT` error code from 7034 to 7600, so the Percona Server for MySQL error codes from 7034 onward match the codes in Percona Server for MySQL. If your application or monitoring checks for error number 7034, update the check to 7600.

* Removes a misleading `unexpected trx release state` Galera error from the error log. The error appeared when a node replayed a brute-force (BF) aborted `INSERT ... ON DUPLICATE KEY UPDATE` statement that did not change any row.

* Fixes several State Snapshot Transfer (SST) issues with the `clone` method, node failures when a session that holds a backup lock runs write statements, and invisible primary keys that nodes added even after you set `sql_generate_invisible_primary_key` to `OFF`.

Find the complete list of bug fixes and changes in the [MySQL 9.7.4 release notes](https://dev.mysql.com/doc/relnotes/mysql/9.7/en/news-9-7-4.html){:target="_blank"}.

Learn more in Percona XtraDB Cluster 9.7.4-4 [release notes](https://docs.percona.com/percona-xtradb-cluster/9.7/release-notes/9.7.4-4.html){:target="_blank"}.
