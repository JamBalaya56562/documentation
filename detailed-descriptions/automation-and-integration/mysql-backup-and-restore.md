---
description: >-
  This page describes how to back up and restore a MySQL or MariaDB database
  with Duplicati
---

# MySQL and MariaDB backup and restore

Duplicati can back up a MySQL or MariaDB database directly from the server, without a dump file on disk. The database is added to a backup as a [remote source](../configuration-and-management/remote-sources.md), and Duplicati runs `mysqldump` or `mariadb-dump` against it each time the backup runs. A backup can be restored into the same database, into another database, or as plain files.

{% hint style="info" %}
MySQL and MariaDB backup and restore is available from canary X.X.X.X. It supports MySQL 8.0 and MariaDB 10.6, and newer.
{% endhint %}

## How it works

When the backup runs, Duplicati starts the dump program and reads its output as a stream. The rows are split into one entry per table, so the rows of a table are stored, deduplicated and restored on their own. The rows are not written to the local disk on the way, so the database may be larger than the free space on the machine running Duplicati.

Within the backup, the database is stored as:

| Entry                | Contents                                                                                     |
| -------------------- | -------------------------------------------------------------------------------------------- |
| `definitions`        | The statements that create the tables, and the sequences of MariaDB                          |
| `programs`           | The statements that create the triggers, events, functions and procedures                    |
| `views`              | The statements that create the views                                                         |
| `tables/<table>.sql` | The rows of one table, as `INSERT` statements                                                |

The entries appear below the folder that the remote source is mounted at, which is shown in the source tree like any other folder.

The rows of all tables come from a single snapshot of the database, so they fit together even if the database is in use during the backup. This only works for tables of a transactional storage engine, such as InnoDB. Rows that are changed in a MyISAM table during the backup may or may not be included.

A backup covers exactly one database. To back up several databases, add a remote source for each, or create a backup for each. The users of the server and their privileges are not part of the backup.

## Requirements

### Client programs

Duplicati uses the client programs of MySQL (`mysql` and `mysqldump`) or MariaDB (`mariadb` and `mariadb-dump`), which must be installed on the machine that runs the backup. They are looked for in the search path, and then in these folders:

* **Windows**: the folders of the MySQL and MariaDB installers, such as `C:\Program Files\MySQL\MySQL Server 8.4\bin` and `C:\Program Files\MariaDB 11.8\bin`.
* **macOS**: the folders of Homebrew and the MySQL installer.

You can also point Duplicati to the folder with the advanced option `--mysql-client-path`. Only that folder is then used.

Use the programs from the makers of the server where you can: those of MySQL for a MySQL server, and those of MariaDB for a MariaDB server. If both are found, Duplicati picks the dump program that fits the server. The programs of the other kind work for most databases, but a MySQL database that has generated columns cannot be backed up with the dump program of MariaDB, and the backup stops with a message if this is the case.

### A user for the backup

The backup only reads from the database, so use a user that can read everything and do nothing else, rather than an administrator. On MySQL:

```sql
CREATE USER 'duplicati_backup'@'%' IDENTIFIED BY '...';
GRANT SELECT, SHOW VIEW, TRIGGER, EVENT ON shop.* TO 'duplicati_backup'@'%';
GRANT SHOW_ROUTINE ON *.* TO 'duplicati_backup'@'%';
```

On MariaDB 11.3 and newer, the last privilege has another name:

```sql
GRANT SHOW CREATE ROUTINE ON *.* TO 'duplicati_backup'@'%';
```

On older versions of MariaDB, grant read access to the table with the functions and procedures instead:

```sql
GRANT SELECT ON mysql.proc TO 'duplicati_backup'@'%';
```

If a view of the database uses a stored function, the user must also be allowed to run it. Without this, the backup fails with a message that names the function:

```sql
GRANT EXECUTE ON shop.* TO 'duplicati_backup'@'%';
```

{% hint style="warning" %}
The server does not tell a user about tables, triggers, functions and procedures that the user has no privilege for, so they would be missing from the backup. Duplicati logs a warning when the user was not found to have the privileges for the triggers, or for the functions and procedures. Use the button **Check permissions** to also check that the user can see every table.
{% endhint %}

A restore needs a user that can create and write objects, so it is often done with another user than the backup.

## Configure a MySQL or MariaDB backup

[Set up a backup following the regular steps](../../getting-started/set-up-a-backup-in-the-ui.md). On the "Source Data" step, click "Add remote path", search for "mysql" and choose **MySQL or MariaDB**. Fill in the connection details:

<figure><picture><source srcset="../../.gitbook/assets/ngclient-mysql-remote-source-dark.png" media="(prefers-color-scheme: dark)"><img src="../../.gitbook/assets/ngclient-mysql-remote-source-light.png" alt="The Remote source dialog with the MySQL or MariaDB connection details"></picture><figcaption></figcaption></figure>

