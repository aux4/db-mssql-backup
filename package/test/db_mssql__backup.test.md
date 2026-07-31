# db mssql backup and restore

Provider commands (contributed by `aux4/db-mssql-backup`) that issue
`BACKUP DATABASE`/`RESTORE DATABASE` T-SQL via `sqlcmd`. Connection is supplied
via `--config` (a `config.yaml` profile) and the destination via `--path` (or
`--dir` + `--file`). `backup` prints a result manifest to stdout; `restore`
loads the backup back into the database.

**Server-side operation:** the backup file is written on the SQL Server host,
not the client. When using Docker, the `--path` must point inside the container
(e.g. `/var/opt/mssql/backup/`). A shared volume can expose the files on the
host.

```file:config.yaml
config:
  test:
    host: 127.0.0.1
    port: 1433
    database: bkptest
    user: sa
    password: YourStrong!Passw0rd
  copyonly:
    host: 127.0.0.1
    port: 1433
    database: bkptest
    user: sa
    password: YourStrong!Passw0rd
    copyOnly: true
  nocompression:
    host: 127.0.0.1
    port: 1433
    database: bkptest
    user: sa
    password: YourStrong!Passw0rd
    compression: false
```

```beforeAll
aux4 db mssql execute --host 127.0.0.1 --port 1433 --user sa --password 'YourStrong!Passw0rd' --query "IF DB_ID('bkptest') IS NOT NULL DROP DATABASE bkptest"
```

```beforeAll
aux4 db mssql execute --host 127.0.0.1 --port 1433 --user sa --password 'YourStrong!Passw0rd' --query "CREATE DATABASE bkptest"
```

```beforeAll
aux4 db mssql execute --host 127.0.0.1 --port 1433 --database bkptest --user sa --password 'YourStrong!Passw0rd' --query "CREATE TABLE items (id INT PRIMARY KEY, name NVARCHAR(100), qty INT)"
```

```beforeAll
aux4 db mssql execute --host 127.0.0.1 --port 1433 --database bkptest --user sa --password 'YourStrong!Passw0rd' --query "INSERT INTO items VALUES (1, 'apple', 10), (2, 'pear', 20), (3, 'plum', 30)"
```


```afterAll
aux4 db mssql execute --host 127.0.0.1 --port 1433 --user sa --password 'YourStrong!Passw0rd' --query "IF DB_ID('bkptest') IS NOT NULL DROP DATABASE bkptest"
```

```afterAll
aux4 db mssql execute --host 127.0.0.1 --port 1433 --user sa --password 'YourStrong!Passw0rd' --query "IF DB_ID('bkptest_restore') IS NOT NULL DROP DATABASE bkptest_restore"
```

## backup with --config and --path

### should write the backup and print a manifest

```timeout
120000
```

```execute
aux4 db mssql backup --configFile config.yaml --config test --path /var/opt/mssql/backup/aux4-bkp-test.bak
```

```expect:regex
\{"bytes":"\d+","format":"mssql-native","path":"/var/opt/mssql/backup/aux4-bkp-test\.bak","status":"success"\}
```

## backup with --dir and --file

### should resolve the path from dir + file

```timeout
120000
```

```execute
aux4 db mssql backup --configFile config.yaml --config test --dir /var/opt/mssql/backup --file aux4-bkp-dirfile.bak
```

```expect:regex
\{"bytes":"\d+","format":"mssql-native","path":"/var/opt/mssql/backup/aux4-bkp-dirfile\.bak","status":"success"\}
```

## backup with auto extension

### should append .bak when the path has no extension

```timeout
120000
```

```execute
aux4 db mssql backup --configFile config.yaml --config test --path /var/opt/mssql/backup/aux4-bkp-noext
```

```expect:regex
\{"bytes":"\d+","format":"mssql-native","path":"/var/opt/mssql/backup/aux4-bkp-noext\.bak","status":"success"\}
```

## backup options

### should accept copyOnly from config profile

```timeout
120000
```

```execute
aux4 db mssql backup --configFile config.yaml --config copyonly --path /var/opt/mssql/backup/aux4-bkp-copyonly.bak
```

```expect:regex
\{"bytes":"\d+","format":"mssql-native","path":"/var/opt/mssql/backup/aux4-bkp-copyonly\.bak","status":"success"\}
```

### should let a CLI flag override the config profile

```timeout
120000
```

```execute
aux4 db mssql backup --configFile config.yaml --config test --compression false --path /var/opt/mssql/backup/aux4-bkp-nocomp.bak
```

```expect:regex
\{"bytes":"\d+","format":"mssql-native","path":"/var/opt/mssql/backup/aux4-bkp-nocomp\.bak","status":"success"\}
```

## backup with no path

### should fail fast when neither path nor dir/file is given

```timeout
120000
```

```execute
aux4 db mssql backup --configFile config.yaml --config test
```

```error:partial
Error: provide --path, or --dir and --file
```

## restore into the same database

### should restore the backup and print an outcome

```timeout
120000
```

```execute
aux4 db mssql restore --configFile config.yaml --config test --path /var/opt/mssql/backup/aux4-bkp-test.bak
```

```expect
{"action":"restore","database":"bkptest","path":"/var/opt/mssql/backup/aux4-bkp-test.bak","status":"success"}
```

### should bring the rows back

```timeout
120000
```

```execute
aux4 db mssql execute --host 127.0.0.1 --port 1433 --database bkptest --user sa --password 'YourStrong!Passw0rd' --query "SELECT * FROM items ORDER BY id" | jq -c .
```

```expect
[{"id":1,"name":"apple","qty":10},{"id":2,"name":"pear","qty":20},{"id":3,"name":"plum","qty":30}]
```

## restore into a fresh database

```beforeAll
aux4 db mssql execute --host 127.0.0.1 --port 1433 --user sa --password 'YourStrong!Passw0rd' --query "IF DB_ID('bkptest_restore') IS NOT NULL ALTER DATABASE bkptest_restore SET SINGLE_USER WITH ROLLBACK IMMEDIATE IF DB_ID('bkptest_restore') IS NOT NULL DROP DATABASE bkptest_restore"
```

### should restore the backup into a different database

```timeout
120000
```

```execute
aux4 db mssql restore --configFile config.yaml --config test --database bkptest_restore --path /var/opt/mssql/backup/aux4-bkp-test.bak
```

```expect
{"action":"restore","database":"bkptest_restore","path":"/var/opt/mssql/backup/aux4-bkp-test.bak","status":"success"}
```

### should have the rows in the fresh database

```timeout
120000
```

```execute
aux4 db mssql execute --host 127.0.0.1 --port 1433 --database bkptest_restore --user sa --password 'YourStrong!Passw0rd' --query "SELECT * FROM items ORDER BY id" | jq -c .
```

```expect
[{"id":1,"name":"apple","qty":10},{"id":2,"name":"pear","qty":20},{"id":3,"name":"plum","qty":30}]
```

## restore with no path

### should fail fast when neither path nor dir/file is given

```timeout
120000
```

```execute
aux4 db mssql restore --configFile config.yaml --config test
```

```error:partial
Error: provide --path, or --dir and --file
```
