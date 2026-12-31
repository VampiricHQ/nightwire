# MySQL 8.4 for Nightwire

The optional [comparison executable](clients/mysql/main.blood) uses the same
Blood routes, views, application logic and request workers as the default
server. Its [package](clients/mysql/package.blood) adds
[vamp_mysql v0.0.1](https://github.com/VampiricHQ/vamp_mysql/tree/v0.0.1).
Building or running this executable requires MariaDB Connector/C 3.x and
its development library on little-endian LP64 Linux. The ordinary
`nightwire.main` build keeps SQLite as the default and rejects `mysql:` targets.

## Start locally

Use a dedicated MySQL 8.4 database with InnoDB, the default strict SQL mode
and a private Unix socket. Give a development user permissions for this
database alone. Put the following values in a private JSON file outside
version control, such as `tmp/mysql.json`, with mode 600.

| Key | Value |
| --- | --- |
| `socket` | Absolute path to the local MySQL Unix socket |
| `database` | Existing database dedicated to this app |
| `user` | Account with DDL and data access in that database |
| `password` | Nonempty password for the account |

```sh
mkdir -p tmp
blood build mysql_demo.main --frozen -o tmp/compare
tmp/compare db prepare --database mysql:tmp/mysql.json
tmp/compare db status --database mysql:tmp/mysql.json
tmp/compare server --database mysql:tmp/mysql.json --port 0 --workers 1
```

Use the loopback port in the ready event. The same executable accepts
ordinary SQLite file paths, Hemocortex files and loopback endpoints, and
`pg:PATH` for PostgreSQL. Each provider needs its own database. There is no
automatic fallback. MySQL uses one connection and one database worker per
process. Jobs and tasks remain SQLite-only. Database commands verify and
report `innodb_flush_log_at_trx_commit=1`, `sync_binlog=1`, binary logging,
foreign keys and autocommit. A failed check stops startup.

## Migration and concurrency rules

Use one migrator with application traffic stopped. MySQL DDL commits
implicitly, so the [ledger](database/mysql_ledger.blood) executes one statement at
a time. It compares the recorded prefix against the
[definition checksums](database/mysql_migrations.blood), including on restart.
It reconstructs each table from `information_schema` before recording a
completed step. Only the next unrecorded table may be present, and it must
match the expected definition. The verifier covers the fixed MySQL 8.4
definitions in this checkout. It is not a general schema diff tool.

`db migrate` and `db prepare` install the fictional cast idempotently.
`db seed` requires completed migrations. The server requires a prepared
database. Each application write transaction locks an existing ledger row
before reading application state. This serializes writers across processes.
MySQL allocates visit IDs with AUTO_INCREMENT. Story and reply IDs remain
scoped to the board. A repeated vote is a no-op under the composite key.

## Run the opt-in test

The [test](test/sql_providers_tests.blood) requires an **empty disposable**
database named `nightwire_fixture`, the restricted user `preflight` and
networking disabled on the server. The [fixture entry](clients/mysql/probe.blood)
intentionally alters its own test schema. It is a separate executable.
Never point this test at an existing installation.

The following commands use a new network-isolated Docker container. Only the
new socket directory is mounted from the host. The password file is private
to the current user.

```sh
umask 077
dir=$(mktemp -d)
mkdir "$dir/socket"
chmod 777 "$dir/socket"
export MYSQL_ROOT_PASSWORD=$(od -An -N24 -tx1 /dev/urandom | tr -d ' \n')
export MYSQL_PASSWORD=$(od -An -N20 -tx1 /dev/urandom | tr -d ' \n')
instance=$(docker run --detach --rm --network none \
  --tmpfs /var/lib/mysql:rw,size=1g \
  --mount type=bind,src="$dir/socket",dst=/var/run/mysqld \
  --env MYSQL_ROOT_PASSWORD --env MYSQL_PASSWORD \
  --env MYSQL_DATABASE=nightwire_fixture --env MYSQL_USER=preflight \
  mysql:8.4 --skip-networking --socket=/var/run/mysqld/mysql.sock)
printf '{"socket":"%s/socket/mysql.sock","user":"preflight","database":"nightwire_fixture","password":"%s"}\n' \
  "$dir" "$MYSQL_PASSWORD" > "$dir/mysql.json"
unset MYSQL_ROOT_PASSWORD MYSQL_PASSWORD
docker logs "$instance"
```

Wait for initialization to finish and for the final server to report ready.
Run these commands in the same shell. Run the cleanup even if a test fails.

```sh
NIGHTWIRE_TEST_MYSQL=1 NIGHTWIRE_MYSQL_CONFIG="$dir/mysql.json" \
  BLOOD_NO_VERDICT_CACHE=1 blood test --engine native --frozen test/sql_providers_tests.blood
docker stop "$instance"
rm "$dir/mysql.json"
rmdir "$dir/socket" "$dir"
```

The fixture closes the connection after creating the second table and
before recording its version. It checks drift rejection and resumption,
duplicate and orphan failures, bound Unicode and SQL NULL, and rollback
of two inserts across reconnect. The same executable prepares an independent
SQLite file and an embedded Hemocortex file, then rejects a missing MySQL
socket. The test starts the real HTTP server twice, preserves the browser
cookie across restart and exercises shared mode with a second visitor.
The memory-backed server tests behavior across reconnects. It supplies no
power-loss or performance evidence.
