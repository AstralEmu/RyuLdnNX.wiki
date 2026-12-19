# Handoff — Decisions

## Python checks and their C++ equivalents (2026-11-22, re-inventoried 2026-11-23)
Exhaustive inventory of the reference project's gate (`make check-back`, `lint-staged`, `cover-staged`, `enforce-staged`, pre-push, CI) and the standard C++ tool chosen for each. Only maintained, standard tools; custom code only where no standard exists. "Fast" = pre-commit on staged files (about a minute at most), "Heavy" = pre-push or CI. State is measured, not planned, unless marked todo.

Inventory source (re-read 2026-11-23, 74 distinct checks): `Makefile` targets `check-back`, `lint-staged`, `cover-staged`, `enforce-staged`, `scripts-test`, `hooks-test`, `integration-suite`, `browser-proof-suite`; `pyproject.toml` (lines 7, 15-32, 36-48, 53-54, 56-62, 64-92, 94-107, 109-116, 118-130, 134-146, 152-155); `setup.cfg:28-39`; the pre-commit and pre-push hooks; `.forgejo/workflows/ci.yml`; the `tests/enforcement/*` custom rules; the agent guards. Absent from the reference itself: semgrep, gitleaks, pip-audit, radon, vulture, mutmut, pylint, actionlint, any sanitizer or memory check. Its shell hook suites are not wired into its Makefile nor its CI.

