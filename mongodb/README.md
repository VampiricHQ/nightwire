# Nightwire on MongoDB 8.0

The optional Blood 0.0.24 workspaces implement the [A06 and A07](https://github.com/maplepreneur/hemocortex/blob/main/roadmap/05-applications.md) model and HTTP journeys using the [F03 fixtures](https://github.com/maplepreneur/hemocortex/blob/main/spec/workloads.md). They have separate lockfiles. The standard app continues to use its SQL configuration and rejects MongoDB targets.

The [story and vote model](app/models/mongo_store.blood) uses the same members, links, space IDs, vote identity and comment nesting limits as the SQL example. A vote, score increment, receipt and logical event commit together. Replaying the original request returns its saved result. A new key for the same member and story adds a no-op receipt. A transaction reads the ranked story, author and per-viewer vote together.

The [model fixture](test/mongo_store_tests.blood) pages tied scores, stages and aborts a vote, replays the successful request, checks a second key and reopens the pool. Replies increment a separate count. The test rejects a reply under a parent in another story or space.

## Requirements

The root build works without MongoDB. For this separate package, install the 64-bit MongoDB C Driver 2.x development and runtime libraries for `mongoc2` and `bson2`. Local validation used 2.5.5 on Linux. If installed in a private directory, expose the library directory through `LIBRARY_PATH`, `LD_LIBRARY_PATH` and `LD_RUN_PATH` before building.

For the live examples, make the `mongo:8.0` image available to Docker. The launcher uses a fresh single-member replica named `vamp_preflight`, private tmpfs volumes, no host mounts and an ephemeral IPv4 loopback port. It does not pull images. Use only on an isolated development machine. The database has no authentication.

## Run the private HTTP app

Run both commands from the Nightwire root. Keep this terminal open. The launcher prints a target such as `mongo:32855`.

```sh
blood run mongodb/http/build/main.blood -- --release
(cd mongodb/replica && blood run replica.main --frozen -- --demo)
```

In a second terminal at the same root, replace the example port with the printed port.

```sh
target=mongo:32855
tmp/mongo_demo db prepare --database "$target"
tmp/mongo_demo db prepare --database "$target"
tmp/mongo_demo server --database "$target" --port 3101 --workers 2
```

The first prepare reports the actual MongoDB version and one applied schema. The second reports zero. Open [Nightwire](http://127.0.0.1:3101/) and follow the [private board tour](../README.md#check-private-boards). The server also accepts `--port 0` and reports its bound port in the ready line. Stop the app with Ctrl+C, then press Enter in the launcher's terminal to remove the entire replica and its data. To check restart behavior, restart the app against the same target before ending the launcher.

The [builder](http/build/main.blood) stages Blood sources from the existing app, framework, model and driver under a temporary private directory. The HTTP build reuses the routes, typed views, form parser, asset handling and fixture parser. Its shared records use the Blood SQL package for row annotations and validation errors. The [controller](http/stories.blood) reads and writes native MongoDB documents in `nightwire_http`. It does not open a SQL connection.

A request checks the browser's form proof, resolves the actor and writes the [private board](app/models/private_boards.blood) in one snapshot transaction. Mutations also update the visit so stale forms cannot commit across an actor change or reset. Failed writes can be retried before commit. An unknown commit returns HTTP 503 and requires reloading the board to reconcile the outcome.

This local comparison build supports private boards only. It excludes the shared playground, moderation, jobs and editor. A visit expires after 24 hours and its 12-hour board reset runs on the next read. Expired documents can remain until the disposable replica is destroyed. A single-node replica on tmpfs cannot establish power-loss durability or failover behavior. These are functional checks with no performance result.

## Verification

From the root, with `VAMP_TEST_MONGO_PORT` unset, run the offline checks.

```sh
(
  cd mongodb
  blood check --frozen
  blood lint --frozen
  blood test --frozen
  blood test --frozen --engine native
  cd replica
  blood check --frozen
  blood lint --frozen
  blood test --frozen
  blood test --frozen --engine native
)
blood run mongodb/http/build/main.blood -- --check
blood run mongodb/http/build/main.blood -- --lint
blood run mongodb/http/build/main.blood -- --test
```

Offline runs skip one live case per suite. For both live suites use the launcher. Omit `-- --http` to run only the model tests.

```sh
(cd mongodb/replica && blood run replica.main --frozen -- --http)
```

The [Blood launcher](replica/main.blood) passes the port to the native tests and stops its container after the tests return. Never set the test port to an existing database. Expect three model tests and two HTTP tests to pass without skips. The [HTTP fixture](http/provider_tests.blood) submits rendered forms, races two votes, rejects a reply to the wrong story, reopens the database and checks link escaping, session isolation and reset.

The [test setup](test/support_tests.blood) validates the primary’s replica identity and wire version, majority reads, journaled majority writes and disabled retryable writes before installing [indexes](db/mongo_indexes.blood). A two-client pool runs the fixture, then a new one-client pool checks the saved state.

The cross-app runner uses `tmp/mongo_demo db verify --database "$target"` only after its [exact smoke journey](https://github.com/maplepreneur/vampiric.dev/blob/main/benchmarks/database/smoke/journeys.blood) on a fresh replica, before any further browser visits. This [database assertion](app/models/verify.blood) requires one Sol session, story 42 above 7, one vote, one receipt and one stored event, plus the Moonrise comment and its Midnight reply. It exits nonzero for missing or different state. Use `GET /ready` for ordinary readiness.

The [local connector](vendor/vamp_mongodb/) is an MIT-licensed development snapshot based on [vamp_mongodb c801b33](https://github.com/maplepreneur/vamp_mongodb/tree/c801b33f83976750aae8f481f3aa3d0230aac064). It includes pooled clients, structured queries, indexes, guarded updates and multi-document transactions. The [license](vendor/vamp_mongodb/LICENSE) accompanies the source. The launcher and connector use explicit native symbol allowlists. Keep query expressions in application code and never accept raw queries or updates from requests.
