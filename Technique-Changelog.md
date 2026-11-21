# Technical changelog

## 2026-11-21 - docs to the GitHub wiki, tracked hooks, Makefile and compose additions

- `scripts/gen_docs.py` (new): renders the C++ reference from Doxygen XML, one flat `Reference-<root>.<path>.md` page per source file, plus `Reference.md`, `Design.md`, `_Sidebar.md`, `_Footer.md` and the `gen:toc` region of `Home.md`. Doxygen runs on the host when installed, otherwise in the `docs` compose service (`--xml-only`, runs as `DOCS_UID:DOCS_GID`, writes `.cache/doxygen-xml`). The tracked `Doxyfile` is removed; its configuration is generated in `WikiDocs._config()`.
- `Makefile`: new targets `hooks`, `hooks-check`, `workflow-lint` (actionlint + shellcheck, image pinned by `ACTIONLINT_IMAGE`) and `docs`; `test` and `lint` depend on `hooks-check`.
- `hooks/` (new, tracked): `pre-commit`, `pre-push`, `docs-pre-commit`, `lib.sh`; `scripts/hooks_path.py` backs `hooks-check`. `scripts/hooks/` is removed.
- `docker-compose.yml`: new `docs` service; `test` now passes `COVERAGE` through, so `COVERAGE=1 make test` reaches the container.
- Workflows: all `uses:` pinned by SHA (tag kept as comment); top-level `permissions: contents: read` with per-job elevation (`issue-automation.yml` included); `${{ }}` removed from `run:` and `github-script` bodies; `_build-base.yml` verifies `yq` v4.54.2 with `sha256sum --check --strict` and pins `gcovr` 8.7; `|| true` and swallowed errors removed from `build.yml`, `_build-base.yml`, `codeql.yml`, `issue-automation.yml`, `game-hub-manager.yml`; `tag-release.yml` checks out the merge commit and dispatches `release.yml`; `release.yml` validates semver, passes `tag_name` and expands the version in the changelog; `submodule-updater.yml` builds the PR body with `--body-file`. New `workflow-lint.yml` (actionlint image pinned by digest). `make workflow-lint` is clean.
- `.claude/` (new, tracked except `settings.local.json`): `settings.json`, four PreToolUse guards in `.claude/hooks/` (`guard-protected-files.py` forbids agent writes to hooks, coverage checker, guards and settings), five skills in `.claude/skills/`.
- Removed: the Astro/Starlight site (`docs/` in the code repo), `docs.yml`, `Doxyfile`.
