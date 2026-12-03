---
date: 2026-12-03
description: >
  Percona Server for MongoDB 9.0.8-1 is available as a Technical Preview for testing.
authors: [rasika-chivate]
categories:
  - MongoDB
tags:
  - Percona Server for MongoDB
---

# Percona Server for MongoDB 9.0.8-1 is available as a Technical Preview

<!-- more -->

[Percona Server for MongoDB 9.0](https://docs.percona.com/percona-server-for-mongodb/9.0/){:target="_blank"} 9.0.8-1 is available as a Technical Preview as of December 3, 2026. This first release in the 9.0 series is for testing and evaluation, not production use. It includes improvements and fixes from MongoDB 9.0.0 through 9.0.8.

This release adds a configurable LDAP user-to-DN cache to reduce repeated LDAP lookups during authentication. The Percona Memory Engine now inherits selected settings from `storage.wiredTiger`, while memory size and other in-memory options remain controlled by `storage.inMemory`. Packages, Docker images, and tarballs also include a software bill of materials (SBOM) to help you inspect the components in each build.

Try the [installation guide](https://docs.percona.com/percona-server-for-mongodb/9.0/install/index.html){:target="_blank"}.

Read the [Percona Server for MongoDB 9.0.8-1 release notes](https://docs.percona.com/percona-server-for-mongodb/9.0/release_notes/9.0.8-1.html){:target="_blank"}.