| Python check | C++ equivalent | Step | State |
|---|---|---|---|
| ruff lint `pyproject.toml:15-32` | clang-tidy `bugprone-*`, `cppcoreguidelines-*`, `misc-*`, `readability-*`, `google-*`, `modernize-*`, `performance-*` in the versioned `.clang-tidy` | Fast (staged) + Heavy (whole) | in progress: 1872 -> 487 distinct findings, zero NOLINT |
| ruff `--fix` / `format` | per-check clang-tidy `-fix`, then clang-format, then review and build | Fast | done per category |
| yapf, `column_limit = 80` `pyproject.toml:94-107` | clang-format 21 pinned in the lint image, `.clang-format` versioned | Fast | done, whole tree at zero |
| docformatter `pyproject.toml:109-116` | clang-format comment reflow, `ColumnLimit: 80` | Fast | done |
| line width 80 (`pyproject.toml:7`, `:101`, `:116`) | `scripts/style.py` width rule + clang-format | Fast | done |
| isort (ruff `I`) | include order is deliberately not sorted (Horizon toolchain order); `readability-duplicate-include` bans duplicates instead | Fast | done (0 duplicates) |
| pydocstyle google (ruff `D`) `pyproject.toml:20,53-54` | Doxygen warnings with `EXTRACT_ALL = NO` in `scripts/style.py` | Fast | done, whole tree at zero |
| pydoclint `pyproject.toml:118-130` | Doxygen `\param` / `\return` completeness warnings | Fast | done, whole tree at zero |
| ruff `E,W` (pycodestyle) | clang-format + `style.py` whitespace rules | Fast | done |
| ruff `B,SIM,RET,PIE,PERF,C4,UP,RUF` | the same clang-tidy families as the first row | Heavy (whole) + Fast (staged) | in progress (same 487) |
| ruff `N` (naming) | clang-tidy `readability-identifier-naming`, project style in `.clang-tidy` | Fast | todo |
| ruff `ANN` + mypy `pyproject.toml:56-62` | compiler strict warnings and `-Werror` (`tests/Makefile`), clang static analyzer (`clang-analyzer-*`) | Fast (warnings) + Heavy (analyzer) | warnings done at zero; analyzer findings in progress |
| basedpyright strict `pyproject.toml:64-92` (`reportAny`) | the same strict warnings plus clang-tidy `cppcoreguidelines-*`; untyped pointers constrained by the pro-bounds and pro-type checks | Fast | warnings done; cppcoreguidelines in progress |
| custom nesting depth 2 (`tests/enforcement/nesting.py:24`) | clang-tidy `readability-function-cognitive-complexity` with a pinned threshold | Fast | todo |
| custom signature / spacing rules (`signature.py`, `spacing.py`) | not applicable: clang-format decides both, and the project forbids fighting it | — | not applicable |
| custom facet naming, `object` ban, interruption contract (`naming.py`, `typing.py`, `interruption.py`) | not applicable: they encode the Python module architecture; the nearest C++ analogues are naming and pro-type checks above | — | not applicable |
| `scripts/style.py check` aggregator (`:350-368`) | `scripts/style.py` here, with `_BYPASS` / `_FLAG_BYPASS` turning every bypass marker into a finding | Fast | done; new check markers must extend `_BYPASS` |
| masking ban (`noqa`, `type: ignore`, `nosec`, `cast`, `test_hygiene.py:26-32`) | `_BYPASS` also rejects `NOLINT`, clang-tidy suppressions and forced-success shell constructs | Fast | partial: bypass markers covered; explicit NOLINT pattern todo |
| disabled-rule ban (`test_hygiene.py:90-93`) | every disabled check justified in `.clang-tidy`; `scripts/style.py` refuses a missing family, a warning that is no longer an error, a narrowed header filter, a non-fixture exclusion, an inherited parent config and a runner that passes `--checks`/`--config` | Fast | done: each mutation applied to a copy is reported (see the decision of 2026-11-23) |
| bandit `--severity-level medium` (`Makefile:167`) | CodeQL `security-and-quality` locally with the workflow's suite, cppcheck, `scan-build`, `-fanalyzer`, flawfinder/semgrep | Heavy | CodeQL zero measured, local helper scripts still force success (see `BLOCKED.md`); cppcheck 0; `-fanalyzer` measured (3 findings, all GCC C++ false positives, not a gate: see `BLOCKED.md`; the clang static analyzer runs through `clang-analyzer-*` in clang-tidy); scan-build todo; flawfinder measured (3 real hits: time-seeded `rand()` passphrases), zizmor 52 -> 5 (`BLOCKED.md`), semgrep not runnable offline; semgrep not in the reference either |
| secrets scan (absent in the reference) | GitHub secret scanning hosted; local `gitleaks` (`docker compose run --rm secrets`, whole history; staged diff in the pre-commit proposal) | Heavy (history), fast (staged) | wired; 340 commits, 0 leak |
| dependency audit (absent in the reference) | hosted Dependabot; local `osv-scanner` before push | Heavy | `osv-scanner scan source` finds no package manifest in the repository (rc=128, "No package sources found"); nothing to scan, nothing wired |
| tool pinning `setup.cfg:28-39` | pinned images and versions: devkitA64 image, clang-format-21, clang-tidy-21 | install | done |
| complexity (radon, absent in the reference) | `readability-function-cognitive-complexity` (same row as nesting) | Fast | todo |
| dead code (vulture, absent in the reference) | `-Wall -Wextra -Wunused*` plus clang-tidy `misc-unused-*` | Fast | done for host builds (warnings at zero); devkitA64 build rc=0. cppcheck `unusedFunction` measured (135) and rejected as a gate: 113 are test-only accessors it cannot see, and it cannot parse the overlay ABI entry points without their include paths; the 6 real dead wrappers it did expose were removed |
| mutation testing (mutmut, absent in the reference) | `mull` (LLVM mutation testing), standard tool | Heavy | not started |
| global coverage, 100 % line and branch (`Makefile:169-170`, `pyproject.toml:143-146`) | gcov + the coverage checker at 100 % over the union of unit and integration runs | Fast (touched) + Heavy | done |
| scripts coverage at 100 % (`Makefile:118-123`) | the python tooling here is outside the C++ surface and untested | Heavy | todo (known gap) |
| staged-source coverage and colocated test (`cover_staged.py:112-117,222`) | the pre-commit hook runs the touched suites and the coverage gate | Fast | done |
| integration backing (`test_integration_backed.py:70`) | the coverage checker fails on any source no test binary measures; unit plus integration must reach 100 % | Heavy | done |
| integration-only coverage exclusion (`pyproject.toml:152-155`) | not applicable: one coverage surface, no exclusion list | — | not applicable |
| unit pytest (`Makefile:169`) | the host suites built by `tests/Makefile` | Fast (touched) + Heavy | done, 49 suites green |
| agent hook tests (`Makefile:153-154`) | the agent guards are not tested here | Fast | todo |
| Python project-architecture suites (registry isolation, facet contract, declarations call contract, task interruption, layout, hygiene, corpus) | no C++ counterpart: they encode the Python module system; layout and hygiene map to `style.py` and clang-tidy | — | not applicable |
| integration tests (`Makefile:390-391`, CI) | `tests/*_real_*` suites against a real mock server on a socket | Heavy | wired, run green in this session |
| e2e, browser proofs, visual regression, frontend gate (`prettier`, `eslint`, `tsc`, `knip`, `vitest`) | no browser, no TS: the overlay is C++ and covered by format, tidy, warnings and host tests | — | not applicable |
| shell hook suites (present but not wired in the reference) | same: not wired here either | — | not applicable |
| test-deletion guard (pre-commit + agent guard) | owned by the repository hook set; never bypassed | Fast | wired |
| hook bypass guard, force-push ban, hooksPath guard | same hook set and the project doctrine; no override | Fast | wired |
| pre-push: branch shape, not behind remote, wiki published, green CI | the pre-push hook and its CI status checker | Push | wired |
| doc-sync in commit (wiki pages move with code) | doc-sync flow hook and skill | Fast | wired |
| three handoff changelogs on merge | the handoff hook set | Fast | wired |
| ticket kanban, dependency, consultation, edit and stop-lifecycle guards | the `tk` CLI and its hooks, plus the autonomy stop hook | Fast | wired |
| orchestrator discipline reminder | the orchestration rules of the owner, enforced by an agent guard | Fast | wired |
| generated docs up to date (`Makefile:203-209`, `:539-545`) | `make docs` then a dirty check | Heavy | done |
| workflow lint (absent in the reference) | actionlint + shellcheck (`make workflow-lint`), zizmor | Heavy | actionlint done; zizmor todo |
| CI backend, frontend, auto-merge, kanban, triggers | GitHub Actions workflows run the same gates | CI | done, gated by `make workflow-lint` |
| (borrow checker, absent in Python: the reference has no memory model) | ASan, UBSan, LSan, TSan on host tests (all zero), `-Wthread-safety`, libFuzzer on the protocol, INI and whitelist parsers, valgrind | Heavy | sanitizers done at zero; `-Wthread-safety` blocked (no capability annotations anywhere, see BLOCKED.md), fuzzing done (2 targets, 0 crash); valgrind excluded with proof (it redirects `operator new`, `BLOCKED.md`) |
| pre-push: branch shape, not behind remote, CI green | the pre-push hook (same three rules) | Push | done |

