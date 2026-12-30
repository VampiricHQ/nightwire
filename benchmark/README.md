# Nightwire benchmark fixture

This opt-in build is for disposable local trials of [Vampiric database protocol v3](https://github.com/VampiricHQ/vampiric.dev/blob/main/benchmarks/database/protocol.json). It puts every actor on **one board**. Keep the database and roster private. Never run it as a public demo or use existing app data.

The [builder](build/main.blood) stages the normal application, locked workspace dependencies and benchmark-only sources in a fresh private directory. Only the resulting `tmp/bench_app` understands `bench-import`. The ordinary Nightwire executable has no benchmark switch, alternate cookie or bypass header.

## Start a quick trial

Use Blood 0.0.24 with its native compiler and a sibling `../vampiric.dev` checkout containing the [fixture and trace generator](https://github.com/VampiricHQ/vampiric.dev/tree/main/benchmarks/database/harness). Run from the Nightwire root on a trusted host.

```sh
set -eu
umask 077
mkdir -p tmp
trial=$(mktemp -d "$PWD/tmp/bench-trial-XXXXXXXX")
(cd ../vampiric.dev/benchmarks/database/harness && blood build database_benchmark.main --release --frozen -o "$trial/inputs")
"$trial/inputs" --fixture nightwire quick > "$trial/nightwire-quick.csv"
"$trial/inputs" --trace nightwire quick 1 1729 > "$trial/nightwire-quick.jsonl"
blood run benchmark/build/main.blood -- --release
target="$trial/nightwire.hcx"
tmp/bench_app db prepare --database "$target"
tmp/bench_app bench-import --database "$target" --fixture "$trial/nightwire-quick.csv" --roster "$trial/roster.jsonl"
tmp/bench_app server --database "$target" --port 0 --workers 2
```

The app announces its IPv4 loopback port in the normal readiness JSON. Stop with Ctrl+C. Use a fresh trial directory and database for each run. Alternatives for `target` include a new SQLite path ending in `.sqlite3`, a [standalone Hemocortex endpoint](../docs/hemocortex-0.0.1.md#standalone) backed by a new journal, or [PostgreSQL](../POSTGRES.md) with a disposable database and a private `pg:PATH` configuration. Keep the database process running through preparation, import and service. The command does not provision external engines.

## Fixture and sessions

- [Import](app/import.blood) accepts only the two exact v3 CSV digests. Quick has 100 members, 200 stories and 800 root comments. Scored has 10,000 members, 50,000 stories and 200,000 roots. Select `--fixture nightwire scored` on the generator to produce the larger input. The importer preserves explicit IDs, ages and timestamps. It binds values, checks the three seed members and maps parent zero to SQL null.
- Import expects a newly prepared target. It commits bounded batches during setup. A final cycle marker permits the server to start. On a failure, discard the entire trial directory and database. A partial import cannot be resumed.
- The roster must be a new absolute path. It contains one JSON object per line with integer `actor`, integer `lane` and the raw cookie value `cookie`. Actors are ascending and each has two independent sessions in order 0 then 1. The file is created with mode 0600 and contains no form proofs. Never save it as evidence.
- Use `Cookie: nw=VALUE` with the assigned lane. Obtain the live hidden `proof` from a GET of `/submit` in that session. The trial disables automatic demo resets, unregistered visitors, character switching, shared-playground controls and other writes. Sessions expire after 24 hours. Public liveness and readiness checks need no cookie.
- POST to the trace path with `application/x-www-form-urlencoded`. Send `proof=VALUE` for a vote. Append `&parent=ID&body=Reply+N` for a reply. Expect a 303 and fetch the same story. Validate and strip the reply's `#comment-ID` fragment before following. Use separate sessions and connections for the paired vote.

## Workload and checks

The standard worker, forms, permission checks, vote uniqueness, comment validation, redirect and HTML renderers handle the workload. The [benchmark queries](app/projections.blood) are the same on each SQL provider. A score increments in the transaction that inserts a new unique vote. A duplicate increments nothing. Each reply reserves its ID inside the existing writer transaction. Ranked reads order by score descending then ID ascending. A single read snapshot covers each card or thread. Resolving authors by key avoids multiplying every story by every comment and member. These changes and the extra index apply to benchmark builds only.

[Worker instrumentation](app/db_timing.blood) returns `X-Bench-Calls` and `X-Bench-Ns` for the outer database operations. The elapsed time includes database client work, transport and waits.

```sh
blood run benchmark/build/main.blood -- --check
blood run benchmark/build/main.blood -- --lint
NIGHTWIRE_BENCH_INPUTS="$trial" BLOOD_NO_VERDICT_CACHE=1 blood run benchmark/build/main.blood -- --test
```

The optional input directory enables a serial correctness replay of the first 100 quick actions through Vampiric's request interface on SQLite and embedded Hemocortex. It checks the reopened vote and reply records. A separate driver must schedule the simultaneous pair, warmups and measured arrivals. These tests do not establish a performance result.