* **Host** and **Port**: The address of the database server. The port defaults to 3306. The connection is always made over TCP, also when the host is `localhost`.
* **Database**: The name of the database to back up.
* **Username** and **Password**: The user the backup connects as. The password is given to the client programs through their environment, never on a command line.
* **TLS mode**: How the connection is encrypted. The default is `required`, which always encrypts the connection but does not check who the server is. Use `verify-ca` to also check the server certificate, and `verify-identity` to also check that the host name matches it. The certificate authority is set with the advanced options. The client programs of MariaDB check the host name with both. Use `disabled` only for a server without TLS on a network you trust.

Click "Test now" to check the connection, and then "Use remote source". The database is now shown in the source tree.

Two buttons in the dialog run checks against the database:

* **Show item counts** shows the number of tables and the size of the database on the server.
* **Check permissions** checks the connection, the TLS encryption, the versions of the server and of the dump program, whether the user can read every table and how everything in the database is created, and warns if something may be hidden from the user, or if the user is an administrator.

### Block size

The rows of each table are stored in segments that are padded to the block size of the backup, so that a change to one part of a table does not change the blocks of the rest. A small block size makes the backup of a changing database much smaller. Set the [block size](../../technical-details/understanding-backup/backup-size-parameters.md) to `64KB` on the "Options" step when you create the backup:

```
--blocksize=64KB
```

The block size cannot be changed after the first backup has run. The rows are read in the order of the primary key, so a table without a primary key may deduplicate poorly.

### Leave out tables

By default, every table is backed up. Expand the database in the source tree and click a table to leave it out, or add filters manually. A table is matched by the path of its entry, so the filter `-*/tables/audit_log.sql` leaves out one table. A character that is not safe in a file name, and a period, is escaped in the path, so the table `log.2026` is `log%2E2026.sql`. See [Filters in Duplicati](../security-and-secrets/filters-in-duplicati.md) for the filter syntax.

The rows of a table that is left out are not read from the server at all. The statement that creates the table is still part of the backup, so a restore can create it without rows.

{% hint style="warning" %}
A restore of the whole database stops if tables were left out of the backup, as it cannot tell if this was intended. Set the option `--mysql-restore-allow-missing-tables=true` to restore the rest and create the missing tables without rows. Foreign keys are not checked during the restore, so rows that refer to a table that was left out then refer to rows that do not exist.
{% endhint %}

## Configuration options

| Option                    | Description                                                                                                                                                    |
| ------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `mysql-host`              | The host name or address of the server. Required                                                                                                               |
| `mysql-port`              | The port the server listens on. Defaults to 3306                                                                                                               |
| `mysql-database`          | The database to back up. Required                                                                                                                              |
| `mysql-username`          | The user to connect as. Required                                                                                                                               |
| `mysql-password`          | The password of the user                                                                                                                                       |
| `mysql-sslmode`           | The TLS mode: `disabled`, `required`, `verify-ca` or `verify-identity`. Defaults to `required`                                                                 |
| `mysql-sslca`             | The path to a file with the certificate authority to verify the server certificate against, for `verify-ca` and `verify-identity`                              |
| `mysql-sslca-content`     | The certificate authority as PEM text, for when there is no file to point to. Cannot be combined with `mysql-sslca`                                            |
| `mysql-max-database-size` | The largest size the database may have, as the server reports it. A backup of a larger database fails before anything is read                                  |
| `mysql-client-path`       | The folder with the client programs, if they are not in a standard location                                                                                    |

The option files of the client programs, such as `my.cnf`, are not read.

## Configure from the command line

On the command line, the database is given as a remote source path in the format `@<mount point>|<url>`, where the URL has no host part and all settings are options. The URL starts with `mysql://` for both MySQL and MariaDB:

```sh
duplicati-cli backup <destination url> \
  "@/mysql/shop|mysql://?mysql-host=db.example.com&mysql-database=shop&mysql-username=duplicati_backup&mysql-password=..." \
  --blocksize=64KB
```

The tables are then stored as `/mysql/shop/tables/<table>.sql`. The [SourceTool](../../duplicati-programs/command-line-interface-cli-1/sourcetool.md) can be used to check a database URL and list its tables.

## When a backup fails

* If Duplicati cannot connect, the server version is not supported, the client programs are missing, or the dump program fails before it sends any rows, the database is not backed up. The backup fails if it has no other sources, so no partial version is stored.
* If the connection is lost while the rows are being read, the backup completes with a warning that names the tables that were affected. The table that was being read when the dump stopped, and every table after it, keep the copy from the previous backup under their real names, so that a damaged copy never replaces a good one. The part of a table that did arrive is kept under the name `<table>.sql.duplicati-partial`.
* If a table is changed with `ALTER TABLE`, dropped or created again while the dump runs, that table can fail in the same way. On MariaDB, a table that is dropped during the dump can be stored without rows and without a warning, so do not change the structure of the database while the backup runs.

A version made by a backup that failed part-way holds some tables from an earlier dump. Such a version is not a consistent database, and the restore of the whole database refuses to complete it unless this is allowed explicitly, see below.

## Restore

A MySQL or MariaDB backup can be restored into a database or as files. When you [restore](../../getting-started/restoring-files.md) from a backup with a database, the restore options offer:

