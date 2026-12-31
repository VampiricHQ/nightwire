# Supervised shared playground

Use fictional data. Keep this prototype on trusted loopback. Shared access
starts off. The person operating this local exercise reviews reports. This is
a manual operator workflow with a single credential. Public hosting, TLS,
individual staff accounts and an audit trail remain separate work.

## Prepare and enable

Stop the old server. Back up the database and run `db prepare` with the same
target as the server. [Migration 003](database/changes/003_playground.blood) adds
the moderation tables to SQLite, PostgreSQL and both Hemocortex modes.
[MySQL steps 7–10](database/mysql_migrations.blood) do the same through the
resumable table ledger. Previous schema checksums stay intact. Restart with
the current app. Earlier binaries expect an earlier migration ledger.

Use a different 32-byte random secret for each app. Supply its 64 lowercase
hex digits as `NIGHTWIRE_MODERATOR` through the operator's private environment.
Use a secret manager and keep the key out of shell history, URLs, logs,
screenshots and the checkout. The app keeps a digest in its configuration.
No review endpoint is available if the key is missing or malformed.

With that variable exported, run the compiled [server command](README.md)
with `NIGHTWIRE_SHARED=1`. Without both settings shared entry stays closed.
Only a deliberate join moves a visitor out of their private sandbox.
Guests receive distinct bat names. All readers on the same shared board
can see posts and replies. A block hides both readers’ contributions from
one another and prevents voting on or replying to the blocked material.
It does not hide either guest from third parties. Only guest stories and
comments can be reported.

## Operator workflow

The operator uses a separate HTTP client without browser cookies. Send
`POST /moderator` with a bearer token in the Authorization header, content
type `application/x-www-form-urlencoded` and one of the bodies below. Supply
the header privately from the secret manager. Never pass the value as a
command argument. Browser cookies, browser Origin headers and visitor role
claims cannot grant permission. The queue and all decisions use no-store
responses.

| Request body | Effect |
| --- | --- |
| `action=queue` | Returns pending reports as JSON. Read a sample as untrusted text. |
| `action=hide&ticket=ID` | Withdraw the reported item from participant views. |
| `action=dismiss&ticket=ID` | Close a report without hiding the item. |
| `action=pause` | Close shared entry, reads and writes. Existing guests can leave. Private work continues. |
| `action=resume` | Remove the pause. Server opt-in is still required. |

Use the exact random ticket returned by the queue. A decision succeeds once
with HTTP 204. Unknown and previously resolved tickets return 409. A pause
persists through restarts and invalidates existing shared forms and live
watches. Reload the normal page for a fresh leave button. A private board
keeps its current forms and watches. An operator can resume with shared entry
still disabled at startup. Previously loaded pages may display old content until
their next request. If a key is lost, restart without sharing and rotate it.

Participants can report visible content from another guest. The server
obtains the author, sample and room from its own records. The queue includes
the reporting character's ID. A report contains at most 1,400 bytes of text.
Each object has one case, including after dismissal. Each visitor may have
12 pending cases and each room can hold 256 total cases. Hidden objects
continue to count toward storage limits. Reports expire with demo data.
The daily board changes at midnight UTC. A new shared board clears the
previous board’s moderation state. A visible reply whose parent is hidden
appears as a top-level reply.

## Reset schedule

A private board resets after 12 hours. The two original stories return
with zero votes and comments. The session ends after 24 hours. The daily
shared board changes at midnight UTC. Active guests remain on the shared
board. Stories, votes, replies, reports and blocks expire together.

The [generation ledger](database/changes/004_cycles.blood) and MySQL step 11
store a separate deadline for each private session and the shared room.
On upgrade, the server starts the new private schedule within each existing
session's remaining lifetime. The interface shows the next reset in UTC.
A manual reset starts a fresh private generation without extending the
deadline. It cannot clear a shared room or another visitor's sandbox.

The [cleanup worker](app/jobs/expire_demos.blood) runs on demand before
application and operator requests. Deadlines come from the server clock.
An idle server does no background work. The next request handles due
changes under one database write lock before displaying data. A reset
rotates form proofs and assigns a new generation. Responses use no-store
and there is no page cache. Reload an old tab if a form is rejected.

The [lifecycle tests](test/demo_lifecycle_tests.blood) advance a test clock,
race two cleanup workers, reopen the database and verify that the other
generation survives each reset. The [standalone suite](test/standalone_tests.blood)
also kills its disposable database child with a reset transaction still open,
then restarts it using the same journal.

## Shared limits

- Six stories or replies combined per guest per window.
- Up to 160 bytes per title, 1,024 per HTTPS link and 1,200 per comment.
- 128 guest identities, 200 stories including the two fixtures, 100 replies
  per story with four levels and 2,000 total replies per board.
- One vote per reader per story. Anonymous aggregate vote totals can include
  votes from blocked readers.

The rate window lasts 60 seconds from its first counted write. Exhausting
the rate returns 429. Rejected writes do not consume an extra slot. Limits
bound the shared application records. They do not cap database file size,
journals or backups.

The [playground tests](test/playground_tests.blood) cover private isolation,
a shared interaction, authorization, hiding, pausing, blocking and a rejected
write with unchanged counts. Run `vamp test test/playground_tests.blood`
and the standalone suite. The [PostgreSQL](POSTGRES.md) and [MySQL](MYSQL.md)
checks require disposable fixtures.
