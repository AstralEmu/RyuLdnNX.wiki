# Handoff — Dev flow

Authoritative description of how a change travels from a branch to `develop`. It moves with the files it describes (`Makefile`, `hooks/`, `.github/workflows/`, `scripts/`, `docker-compose*.yml`, `.claude/hooks/`); the `dev-flow` skill is only a map to this page.

## Hook fallbacks

A hook fallback tolerates one named exit status (`|| [ $? -eq 1 ]`), never every failure; regress-guard flags the latter as a swallowed error.

## Branches

- `main` (releases) and `develop` (integration) are never committed on directly.
- Work branches are `feature/*`, `bugfix/*`, `hotfix/*`, `chore/*`, `docs/*`. The pre-push hook refuses any other name.
- Commits are DCO-signed (`git commit -s`); CI no longer re-checks sign-offs.
- No history rewrite on a published branch, no force push.

## Git hooks (`hooks/`, wired by `make hooks`)

`make hooks` sets `core.hooksPath` to the tracked `hooks/` directory and installs `hooks/docs-pre-commit` in the wiki clone. `make hooks-check` (run by `make lint` and `make test`) fails when the effective hooks path is not this repo's `hooks/`, because git silently runs nothing otherwise.

| Hook | What it judges |
|------|----------------|
| `pre-commit` | Doc-sync policy (below), test-deletion guard, the style gate on the staged C/C++ files (`style.py check <files>`: clang-format, 80 columns, forbidden bypass markers, Doxygen completeness), then host unit tests + per-file coverage of the staged sources in the build container |
| `pre-push` | Branch name, branch not behind its remote, wiki not behind its remote, then publishes the wiki |
| wiki `pre-commit` | Refuses a commit in the wiki off its default branch (detached HEAD included) |

Containers run as the calling user. `make` exports `DOCS_UID`/`DOCS_GID`, but a git hook calls `docker compose` directly, where the compose fallback is 1000: with another uid the hook's `make clean` could not delete the caller's build products (reproduced: `rm: cannot remove 'run_main_tests': Permission denied` at commit time, uid 1100). `make hooks` therefore also writes the untracked `.env` with the caller's ids, which compose reads on its own; rerun `make hooks` after cloning.

There is no skip switch: `--no-verify`, `-n`, `HUSKY=0`, `SKIP_DOCS_GATE` and a `core.hooksPath` override are refused by `.claude/hooks/block-hook-skip.sh` for the agent and are not honoured by the hooks.

### Doc-sync policy

The wiki is the project memory and is a separate git repository, reached through the `docs` symlink at the repo root (local, untracked). A commit touching `sysmodule/source/`, `overlay/source/` or `scripts/` is refused unless, in the wiki, a commit made after the previous parent commit touched both `Handoff-Changes.md` and `Handoff-Current-State.md`, and the wiki working tree is clean. A genuine no-op is written as such in the changelog; there is no bypass.

A commit touching the flow files (`Makefile`, `hooks/`, `.github/workflows/`, `scripts/ci/`, `docker-compose*.yml`, `.claude/hooks/`) must also move `Handoff-Dev-Flow.md` or `.claude/skills/dev-flow/SKILL.md` (agent guard `guard-flow-docs.py`).

## CI (`.github/workflows/`)

| Workflow | Trigger | Purpose |
|----------|---------|---------|
| `build.yml` | PR, push to `develop` | clang-tidy, tests + coverage, build, `dev` pre-release |
| `_build-base.yml` | reusable | tests (host + integration against LdnServer), per-file coverage >= 80 %, build |
| `release.yml` | tag `v*` / dispatch | build and publish a release; the tag must be on `main` |
| `tag-release.yml` | merged PR to `main` | creates the tag from the `release:vX.Y.Z` label and dispatches `release.yml` |
| `codeql.yml` | PR, push, weekly | CodeQL on the cross-compiled sysmodule |
| `build-container.yml` | monthly, Dockerfile change | publishes the dev container to GHCR |
| `submodule-updater.yml` | daily | opens one PR bumping outdated submodules |
| `issue-automation.yml`, `game-hub-manager.yml` | issues, pushes | deterministic scripted triage (no AI) |
| `workflow-lint.yml` | PR touching workflows | `actionlint` |

The ticket workflow (`tk.yml`) runs on the hosted runner without a tk CLI on PATH. It reads tk from the repository itself: `tk align --fix tk` vendors `.tk/bin/tk` and `.tk/tk/gate.py` (tool-owned, never judged by the gate), and the `start`, `board` and `auto-merge` jobs check the repo out first and resolve `TK="${TK_BIN:-${GITHUB_WORKSPACE:-.}/.tk/bin/tk}"`. Vendoring tk is what removes the former `tk not on PATH (set TK_BIN)` failure; the remaining requirement is the repository setting "Allow GitHub Actions to create and approve pull requests", which the auto-merge step needs to open the PR.

