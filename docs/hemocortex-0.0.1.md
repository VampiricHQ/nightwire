# Nightwire with Hemocortex 0.0.1

Hemocortex is experimental. SQLite remains the default. The [application checks](https://github.com/VampiricHQ/hemocortex/tree/387212a8cbf6cbb9de03fe8e026c143fd2f4fe69/bench/journeys) used [Nightwire `089b56a`](https://github.com/VampiricHQ/nightwire/tree/089b56ab8c0f8ffd3c5682e686ff9efc2459da26). This guide is a later documentation-only change. To reproduce the checks in a fresh clone, run `git checkout --detach 089b56ab8c0f8ffd3c5682e686ff9efc2459da26`.

That release checkout uses [adapter `80f44d0`](https://github.com/VampiricHQ/vamp_hemocortex/tree/80f44d0c6e953e8eaf6f032cc5328f6141d9adb7) and [engine `860d7cd`](https://github.com/VampiricHQ/hemocortex/tree/860d7cdb43cec4db24e9a4a384fb1182da647bab).

The current [development lockfile](../package.lock) pins [adapter `ada3499`](https://github.com/VampiricHQ/vamp_hemocortex/tree/ada3499db74c8b028ca622f4bca032dea3ce245b) and [engine `c6ab36f`](https://github.com/VampiricHQ/hemocortex/tree/c6ab36f80318025cb6f96d6e38ef6435d017fa5d). Both modes can use an index on the first table of a two-table inner join when the engine proves the full join fits its limits. In embedded mode and on the [bundled server](../lib/standalone/main.blood), readers of the same committed version share a snapshot within the database process. The engine releases it when the last reader finishes. If another writer holds the lock, the server immediately returns `Busy` so it can keep serving the active writer. The app’s adapter can request up to 120 ms of delay in total before retrying an immediate transaction’s start. It never replays an application write or commit.

## Embedded

From the app root with Blood 0.0.24 and its native compiler, use a fresh journal.

```sh
mkdir -p tmp
blood build nightwire.main --release --frozen -o tmp/nightwire
tmp/nightwire db prepare --database tmp/private.hcx
tmp/nightwire server --database tmp/private.hcx --port 3101 --workers 2
```

## Standalone

Stop the embedded app. In one terminal, start the bundled server on trusted loopback only. It has no authentication.

```sh
blood build demo_db.main --release --frozen -o tmp/demo_db
tmp/demo_db tmp/remote.hcx 4949
```

To try the compatible [release server `387212a`](https://github.com/VampiricHQ/hemocortex/tree/387212a8cbf6cbb9de03fe8e026c143fd2f4fe69), run `hc_server tmp/release.hcx 4949` instead with that binary on your PATH. This uses a separate journal and the same protocol v1 client.

After `READY`, run in another terminal at the app root.

```sh
tmp/nightwire db prepare --database hc://127.0.0.1:4949
tmp/nightwire server --database hc://127.0.0.1:4949 --port 3101 --workers 2
```

## Verify a restart

To rehearse recovery into a fresh directory, follow the [offline backup and restore guide](restore.md).

Open [Nightwire](http://127.0.0.1:3101/) in a fresh browser profile for each mode. Switch to Sol, open the second story and vote for story 42. It should move above story 7 with one point. Add a comment and a nested reply. After restarting, check the order, score and reply in the same browser.

For a restart, stop the app first, then its database server if present. Relaunch in reverse order with the same paths and browser cookie. Keep the closed journal with its entire `.head` directory. If a write loses its reply, check the saved state before retrying. These [recovery checks](https://github.com/VampiricHQ/hemocortex/blob/387212a8cbf6cbb9de03fe8e026c143fd2f4fe69/spec/crash-evidence.md) do not establish hardware power-loss safety.

Run the focused tests against the pinned builds with disposable data.

```sh
BLOOD_NO_VERDICT_CACHE=1 blood test --engine native --frozen test/stories_tests.blood test/standalone_tests.blood
```
