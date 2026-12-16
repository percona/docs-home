---
date: 2026-12-16
description: >
  Percona Server for MySQL 5.7.44-62 has been released on Wednesday, December 16, 2026.
authors: [patrickbirch]
categories:
  - MySQL
tags:
  - Percona Server for MySQL
---

# Percona Server for MySQL 5.7.44-62 has been released

<!-- more -->

[Percona Server for MySQL 5.7.44-62](https://docs.percona.com/percona-server/5.7/){:target="_blank"} has been released on Wednesday, December 16, 2026.

Try it out using the [Installation guide](https://docs.percona.com/percona-server/5.7/installation.html){:target="_blank"}.

This release is part of [Percona's MySQL 5.7 Post-End-of-Life (EOL) support](https://www.percona.com/post-mysql-5-7-eol-support){:target="_blank"} program. This program provides critical updates and ensures the stability for businesses relying on MySQL 5.7 beyond its official EOL. Customers can access the full release, including pre-compiled binaries, through our private repository. Community members will be able to build the release from publicly available source code, which will be released on a quarterly basis.

Percona Server for MySQL 5.7.44-62 builds on MySQL 5.7.44 Community Edition. This release contains 44 bug fixes. The following fixes are the most important for users.

## Bug fixes

* `mysqldump` dumps tables with compressed columns correctly. The dump keeps the original table definition when a comment contains text that looks like a compressed column attribute. `mysqldump` also dumps and restores compression dictionaries with unusual names or data.

* Renaming a column of a foreign key no longer crashes the server. Renaming several columns of one foreign key in a single `ALTER TABLE` statement no longer drops the foreign key.

* InnoDB full-text search (FTS) is more stable. The fixes cover the following problems:
    * Stack overflows in Boolean mode queries, including deeply nested sub-expressions
    * Reads of freed memory
    * Missing metadata locks on `INFORMATION_SCHEMA` FTS tables
    * Incorrect savepoint rollbacks

* InnoDB no longer stops with an assertion failure when an `UPDATE` statement changes a table with many secondary indexes. A statement rollback on indexed virtual columns no longer crashes the server.

* The server rejects malformed input earlier. This includes binary JSON headers, row events, raw rotate events in `mysqlbinlog`, XCom messages, and polygon ring lengths.

* Several crashes and memory errors are fixed. The fixes cover `ST_AsGeoJSON`, `ExtractValue`, nested subqueries in `IN` and `NOT IN` predicates, and `COM_STMT_EXECUTE` with `MYSQL_TYPE_TIME` parameters.

* The MySQL client, `mysqldump`, and the slow query log no longer overflow stack or heap buffers in specific cases. The cases include oversized RSA public keys, long table names, and large IDs.

* `CREATE USER` no longer hangs on a replica.

* The bundled libevent library is upgraded to version 2.1.13.

Learn more in Percona Server for MySQL 5.7.44-62 [release notes](https://docs.percona.com/percona-server/5.7/release-notes/5.7.44-62.html){:target="_blank"}.
