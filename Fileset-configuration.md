FileSet example for PGSQL database files backup.

    File Set {
      Name = "FileSetPostgreSQLDBSet01"
      Include {
        Options { Signature = MD5 }
        Plugin = "pgsql:/opt/bacula/etc/pgsql.conf:db"
      }
    }

The parameter: /opt/bacula/etc/pgsql.conf in the Plugin definition is the name of the PGSQL-FD configuration file described at []. 
asd

    File Set {
      Name = "FileSetPostgreSQLArchSet01"
      Include {
        Options { Signature = MD5 }
        Plugin = "pgsql:/opt/bacula/etc/pgsql.conf:wal"
      }
    }