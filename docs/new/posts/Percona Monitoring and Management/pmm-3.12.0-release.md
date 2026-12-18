---
date: 2026-12-16
description: >
  Percona Monitoring and Management 3.12.0 has been released on Wednesday, December 16, 2026.
authors: [catalinaadam]
categories:
  - Percona Monitoring and Management
tags:
  - Percona Monitoring and Management
---

# Percona Monitoring and Management 3.12.0 has been released

<!-- more -->

We're excited to announce the release of [Percona Monitoring and Management](https://docs.percona.com/percona-monitoring-and-management/3/index.html){:target="_blank"} 3.12.0, available since Wednesday, December 16, 2026.

This release brings **Real-time Query Analytics to MySQL and PostgreSQL**, helps you **spot the hot shard** in a sharded MongoDB cluster, and adds **health monitoring for Percona Search for MongoDB**.

It also adds support for MongoDB 8.3, shows each channel of a multi-source MySQL replica, and fixes vulnerabilities in Grafana, Go, the Valkey exporter and PMM Dump. Before you upgrade, check the [breaking changes](https://docs.percona.com/percona-monitoring-and-management/3/release-notes/3.12.0.html#breaking-changes){:target="_blank"}.

Get hands-on with PMM 3.12.0 by setting up your instance using our [quickstart guide](https://docs.percona.com/percona-monitoring-and-management/3/quickstart/quickstart.html){:target="_blank"}.

Here's a summary of the main changes in this release:

- [Real-time Query Analytics for MySQL and PostgreSQL](https://docs.percona.com/percona-monitoring-and-management/3/release-notes/3.12.0.html#real-time-query-analytics-rta-for-mysql-and-postgresql){:target="_blank"} shows which queries are waiting on locks and which transaction is blocking them. PostgreSQL support is a Technical Preview
- [Four per-shard panels](https://docs.percona.com/percona-monitoring-and-management/3/release-notes/3.12.0.html#spot-the-hot-shard-in-your-mongodb-cluster){:target="_blank"} on the **MongoDB Sharded Cluster Summary** dashboard show how the load is spread across your shards, and a new alert template warns you when no mongos router responds
- [Monitoring for Percona Search for MongoDB](https://docs.percona.com/percona-monitoring-and-management/3/release-notes/3.12.0.html#find-out-when-mongodb-search-stops-working){:target="_blank"}, with two new dashboards that show when search falls behind or fails, even while MongoDB itself is healthy
- [Support for MongoDB 8.3](https://docs.percona.com/percona-monitoring-and-management/3/release-notes/3.12.0.html#improvements){:target="_blank"} in dashboards, Query Analytics and Real-time Query Analytics
- [Per-channel status for multi-source MySQL replicas](https://docs.percona.com/percona-monitoring-and-management/3/release-notes/3.12.0.html#improvements){:target="_blank"}: the new **Replication channels** row on the **MySQL Replication Summary** dashboard shows the lag and thread state of each channel, so you can tell which channel failed
- [More credential protection](https://docs.percona.com/percona-monitoring-and-management/3/release-notes/3.12.0.html#breaking-changes){:target="_blank"}: PMM now also encrypts the credentials of your backup storage locations and your Valkey TLS certificates and keys. You can't downgrade after this upgrade, so back up your encryption key file first
- [Security fixes](https://docs.percona.com/percona-monitoring-and-management/3/release-notes/3.12.0.html#security){:target="_blank"} for Grafana, the Go standard library, the Valkey exporter and PMM Dump
- [Plan ahead](https://docs.percona.com/percona-monitoring-and-management/3/release-notes/3.12.0.html#plan-ahead){:target="_blank"}: upcoming releases remove VictoriaMetrics downsampling in PMM 3.13.0 and PostgreSQL 14 from PMM Server in PMM 3.15.0

You can find the full list of changes in the [Release Notes](https://docs.percona.com/percona-monitoring-and-management/3/release-notes/3.12.0.html){:target="_blank"}.
