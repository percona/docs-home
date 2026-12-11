---
date: 2026-12-15
description: >
  Percona Distribution for MySQL 8.4.13 using Percona XtraDB Cluster has been released on December 15, 2026.
authors: [alina-derkach-oaza]
categories:
  - MySQL
tags:
  - Percona Distribution for MySQL using Percona XtraDB Cluster
---

# Percona Distribution for MySQL 8.4.13 using Percona XtraDB Cluster has been released

<!-- more -->

[Percona Distribution for MySQL 8.4.13 using Percona XtraDB Cluster](https://docs.percona.com/percona-distribution-for-mysql/8.4/index.html){:target="_blank"} has been released on December 15, 2026.

Try it out using the [Installation guide](https://docs.percona.com/percona-distribution-for-mysql/8.4/installing.html){:target="_blank"}.

## Percona XtraDB Cluster 8.4.13-13

Percona XtraDB Cluster 8.4.13-13 introduces the following improvements:

* Reverts the behavior of `pxc_strict_mode` set to `ENFORCING` or `MASTER` to the behavior in Percona XtraDB Cluster 8.4.10-10. Percona XtraDB Cluster 8.4.11-11 enabled `sql_require_primary_key` globally in these modes, which broke backward compatibility. Percona XtraDB Cluster no longer enables `sql_require_primary_key` when `pxc_strict_mode` is `ENFORCING` or `MASTER`, and no longer rejects setting `sql_require_primary_key` to `OFF`. You can again create or alter a table without a primary key, but you still cannot run DML statements on it.

* Increases the `TimeoutStartSec` value in the `mysql@.service` systemd unit to give nodes more time to start.

* Prevents a node from aborting with the Galera error `unexpected trx release state` when the node replays a brute force (BF) aborted `INSERT ... ON DUPLICATE KEY UPDATE` statement that does not change any row.

* Updates Galera to version 26.4.29. Find the complete list of changes in the [Galera 26.4.29 release notes](https://mariadb.com/docs/release-notes/galera-cluster/26.4/26.4.29){:target="_blank"}.

## Supplied components

Review each component’s release notes for What’s new, improvements, or bug fixes. The following is a list of the components supplied with the Percona XtraDB Cluster-based variation of the Percona Distribution for MySQL:

| Component               | Version   | Description                                |
| ----------------------- | --------- | -------------------------------------------|
| Percona XtraBackup      | [8.4.0-8](https://docs.percona.com/percona-xtrabackup/8.4/release-notes/8.4.0-8.html){:target="_blank"}| An open-source hot backup utility for MySQL-based servers that doesn’t lock your database during the backup.|
| HAProxy                 | [2.8.33](https://git.haproxy.org/?p=haproxy-2.8.git;a=commit;h=refs/tags/v2.8.33){:target="_blank"} | A high-availability and load-balancing solution for Percona XtraDB Cluster. This is a default proxy.|
| ProxySQL                | [2.7.3-1.6](https://docs.percona.com/proxysql/2.7.3.html){:target="_blank"}| A high performance, high-availability, protocol-aware proxy for MySQL.          |
| Percona Toolkit         | [3.7.2](https://docs.percona.com/percona-toolkit/release_notes.html#v3-7-2-released-2026-10-22){:target="_blank"}     | The set of scripts to simplify and optimize database operation. |
| replication_manager.sh   | [1.0](https://docs.percona.com/percona-distribution-for-mysql/8.4/replication-manager-for-pxc.html){:target="_blank"}  | A tool to manage multi-source replication between multiple Percona XtraDB Cluster clusters. |

Learn more in Percona Distribution for MySQL 8.4.13 using Percona XtraDB Cluster [release notes](https://docs.percona.com/percona-distribution-for-mysql/8.4/release-notes-pxc-8.4.13.html){:target="_blank"}.
