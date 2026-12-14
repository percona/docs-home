---
date: 2026-12-16
description: >
  Percona XtraDB Cluster 8.0.46-41 has been released on Wednesday, December 16, 2026.
authors: [patrickbirch]
categories:
  - MySQL
tags:
  - Percona XtraDB Cluster
---

# Percona XtraDB Cluster 8.0.46-41 has been released

<!-- more -->

[Percona XtraDB Cluster 8.0.46-41](https://docs.percona.com/percona-xtradb-cluster/8.0/){:target="_blank"} has been released on Wednesday, December 16, 2026.

Try it out using the [Quickstart guide](https://docs.percona.com/percona-xtradb-cluster/8.0/quickstart-overview.html){:target="_blank"}.

MySQL 8.0 and Percona Server for MySQL 8.0 have reached their End of Life (EOL). Percona provides this post-EOL release for Percona XtraDB Cluster 8.0.

Percona offers support for your move to Percona XtraDB Cluster 8.4. Percona can also keep your Percona XtraDB Cluster 8.0 deployment secure through [MySQL 8.0 Post-EOL Support from Percona](https://www.percona.com/mysql-8-0-eol-support/){:target="_blank"}.

Percona XtraDB Cluster 8.0.46-41 includes the fixes from [Percona Server for MySQL 8.0.46-41](https://docs.percona.com/percona-server/8.0/release-notes/8.0.46-41.html){:target="_blank"}.

## Percona XtraDB Cluster 8.0.46-41

This release contains the following bug fix:

* Increased the `TimeoutStartSec` value in the `mysql@.service` systemd unit. Nodes with a large `gcache` no longer fail to bootstrap when the start takes longer than the timeout.

Learn more in the Percona XtraDB Cluster 8.0.46-41 [release notes](https://docs.percona.com/percona-xtradb-cluster/8.0/release-notes/8.0.46-41.html){:target="_blank"}.
