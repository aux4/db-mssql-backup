#### Description

The `backup` command creates a native SQL Server backup by issuing a `BACKUP DATABASE` T-SQL statement through the `sqlcmd` CLI. It is a backup **provider**: connection details come from a `config.yaml` profile (via `--config`/`--configFile`) so credentials stay out of any catalog, and the destination is resolved from a path.

This command is contributed by the `aux4/db-mssql-backup` package, which extends the `db:mssql` profile owned by `aux4/db-mssql`. It is packaged separately so the `sqlcmd` system dependency is only required when backup/restore is actually used -- the core `aux4/db-mssql` query commands need no external CLIs.

**Server-side operation.** Unlike MySQL or PostgreSQL where a dump lands on the client machine, SQL Server `BACKUP DATABASE` writes the `.bak` file to the **SQL Server host's filesystem**. The `--path` you provide is a path on the server, not on the machine running `aux4`. The backup directory must exist on the server and be writable by the SQL Server process.

The destination path is resolved in this order:

- **`--path <file>`** -- the full server-side path to write the backup to (takes precedence).
- **`--dir <directory>` + `--file <name>`** -- combined as `<dir>/<file>`.

If neither `--path` nor a `--dir`/`--file` pair is provided, the command fails fast with a clear error and a non-zero exit code. When the resolved path has no extension, `.bak` is appended -- this lets `aux4/backup` pass an extension-less base path and leave artifact naming to the provider, while an explicit `--path dump.bak` is still written exactly as given.

**Backup options.** What goes into the backup is controlled by variables, so they can be set once in the `config.yaml` profile (and overridden per run on the command line):

| Option | Default | T-SQL WITH clause |
|--------|---------|-------------------|
| `--compression` | `true` | `COMPRESSION` |
| `--copyOnly` | -- | `COPY_ONLY` |
| `--differential` | -- | `DIFFERENTIAL` |
| `--options` | -- | appended verbatim |

The `BACKUP DATABASE` statement always includes `FORMAT, INIT` to overwrite existing backup sets. `COMPRESSION` is enabled by default to reduce backup size. `COPY_ONLY` creates a backup that does not affect the log chain -- useful for ad-hoc backups. `DIFFERENTIAL` creates a differential backup capturing only changes since the last full backup.

After the backup, the command queries `msdb.dbo.backupset` for the compressed backup size and prints a **result manifest** as a single line of JSON to stdout:

```json
{
  "path": "<resolved path>",
  "bytes": "<compressed backup size>",
  "checksum": null,
  "status": "success",
  "format": "mssql-native"
}
```

The `checksum` is always `null` because the backup file resides on the server and cannot be hashed locally. The manifest is consumed by the `aux4/backup` orchestrator to catalog each run.

**Binary resolution:** the command locates `sqlcmd` automatically. It first checks `PATH` (`command -v sqlcmd`), and if not found falls back to the Homebrew keg-only location (`$(brew --prefix mssql-tools)/bin/sqlcmd`). If the binary cannot be found anywhere, the command fails with an install hint.

**System dependency:** requires the `sqlcmd` CLI. Install with `brew install mssql-tools` (macOS) or follow the [Microsoft install guide](https://learn.microsoft.com/en-us/sql/tools/sqlcmd/sqlcmd-utility) (Linux).

#### Usage

```bash
aux4 db mssql backup --configFile config.yaml --config <profile> --path <server-path>
aux4 db mssql backup --configFile config.yaml --config <profile> --dir <server-dir> --file <name>
```

--host          Database host (default: localhost)
--port          Database port (default: 1433)
--database      Database name (default: master)
--user          Database user (default: sa)
--password      Database password
--path          Full path on the server to write the backup file (takes precedence over --dir/--file)
--dir           Directory on the server to write the backup file (combined with --file)
--file          File name for the backup (combined with --dir)

Backup options: --compression, --copyOnly, --differential, --options

Configuration file -- backup options live alongside the connection settings:

```yaml
config:
  prod:
    host: 127.0.0.1
    port: 1433
    database: myapp
    user: sa
    password: YourStrong!Passw0rd
    compression: true
    copyOnly: true
```

#### Example

```bash
aux4 db mssql backup --configFile config.yaml --config prod --path /var/opt/mssql/backup/myapp.bak
```

```text
{"path":"/var/opt/mssql/backup/myapp.bak","bytes":1234567,"checksum":null,"status":"success","format":"mssql-native"}
```
