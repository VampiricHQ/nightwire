# Run Nightwire as a local Linux service

For a one-off session, start with [Run locally](../../README.md#run-locally). This optional user service keeps the packaged app and its private Hemocortex data in separate directories. Only your machine needs to be running. There is no remote service, proxy, visitor account or standalone database to set up.

## Install from this checkout

Use Linux x86-64 with systemd user services, Blood 0.0.24, Vamp CLI 0.0.1 and jq. Stop the quickstart process first. Both use port 13101. This service starts with a separate empty database. Run the commands from the repository root as your regular user.

```sh
set -e
mkdir -p tmp
blood pkg fetch
vamp build --release --json > tmp/local-release.json
binary=$(jq -er '.data.binary' tmp/local-release.json)
release=$(dirname "$(dirname "$binary")")
target="$HOME/.local/share/vampiric-demos/nightwire"
test -x "$binary"
test -f "$release/release.json"
test ! -e "$target"
mkdir -p "$(dirname "$target")" "$HOME/.config/systemd/user"
cp -a "$release" "$target"
install -m 644 ops/systemd/vampiric-nightwire.service "$HOME/.config/systemd/user/"
systemctl --user daemon-reload
systemctl --user start vampiric-nightwire.service
```

The unit prepares the database on each start. Existing migrations are skipped. It uses two workers and listens on IPv4 loopback. It starts manually and leaves moderator and shared-playground settings unset. The release build disables the editor. No admin privileges or network forwarding are needed.

## Check and stop

Wait for both probes before opening [Nightwire](http://127.0.0.1:13101/). Use fictional data in a private browser profile.

```sh
curl --fail --retry 10 --retry-connrefused --retry-delay 1 http://127.0.0.1:13101/up
curl --fail http://127.0.0.1:13101/ready
systemctl --user status vampiric-nightwire.service
```

Use `systemctl --user stop vampiric-nightwire.service` to stop it. Repeat the start command to reopen your data. The service writes to `$XDG_STATE_HOME/vampiric-nightwire/`, normally `~/.local/state/vampiric-nightwire/`. Keep that entire directory together, including the journal and its sibling metadata. The app's session expiration and reset rules still apply.

To replace the application, stop it, keep an offline copy of the state and move the existing release aside before repeating the installation. Follow the [compatibility and recovery checks](../demo.md) before rolling back. To uninstall, stop it, remove only the installed unit and application directory and run `systemctl --user daemon-reload`. This leaves your state intact.
