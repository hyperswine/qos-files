# Files

A QOS desktop app: a browser for the URL namespace: list what is registered under a prefix, preview a file.

It is an ordinary QOS SDK project (see QOS `docs/2026-12-18-REAL-APPS.md`):
it builds with the installed SDK alone (0.9.0) and imports only the public
`qos/desktop` and `qos/ui` modules.

Permissions (`qos.toml`): `"/" = "read"`. A job outside them is refused with a
message saying what to add.

```sh
qos build                                       # build/files.qa
qos disk create data/test.disk                  # once
qos disk add data/test.disk build/files.qa       # installs /apps/files.qa
qos run data/test.disk
```

Keys: arrows move, ENTER opens a folder, SPACE previews a file, BACKSPACE goes up, R lists again.
