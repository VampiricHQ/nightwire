# Nightwire benchmark fixture

This opt-in build is for disposable local trials of [Vampiric database protocol v3](https://github.com/VampiricHQ/vampiric.dev/blob/main/benchmarks/database/protocol.json). It puts every actor on **one board**. Keep the database and roster private. Never run it as a public demo or use existing app data.

The [SQL builder](build/main.blood) and [MongoDB builder](../mongodb/http/build/main.blood) stage the application, locked dependencies and benchmark sources in a fresh private directory. Only trial builds understand `bench-import` and `bench-export`. The ordinary Nightwire executable has no benchmark switch, alternate cookie or bypass header.

## Start a quick trial

Use Blood 0.0.24 with its native compiler and a sibling `../vampiric.dev` checkout containing the [fixture and trace generator](https://github.com/VampiricHQ/vampiric.dev/tree/main/benchmarks/database/harness). Run from the Nightwire root on a trusted host.

```sh
set -eu
umask 077
mkdir -p tmp
trial=$(mktemp -d "$PWD/tmp/bench-trial-XXXXXXXX")
(
  cd ../vampiric.dev/benchmarks/database/harness
  blood build database_benchmark.main --release --frozen -o "$trial/inputs"
  "$trial/inputs" --fixture nightwire quick > "$trial/nightwire-quick.csv"
  "$trial/inputs" --trace nightwire quick 1 1729 > "$trial/nightwire-quick.jsonl"
)
blood run benchmark/build/main.blood -- --release
target="$trial/nightwire.hcx"
tmp/bench_app db prepare --database "$target"
tmp/bench_app bench-import --database "$target" --fixture "$trial/nightwire-quick.csv" --roster "$trial/roster.jsonl"
tmp/bench_app server --database "$target" --port 0 --workers 2
```

The app announces its IPv4 loopback port in the normal readiness JSON. Stop with Ctrl+C. Use a fresh trial directory and database for each run. Alternatives for `target` include a new SQLite path ending in `.sqlite3`, a [standalone Hemocortex endpoint](../docs/hemocortex-0.0.1.md#standalone) backed by a new journal, or [PostgreSQL](../POSTGRES.md) with a disposable database and a private `pg:PATH` configuration. Keep the database process running through preparation, import and service. The command does not provision external engines.

The file-backed `sql.sqlite.Open` in Blood 0.0.24 uses WAL with NORMAL synchronization. Its local smoke check cannot establish FULL durability. Use the [native SQLite comparison build](https://github.com/VampiricHQ/vampiric.dev/tree/main/benchmarks/database/sqlite) for the durable comparison.

## MySQL and MongoDB trials

The optional executables use the same quick CSV and HTTP trace as `bench_app`. Set up one fresh service at a time. Keep the service available through the final export.

For [MySQL 8.4](../MYSQL.md), install MariaDB Connector/C 3.x. Supply the absolute path to a private socket configuration for an empty database. Each process has one connection. For competing requests start a second server process against the same target and direct one lane to each listener.

```sh
blood run benchmark/build/main.blood -- --mysql --release
binary=tmp/bench_mysql
target="mysql:$PWD/tmp/mysql.json"
workers=1
```

For [MongoDB 8.0](../mongodb/README.md), install the MongoDB C Driver 2.x with `mongoc2` and `bson2`. Run `(cd mongodb/replica && blood run replica.main --frozen -- --demo)` in another terminal for a disposable local replica. Set `MONGO_PORT` to the printed port number. The launcher uses memory-backed storage for functional checks. A power-loss trial requires persistent storage.

```sh
blood run mongodb/http/build/main.blood -- --benchmark --check
blood run mongodb/http/build/main.blood -- --benchmark --lint
blood run mongodb/http/build/main.blood -- --benchmark --test
blood run mongodb/http/build/main.blood -- --benchmark --release
binary=tmp/bench_mongo
target="mongo:${MONGO_PORT:?set the disposable replica port}"
workers=2
```

After setting the three variables for one service, reuse the CSV from the quick trial.

```sh
run=$(mktemp -d "$trial/provider-XXXXXXXX")
"$binary" db prepare --database "$target"
"$binary" db prepare --database "$target"
"$binary" bench-import --database "$target" --fixture "$trial/nightwire-quick.csv" --roster "$run/roster.jsonl"
"$binary" server --database "$target" --port 0 --workers "$workers"
```

The second prepare should report zero migrations applied. Stop all app listeners after the workload. For a crash-recovery check restart the database service on its original storage before exporting.

## Verify reopened storage

Run the matching command in a fresh application process. An export fails on an incomplete import or data outside the trial board. Discard output on a nonzero exit. For the initial Hemocortex trial use its original target.

```sh
tmp/bench_app bench-export --database "$trial/nightwire.hcx" > "$trial/records.jsonl"
```

For a MySQL or MongoDB trial use the variables from the corresponding service setup.

```sh
"$binary" bench-export --database "$target" > "$run/records.jsonl"
```

The [SQL exporter](app/export.blood) and [MongoDB exporter](mongo/export.blood) read one snapshot. Each JSON line contains `entity`, `id`, `actor`, `target`, `value`, `detail`, `points` and `depth`. Members carry name and age. Stories retain the stored points, title and URL. Comments carry author, story, body, parent ID as text and depth. A root has parent `"0"`. Votes carry member, story and `"up"`. Unused numbers are zero and unused strings are empty. No session data, form proofs or internal counters are exported.

Expect 1,100 rows immediately after a quick import. In the first 100-action block with seed 1729, two simultaneous submissions share one vote key. Expect 19 votes on story 42, 10 new replies and 1,129 rows after reopening. Compare the complete records by logical identity, including each reply's parent and every score. Counts alone cannot show which member voted or whether a reply appeared on the right story.

### Check the large export

With 200,000 starting comments, sorting the whole table before applying `LIMIT` exceeds the Hemocortex intermediate row budget. The SQL exporter now bounds each comment query to a range of 4,096 IDs. It checks the stored counter, every ID in each range and any records outside those ranges. Votes are read in groups of 100 members. All queries still run in a single read transaction. The exporter never fills gaps from the fixture or changes the database limits.

To exercise a fresh embedded import and reopen using both fixture sizes, generate the quick inputs above, then run from the app root.

```sh
(cd ../vampiric.dev/benchmarks/database/harness && "$trial/inputs" --fixture nightwire scored > "$trial/nightwire-scored.csv")
NIGHTWIRE_BENCH_INPUTS="$trial" NIGHTWIRE_BENCH_SCORED="$trial/nightwire-scored.csv" \
  BLOOD_NO_VERDICT_CACHE=1 blood run benchmark/build/main.blood -- --test
```

The larger test expects 260,000 rows before the first timed request. It checks both sides of a page boundary and the last root. The quick test also moves the comment counter behind the saved rows and removes a reply to verify that both discrepancies stop the export.

The MongoDB exporter reads pages of up to 100 documents in one snapshot. Each story and comment page resumes after the previous ID in the trial space. Vote pages resume after the last `(story, member)` pair, even when one story spans pages. Before scanning each of these collections, the exporter checks for documents outside the trial space and missing or noninteger keys. Members retain offset paging because they lack an index on `value.id`.

The MongoDB `--benchmark --test` command above uses an offline session to check the page queries, ordering, wrong-space rejection and reply counts. To check the full snapshot on a replica, import the scored CSV and run `bench-export` before sending any requests. Expect 260,000 rows.

## Storage and transaction rules

- SQL stores stories and comments by `(space,id)`, votes by `(space,story,member)` and replies under a composite foreign key to the parent in the same story. The extra `trial_rank(space,points,id)` and existing `reply_order(space,story,parent,id)` indexes support the read paths. `trial_writer` reserves a comment ID in the transaction that inserts it. A replay leaves both the vote and score unchanged.
- Embedded Hemocortex shares one journal owner. Standalone workers open separate connections. Both use the same adapter and writer transaction. PostgreSQL uses the configured web pool, repeatable-read snapshots for page rendering and export, and a share-row-exclusive lock on `play_pause` before a write. Record the server's effective isolation and commit settings with each run.
- MySQL creates the benchmark columns and index during preparation because DDL commits implicitly. InnoDB writers lock the first migration row before reading application state. Use the default repeatable-read isolation. The [connection check](../config/databases.blood) requires foreign keys, binary logging, autocommit, `innodb_flush_log_at_trx_commit=1` and `sync_binlog=1`. A duplicate key updates the vote to its existing value. Import batches respect the driver's limit of 256 bound values.
- MongoDB uses the `nightwire_benchmark` database with [unique story, vote, comment and vote-event indexes](../mongodb/database/mongo_indexes.blood), a descending-score/ascending-ID ranking index and a story reply index. Visits have unique token keys and share a nonunique board index. Each worker can check out one pooled client. The driver uses snapshot transactions, majority reads and majority writes with journaling. A vote stores its receipt, event and score change together. Replies update the story's reply count, which the exporter cross-checks against stored comments. Failed writes can retry before commit. An uncertain commit returns HTTP 503 and requires reconciliation.

## Fixture and sessions

- The [fixture reader](app/fixture.blood) accepts only the two exact v3 CSV digests. Quick has 100 members, 200 stories and 800 root comments. Scored has 10,000 members, 50,000 stories and 200,000 roots. Select `--fixture nightwire scored` on the generator to produce the larger input. The [SQL importer](app/import.blood) and [document importer](mongo/storage.blood) preserve explicit IDs, ages and timestamps. They map parent zero to null.
- Import expects a newly prepared target. It commits bounded batches during setup. A final import marker permits the server to start. On a failure, discard the entire trial directory and database. A partial import cannot be resumed.
- The roster must be a new absolute path. It contains one JSON object per line with integer `actor`, integer `lane` and the raw cookie value `cookie`. Actors are ascending and each has two independent sessions in order 0 then 1. The file is created with mode 0600 and contains no form proofs. Never save it as evidence.
- Use `Cookie: nw=VALUE` with the assigned lane. Obtain the live hidden `proof` from a GET of `/submit` in that session. The trial disables automatic demo resets, unregistered visitors, character switching, shared-playground controls and other writes. Sessions expire after 24 hours. Public liveness and readiness checks need no cookie.
- POST to the trace path with `application/x-www-form-urlencoded`. Send `proof=VALUE` for a vote. Append `&parent=ID&body=Reply+N` for a reply. Expect a 303 and fetch the same story. Validate and strip the reply's `#comment-ID` fragment before following. Use separate sessions and connections for the paired vote.

## Workload and checks

The standard worker, forms, permission checks, vote uniqueness, comment validation, redirect and HTML renderers handle the workload. The [benchmark queries](app/projections.blood) are the same on each SQL provider. A score increments in the transaction that inserts a new unique vote. A duplicate increments nothing. Each reply reserves its ID inside the existing writer transaction. Ranked reads order by score descending then ID ascending. A single read snapshot covers each card or thread. Resolving authors by key avoids multiplying every story by every comment and member. These changes and the extra index apply to benchmark builds only.

[SQL worker instrumentation](app/db_timing.blood) returns `X-Bench-Calls` and `X-Bench-Ns` for the outer database operations. The elapsed time includes database client work, transport and waits. [MongoDB instrumentation](mongo/requests.blood) times session reads, writes and commits across retries. Pool checkout, transaction setup and rendering are outside those counters. Use end-to-end HTTP latency for comparisons.

```sh
blood run benchmark/build/main.blood -- --check
blood run benchmark/build/main.blood -- --lint
NIGHTWIRE_BENCH_INPUTS="$trial" BLOOD_NO_VERDICT_CACHE=1 blood run benchmark/build/main.blood -- --test
```

The optional input directory enables a serial correctness replay of the first 100 quick actions through Vampiric's request interface on SQLite and embedded Hemocortex. It checks the reopened vote and reply records. A separate driver must schedule the simultaneous pair, warmups and measured arrivals. These tests do not establish a performance result.
