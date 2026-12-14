---
date: 2026-12-17
description: >
  Percona Distribution for MySQL 9.7.4 using Percona XtraDB Cluster has been released on December 17, 2026.
authors: [alina-derkach-oaza]
categories:
  - MySQL
tags:
  - Percona Distribution for MySQL using Percona XtraDB Cluster
---

# Percona Distribution for MySQL 9.7.4 using Percona XtraDB Cluster has been released

<!-- more -->

[Percona Distribution for MySQL 9.7.4 using Percona XtraDB Cluster](https://docs.percona.com/percona-distribution-for-mysql/9.7/index.html){:target="_blank"} has been released on December 17, 2026.

Try it out using the [Installation guide](https://docs.percona.com/percona-distribution-for-mysql/9.7/installing.html){:target="_blank"}.

This release is based on [Percona XtraDB Cluster 9.7.4-4](https://docs.percona.com/percona-xtradb-cluster/9.7/release-notes/9.7.4-4.html){:target="_blank"} and [Percona Server for MySQL 9.7.4-4](https://docs.percona.com/percona-server/9.7/release-notes/9.7.4-4.html){:target="_blank"}.

## Percona XtraDB Cluster 9.7.4-4

Percona XtraDB Cluster 9.7.4-4 includes the following changes:

* Reverts the behavior of `pxc_strict_mode` set to `ENFORCING` or `MASTER` to the behavior before Percona XtraDB Cluster 9.7.2-2. Percona XtraDB Cluster no longer changes `sql_require_primary_key` in these modes. You can again create or alter a table without a primary key, but the server still denies DML statements that write to that table.

* Sets `TimeoutStartSec` to 300 seconds in the `mysql@.service` systemd unit, so bootstrap no longer fails with a timeout after the systemd default of 90 seconds when the gcache is large.

* Changes the `ER_PXC_GR_INIT` error code from 7034 to 7600, so the Percona Server for MySQL error codes from 7034 onward match the codes in Percona Server for MySQL. If your application or monitoring checks for error number 7034, update the check to 7600.

* Removes a misleading `unexpected trx release state` Galera error from the error log. The error appeared when a node replayed a brute-force (BF) aborted `INSERT ... ON DUPLICATE KEY UPDATE` statement that did not change any row.

* Fixes several State Snapshot Transfer (SST) issues with the `clone` method, node failures when a session that holds a backup lock runs write statements, and invisible primary keys that nodes added even after you set `sql_generate_invisible_primary_key` to `OFF`.

## Known issues

* In 9.7.x environments, the ProxySQL binlog reader can fail to initialize because it uses legacy commands, such as SHOW MASTER STATUS. Some internal counters also use outdated terminology. To address most terminology issues, enable the [terminology_use_previous](https://dev.mysql.com/doc/refman/9.7/en/replication-options-replica.html#sysvar_terminology_use_previous){:target="_blank"} system variable on the database server. This workaround addresses only terminology compatibility and may not fix all failures.

## Supplied components

Review each component’s release notes for What’s new, improvements, or bug fixes. The following is a list of the components supplied with the Percona XtraDB Cluster-based variation of the Percona Distribution for MySQL:

| Component               | Version   | Description                                |
| ----------------------- | --------- | -------------------------------------------|
| Percona XtraBackup      | [9.7.2-3](https://docs.percona.com/percona-xtrabackup/9.7/release-notes/9.7.2-3.html){:target="_blank"}| An open-source hot backup utility for MySQL-based servers that doesn’t lock your database during the backup.|
| HAProxy                 | [3.4.9](https://git.haproxy.org/?p=haproxy-3.4.git;a=commit;h=refs/tags/v3.4.9){:target="_blank"} | A high-availability and load-balancing solution for Percona XtraDB Cluster. This is a default proxy.|
| ProxySQL                | [3.0.9](https://docs.percona.com/proxysql/3.0.9.html){:target="_blank"}| A high performance, high-availability, protocol-aware proxy for MySQL.|
| Percona Toolkit         | [3.7.2](https://docs.percona.com/percona-toolkit/release_notes.html#v3-7-2-released-2026-10-22){:target="_blank"}     | The set of scripts to simplify and optimize database operation. |
| replication_manager.sh   | [1.0](https://docs.percona.com/percona-distribution-for-mysql/9.7/replication-manager-for-pxc.html){:target="_blank"}  | A tool to manage multi-source replication between multiple Percona XtraDB Cluster clusters. |

Learn more in Percona Distribution for MySQL 9.7.4 using Percona XtraDB Cluster [release notes](https://docs.percona.com/percona-distribution-for-mysql/9.7/release-notes-pxc-9.7.4.html){:target="_blank"}.
