# What's new with Percona?

At Percona, we've been hard at work listening to your feedback and developing innovative solutions to improve your database experience.

Our latest releases offer a range of enhancements, from performance optimizations to new features, designed to streamline your database operations and maximize your database's potential.

[Subscribe to RSS feed](/feed_rss_created.xml){.md-button target="_blank"}

Only interested in one product? Subscribe to its feed: [MongoDB](/feed_rss_mongodb.xml){target="_blank"} · [MySQL](/feed_rss_mysql.xml){target="_blank"} · [PostgreSQL](/feed_rss_postgresql.xml){target="_blank"} · [Percona Operators](/feed_rss_percona-operators.xml){target="_blank"} · [PMM](/feed_rss_percona-monitoring-and-management.xml){target="_blank"} · [Percona Toolkit](/feed_rss_percona-toolkit.xml){target="_blank"} · [Valkey](/feed_rss_valkey.xml){target="_blank"}

## Featured announcements

<div data-grid markdown>

<div data-banner="mongodb" markdown>

### <span style="font-size:1.875em;margin-right:0.125em">:percona-mongodb:</span> Percona ClusterSync for MongoDB 1.2.0 and Percona Backup for MongoDB 2.18.0 have been released {.title}

Percona ClusterSync for MongoDB checks feature compatibility at startup. Percona Backup for MongoDB adds selective point-in-time recovery for sharded clusters.

??? info "Percona ClusterSync for MongoDB 1.2.0 highlights"

    - Checks the source and target **feature compatibility versions (FCVs)** at startup.
    - **Stops before copying data** by default if a target database the run needs to write to already exists.
    - Lets you **replicate a source database under a different name** on the target.

??? info "Percona Backup for MongoDB 2.18.0 highlights"

    - Adds **selective point-in-time recovery** for sharded clusters. Percona tested it on Percona Server for MongoDB 7.0 and 8.0. Version 9.0 is unsupported for this feature.
    - Adds **Microsoft Entra ID authentication** so you can back up to Azure Blob Storage without a storage account key.
    - **Replays oplog chunks in chronological order** during logical restores so older operations cannot overwrite newer changes.

<div class="actions" markdown>

[Read more :material-arrow-right:](../new/posts/MongoDB/pcsm-1.2.0-and-pbm-2.18.0-release.md){:target="_blank"}

<span style="float: right;">December 21, 2026</span>

</div>
</div>

<div data-banner="pmm" markdown>

### <span style="font-size:1.875em;margin-right:0.125em">:percona-pmm:</span> PMM 3.12.0: Real-time Query Analytics for MySQL and PostgreSQL {.title}

See which queries are waiting on locks and which transaction blocks them, now also for MySQL and PostgreSQL. This release also spots the hot shard in your MongoDB cluster and monitors MongoDB search.

<div class="actions" markdown>

[Read more :material-arrow-right:](../new/posts/Percona%20Monitoring%20and%20Management/pmm-3.12.0-release.md){:target="_blank"}

<span style="float: right;">December 16, 2026</span>

</div>
</div>

<div data-banner="operators" markdown>

### <span style="font-size:1.875em;margin-right:0.125em">:percona-operators:</span> Percona Operator for MongoDB 1.24.0 adds MongoDB 8.3, storage shrinking, and ClusterSync high availability {.title}

New clusters use Percona Server for MongoDB 8.3. Shrink oversized volumes, restore physical and snapshot backups sooner, and keep Percona ClusterSync for MongoDB replicating through a Pod failure.

<div class="actions" markdown>

[Read more :material-arrow-right:](../new/posts/Percona%20Operators/operator-for-mongodb-1.24.0.md){:target="_blank"}

<span style="float: right;">December 15, 2026</span>

</div>
</div>

<div data-banner="mongodb" markdown>

### <span style="font-size:1.875em;margin-right:0.125em">:percona-mongodb:</span> Percona Server for MongoDB patch releases are now available {.title}

Percona Server for MongoDB 8.0.40-17, 7.0.50-26, 9.0.9-2, and 8.3.18-6 include upstream MongoDB security fixes. Version 9.0.9-2 is a Technical Preview for testing only.

<div class="actions" markdown>

[Read more :material-arrow-right:](../new/posts/MongoDB/psmdb-december-2026-patch-releases.md){:target="_blank"}

<span style="float: right;">December 15, 2026</span>

</div>
</div>

</div>
