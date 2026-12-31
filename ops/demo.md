# Rehearse a Nightwire release locally

To try Nightwire yourself, follow [Run locally](../README.md#run-locally). The demo runs on your machine at [http://127.0.0.1:13101/](http://127.0.0.1:13101/). Linux users can also set up a [local-only systemd service](systemd/README.md). Stop any existing instance before reusing its port.

This Linux x64 rehearsal covers a pinned release bundle, health checks and rollback. Use two isolated browser profiles and fictional data. Keep both listeners on loopback. The standalone database accepts unauthenticated connections, so use a trusted host and never forward its port. Keep operator requests, cookies, form values and watch URLs out of logs.

## Tested inputs

| Component | Pin |
| --- | --- |
| [Nightwire candidate](https://github.com/VampiricHQ/nightwire/tree/5a010e5fbb7238973e2158aba21d5bcda0fff040) | `5a010e5fbb7238973e2158aba21d5bcda0fff040` |
| [Previous compatible build](https://github.com/VampiricHQ/nightwire/tree/fc1da3033227d080605d4b6a3fe0ad3181ced513) | `fc1da3033227d080605d4b6a3fe0ad3181ced513` |
| Build tools | Blood 0.0.24 and Vamp CLI 0.0.1 |
| Vendored Vampiric Web and Server | 0.0.1 in the candidate tree |
| [Live reader](https://github.com/VampiricHQ/web/tree/025a6d850575a88abae239790e97b05513556815/framework/live) | `025a6d850575a88abae239790e97b05513556815` |
| [Adapter](https://github.com/VampiricHQ/vamp_hemocortex/tree/140121bbd1ef667fa0e21f6da6fe627b0b3d103d) | `140121bbd1ef667fa0e21f6da6fe627b0b3d103d` |
| [Engine, client and server](https://github.com/VampiricHQ/hemocortex/tree/e68344cb275d5faeff741c2b19ef74a5cbe32e75) | `e68344cb275d5faeff741c2b19ef74a5cbe32e75` |
| [Schema](../database/changes/) | 1 members, 2 forum, 3 playground, 4 cycles |
| [Lock](../package.lock) SHA-256 | `f62814aa1a02df184a3b851eedd2066544f3cff85bad042026048ac98b5ec5d8` |
| `release.json` SHA-256 | `db6d1282a0240d0b5c6215674f283b51b0f0035cbbd2607bfae5b9773ba0b79a` |
| `bin/nightwire` SHA-256 | `2586a3d47caa9c5b0d09d29a7146adfd770d19002d4664770171f353e8ee834b` |
| `demo_db` SHA-256 | `5cd345077cecf9011129e6774ec23d945bf4ed951c333cc793189230e95e3fb2` |

The two release builds produced byte-identical app executables and manifests on this host. The digests identify these artifacts. Capture new evidence for a different build or platform.

## Build and isolate storage

Use a clean checkout at the candidate commit. Fetch the locked dependencies once. Run the release builder from that checkout. The resulting bundle fixes the release profile, rejects the development editor and includes the fingerprinted assets. A direct `blood build --release` optimizes the code and leaves the profile selectable.

```sh
export BLOOD_JOBS=2
mkdir -p tmp
blood pkg fetch
blood check --frozen
blood lint --frozen
vamp build --release --json > tmp/release-build.json
blood build demo_db.main --release --frozen -o tmp/demo_db
```

Read `data.binary` from the build result and keep the whole containing release directory, including `bin/`, `public/` and `release.json`. Record the release manifest and database executable digests alongside the source pin. Retain the previous release separately. Run the commands below from the moved release directory. Set `STATE` to a private absolute directory on persistent storage outside both releases. Set `DB_BIN` to the absolute path to the matching `demo_db`. Use a filesystem with working file and directory synchronization. Reserve space for journal growth, the complete sibling `.head` directory, a backup and a second restore.

Use one storage owner. For the standalone exercise, start the following in a separate terminal and wait for its loopback `READY` line.

```sh
"$DB_BIN" "$STATE/board.hcx" 4949
```

In the release terminal use `DATABASE=hc://127.0.0.1:4949`. For an embedded rehearsal use `DATABASE="$STATE/embedded.hcx"` with no database server. Never open the same file from both modes. Stop the app and take an offline backup before applying changes to an existing database.

```sh
bin/nightwire db prepare --database "$DATABASE"
bin/nightwire db status --database "$DATABASE"
bin/nightwire server --database "$DATABASE" --port 13101 --workers 2
```

Run only one migrator. Expect four applied steps on a fresh database, then all four listed as applied in status. Restart with the server command alone. The app binds loopback and announces two workers, four in-flight actions and a 5,000 ms drain. The release profile defaults to 6,000 requests per minute per process. Each active watch checks about every two seconds and also refetches after changes. Measure capacity separately under the expected mix of requests.

## Check the local release

1. Probe [`/up`](http://127.0.0.1:13101/up) and [`/ready`](http://127.0.0.1:13101/ready) with ordinary GETs. Both must return 200. The first checks the process. The second checks the migration ledger and tables on live storage. If either returns 503, times out or refuses the connection, resolve the failure before continuing.
2. Verify `/editor/stories/new` returns 404. Never set `VAMP_EDITOR` or pass `--editor`. Start with sharing disabled and confirm there is no join control. As Sol submit the story 42 vote twice. The score must remain one. Another private visitor must see no vote. Reopen the same session after restart and check the rank and score.
3. To rehearse [moderation](../PLAYGROUND.md#operator-workflow), inject a fresh per-app `NIGHTWIRE_MODERATOR` via the operator’s private environment and set `NIGHTWIRE_SHARED=1` before starting the web process. The key must be 64 lowercase hexadecimal digits. Keep it out of commands, images and logs. Join from both profiles. Test a shared vote, a comment, a dropped connection, a report, hiding, blocking, leaving and a pause. Use a separate cookie-free operator client. After a pause, old shared watches must stay closed even if the operator resumes sharing.
4. Verify [reset behavior](../PLAYGROUND.md#reset-schedule). A manual private reset restores both original stories, revokes old forms and watches, and leaves the other profile alone. Automatic private resets run after 12 hours and sessions expire after 24 hours. Shared data resets at midnight UTC. An ordinary application or operator request performs due cleanup. Live reads cannot renew or reset the room.
5. For standalone mode with disposable data only, stop the database while the app stays up. Check `/up` still returns 200 and `/ready` returns 503. Drain the app, restart the database and then restart the app. Repeat both probes. The [release test](../test/release_demo_tests.blood) exercises the profile, unavailable storage and graceful shutdown through real loopback requests. Run `vamp test test/release_demo_tests.blood` from the working checkout containing that test.

## Drain and roll back

Close browser tabs with active watches. Signal the web process with SIGTERM. Allow at least the announced drain interval and confirm it exited. Stop the database with SIGTERM after its last client disconnects. If a child cannot stop, investigate ownership before restarting.

The two pins above differ only in the tutorial and its test. Their application code, lock and schema are identical. To reverse this release, keep the same storage owner and schema. Start the matching database server if needed, run the previous bundle’s `db status` against the same target and confirm every step is applied. Start the previous app from its own release directory. Recheck health, the original visitor’s committed vote, the other visitor’s isolation and watch permissions before resuming the demo. Do not apply a reverse migration.

If schema, file format or checksums differ, stop. Follow the [pinned offline recovery procedure](https://github.com/VampiricHQ/hemocortex/blob/e68344cb275d5faeff741c2b19ef74a5cbe32e75/docs/operations.md) with all writers stopped. Preserve the original. Verify the backup and restore into a fresh location. Compare the capture, verification and restore receipts, inspect the recovered sequence and reconcile every acknowledged write since capture before switching storage. Stop the rehearsal if isolation, recovery or readiness checks fail.

## Local rehearsal results

The candidate prepared four migrations in each of two new databases. Both the embedded file and the standalone URL accepted two workers. On loopback the stylesheet, home page and health probes returned 200. The packaged app rejected `--editor` with exit code 2 and the editor URL returned 404. The shared join button appeared with both operator settings supplied.

After SIGTERM stopped the standalone database, two successive readiness probes returned 503 while liveness stayed at 200. After draining the web processes and starting the previous package against each existing database, status showed all four migrations applied. Both modes recovered Sol’s single vote on story 42 at rank one and its live score. A new visitor still saw Mira’s original board with zero votes. This exercise covered local process failure and a compatible rollback. It did not test cross-format recovery.
