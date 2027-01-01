# Nightwire

A tiny newspaper for the night shift. Run this [Vampiric Web](https://github.com/VampiricHQ/web) app on your own machine, submit a link, vote it onto the front page and follow a conversation through nested replies.

## Run locally

Install Git and Blood 0.0.24 with its native compiler. These commands run [Hemocortex](https://github.com/VampiricHQ/hemocortex) embedded in Nightwire. Both web workers share one journal. You can run the demo without the Vamp CLI or a separate database server.

```sh
git clone https://github.com/VampiricHQ/nightwire.git
cd nightwire
blood pkg fetch
mkdir -p tmp
blood build nightwire.main --frozen --release -o tmp/nightwire
tmp/nightwire db prepare --database tmp/demo.hcx
tmp/nightwire server --database tmp/demo.hcx --port 13101 --workers 2
```

1. Open [http://127.0.0.1:13101/](http://127.0.0.1:13101/). Your private board starts with two stories. You’re reading as Mira.
2. Choose **Sol**, then open **Next story** in two tabs. Click **Upvote** on *The Moon, mapped in a year of changing light* in both tabs.
3. Follow **Top stories**. The Moon story should rank first with one vote. Sol gets only one vote per story, even when two tabs submit it.

Press **Ctrl+C** to stop Nightwire. Keep `tmp/demo.hcx` and the `tmp/demo.hcx.head/` directory together. To restart, run only the server command from the same checkout.

```sh
tmp/nightwire server --database tmp/demo.hcx --port 13101 --workers 2
```

Reload the front page in the same browser profile to see Sol’s vote again. A [private board resets](PLAYGROUND.md#reset-schedule) after 12 hours and its session expires after 24 hours. For an optional local-only Linux service, see [Run Nightwire with systemd](ops/systemd/README.md).

## Database choices

The [Hemocortex 0.0.1 tutorial](docs/hemocortex-0.0.1.md) records the pinned revisions and restart checks. SQLite remains Nightwire’s default. The `.hcx` filename above selects embedded Hemocortex.

### Hemocortex server

Stop the app before switching modes. For standalone mode, run the pinned server in a separate terminal. Use a trusted machine. The database listens on loopback without authentication.

```sh
mkdir -p tmp
blood build demo_db.main --frozen --release -o tmp/demo_db
tmp/demo_db tmp/remote.hcx 4949
```

After the server prints `READY`, point the app at its port.

```sh
tmp/nightwire db prepare --database hc://127.0.0.1:4949
tmp/nightwire server --database hc://127.0.0.1:4949 --port 13101 --workers 2
```

Repeat the vote in a fresh browser profile. Stop the app, then the database. Start them again in reverse order on the same ports and files. Reload in that second profile. The [tutorial tests](test/tutorial_tests.blood) replay both restarts with rendered forms and check the vote rows. Run `blood test --frozen --engine native test/tutorial_tests.blood`. Follow the request through the [controller](app/actions/stories.blood), [vote model](app/data/vote.blood) and [forum migration](database/changes/002_forum.blood).

Stop the current owner before switching an existing Hemocortex journal between modes. Keep its entire `.head` directory with it. Legacy journals keep their `.head` file. The [standalone test](test/standalone_tests.blood) checks the ranking after a server restart. Jobs and task runners still use SQLite.

### SQLite

Stop Nightwire and reuse the executable from [Run locally](#run-locally) with a separate SQLite file.

```sh
mkdir -p storage/databases
tmp/nightwire db prepare --database storage/databases/development.sqlite3
tmp/nightwire server --database storage/databases/development.sqlite3 --port 3000 --workers 2
```

If you have the Vamp CLI, you can also start the default SQLite app from the repository root.

```sh
vamp db prepare
vamp server --port 3000 --workers 2
```

Open [http://127.0.0.1:3000/](http://127.0.0.1:3000/) in a fresh browser profile.

### Other providers

The standard app also supports [PostgreSQL 18](POSTGRES.md). Optional comparison builds serve the same private boards on [MySQL 8.4](MYSQL.md) or [MongoDB 8.0](mongodb/README.md#run-the-private-http-app). See [provider compatibility and test limits](docs/compatibility.md) and the [shared playground guide](PLAYGROUND.md) for moderation and limits on the SQL app.

## Take a tour

If you already tried the vote above, choose **Reset private board** or open Nightwire in a fresh browser profile to start with the original ranking.

1. Start as Mira. Follow **Next story**. Story 7 precedes story 42 because their scores are tied and the smaller ID wins.
2. Switch to Sol, return to the second story and vote. Follow **Top stories**. Story 42 now ranks first, with one point.
3. Write a comment. Switch to Ren, visit the story and reply. Entering a second browser profile starts a separate board.
4. Switch back to Mira. Choose **Post a link** and submit *Midnight edition* with `https://example.org/news`. The story page names the author. Use **Reset private board** to restore the original stories.

### Check private boards

Open two browser profiles without enabling sharing. Switch to Sol in each,
vote on story 7 and write different comments. Reload the same link in each
profile. Each should have one vote and its own comment. The [sandbox test](test/sandbox_tests.blood)
also publishes a different story 43 in each board, tries a form from the other
visitor and checks the rows after reopening SQLite and embedded Hemocortex twice.

### Watch a rank or a discussion

On the SQL app, choose **Watch live** on the front page, a numbered page or a story. The board follows a rank. A story follows its own score and thread. Keep the live page open and vote on story 42 in a second tab. When the vote commits, the first rank changes. A second private browser profile keeps its own scores. Join the shared board in both profiles to watch each other’s votes and replies.

The read-only page checks every two seconds using the browser’s HTTP Refresh support. Choose **Refresh** to check manually or **Back to normal** to vote or comment. Each check runs the usual visibility queries in a read transaction. Changing characters, leaving a board, blocking a reader, resetting or reaching the deadline ends the old watch. Open the ordinary page again to start a new one. A live request alone cannot register a visitor or renew a board.

Run `vamp test test/live_demo_tests.blood` for the [two-reader tests](test/live_demo_tests.blood) on SQLite and embedded Hemocortex.

### Try a shared board on loopback

Prepare the database and follow the [operator guide](PLAYGROUND.md) to set `NIGHTWIRE_MODERATOR` privately. Start the native executable directly. The Vampiric CLI filters environment variables when starting the server.

```sh
blood build nightwire.main -o tmp/nightwire
NIGHTWIRE_SHARED=1 tmp/nightwire server --database storage/databases/development.sqlite3 --port 3000 --workers 2
```

Join the shared board explicitly from two different browser profiles. Each receives a separate fictional identity. Cast a vote in one profile and reload the other. The shared edition changes at midnight UTC. Leaving it restores the private board. The first application request after a deadline collects expired records.

Shared mode is a local experiment. Use fictional content only. The app limits a board to 200 stories and a story to 100 comments with four reply levels. Use **Report** or **Block reader** on another guest’s contribution. The local operator can pause sharing and review reports. Keep the app on loopback.

## Implementation

The checkout includes the Vampiric 0.0.19 Web and Server packages, a package lock, four migrations, fictional readers and a hand-drawn CSS nightscape. No browser scripts, external fonts or sibling repositories are needed.

- [Story routes](config/story_routes.blood), [form parsing](app/actions/forms.blood) and [pages](app/pages/stories.blood) are shared by the [SQL controller](app/actions/stories.blood) and the [MongoDB controller](mongodb/http/stories.blood). A random HttpOnly cookie identifies the visitor. POST requests require a form proof bound to the current board.
- [Migrations](database/changes/) define composite keys that keep stories, votes and parent comments on the same board. [Fixture v1](database/starting_data.blood) gives every new board the same starting order.
- [Data functions](app/data/) resolve the active identity on the server. A vote uses a unique database key. Changing character, switching mode or resetting invalidates earlier forms.
- [Pages](app/pages/stories.blood) use typed HTML. The [stylesheet](public/assets/vamp.css) is plain CSS served through the framework’s built-in stylesheet route. Run `vamp assets build` after changes if using a fingerprint manifest.
- [Vampiric sources](framework/) were generated with `vamp new nightwire --full-stack --no-wasm`. See the [framework license](framework/LICENSE).

## Package the stylesheet

With Vamp CLI and Web 0.0.19, run `vamp build --release` from this
checkout. The [encoding settings](app/assets/encodings.json) request a
gzip copy of the [stylesheet](public/assets/vamp.css) when it saves space.
Serve the binary from its release directory so it finds the manifest.
Normal and live pages share one fingerprinted CSS URL. The server picks
the representation from `Accept-Encoding`. Personal pages keep their
existing cache policy. A direct Blood build without an asset manifest
still uses `/assets/vamp.css`.

In a local release with two server workers, the stylesheet body was
6,992 bytes with identity encoding and 2,570 bytes with gzip. Both
decoded to the checked-in CSS. These sizes exclude HTTP headers.

Run `vamp test test/asset_encoding_tests.blood` to check both representations,
cache validation and stylesheet links.

## Reproduce fixture 1

The [A01 test](test/a01_tests.blood) runs seed 1 twice with a UTC clock starting
at Unix second `1735689600`. The fictional adults have stable public IDs.
Mira is 31 (ID 11), Sol is 29 (ID 22) and Ren is 34 (ID 33).

Each board starts with Ren’s story 7 and Mira’s story 42, ranked in that order
with no votes or comments. At +1 second Sol submits `Vote` for 42 and retries the
same form. At +2 seconds `SecondVote` repeats the choice from another open tab.
The unique vote belongs to Sol. The new order is 42 then 7, while the other
visitor still sees 7 then 42.

```sh
blood test --engine native --slot hc-a01 test/a01_tests.blood
```

Each run prepares a new temporary SQLite file twice. The [Blood client](test/sample_data/requests_tests.blood)
uses the in-process HTTP handler, reads the rendered forms, follows redirects
and keeps two independent cookies. It reopens the file, compares the pages
with SQL reads and submits reset only in that temporary database. The test
compares the ordered results across runs and checks that replacing Ren’s ID
with 34 fails the cast comparison.

## Verify ranking under concurrent writes

Run `blood test --engine native --slot hc-a02 -k A02`. The [link test](test/stories_tests.blood)
submits *Midnight edition* as Mira, reopens the file and verifies the title,
author and URL. A [separate race](test/worker_tests.blood) starts on an untouched
board. Two SQLite connections both see zero votes before a barrier releases
Sol’s two copies of the same rendered form. Both requests redirect to story 42.
The reopened board has one vote and ranks 42 above 7.

The same test submits a comment and a nested reply on story 42. A request to
attach that reply to story 7 returns 422. Both discussion pages must still
match their original HTML, and the two stored rows must retain the parent link.

## Verification

```sh
blood check --frozen
blood lint
blood test --engine native
```

[Request tests](test/stories_tests.blood) submit forms, follow redirects and inspect stored rows. [Worker tests](test/worker_tests.blood) race two connections against a temporary file, reopen it, and simulate expiration using a controlled clock. No test uses the development database.
