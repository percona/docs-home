---
date: 2026-12-15
description: >
  Percona Operator for MongoDB 1.24.0 has been released on December 15, 2026.
authors: [nastena1606]
categories:
  - Percona Operators
tags:
  - Percona Operator for MongoDB
---

# Percona Operator for MongoDB 1.24.0 has been released

<!-- more -->

[Percona Operator for MongoDB](https://docs.percona.com/percona-operator-for-mongodb/){:target="_blank"} 1.24.0 has been released on December 15, 2026.

Try it out using the [Quickstart guide](https://docs.percona.com/percona-operator-for-mongodb/1.24.0/quickstart.html){:target="_blank"}.

This release adds Percona Server for MongoDB 8.3, storage resizing and shrinking, faster restores, and high availability for Percona ClusterSync for MongoDB.

What's new:

* **Run Percona Server for MongoDB 8.3.** New clusters use 8.3 by default, and 7.0 and 8.0 stay supported. You get the current major version on every new cluster. Certified images for 8.3 are in the [Percona certified images](https://docs.percona.com/percona-operator-for-mongodb/1.24.0/images.html){:target="_blank"}.

* **Size database Pods from real usage.** The Operator applies Kubernetes Vertical Pod Autoscaler recommendations within the CPU, memory, and stabilization limits you set. Pods stay close to real usage, so you waste less capacity and avoid memory kills. The feature is off by default. Learn how it works in [Vertical scaling](https://docs.percona.com/percona-operator-for-mongodb/1.24.0/scaling-vertical.html){:target="_blank"}, then [Configure vertical autoscaling](https://docs.percona.com/percona-operator-for-mongodb/1.24.0/scaling-vpa.html){:target="_blank"}. A resources change can also be applied in place. See [What happens when you change a field](https://docs.percona.com/percona-operator-for-mongodb/1.24.0/architecture-reconciliation.html#what-happens-when-i-change-a-field){:target="_blank"}.

* **Shrink storage after your data shrinks.** The Operator replaces one member volume at a time, and MongoDB copies the data, so the replica set stays available. You stop paying for volumes the data no longer fills. See [Shrink storage](https://docs.percona.com/percona-operator-for-mongodb/1.24.0/scaling-storage-resize.html#shrink-storage){:target="_blank"}.

* **Resize `mongos` log and search volumes automatically.** The Operator uses the same autoscaling settings as for database volumes. Since these volumes grow differently, you can scale them to better meet your requirements. See [Volumes and their size](https://docs.percona.com/percona-operator-for-mongodb/1.24.0/scaling-storage-resize.html#volumes-and-their-size){:target="_blank"}.

* **Cancel a running backup.** Stop an on-demand or scheduled backup from the Backup object. This improves backup management since a backup that would run for hours ends when you cancel it, and the next scheduled backup can start. See [Cancel a running backup](https://docs.percona.com/percona-operator-for-mongodb/1.24.0/backups-cancel.html){:target="_blank"}.

* **Start physical and snapshot restores sooner.** Database Pods stop together before a physical or snapshot restore making the database unavailable for less time. See [Downtime to expect](https://docs.percona.com/percona-operator-for-mongodb/1.24.0/backups-restore.html#downtime-to-expect){:target="_blank"}.

* **Shorter downtime for snapshot restores on sharded clusters (tech preview).** Shards and the config server restore at the same time. The cluster is down for as long as the slowest shard. Read [How backup and restore work](https://docs.percona.com/percona-operator-for-mongodb/1.24.0/backups.html#from-pvc-snapshot-external-backup){:target="_blank"} and track progress in [PVC snapshot restore conditions](https://docs.percona.com/percona-operator-for-mongodb/1.24.0/cr-statuses.html#pvc-snapshot-restore-conditions){:target="_blank"}.

* **Use temporary AWS credentials for backups.** Pass an AWS session token to Percona Backup for MongoDB. You can use short-lived credentials from AWS Security Token Service. See [Use temporary credentials](https://docs.percona.com/percona-operator-for-mongodb/1.24.0/backups-storage-s3.html#use-temporary-credentials){:target="_blank"}.

* **Use an Azure Storage connection string.** Put the account name and key in one Secret value. You paste the connection string from the storage account. See [How the Operator reads the credentials](https://docs.percona.com/percona-operator-for-mongodb/1.24.0/backups-storage-azure.html#how-the-operator-reads-the-credentials){:target="_blank"}.

* **Keep replication running if a ClusterSync Pod fails.** High-availability support in ClusterSync ensures a Pod failure no longer stops a migration that is already replicating. The standby Pod takes over and continues from the last checkpoint. See [High availability](https://docs.percona.com/percona-operator-for-mongodb/1.24.0/clustersync.html#high-availability){:target="_blank"}.

* **Give backup connections their own TLS certificate.** The Operator and the backup agents present a client certificate instead of the server certificate. MongoDB stops logging a warning that a client connected with the server certificate. See [Transport Layer Security (TLS)](https://docs.percona.com/percona-operator-for-mongodb/1.24.0/TLS.html){:target="_blank"}.

* **Respect TLS verification for backup connections.** Backup connections follow `tls.allowInvalidCertificates`. When you require valid certificates, backup connections check them too. See [Transport Layer Security (TLS)](https://docs.percona.com/percona-operator-for-mongodb/1.24.0/TLS.html){:target="_blank"} and [`tls.allowInvalidCertificates`](https://docs.percona.com/percona-operator-for-mongodb/1.24.0/operator.html#tlsallowinvalidcertificates){:target="_blank"}.

* **Receive High or Critical vulnerability fixes without a version upgrade via security builds.** A weekly scan rebuilds the Operator image you already run when it finds a High or Critical CVE. Use a numbered tag, such as `1.24.0-2`, to stay on that exact fix, or `1.24.0-latest` to pick up every later fix for this version. The database cluster keeps running. When the next Operator version ships, these images stay available, and new scans start for that version. See [Operator security builds](https://docs.percona.com/percona-operator-for-mongodb/1.24.0/security-builds.html){:target="_blank"}.

* **Check cert-manager only when certificates are created.** Installing cert-manager no longer moves existing clusters that already have Operator-generated certificates over to cert-manager. Those clusters keep the certificates they already use, and the Operator makes fewer API calls.

* **Tune how often the Operator checks backups and restores.** Set a separate interval for each in [`BACKUP_RECONCILE_INTERVAL`](https://docs.percona.com/percona-operator-for-mongodb/1.24.0/env-vars-operator.html#backup_reconcile_interval){:target="_blank"} and [`RESTORE_RECONCILE_INTERVAL`](https://docs.percona.com/percona-operator-for-mongodb/1.24.0/env-vars-operator.html#restore_reconcile_interval){:target="_blank"} environment variables. Clusters with many backups send fewer requests to the Kubernetes API.

* **See which containers are still changing during an image upgrade.** The cluster status names the containers that still differ from the new image. See [Conditions](https://docs.percona.com/percona-operator-for-mongodb/1.24.0/cr-statuses.html#conditions){:target="_blank"}. You can tell an upgrade that is still rolling from one that is finished. 

* **Telemetry reports the features and platforms you use.** Reports stay anonymous. Percona can see which platforms and features are in use, without data that identifies your system. See [Platform and provider](https://docs.percona.com/percona-operator-for-mongodb/1.24.0/telemetry.html#platform-and-provider){:target="_blank"} and [Features in use](https://docs.percona.com/percona-operator-for-mongodb/1.24.0/telemetry.html#features-in-use){:target="_blank"}.

* **Install and upgrade from Rancher Apps.** The Operator and database charts are certified Rancher partner charts, enabling you to install and upgrade from the Rancher UI. See the [Rancher documentation](https://docs.percona.com/percona-operator-for-mongodb/1.24.0/rancher.html){:target="_blank"}.

Learn more in Percona Operator for MongoDB 1.24.0 [release notes](https://docs.percona.com/percona-operator-for-mongodb/1.24.0/RN/Kubernetes-Operator-for-PSMONGODB-RN1.24.0.html){:target="_blank"}.