All third-party actions are pinned by commit SHA (Dependabot keeps them current). Workflow tokens default to read-only; each job elevates only what it needs. Untrusted values (labels, issue text, inputs) reach shell steps through `env:` only, never through `${{ }}` interpolation inside `run:`.

## Agent guards (`.claude/`)

`.claude/settings.json` denies hook skipping and force push and wires four PreToolUse guards. `guard-protected-files.py` forbids the agent any write to a gate: `hooks/`, `.claude/hooks/`, `.claude/settings*.json`, `scripts/check-coverage.py`, `scripts/hooks_path.py` (file tools and shell writes; reading and `git add` pass). A gate that fails is fixed by fixing the code or the tests it judges; only the human changes a gate. The other three: `block-hook-skip.sh` (no `--no-verify`, `HUSKY=0`, `SKIP_DOCS_GATE`, hooksPath override), `guard-no-test-deletion.py` (a test file under `tests/` cannot be removed, truncated, or edited so that its test or assertion count drops) and `guard-flow-docs.py` (a commit staging flow files must also move this page or the `dev-flow` skill; it refuses when the staged-file read fails). `settings.local.json` is per developer and git-ignored.

## Releases

Merging a PR into `main` with a `release:vX.Y.Z` label makes `tag-release.yml` tag the merge commit and dispatch `release.yml` (a tag pushed with `GITHUB_TOKEN` cannot start another workflow, only `workflow_dispatch` can). A tag pushed by a person still triggers `release.yml` directly; it verifies the commit is on `main`.

## Make targets

`make build | test | lint | clean | dist | shell | debug IP=...` wrap the Docker Compose services; `make hooks`, `make hooks-check`, `make workflow-lint` are host-side.

## Not adopted from the reference project

No AI-driven issue/ticket handling is used on this public repository: issues are triaged by people and by the deterministic workflows above only.

## Lint image

`lint.Dockerfile` extends the dev image with clang 21 (`clang++`, for `-Wthread-safety`), clang-tidy 21 and clang-format 21, plus flawfinder, semgrep and zizmor in `/opt/analysers` (virtualenv, symlinked into `/usr/local/bin`) and valgrind. They are installed but not yet gates; placement is tracked in [[Handoff-Gate-Placement]].

## Style gate

The pre-commit hook runs `docker compose run --rm style check <staged C/C++ files>`: every file a commit touches must be formatted, within 80 columns and fully documented, so the backlog shrinks with each commit instead of being cleared in one pass. `style.py check` without arguments covers the whole tree (target state for CI once the backlog is zero).

Workflow hardening is measured with `docker compose run -T --rm --entrypoint zizmor lint .github/workflows`: checkouts set `persist-credentials: false` unless the job pushes, and permissions are granted per job, not per workflow. Not a gate yet (5 findings left, see `BLOCKED.md`).

The bypass check of `style.py` rejects, anywhere in the tree, `NOLINT` (and `NEXTLINE`/`BEGIN`/`END`), `cppcheck-suppress`, `NOSONAR`, `lgtm`, `#pragma GCC|clang diagnostic`, `[[clang::suppress]]` / `gsl::suppress`, `__clang_analyzer__` guards, `analyzer_noreturn` and sanitizer / thread-safety opt-outs. A clang-tidy finding is fixed in the code (usually ownership), never suppressed. `docker compose run lint` must end with no warning.

The same check polices the static-analysis configuration itself: `.clang-tidy` must start from `-*`, keep every required check family (`clang-analyzer`, `bugprone`, `cppcoreguidelines`, `google`, `hicpp`, `misc`, `modernize`, `performance`, `portability`, `readability`), turn warnings into errors, cover the three analysed surfaces, exclude only the system-header fixtures of `tests/stubs/system` and never inherit a parent configuration. Disabling a check there is a bypass like a `NOLINT`. The runners (`scripts/lint.sh`, `scripts/tidy-host.sh`) must not pass `--checks` or `--config`: the versioned file is the only source of the check set, so the cross-target and host runs cannot drift apart.

All compose services run as the calling user: `make` exports `DOCS_UID`/`DOCS_GID`, plain `docker compose` falls back to 1000 (export them if your ids differ), CI jobs export them from the runner. Nothing the containers create in the checkout is root-owned. Doxygen runs with its HTML backend into a scratch directory because the 1.9.x of the lint image otherwise misreports documented parameters.

`make cppcheck` runs `scripts/cppcheck.sh` in the lint image (`docker compose run --rm cppcheck`): `--enable=warning,style,performance,portability --inconclusive` over `sysmodule/source` and `overlay/source`, `--error-exitcode=1`, no suppression. Any finding fails; fix the code.

