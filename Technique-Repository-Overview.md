# Repository overview

A map of the code repository for a new contributor. The per-symbol detail is the generated [code reference](Reference); the terse lookup table is [File map](Handoff-File-Map).

| Path | What it is |
|------|------------|
| `sysmodule/` | The Atmosphere sysmodule: `source/` (ldn, bsd, network, protocol, p2p, config, debug, util), its Makefile, `Atmosphere-libs/` (submodule) |
| `overlay/` | The Tesla overlay (`.ovl`) that talks to the `ryu:cfg` IPC service |
| `tests/` | Host unit tests (g++, `-DTEST_BUILD`), plus `integration/` (real server in compose) and `ldn-server/` (C# test server) |
| `scripts/` | Coverage gate, lint, GDB tracepoint generator, wiki generator, CI helpers, build entrypoints |
| `hooks/` | Tracked git hooks, wired by `make hooks` |
| `.github/` | Workflows, issue and PR templates, CODEOWNERS |
| `Makefile`, `docker-compose.yml`, `Dockerfile`, `lint.Dockerfile` | The only entry points: everything runs in containers |
| `docs` | Untracked symlink to the sibling wiki clone |

Related: [Architecture](Handoff-Architecture), [Technical overview](Technique-Overview), [Build guide](Technique-Building).