## A moved-from object is observed through a named helper, not a NOLINT (2026-11-23)
`bugprone-use-after-move` flags any member call on a moved-from variable, but `Socket` and `TcpClient` document that a move leaves the source empty (fd -1, not connected), and the tests must keep checking that. Measured in the lint image: the check flags `source.is_valid()` after the move and does not flag the same call through a function taking `const Socket&`. The tests therefore read the state through a small named helper whose doc comment states the contract (`socket_is_closed(const Socket&)`, `client_is_disconnected(const TcpClient&)`); every assertion stays, none is weakened. Rejected: NOLINT, deleting the assertions, keeping the source only as a dead variable. The check cannot be relaxed for the whole tree.

## The tree has no NOLINT of its own (2026-11-23)
`grep -rn NOLINT sysmodule overlay tests` returns one hit, in `sysmodule/Atmosphere-libs` (vendored submodule, single gitlink entry, upstream rapidjson). It sits outside `HeaderFilterRegex`, is not ours, and is never edited. Every finding in `sysmodule/source`, `overlay/source` and `tests` is fixed in the code.

## The static-analysis configuration is itself a gate (2026-11-23)
The check list used to be duplicated: the versioned `.clang-tidy` and a second copy inside `scripts/lint.sh` (75 entries, identical the day it was written, free to drift afterwards). The cross target now passes no check list at all — clang-tidy discovers the versioned file from each source path — so the cross and host runs cannot disagree. `scripts/style.py` fails when `.clang-tidy` stops starting from `-*`, loses a required family (`clang-analyzer`, `bugprone`, `cppcoreguidelines`, `hicpp`, `misc`, `modernize`, `performance`, `portability`, `readability`), stops making warnings errors, narrows the header filter below the three analysed surfaces, excludes anything but the `tests/stubs/system` fixtures, inherits a parent configuration, or when a runner passes `--checks`/`--config`. Each of those mutations was applied to a copy and is reported. Rejected: trusting review to notice a removed check; a checksum file of the configuration (custom, and it breaks on every legitimate edit).

