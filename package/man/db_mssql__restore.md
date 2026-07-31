#### Description

The `restore` command loads a native SQL Server backup into a database by issuing a `RESTORE DATABASE` T-SQL statement through the `sqlcmd` CLI. It is the counterpart of the `backup` provider command and uses the same connection and path resolution.

This command is contributed by the `aux4/db-mssql-backup` package, which extends the `db:mssql` profile owned by `aux4/db-mssql`. It is packaged separately so the `sqlcmd` system dependency is only required when backup/restore is actually used.

**Server-side operation.** The backup file must exist **on the SQL Server host's filesystem**. The `--path` you provide is a path on the server, not on the machine running `aux4`.

Connection details come from a `config.yaml` profile (via `--config`/`--configFile`). The backup path is resolved in this order:

- **`--path <file>`** -- the full server-side path to the backup to restore (takes precedence).
- **`--dir <directory>` + `--file <name>`** -- combined as `<dir>/<file>`.

If neither `--path` nor a `--dir`/`--file` pair is provided, the command fails fast with a clear error and a non-zero exit code.

The `RESTORE DATABASE` statement uses `WITH REPLACE` to overwrite the existing database. Pass `--noRecovery true` to leave the database in RESTORING state for additional log restores in a restore chain.

On success `restore` prints a small outcome JSON to stdout:

```json
{
  "path": "<resolved path>",
  "database": "<database name>",
  "status": "success",
  "action": "restore"
}
```

### Restore options

| Option | Default | T-SQL WITH clause |
|--------|---------|-------------------|
| `--noRecovery` | -- | `NORECOVERY` |
| `--options` | -- | appended verbatim |

**Binary resolution:** the command locates the `sqlcmd` client automatically. It first checks `PATH` (`command -v sqlcmd`), and if not found falls back to the Homebrew keg-only location (`$(brew --prefix mssql-tools)/bin/sqlcmd`). If the binary cannot be found anywhere, the command fails with an install hint.

**System dependency:** requires the `sqlcmd` CLI. Install with `brew install mssql-tools` (macOS) or follow the [Microsoft install guide](https://learn.microsoft.com/en-us/sql/tools/sqlcmd/sqlcmd-utility) (Linux).

#### Usage

```bash
aux4 db mssql restore --configFile config.yaml --config <profile> --path <server-path>
aux4 db mssql restore --configFile config.yaml --config <profile> --dir <server-dir> --file <name>
```

--host          Database host (default: localhost)
--port          Database port (default: 1433)
--database      Database name (default: master)
--user          Database user (default: sa)
--password      Database password
--path          Full path on the server to the backup file to restore (takes precedence over --dir/--file)
--dir           Directory on the server containing the backup file (combined with --file)
--file          File name of the backup (combined with --dir)

Configuration file:

```yaml
config:
  prod:
    host: 127.0.0.1
    port: 1433
    database: myapp
    user: sa
    password: YourStrong!Passw0rd
```

#### Example

```bash
aux4 db mssql restore --configFile config.yaml --config prod --path /var/opt/mssql/backup/myapp.bak
```

```text
{"path":"/var/opt/mssql/backup/myapp.bak","database":"myapp","status":"success","action":"restore"}
```
