# Gate placement proposal

Proposal only: the git hooks are changed by the repository owner. Everything runs through `docker compose` (see [[Handoff-Dev-Flow]]).

The ready-to-apply pre-push block is `hooks-proposal/pre-push-heavy-gates.sh` in the code repository (style, cppcheck, clang-tidy, coverage suite, ASan+UBSan, TSan, devkitA64 build). It fails today on `tidy-host` (7 recorded findings, see `BLOCKED.md`), so the owner decides whether to apply it before they are cleared.

## pre-commit (fast, staged files, target under about one minute)

| Gate | Command | Status |
|---|---|---|
| format, width, Doxygen, bypass markers, gate configuration | `docker compose run -T style check <staged>` | wired |
| strict warnings as errors | compile flags of `tests/Makefile` | wired through the test run |
| tests of touched code | `docker compose run -T test` | wired |
| cppcheck | `docker compose run -T cppcheck` | wired |
| workflow lint | `make workflow-lint` | wired |
| clang-tidy on staged files | `docker compose run -T tidy-host <staged files>` | proposed, enabled once the repository count is 0 (7 left, all recorded in `BLOCKED.md` or in the owner's untracked probe) |

## pre-push (heavy)

| Gate | Command | Status |
|---|---|---|
| full suite with coverage | `COVERAGE=1 docker compose run -T test` plus the coverage checker | wired in pre-commit today, move here if it exceeds a minute |
| ASan + UBSan | `SANITIZE=address,undefined docker compose run -T test` | compose variable wired |
| TSan | `SANITIZE=thread docker compose run -T test` | compose variable wired, remaining races being fixed |
| full clang-tidy | `docker compose run -T tidy-host` | proposed |
| CodeQL with the same query suite as GitHub | `scripts/codeql.sh` | helper scripts contain `|| true`, tracked in `BLOCKED.md` |
| valgrind memcheck | not wired: it redirects the global `operator new`, so the three allocator-owning suites cannot be judged (`BLOCKED.md`) | excluded with proof |
| short fuzz run (protocol, INI) | `docker compose run -T fuzz` (`tests/fuzz/`, `FUZZ_SECONDS`, default 60 s per target) | wired as a target, 0 crash on both targets; the whitelist target is not possible without a seam (`LoadWhitelist` latches, one load per process — its parsing is covered by `game_whitelist_tests.cpp`) |