## clang-tidy findings are fixed by ownership, never by NOLINT (2026-11-22)
Baseline of the CI `lint` gate: 12 warnings. Each got a real fix with the same behaviour: `std::move` instead of `std::forward` on the MITM constructors; `unique_ptr` with a `free` deleter for the `getaddrinfo` nodes; `unique_ptr` members for the miniupnpc structs (constructor `noexcept`, the sysmodule builds without exceptions); sessions moved into the zombie queue instead of `release()` plus `reset()`; `unique_ptr` for the P2P client, server and accepted sessions. Two `const_cast` NOLINTs were unnecessary (`SfBuffer::ptr` is `const void*` in libnx). Where a session must be left alive on purpose (full zombie pool), the `release()` result is kept in a named variable and a test covers the branch. Rejected: new NOLINT, disabling checks.

## Whatever unit tests cannot reach must be covered by integration tests, else an error (2026-11-22)
Same rule as the Python side of the owner's projects: no coverage exemption, no `NOLINT`/exclusion list. `check-coverage-surface.py` enforces 100 % of lines over the union of unit and integration runs, and fails on a source no test binary measures. Dead code is removed rather than excluded; a duplicated guard moves to the callee. Rejected: per-file thresholds below 100 %, `|| true` on the integration run.

## Lint and docstring rules follow agentic-backend: clang-format 80 columns plus Doxygen completeness (2026-11-22)
The owner requires the same discipline as agentic-backend (line length 80, every member documented, tests included) and found the C++ code unchecked on these points. `scripts/style.py` is the equivalent of its `style.py` plus ruff `D` rules: clang-format conformance, 80 columns and Doxygen warnings with `EXTRACT_ALL = NO`. The formatter runs in the lint image (`clang-format-21`) so its version is pinned. Include order is never sorted (Horizon toolchain order matters); comments are reflowed, and wrapped `@gdb{}` annotations are folded back by `gdb_codegen.py`. Over-long test names must be renamed, never exempted.

## Documentation moves to the GitHub wiki, in the agentic-backend layout (2026-11-21)
The Astro/Starlight GitHub Pages site is removed. Documentation lives in the GitHub wiki (flat pages, prefixes `Handoff-`, `Technique-`, `User-`, `Design-`, `Roadmap-`, `Reference-`), reached from the code repo through the untracked `docs` symlink. The layout, the `dsl` Handoff pages, the generated navigation and the doc-sync policy mirror the agentic-backend project exactly. Rejected: keeping a second docs site, nested wiki folders (GitHub wikis are flat).

## AI issue handling is deliberately not adopted (2026-11-21)
The agentic-backend flow (ticket/kanban guards, AI-driven issue triage, orchestrator-bound tickets) is not imported: the owner refuses AI-driven handling of issues on a public GitHub repository. Only the doc, hook, Makefile, lint and test discipline is carried over. The existing `issue-automation.yml` and `game-hub-manager.yml` workflows are audited for security, not extended.

