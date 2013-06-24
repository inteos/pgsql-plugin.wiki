asd

    File Set {
      Name = "FileSetPostgreSQLDBSet01"
      Include {
        Options { Signature = MD5 }
        Plugin = "pgsql:/opt/bacula/etc/pgsql.conf:db"
      }
    }

asd

    File Set {
      Name = "FileSetPostgreSQLArchSet01"
      Include {
        Options { Signature = MD5 }
        Plugin = "pgsql:/opt/bacula/etc/pgsql.conf:wal"
      }
    }