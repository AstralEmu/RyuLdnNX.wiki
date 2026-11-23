# Handoff — Decisions

## Python checks and their C++ equivalents (2026-11-22)
Inventory of what the reference project's gate runs (`make check-back`, `lint-staged`, `cover-staged`, `enforce-staged`, pre-push, CI) and the standard C++ tool chosen for each. Only maintained, standard tools; custom code only where no standard exists. "Fast" = pre-commit on staged files (about a minute at most), "Heavy" = pre-push or CI. State is measured, not planned, unless marked todo.

Inventory source (re-read 2026-11-23): `Makefile` targets `check-back`, `lint-staged`, `cover-staged`, `enforce-staged`, `scripts-test`, `hooks-test`, `integration-suite`, `browser-proof-suite`; `pyproject.toml` and `setup.cfg` tool config; `hooks/pre-commit`, `hooks/pre-push`; `.forgejo/workflows/ci.yml`.

| Python check | C++ equivalent | Step | State |
|---|---|---|---|
| yapf `--diff` (`lint-staged` fixes, `check-back` refuses) | clang-format 21 pinned in the lint image, `.clang-format` versioned, 80 columns | Fast | done, whole tree at zero |
| docformatter (docstring prose wrapped to 80) | clang-format reflow of comments, `ColumnLimit: 80` | Fast | done |
| ruff `D` + pydoclint (every arg and return documented) | Doxygen warnings with `EXTRACT_ALL = NO` in `scripts/style.py` | Fast | done, whole tree at zero |
| `scripts/style.py check` (whole-tree project rules, no bypass) | `scripts/style.py` (`_BYPASS`, `_FLAG_BYPASS` make every bypass marker a finding) | Fast | done |
| ruff `F` (pyflakes: undefined names, unused imports/vars) | compiler `-Wall -Wextra -Wunused*` + clang-tidy `bugprone-*` | Fast + Heavy | warnings done (`3fad248`); clang-tidy full set in `lint` |
| ruff `E,W` (pycodestyle) | clang-format + `style.py` width/whitespace rules | Fast | done |
| ruff `B,SIM,RET,PIE,PERF,C4,UP,RUF` (bugs, simplify, perf, modernize) | clang-tidy `bugprone-*`, `performance-*`, `modernize-*`, `readability-*`, `misc-*` | Heavy (whole) + Fast (staged, todo) | partially done: `scripts/lint.sh` runs a curated set; measure the full set, then version `.clang-tidy` |
| ruff `N` (naming) | clang-tidy `readability-identifier-naming` with the project's style in `.clang-tidy` | Fast | todo |
| ruff `ANN` + mypy + basedpyright strict + `reportAny` (explicit types everywhere) | `STRICT_WARNINGS` + `-Werror` on tests and sysmodule; clang-tidy `cppcoreguidelines-*`; clang static analyzer | Fast (warnings) + Heavy (analysis) | warnings done and measured at zero (`build-logs/warn-unique.txt` empty); analyzers todo |
| bandit `--severity-level medium` | CodeQL `security-and-quality` (the workflow's own suite), cppcheck, `scan-build`, `-fanalyzer`, flawfinder/semgrep | Heavy | CodeQL done (zero); cppcheck measured, triage in progress; others todo |
| pytest `-m "not integration"` + `--cov` + `check_coverage.py 100` per file | host gtest-free suites built by `tests/Makefile`, gcov, `scripts/check-coverage-surface.py` at 100 % over unit + integration | Fast (touched) + Heavy | done; surface gate wired in `coverage-full-enforce` |
| `scripts-test` (the tool scripts at 100 % line and branch) | `scripts/*.py` are outside the C++ surface; no host test today | Heavy | todo (only real gap: the python tooling is untested here) |
| `hooks-test` (`.claude/hooks/tests`) | same: the agent guards are untested in this repo | Fast | todo |
| integration suite (`pytest -m integration` against postgres/redis/forgejo) | `tests/ldn_integration_*` against a real `LdnServer`, run in its own compose service | Heavy | wired, not run in this session |
| browser-proof / e2e / frontend `prettier`, `eslint`, `tsc`, `knip`, `test:coverage` | no browser and no TS here; overlay is C++ already covered by clang-format, clang-tidy, warnings and host tests | — | not applicable |
| CI (`.forgejo/workflows/ci.yml`: `make check-back`, `check-front`, `integration-suite`, `e2e`) | `.github/workflows/ci.yml` (+ `codeql.yml`) runs the same gates in GitHub Actions | CI | done, gated by `make workflow-lint` |
| workflow lint (implicit in the reference: its YAML is reviewed by hand) | actionlint + shellcheck (`make workflow-lint`), zizmor | Heavy | actionlint done, zizmor todo |
| dependencies, secret scanning (hosted: Dependabot, secret scanning) | hosted Dependabot and secret scanning already on GitHub; local `gitleaks`, `osv-scanner` before push | Heavy | hosted yes; local todo |
| (borrow checker, absent in Python: the reference has no memory model) | ASan, UBSan, LSan, TSan on host tests; libFuzzer on the protocol/INI/whitelist parsers; `-Wthread-safety` | Heavy | todo |
| pre-push: branch shape, not behind remote, CI green | `hooks/pre-push` (same three rules) | Push | done |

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
