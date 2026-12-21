---
date: 2026-12-21
description: >
  ClusterSync 1.2.0 checks feature compatibility at startup and changes how
  migrations handle target database collisions. Backup 2.18.0 adds selective
  point-in-time recovery for sharded clusters and changes full logical restores.
authors: [rasika-chivate]
categories:
  - MongoDB
tags:
  - Percona ClusterSync for MongoDB
  - Percona Backup for MongoDB
---

# Percona ClusterSync for MongoDB 1.2.0 and Percona Backup for MongoDB 2.18.0 have been released

<!-- more -->

Percona ClusterSync for MongoDB 1.2.0 and Percona Backup for MongoDB 2.18.0 have been released. Both releases are dated December 21, 2026.

- [**Percona ClusterSync for MongoDB 1.2.0**](https://docs.percona.com/percona-clustersync-for-mongodb/release-notes/1.2.0.html){:target="_blank"} checks MongoDB feature compatibility at startup and lets you replicate a source database under a different name on the target. By default, a run stops before copying data if a target database it needs to write to already exists. Review the [upgrade steps](https://docs.percona.com/percona-clustersync-for-mongodb/upgrade.html){:target="_blank"} before upgrading.
- [**Percona Backup for MongoDB 2.18.0**](https://docs.percona.com/percona-backup-mongodb/2.18.0/release-notes/2.18.0.html){:target="_blank"} adds selective point-in-time recovery for sharded clusters. Percona tested it on Percona Server for MongoDB 7.0 and 8.0. A full logical restore now drops destination databases other than `admin`, `config`, and `local`, even if they are absent from the backup. Preserve any destination data you need before you [restore a logical backup](https://docs.percona.com/percona-backup-mongodb/2.18.0/usage/restore.html){:target="_blank"}.
