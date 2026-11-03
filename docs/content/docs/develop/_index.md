---
title: "Developer Guide"
weight: 30
---

# Developer Guide

Building and changing eds-inventory. Each project has its own `Makefile` and
README; nothing builds the monorepo as a whole, and you work inside one
project directory at a time.

| Path | Language | Entry point |
|---|---|---|
| `services/inventory` | Go 1.26, SQLite | `make check build`, `make collect XML=…`, `make run` |
| `deploy` | make, podman on the Builder | `make image load unit library WHERE=builder` |
| `docs` | Hugo | `make server` |

After a fresh clone, fetch the docs theme:

```bash
git submodule update --init --recursive
```

## From Windows

Use WSL2. The service builds anywhere Go does, but `deploy` needs bash, make,
rsync and ssh, and `make library` runs `go run`. Clone inside WSL (`~/…`, not
`/mnt/c`): a Windows checkout loses `load.sh`'s mode, and line endings
would change the sources hash the image is sent by. `.gitattributes` keeps
LF, but only in a checkout made after it. In WSL you need Go, an SSH key
for the Builder and for `tenant@services.eds.mobile.deevnet.net`, and
`WHERE=builder` unless podman is installed there.

The library is on the Windows side:

```bash
make library XML="/mnt/c/Users/<you>/Music/iTunes/iTunes Library.xml"
```

iTunes for Windows writes that file only with *Share iTunes Library XML with
other applications* turned on (Preferences, Advanced). The Apple Music app for
Windows writes none.