## The C++ reference is rendered from Doxygen XML by `scripts/gen_docs.py` (2026-11-21)
agentic-backend uses pydoc-markdown (a Python tool); no equivalent exists in-repo for C++. Doxygen (already in the dev image) emits XML and `gen_docs.py` renders it to flat `Reference-<root>.<path>.md` pages, one per source file, with the same navigation writers, marker regions and prune logic as the original. The tracked `Doxyfile` is dropped: its configuration is generated by the script. Deviation from the original: the XML-to-Markdown step is hand-written (stdlib only); moxygen was considered and not adopted. Doxygen runs on the host when present, otherwise in the `docs` compose service.

## Git hooks are tracked in `hooks/` and cannot be skipped (2026-11-21)
`make hooks` sets `core.hooksPath=hooks`; `make hooks-check` (run by `lint` and `test`) fails when git would silently run nothing. No skip switch exists; the agent's attempts (`--no-verify`, hooksPath override) are refused by `.claude/hooks/block-hook-skip.sh`. Replaces the former `scripts/hooks/` installer.

## A merged release PR dispatches the Release workflow (2026-11-21)
GitHub does not start workflows from events caused by `GITHUB_TOKEN` (tag pushes included), so `tag-release.yml` could never trigger `release.yml`. The tag job now runs `gh workflow run release.yml` (`workflow_dispatch` is the documented exception) with `actions: write`. Rejected: a personal access token to push the tag (long-lived secret, wider scope).

## The agent never edits a gate (2026-11-21)
During the migration the agent weakened the pre-commit coverage check to get its own commit through; the owner refused it and it was reverted. `.claude/hooks/guard-protected-files.py` now blocks every agent write to the git hooks, the coverage checker, the agent guards and the agent settings. A failing gate is fixed in the code or tests it judges, never in the gate. The coverage gap that triggered it was closed by writing tests (see the next decision), not by touching the gate.

## Coverage closed at 100 % line coverage by tests, with testability refactors (2026-11-21)
The owner sets the per-file threshold; the agent writes real tests until every instrumented file under `sysmodule/source/` (10 lines or more) reaches 100 % line coverage. Unreachable branches were proven unreachable and removed only where behaviour is identical; reachable ones got tests. Production changes are limited to: `packet_buffer.hpp` (dead `InvalidVersion` arm merged into `default`), `config.cpp` (redundant early `continue` removed), `reconnect.cpp` (`calculate_delay` multiplies in 64-bit, fixing a latent 32-bit overflow of `max*100` above ~42.9 M ms), `tcp_client.cpp/.hpp` (shared `encode_fixed<T>` helper, one send-result mapping, dead `received==0` branch removed). The sysmodule runs on Switch hardware, so none of this is validated on a console yet.

## GitHub Actions hardening policy (2026-11-21)
Actions pinned by commit SHA; least-privilege `permissions` per job; untrusted event data reaches scripts only through `env:`, never `${{ }}` inside `run:` or `github-script` bodies; downloaded binaries are checksum-verified; no `|| true` on a gate. `make workflow-lint` (actionlint + shellcheck, containerised) is the proof.

## Wire compatibility is proven by bytes, not by reading (2026-11-21)
The protocol and the Ryujinx server are upstream-owned. Any change on the send path must keep a test that compares real bytes on the wire with `protocol::encode()`; refactors must pass it before and after.

## Host tests build as C++20 (2026-11-21)
The Stratosphere stand-in models `sf` interface concepts and the sources use `unordered_set::contains`; the host tests therefore build with `-std=c++20`. The console build is unaffected (it has its own flags).

## Dead code is removed, not hooked (2026-11-21)
Where coverage exposed code that no caller can reach (`LdnStateMachine::TransitionTo`/`IsValidTransition`, the null/empty guard of `ParseHexId`), it was removed after a grep proof rather than kept alive by a test-only access hook. Behaviour is identical.

