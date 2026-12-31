# PostgreSQL 18 on loopback

Use a disposable local PostgreSQL database and a role that can create tables. Save a private JSON file at `tmp/pg-local.json` with the fields `port` (number), `database`, `user`, `password` (strings) and `web` (the connection limit, for example 2). See the [configuration validator](framework/vamp_web/database.blood). Restrict the file to its owner. Use a trusted host because connections are limited to 127.0.0.1 with TLS disabled.

```sh
mkdir -p tmp
blood build nightwire.main -o tmp/nightwire
tmp/nightwire db prepare --database pg:tmp/pg-local.json
tmp/nightwire db status --database pg:tmp/pg-local.json
tmp/nightwire server --database pg:tmp/pg-local.json --port 3101 --workers 2
```

Create the database separately. Run a single migrator before starting workers. The app uses the Blood PostgreSQL driver and a bounded connection pool. Generated task runners and jobs still use SQLite.

## Exercise the provider

On a disposable loopback instance, create a role named `nightprobe`. Create seven fresh databases owned by it, using a common prefix followed by `playground`, `front`, `publish`, `thread`, `shared`, `expiry` and `race`. Supply the prefix, port and test role password via `NIGHTWIRE_PG_PREFIX`, `NIGHTWIRE_PG_PORT` and `NIGHTWIRE_PG_PASSWORD` outside the checkout.

```sh
NIGHTWIRE_TEST_PG=1 BLOOD_NO_VERDICT_CACHE=1 blood test --engine native test/postgres_tests.blood
```

The [provider test](test/postgres_tests.blood) exercises request journeys, expiration, two simultaneous votes, rollback and reopen. The test writes data and requires fresh databases on each run. The default offline suite skips this external service test.
