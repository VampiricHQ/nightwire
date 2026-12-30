# Restore a private Nightwire discussion

Use [the tested Nightwire fixture](hemocortex-0.0.1.md) with Blood 0.0.24 on a trusted local machine. Run these commands from the app root in one shell. This assumes a current [Hemocortex source checkout](https://github.com/VampiricHQ/hemocortex) at `../hemocortex`. The v0.0.1 release predates `hc_maintain`.

```sh
set -eu
umask 077
mkdir -p tmp
drill=$(mktemp -d "$PWD/tmp/restore-XXXXXXXX")
HC_MAINTAIN="$drill/hc_maintain"
(cd ../hemocortex && blood build hc_maintain.main --frozen --release -o "$HC_MAINTAIN")
blood build nightwire.main --frozen --release -o "$drill/nightwire"
"$drill/nightwire" db prepare --database "$drill/live.hcx"
"$drill/nightwire" server --database "$drill/live.hcx" --port 0 --workers 2
```

In a fresh browser profile, open `http://127.0.0.1:PORT/` using the printed HTTP port. Switch to Sol. On the second page, vote for story 42. Comment “Moonrise” and reply “Midnight” to that comment. Check that story 42 ranks first with one point.

Stop the app with Ctrl+C and wait for it to exit. Keep the browser profile open. Leave the journal and its `.head` directory together. Both destination directories must be new.

```sh
"$HC_MAINTAIN" backup "$drill/live.hcx" "$drill/backup"
"$HC_MAINTAIN" verify "$drill/backup"
"$HC_MAINTAIN" restore "$drill/backup" "$drill/restored"
cmp "$drill/live.hcx" "$drill/restored/database.hcx"
diff -qr "$drill/live.hcx.head" "$drill/restored/database.hcx.head"
```

Expect matching `sequence` and SHA-256 fields in all three reports and silent file comparisons. Stop on any discrepancy. Open the restored database directly. Running `db prepare` again can advance the journal.

```sh
"$drill/nightwire" server --database "$drill/restored/database.hcx" --port 0 --workers 2
```

Use the same browser profile and the new port before the private board resets after 12 hours. Check that story 42 still leads with one point and shows “Moonrise” with one nested “Midnight” reply. In a separate browser profile, story 7 should lead and the comments should be absent.

See [offline operations](https://github.com/VampiricHQ/hemocortex/blob/main/docs/operations.md) and [the automated restore checks](https://github.com/VampiricHQ/hemocortex/blob/main/bench/journeys/RESTORE.md) for the embedded and standalone results.