`make tidy-host` runs `scripts/tidy-host.sh` in the lint image (`docker compose run --rm tidy-host [file ...]`): clang-tidy 21 with the versioned `.clang-tidy` over the host-built sources, tests, stubs and headers, `WarningsAsErrors: '*'`; `TIDY_ARGS` forwards extra `run-clang-tidy` arguments (for example `-fix -checks=-*,<check>`; apply fixes one check at a time, a combined `-fix` aborts on overlapping replacements, and header fixes seen from several translation units can be applied repeatedly, so review the diff and build afterwards). The gate is not wired yet: the repository count is 640.

Sanitizers: `docker compose run -T -e SANITIZE=address,undefined test make clean test` and `-e SANITIZE=thread -e TSAN_OPTIONS=allocator_may_return_null=1:halt_on_error=0` (run `make clean` between modes, object files are not shared). Placement of every gate: [[Handoff-Gate-Placement]].

The host test binaries link as PIE with full RELRO (`-pie -Wl,-z,relro,-z,now` in `tests/Makefile`), on top of `-D_GLIBCXX_ASSERTIONS -fstack-protector-strong -fstack-clash-protection -fcf-protection`. `_FORTIFY_SOURCE` is not used (GCC 12 false positive, see `BLOCKED.md`). The libc interposers of the suites work as PIE: the full suite passes and `readelf` reports `DYN`, `GNU_RELRO`, `BIND_NOW`.

`make fuzz` runs `scripts/fuzz.sh` in the lint image: it builds the libFuzzer targets of `tests/fuzz/` with clang 21 (ASan+UBSan+libFuzzer) and runs each for `FUZZ_SECONDS` (default 60) over a corpus in `build-logs/fuzz/`; any crash, sanitizer report or timeout fails. Targets: the TCP stream reassembly (`PacketBuffer`) and the INI parser (`load_config`).

`make style` runs `scripts/style.py check` in the lint image: clang-format conformance (`.clang-format`), the 80-column limit and Doxygen completeness (every member, parameter and return value documented, tests included). `make style-fix` formats in place. Editing `lint.Dockerfile`, `docker-compose.yml` or `scripts/style.py` moves this page.

## Strict warnings gate

`tests/Makefile` compiles every host test and every sysmodule source it links with `STRICT_WARNINGS` (pedantic, shadow, conversion, sign-conversion, old-style-cast, cast-qual, null-dereference, double-promotion, format=2, useless-cast, duplicated-cond, logical-op, overloaded-virtual, non-virtual-dtor, implicit-fallthrough) and `-Werror`, so `docker compose run test` fails on any new warning. Fix the code; never add `-Wno-*`: `style.py check` rejects `-Wno-<x>`, `-Wno-error` and `-fpermissive` in the Makefiles, the Dockerfile and the compose file. Host stubs that wrap a system header with `#include_next` live in `tests/stubs/system/` and are put on `-isystem`.

## Secret scan

`make secrets` (`docker compose run --rm secrets`, `scripts/secrets.sh`) runs gitleaks over the whole git history in the lint image (`gitleaks` is installed there from the release archive, checksum verified, version `GITLEAKS_VERSION` in `lint.Dockerfile`) and exits 1 on any leak. Findings are written redacted to `build-logs/gitleaks-history.json`. The staged-diff variant for the pre-commit stage is in `hooks-proposal/pre-commit-fast-gates.sh`. `scripts/codeql-create.sh` and `scripts/codeql-analyze.sh` only forward to `scripts/codeql.sh`.

## CodeQL local gate

`CODEQL_HOME=<unpacked CodeQL bundle> docker compose run --rm codeql` (`scripts/codeql.sh`, about 10 minutes) builds a CodeQL database over the host tests (`COVERAGE=1`) and the cross-compiled sysmodule, analyses it with the suite of `.github/codeql-config.yml` (`security-and-quality`), drops the results under that file's `paths-ignore` (the CLI ignores it for C++) and exits 1 on any remaining alert. It is meant for the pre-push stage, next to the full test run; the bundle is not in the image, so the host provides it. `// codeql[...]` comments are not a suppression mechanism and are rejected by `style.py`.

## Coverage surface gate

`scripts/check-coverage-surface.py` (run from the repo root after the tests, in the test container as `python3 /workspace/scripts/check-coverage-surface.py --root /workspace`) requires every tracked `sysmodule/source` `.c`/`.cpp` to be measured and executed to 100 % by the unit and integration runs together. `make -C tests coverage-full-enforce` runs it as Phase 5, after the integration tests against LdnServer (their failure now fails the target). The pre-commit and pre-push hooks belong to the owner: add the same command after the per-file coverage step there.

## Test seam link order (2026-11-23)

