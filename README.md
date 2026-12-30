# Files

A QOS desktop app: a browser for the URL namespace: list what is registered under a prefix, preview a file.

It is an ordinary QOS SDK project (see QOS `docs/2026-12-18-REAL-APPS.md`):
it builds with the installed SDK alone (0.9.5) and imports only the public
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

## Scripting

Scripts around this project (build, test, release and other tooling) are written in [Sol](https://github.com/hyperswine/fprisc), the scripting language of the FP-RISC toolchain, and run with `sol script.sol`. Write new scripts in Sol only: no new Bash or Python scripts.