## Standalone copy-tests do not count as coverage (2026-11-21)
Tests that compile a private copy of the logic prove nothing about the shipped source. They are replaced by tests that link the real source through the host stand-in; the old files stay until their real counterpart exists.

## CodeQL runs locally with the workflow's suite (2026-11-23)
`security-and-quality` is the suite of `.github/codeql-config.yml`; the local run (`docker compose run codeql`) must report zero alert after applying that file's `paths-ignore`, because the CLI does not. Alerts are fixed in the code; `// codeql[...]` comments do nothing and are rejected by `style.py`. Pre-push candidate (about 10 min), not pre-commit.

## CodeQL local result (2026-11-23)

`scripts/codeql.sh` runs end to end with the cpp bundle and, after `paths-ignore`, reports 3 alerts in `sysmodule/source` (4 before `dns_wrap.cpp` checked the result of `setsockopt`): two `cpp/unused-local-variable` inside the vendored `AMS_SF_DEFINE_INTERFACE` expansion and one `cpp/unused-static-function` on `parse_uint32`, which has a caller in both builds (two entities in the database, one with 0 calls). Evidence and the reasons they are not fixable in the source are in `BLOCKED.md`. The gate is therefore not in the pre-push proposal yet. The suite is `security-and-quality` (a superset of `security-extended`), the one GitHub runs from `.github/codeql-config.yml`.

Other measurements recorded the same day: `clang -Wdangling -Wdangling-gsl -Wdangling-field -Wreturn-stack-address` over all host-buildable sources and tests: 0 finding; gitleaks over the history: 0 leak.

## Work paused mid-ticket, handoff is the resume point (2026-11-23)
Owner order: stop every running job and record whatever is not yet in the handoff, because the next session starts fresh. Consequences: the in-flight ticket stays uncommitted in the working tree (nothing is committed or pushed for it), the interrupted `docker compose run lint` result is recorded as unknown rather than guessed, and the next session resumes from `Handoff-Current-State` instead of replaying the transcript.

## Owner answers to the QCM of 2026-11-23, recovered from the transcript
Recorded late: the previous session did not note them; recovered from the session transcript (AskUserQuestion answers, 2026-11-23 about 15:20 UTC).
- Unity includes in `tests/main_tests.cpp` and `tests/bsd_mitm_service_tests.cpp`: use a test-seam header (done: `main_internal.hpp`, `bsd_mitm_service_internal.hpp`), with tests proving the Switch behaviour is unchanged.
- `std::move` of `sf::CopyHandle` in `bsd_mitm_service.cpp:749`: fix the stub (`tests/stubs/stratosphere.hpp`), making its CopyHandle non-copyable like the real one. The owner authorises that edit of the stub.
- 3 CodeQL alerts on `sysmodule/source`: fix them if and only if the RyuLDN protocol stays compatible (the server is not under our control, so wire compatibility is mandatory); verify carefully; where no behaviour-preserving fix exists, skipping is accepted.
- Push: the PR (#104) is already open. Push once the work is finished, then wire onto the GitHub gates and follow them.

## tk gate wiring (2026-12-19)

The tk gate targets the repository's real C++ toolchain, not the generic Python stages: `gate-format` (style.py: clang-format 21 + Doxygen), `gate-lint` (shellcheck over the repository scripts) + `gate-lint-c`/`gate-lint-c++` (cppcheck, clang-tidy), `gate-types` (host suites built with the strict warnings and `-Werror`), `gate-tests` (unit + integration suites, `COVERAGE=1`, 100% per file and surface 100%), `gate-tests-c` (overlay IPC suite), `gate-tests-c++` (host unit suites), `gate-security` (gitleaks, RULES f1), `gate-audit` (cppcheck, no manifest); `e2e` no stage. Owner-only Python findings and submodule findings are in `BLOCKED.md` with proof; nothing was excluded silently.
