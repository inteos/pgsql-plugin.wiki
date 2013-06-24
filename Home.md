# Welcome to the pgsql-plugin wiki!

# Bacula PostgreSQL Plugin

Bacula PostgreSQL Plugin is a utility which support a backup and restore of [PostgreSQL](http://www.postgresql.org) database with [Bacula](http://www.bacula.org) network backup system. PGSQL-FD Plugin loads into a Bacula File Daemon using a Bacula Plugin API. It is a first fully functional and publicly available Bacula File Daemon Plugin. Plugin support an online (Hot) backup of database files and database transaction logs (WAL) archiving (with pgsql-archlog) and backup. With online database and transaction logs backup plugin can perform [Poin-In-Time-Restore](http://www.postgresql.org/docs/9.2/static/continuous-archiving.html#BACKUP-PITR-RECOVERY) up to a single selected transaction or date/time. Database recovery is performed fully automatic with dedicated pgsql-restore utility.

PGSQL-FD Plugin was funded and developed by [Inteos Sp. z o.o.](http://www.inteos.pl/).

## Requirements:
- Bacula source code. It could be [Community](http://www.bacula.org) or [Enterprise](http://www.baculasystems.com) version
- compiler utilities and libraries
- PostgreSQL development library - libpq-dev
- PostgreSQL catalog database - recommended Bacula catalog

## Installation:
- All about building and installing Inteos PGSQL Plugin you can find on [Install](/inteos/pgsql-plugin/wiki/Install) page.

## Configuration:
- Required pre configuration steps on PostgreSQL catalog database (Bacula catalog) you can find on [Catalog configuration](/inteos/pgsql-plugin/wiki/Catalog-configuration) page.
- Plugin configuration file is described on [Configuration files](/inteos/pgsql-plugin/wiki/Configuration-files) page.
- Bacula [FileSet configuration](/inteos/pgsql-plugin/wiki/FileSet-configuration).

## Backup:
- PostgreSQL instance WAL [archiving configuration](/inteos/pgsql-plugin/wiki/Archiving-configuration) page.
- Archived WAL [Bacula backup Job](/inteos/pgsql-plugin/wiki/Archive-backup) page.
- PostgreSQL [database files Bacula backup Job](/inteos/pgsql-plugin/wiki/Database-backup) page.

## Restore:
- Bacula [console resource configuration](/inteos/pgsql-plugin/wiki/Console-resource).
- Automatic [Point-In-Time-Recovery with pgsql-restore](/inteos/pgsql-plugin/wiki/Automatic-recovery).
- [Manual recovery](/inteos/pgsql-plugin/wiki/Manual-recovery).