`tests/Makefile` links `sysmodule/source/main.cpp` and `bsd/bsd_mitm_service.cpp` as their own objects for `main_tests` and `bsd_mitm_service_tests`; the source `.o` must come BEFORE the test `.o` (static-initialiser order). The tests include `main_internal.hpp` / `bsd_mitm_service_internal.hpp`, never the `.cpp`.

- CI: `_build-base.yml` pulls only the service each job runs (`docker compose pull test` / `build`); a bare `pull` failed on `lint`, whose image `ryu_ldn_nx-lint:local` is build-only.

## Ticket CI (2026-11-24)

`.github/workflows/tk.yml` (from the tk template, installed by `tk align --fix ci`) runs on every push: `rules` (RULES.md present), `gate` (first of `make gate|check|test`), then `board`/`auto-merge`. The branch carries the ticket id (`<type>/<ticket-id>…`); CI alone moves a ticket to review or done, the agent never does. The ticket backend of this clone is the private GitHub project (`tk detect` resolves the SSH alias through `ssh -G`).

The runner has no tk of its own: `scripts/tk` (stdlib-only copy of the tk CLI, no identity or secret inside) is vendored in the repository and the `start`, `board` and `auto-merge` jobs check the repository out and run it through `TK_BIN`. The `gate` job checks out with `submodules: recursive` because the test image builds from `sysmodule/Atmosphere-libs`. The copy is frozen at the version CI needs: re-sync it by hand only when CI needs a newer tk. Ticket moves through the GitHub App still need its credentials on the runner; without them the bookkeeping jobs warn and exit 0, while `auto-merge` (job token) fails loud.

## Gate lint targets (2026-12-03)

`tk gate` has no C/C++ linter of its own: it runs `make gate-lint-c` (cppcheck) and `make gate-lint-c++` (cppcheck, then clang-tidy), both through the compose services.

## Gate targets wired on the C++ toolchain (2026-12-19)

`tk gate` probes `make -n gate-<category>-<language>` then `make -n gate-<category>`, and the project replaces a stage with its own target. The repository's real C++ toolchain is wired in the `Makefile`; the generic Python stages (ruff, mypy, pytest, bandit) do not judge this C++ repository's owner-only tooling or its submodules:

| stage | Makefile target | real tool |
|---|---|---|
| format | `gate-format` | `style.py` in the pinned lint image (clang-format 21 + Doxygen) |
| lint | `gate-lint` | shellcheck over the repository scripts (owner-only `hooks/` and `.claude/hooks/` excluded) |
| lint/c, lint/c++ | `gate-lint-c`, `gate-lint-c++` | cppcheck, then clang-tidy (compose `cppcheck`/`lint`) |
| types | `gate-types` | host suites compiled with the strict warnings and `-Werror` (`docker compose run test make all`) |
| tests | `gate-tests` | unit + integration suites, `COVERAGE=1`, `check-coverage.py --min 100` and `check-coverage-surface.py --min 100` (100% per file and every tracked `sysmodule/source` line executed) |
| tests/c, tests/c++ | `gate-tests-c`, `gate-tests-c++` | overlay IPC suite, then the host unit suites |
| security | `gate-security` | gitleaks over the whole history (`make secrets`) |
| audit | `gate-audit` | cppcheck (no package manifest to audit) |

`e2e` has no stage here (the gate exits 0 without one). Owner-only findings the generic gate used to report are recorded with their proof in `BLOCKED.md`; the Python checks and their C++ equivalents are mapped in `Handoff-Decisions`.

## Ticket CI on the current template (2026-12-19)

`.github/workflows/tk.yml` is the current template (merged by hand; `tk align --fix ci` never overwrites a differing file): jobs `rules`, `lint`, `test`, `audit`, `e2e` (`tk gate --only <category>`), `start`, `board` (needs `[rules, lint, test, audit, e2e]`, `TK_JOBS` names the five results) and `auto-merge` (needs the five, off unless `vars.TK_AUTO_MERGE == 'true'`). The gate jobs run with `contents: read` and the repository's own tk resolved as `TK="${TK_BIN:-${GITHUB_WORKSPACE:-.}/.tk/bin/tk}"`; `actions/checkout@v7` fetches `fetch-depth: 0`. The writing `auto-merge` job runs the `.tk` of the base branch `flow` (fetched and archived, `TK_BIN` ignored), never the branch's copy.

## tk test job checks out submodules (2026-12-19)

The `test` job of `.github/workflows/tk.yml` uses `actions/checkout@v7` with `submodules: recursive`. `gate-tests` builds `tests/integration/docker-compose.yml` through `tests/integration/prepare-compose.sh`, which reads `tests/ldn-server/docker-compose.yml`: without submodules the gate fails at that step ("submodule docker-compose not found ... Did you clone with --recurse-submodules?", CI run 50535838578). The `lint`/`audit`/`e2e` jobs do not need it.