* **Same MySQL or MariaDB database**: Restores into the database the backup was taken from, with the credentials of the backup. The backup user may only be allowed to read, so this often needs another user.
* **Different MySQL or MariaDB database**: Restores into another database, on the same or another server. The database must exist. Enter the connection details as for the backup.
* **Local file system**: Restores the entries as plain files.

Use the permission check to see if the target database is ready: it checks the connection, the server version, whether the user can create tables, and whether the database already has tables.

### Restoring the whole database

When everything in the version is selected, the whole database is restored. The tables are created first, then the rows of every table are loaded, and then the triggers, events, functions, procedures and views are created. Each table is loaded in its own transaction and streamed directly into the server, so the rows are not written to the local disk.

* The target database must be empty. If it has tables, the restore stops before changing anything, unless **Replace the tables that exist in the database** is checked (`--overwrite`). The tables of the backup are then dropped and created again. MySQL and MariaDB cannot undo this, so if the restore fails after that point, the previous contents are gone. Tables in the target that are not in the backup are not touched.
* Triggers, events, functions, procedures and views belong to a user, the _definer_, and by default run with the privileges of that user. The restore keeps the definers, and this needs an extra privilege on the server, such as `SET_ANY_DEFINER` on MySQL 8.4 or `SET USER` on MariaDB. If the restoring user does not have it, the tables and rows are restored, and then the restore fails with a message about this. Check **Create triggers, functions and views as the restoring user** (`--mysql-restore-skip-definers`) to make the restoring user the definer instead. They then run with the privileges of that user, which can be more than they had.
* A version where a backup failed part-way is refused, unless **Restore a version where a backup failed part-way** is checked (`--mysql-restore-allow-mixed-versions`). The rows are loaded either way, but without the option, the triggers, events, functions, procedures and views are not created and the restore is reported as failed.
* Restore into the same kind of server. A backup of a MySQL server may not restore into MariaDB, or the other way around, as each has column types and statements that the other does not know. Duplicati logs a warning when this is tried.

### Restoring tables

When only some tables are selected, the rows of those tables are loaded into tables that already exist. Views, functions and other objects are not changed.

* A table that already has rows is not loaded, unless **Replace the rows of the tables** is checked (`--overwrite`), which deletes the rows first. If loading the new rows fails, the table keeps the rows it had, if it uses a transactional storage engine such as InnoDB.
* **Create the tables that are missing** (`--mysql-restore-create-tables`) creates a selected table that does not exist in the target. This needs the `definitions` entry, which is added to the restore automatically in the UI.
* Foreign keys are not checked for the loaded rows. Restore the tables that refer to each other together.
* If a table has triggers, they run for each row that is restored. Duplicati logs a warning when a table has triggers.

### Restore options

| Option                               | Description                                                                                                                                                 |
| ------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `mysql-restore-mode`                 | `database` (default) restores the whole database and needs every table of the version. `tables` only loads the rows of the restored tables                  |
| `mysql-restore-create-tables`        | In `tables` mode, create a restored table that does not exist                                                                                               |
| `mysql-restore-skip-definers`        | Create the triggers, events, functions, procedures and views with the restoring user as the definer                                                         |
| `mysql-restore-allow-mixed-versions` | Restore the whole database from a version where the dump failed part-way                                                                                   |
| `mysql-restore-allow-missing-tables` | Restore the whole database when some tables are not part of the restore, and create those tables without rows                                               |
| `overwrite`                          | Replace what exists in the target, as described above                                                                                                      |

On the command line, the database is given as the restore path, with the same connection options as the source:

```sh
duplicati-cli restore <destination url> "*" \
  "--restore-path=@mysql://?mysql-host=db.example.com&mysql-database=shop_restore&mysql-username=restore_admin&mysql-password=..."
```

Add `--dry-run` to check the target without changing it.

### Restore as files

The backup is a normal Duplicati backup, so it can also be restored as plain files, without a database and without the client programs. A restored table holds the `INSERT` statements for its rows, padded with NUL bytes to the block size. Remove the padding to get plain SQL:

```sh
tr -d '\000' < tables/customers.sql > customers.sql
```

The files of the tables do not hold the settings of the connection they were made with. When you load them yourself, set these first, or times in `TIMESTAMP` columns can be shifted and foreign keys can stop a table from loading. In the folder with the restored files, this puts a whole database together in one file:

```sh
{
  cat definitions
  echo "SET NAMES utf8mb4;"
  echo "SET foreign_key_checks = 0, unique_checks = 0, sql_mode = 'NO_AUTO_VALUE_ON_ZERO', time_zone = '+00:00';"
  cat tables/*.sql | tr -d '\000'
  cat programs views
} > shop.sql
```

Load the file into an empty database with `mysql` or `mariadb`:

```sh
mysql -h db.example.com -u restore_admin -p shop_restore < shop.sql
```

{% hint style="warning" %}
The file `definitions` drops each table before it creates it. Do not load it into a database with tables you want to keep.
{% endhint %}
