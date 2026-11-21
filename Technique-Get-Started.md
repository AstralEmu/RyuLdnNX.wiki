# Technical get-started

The shortest path from a fresh clone to a verified change. The authoritative flow is [Dev flow](Handoff-Dev-Flow); commands are in [Development](Handoff-Development).

1. **Prerequisites.** Docker with the compose plugin and `python3`; nothing else. devkitPro, doxygen and clang-tidy live in the dev container.
2. **Clone both repos side by side.** The code repo and the wiki clone (`RyuLdnNX.wiki`); the code repo's untracked `docs` symlink points at the wiki.
3. **Wire the hooks once:** `make hooks`. `make test` and `make lint` fail when this is missing (`make hooks-check`).
4. **Build:** `make build` (sysmodule + overlay + dist ZIP in `output/`).
5. **Test:** `make test` (host unit tests in the container; `COVERAGE=1 make test` for coverage).
6. **Document:** `make docs` regenerates the reference and navigation; hand-write the prose pages, then commit the wiki first and the code second (see [Dev flow](Handoff-Dev-Flow)).
7. **Hardware test:** logs land in `tmp/logs/ryu_ldn_nx.log`; `make debug IP=<SWITCH_IP>` attaches GDB ([debugging guide](Technique-Debugging)).

Where things live: [Repository overview](Technique-Repository-Overview), [Technical overview](Technique-Overview).
