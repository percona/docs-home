---
date: 2026-12-10
description: >
  Percona ClusterSync for MongoDB 1.1.1 and Percona Backup for MongoDB 2.17.1
  improve SBOM compatibility with Red Hat certification scans. PBM also
  updates dependencies to address security issues.
authors: [rasika-chivate]
categories:
  - MongoDB
tags:
  - Percona ClusterSync for MongoDB
  - Percona Backup for MongoDB
---

# Percona ClusterSync for MongoDB 1.1.1 and Percona Backup for MongoDB 2.17.1

<!-- more -->

[Percona ClusterSync for MongoDB](https://docs.percona.com/percona-clustersync-for-mongodb/){:target="_blank"} 1.1.1 and [Percona Backup for MongoDB](https://docs.percona.com/percona-backup-mongodb/latest/index.html){:target="_blank"} 2.17.1 have been released on December 10, 2026. Both releases update their software bills of materials (SBOMs) so Red Hat certification scans can read them.

- **PCSM 1.1.1** adds the root component to the SBOM dependency list for RPM packages, DEB packages, and binary tarballs. See the [release notes](https://docs.percona.com/percona-clustersync-for-mongodb/release-notes/1.1.1.html){:target="_blank"} and the [PCSM quickstart](https://docs.percona.com/percona-clustersync-for-mongodb/installation.html){:target="_blank"}.
- **PBM 2.17.1** makes the same SBOM change for packages, tarballs, and Docker images. It also updates dependencies to address security issues in packaged binaries. See the [release notes](https://docs.percona.com/percona-backup-mongodb/2.17.0/release-notes/2.17.1.html){:target="_blank"} and the [PBM quickstart](https://docs.percona.com/percona-backup-mongodb/latest/installation.html){:target="_blank"}.
