# Handoff — Current state

> **2026-12-19 (K-0095, state)** - tk alignment complete: `tk align` -> `{"aligned": true, "missing": []}` (workflow tk.yml = current template: rules/lint/test/audit/e2e/start/board/auto-merge; .tk vendored and refreshed); Makefile gate targets wired on the real C++ toolchain: `gate-format` (style.py), `gate-lint` (shellcheck), `gate-lint-c`/`gate-lint-c++` (cppcheck/clang-tidy), `gate-types` (-Werror build), `gate-tests` (unit + integration, COVERAGE=1, 100% per-file + surface; 45/45 files covered; socket/tcp_client/p2p tests added; C++ format fixed with Doxygen PREDEFINED RYU_*), `gate-tests-c` (overlay suite), `gate-tests-c++` (host suites), `gate-security` (gitleaks), `gate-audit` (cppcheck); e2e no stage. Owner-only/submodule findings the generic Python stages reported are in BLOCKED.md; mapping in Handoff-Decisions.

> **2026-12-03 (tk-1fccc6, state)** - `tk gate --only lint`: lint/shell, lint/c, lint/c++ ok; format/python, lint/python (owner-only files) and types/python (submodule) fail. Branch `chore/tk-1fccc6-ci-align`.

> **2026-12-03 (tk-1fccc6, state)** - `.tk/bin/tk` refreshed. Open: `ci` alignment (BLOCKED.md T9), auto-merge (T11), owner mandate for read-only `gh` calls.

> **2026-11-26 (tk-9e6033, state)** - The ticket workflow now carries its own tk: `.tk/bin/tk` + `.tk/tk/gate.py` are versioned, `start`/`board`/`auto-merge` check the repo out and resolve `TK="${TK_BIN:-${GITHUB_WORKSPACE:-.}/.tk/bin/tk}"`, so the former `tk not on PATH` failure is gone (actions checkout + path proven by actionlint exit 0). Still open on the owner side: the repository setting "Allow GitHub Actions to create and approve pull requests" for the auto-merge step, and the full `ci` alignment (the template wants `gate-tests-c`/`gate-tests-c++` Makefile targets, 26 mypy errors cleared, a coverage threshold decision). see BLOCKED.md.

> **2026-11-26 (tk-9e6033, state)** - ldn:u shared state fully annotated: 8 members `RYU_GUARDED_BY(m_shared_mutex)`, 7 methods `RYU_REQUIRES(m_shared_mutex)`, 17 locks converted to `ryu::ScopedLock`, 13 previously unguarded accesses now locked (`Scan`, `Connect`, `Disconnect`, `Reject`, `SetAdvertiseData`, `SetStationAcceptPolicy`, `CreateNetwork`, `DestroyNetwork`, `CloseAccessPoint`, `OnInactivityTimeout`). Sweep 31/31 .cpp clean under `-Wthread-safety -Werror=thread-safety`, analyzer clean, build/test/lint/style exit 0. Open: tk CI alignment and the auto-merge 403 (owner); see BLOCKED.md.

> **2026-11-26 (tk-9e6033, state)** - -Wthread-safety sweep complete: all 31 `sysmodule/source` .cpp compile host-side with no diagnostic; clang analyzer clean on the p2p client, p2p server, network/client and proxy_socket_manager. The stub Mutex now backs onto one pthread mutex (fixed the last BlockInCriticalSection false positive). Open: tk CI alignment (`.github/workflows/tk.yml` lacks the lint/test/audit/e2e jobs; `tk align` asks for a hand merge) and the auto-merge 403; see BLOCKED.md.

> **2026-11-24 (tk-9e6033, state)** - network/client and p2p_proxy_client converted; p2p_proxy_server, upnp_port_mapper and debug/log already clean under clang; remaining: bsd_mitm_service_internal (header only, check via an including .cpp).

> **2026-11-24 (tk-9e6033, state)** - network/client converted; remaining: p2p_proxy_server/client, upnp_port_mapper, bsd_mitm_service_internal, debug/log.

> **2026-11-24 (tk-3c54fa, state)** - tk.yml: vendored tk works (start/board/rules green on run 45449563126); gate checkout fixed to fetch submodules, awaiting the new run.

> **2026-11-24 (tk-3c54fa, state)** - tk vendored in scripts/tk and wired in tk.yml on branch chore/vendor-tk; the gist history rewrite is pushed, badge removal from the tree still to do.

> **2026-11-24 (tk-9e6033, state)** - proxy_socket, tcp_client converted; remaining: network/client, p2p_proxy_server/client, upnp_port_mapper, bsd_mitm_service_internal, debug/log.

> **2026-11-24 (tk-9e6033, state)** - proxy_socket converted; remaining: p2p_proxy_server/client, upnp_port_mapper, bsd_mitm_service_internal, debug/log, tcp_client, network/client.

> **2026-11-24 (tk-9e6033, state)** - proxy_socket_manager converted; remaining: p2p_proxy_server/client, upnp_port_mapper, bsd_mitm_service_internal, proxy_socket, debug/log, tcp_client, network/client.

> **2026-11-24 (tk-9e6033, state)** - regress-guard push refusal on ephemeral_port_pool.hpp traced to RYU_REQUIRES defined through RYU_TSA; now literal.

> **2026-11-24 (tk-9e6033, state)** - thread-safety conversion: node mapper, ephemeral port pool, network timeout done; remaining mutex headers: p2p_proxy_server/client, upnp_port_mapper, bsd_mitm_service_internal, proxy_socket, proxy_socket_manager, debug/log, tcp_client, network/client.

> **2026-11-24 (tk-49853d, state)** - clang-tidy host stubs clean at the cause (0 findings outside the owner's `tests/_probe_move.cpp`), host tests pass. Owner decisions recorded: auto-merge always targets `develop`; the tk CI runner gets its credentials as a token on GitHub. Open: runner side (`tk.yml` is a gate file, creating the secret returns 403), see `BLOCKED.md`.

> **2026-11-23 (ticket L12, state)** - conflicts of PR #104 with develop resolved by merge commit `2f8c11d` (tree identical to the branch). `dco-check` job removed from `build.yml` (owner decision). Open: tickets never move by CI because `tk detect` reports `kind: local, enabled: false` (remote host is the SSH alias `github-ethiquema`, owner `AstralEmu` not in tk config owners, no `.github/workflows/tk.yml`).

> **2026-11-23 (ticket L10, state)** - hook fallbacks now tolerate only exit status 1 (`hooks/lib.sh`, `hooks/docs-pre-commit`, `.claude/hooks/block-hook-skip.sh`). Push still waits on: the same idiom in the owner's `hooks/pre-commit`, `Regress-Accept:` trailers for the docs/_bmad deletion and dead symbols, the wiki 403 (`BLOCKED.md`).

> **2026-11-23 (ticket L9, state)** - test seams in the working tree
> (`main_internal.hpp`, `bsd/bsd_mitm_service_internal.hpp`, `tests/Makefile` links
> the sources before the tests); 4 `pro-type-member-init` findings fixed. `lint`
> still exits 1 on one finding, `ldn/interfaces/iservice.hpp:49`
> (`performance-unnecessary-value-param`, AMS macro), see `BLOCKED.md`.
> Branch `chore/post-audit-fixes`, PR #104; the wiki push to the AstralEmu wiki
> returned 403 (`BLOCKED.md`).

> **2026-11-23 (google-\*)** - `.clang-tidy` now includes `google-*`; default arguments on `ITcpClient` virtuals replaced by overloads, test using-directives removed. tidy-host leaves only the known findings in `BLOCKED.md` (2 blocking-call-in-lock, 1 move, 2 suspicious includes, 2 `operator""` literals, owner probe file). style rc=0, 49/49 suites, build rc=0.

> **2026-11-23 (CodeQL, secrets)** - `scripts/codeql.sh` runs locally: 4 alerts in `sysmodule/source`, 1 fixed (`dns_wrap.cpp` `setsockopt` result checked, test added), 3 left and recorded in `BLOCKED.md` (2 inside the vendored `AMS_SF_DEFINE_INTERFACE` macro, `parse_uint32` reported unreachable although called). gitleaks gate wired (340 commits, 0 leak). Gates at this point: style rc=0, 49/49 suites, devkitA64 build rc=0, tidy-host 7 known findings.

> **2026-11-23 (valgrind)** - memcheck over all 46 host binaries: 43 clean, 3 fail because they replace the global `operator new`, which memcheck redirects (probe: 1 call directly, 0 under valgrind). Not a gate; ASan/LSan/UBSan keep the program's allocator. See `BLOCKED.md`.

> **2026-11-23 (PIE + RELRO)** - host test binaries now link with `-pie -Wl,-z,relro,-z,now` instead of `-no-pie`; 49 suites pass and `readelf` confirms `DYN`, `GNU_RELRO`, `BIND_NOW`. Interposers still work (a missed injection would fail the suite, not pass it).

> **2026-11-23 (libFuzzer)** - `make fuzz` builds and runs two libFuzzer targets (protocol stream reassembly, INI parser) under ASan+UBSan with clang 21: 0 crash in 60 s each. Not yet part of the pre-push proposal. The whitelist target is excluded by the load-once latch.

> **2026-11-23 (workflows, flawfinder, semgrep)** - zizmor over `.github/workflows`: 52 findings -> 5 (`artipacked` x3 in jobs that push, floating `latest` image in `codeql.yml`, `issue_comment` trigger), all left for the owner in `BLOCKED.md`. flawfinder: 5 hits at level >= 3, 3 real (time-seeded `rand()` for passphrases), 2 false positives. semgrep not measurable offline (rc=7). Workflows not exercised on GitHub (no push).

> **2026-11-23 (fuzzing, cppcheck measured)** - `docker compose run --rm -T -e FUZZ_SECONDS=30 fuzz` ends rc=0: 408007 runs in 31 s on the protocol and INI targets, `fuzz: all targets clean`, no crash. `docker compose run --rm -T cppcheck` rc=0. Fuzzing is therefore wired and clean; the open L1 items are `-Wthread-safety` (needs the stub `Mutex` annotated, `BLOCKED.md`), the CodeQL helper scripts and the gate placement ([[Handoff-Gate-Placement]]).

> **2026-11-23 (-fanalyzer)** - measured over all of `sysmodule/source`: 3 findings (`config.hpp:332` x2 leak, `ldn_icommunication.cpp:3201` null `this`), all false positives of GCC's C++ analyzer (a named-functor deleter did not change the result, reverted). Not a gate; clang-analyzer via clang-tidy covers this. See `BLOCKED.md`.

> **2026-11-23 (clang 21, thread-safety)** - the lint image now ships clang 21 (`clang++ --version` answers LLVM 21). `-Wthread-safety` is blocked: zero capability annotations in `sysmodule/source` and `tests/stubs` while 22 files use a mutex (`BLOCKED.md`, owner decision). Previous state unchanged: tidy-host 7 findings, `style check` rc=0, 49 suites pass.

> **2026-11-23 (clang-tidy findings by cause)** - `make tidy-host` is at 7 distinct findings (from 114, 17 at the previous commit): 2 in an untracked probe the owner must delete, 2 deliberate unity-build includes (`bugprone-suspicious-include`, see `BLOCKED.md`), 2 `clang-analyzer-unix.BlockInCriticalSection` and 1 `hicpp-move-const-arg` that originate in the test stubs (`BLOCKED.md`). The libc interposers of `tests/socket_tests.cpp` and `tests/dns_wrap_tests.cpp` are bound to their libc symbols with `__asm__` labels, so no parameter-name clash with system headers remains. `style check` rc=0, 49 host suites pass with coverage (rc=0); the bypass check also rejects `[[clang::suppress]]`, `gsl::suppress`, `__clang_analyzer__` guards and `analyzer_noreturn`. The pre-push proposal is in `hooks-proposal/pre-push-heavy-gates.sh`. The lint image also ships flawfinder, semgrep, zizmor and valgrind (not yet wired as gates, see [[Handoff-Gate-Placement]]).

> **2026-11-23 (clang-tidy config gate, ownership refactors)** - `docker compose run -T style check` rc=0 (now also validates `.clang-tidy`: required check families, header-filter surfaces, no excludes beyond the system stubs); 49 host suites pass with coverage (rc=0); `docker compose run build` (sysmodule + overlay) rc=0; `make tidy-host` (clang-tidy 21 over sysmodule, overlay, tests and headers) is at 114 distinct findings (from 1872, 640 and 239 over the day). Six unused overlay IPC wrappers removed. Not done: the remaining 114 findings, `-fanalyzer` FILE* ownership findings, `-Wthread-safety`, CodeQL helper scripts (`BLOCKED.md`), fuzzing, gate wiring ([[Handoff-Gate-Placement]]). Nothing run on a console.

> **2026-11-23 (sanitizers, clang-tidy)** - host suites pass under ASan+UBSan and ThreadSanitizer with 0 report; `style check`, cppcheck, tests and the devkitA64 build all rc=0; clang-tidy 21 (`make tidy-host`) at 640 distinct findings (from 1872), dominated by `pro-type-member-init`, `use-designated-initializers`, `avoid-pragma-once`, `use-scoped-lock`, `owning-memory`. Open: remaining clang-tidy categories, CodeQL helper scripts (`BLOCKED.md`), fuzzing, `-Wthread-safety`, gate wiring ([[Handoff-Gate-Placement]]).

> **2026-11-23 (cppcheck at zero)** - `docker compose run cppcheck` rc=0 (0 finding over sysmodule and overlay sources, rc=1 on a probe); 49 host suites pass, `style check` rc=0, `docker compose run build` rc=0. Next: full clang-tidy set, scan-build/`-fanalyzer`, sanitizers, fuzzing, placement of fast and heavy gates (see Handoff-Decisions).

> **2026-11-23 (strict warnings)** - host tests build with the strict warning set and `-Werror` (0 warning, 53 suites pass with coverage, surface gate 31 of 31 at 100 %); the sysmodule Makefile has no `-Wno-*` left and the devkitA64 build passes; the style gate rejects `-Wno-*`. Next: clang static analyzer, cppcheck, hardening flags, sanitizers, fuzzing of the parsers; hook placement proposal.

> **2026-11-23 (CodeQL at zero)** - local CodeQL (`docker compose run codeql`, suite `security-and-quality`) reports 0 alert after the config's `paths-ignore`; style, tests with coverage, surface gate (31 of 31 at 100 %) and the devkitA64 build pass. Clang-tidy rerun after the refactors: see Handoff-Changes. Nothing run on a console.

> **2026-11-22 (clang-tidy at zero)** - `docker compose run lint` rc=0 with no warning; `style check` rc=0 with the extended bypass check; tests with coverage rc=0 (surface gate 31 of 31 at 100 %); `docker compose run build` rc=0. Nothing run on a console. Open: 8 `// codeql[...]` suppression comments, wider clang-tidy scope (overlay, tests, headers, versioned `.clang-tidy`), warning flags with `-Werror`, cppcheck/analyzer, local CodeQL, sanitizers, fuzzing, hook placement proposal.

> **2026-11-22 (coverage surface)** - `scripts/check-coverage-surface.py` passes: 31 of 31 sources measured, 100 % of lines under the unit tests (49 suites, rc=0). `coverage-full-enforce` no longer masks integration failures. The integration run itself (needs Docker-in-Docker for LdnServer) was not executed here. Open: hook line for the owner, whole-tree style in CI, wider clang-tidy, extra type/security/memory checks.

> **2026-11-22 (documentation sweep committed)** - the source documentation, formatting and test renames are in the repository; the style gate is at zero, 49 suites pass and the build succeeds. Next: whole-tree style in CI, the coverage rule for code that unit tests cannot reach (integration tests or an error), then the extra static, security and memory checks.

> **2026-11-22 (style gate at zero)** - `scripts/style.py check` on the whole tree prints nothing (rc=0), including the new bypass check; 49 host test suites pass with coverage (rc=0) and `docker compose run build` (sysmodule + overlay) succeeds (rc=0). The documentation sweep of the sources is not committed yet. Open: whole-tree style in CI, a wider clang-tidy scope, the extra Python-side checks (types, inspections, security, memory, sanitizers) and the rule "anything not unit-testable must be covered by integration tests, else a coverage error". Nothing run on a console.

> **2026-11-22 (commit gate)** - the pre-commit hook runs the style gate on the staged C/C++ files (`style.py check <files>`); whole-tree CI enforcement waits for the Doxygen backlog (about 4400 lines) to reach zero, and the doc agents are paused by the API quota (resume after 15:30). Not yet done: a wider clang-tidy scope (overlay, tests, headers).
>
> **2026-11-22 (workflow security)** - GHCR login uses `GITHUB_TOKEN`, the badge secret is forwarded to the reusable workflow (actionlint clean). Unverified until the next CI run: package write access of `GITHUB_TOKEN`. `codeql.yml` still on `:latest`. The style gate no longer reports false parameter/return warnings (Doxygen HTML backend on); about 4400 real lines remain, and the root-owned files came from compose services running as root; they now run as the caller (verified: test and build leave 0 root files).
>
> **2026-11-22 (style ticket)** - `.clang-format`, `scripts/style.py` (`make style`) and the formatted tree are in place; the Doxygen completeness backlog (about 5400 warnings, mostly test cases and parameter/return tags) and the over-long test names are open, so `make style` is still red. Nothing run on a console.

> **2026-11-22 (coverage ticket)** - `ldn/ldn_icommunication.cpp`, `ldn/ldn_mitm_service.cpp`, `bsd/bsd_mitm_service.cpp`, `protocol/ryu_protocol.hpp` and `p2p/p2p_proxy_server.cpp` are at 100 % of their lines under host tests. All linked source files are at 100 % per line and per template instantiation. `main.cpp` is covered too (`test-main`). Nothing run on a console.

> **2026-11-21 (docs to wiki + agentic-backend discipline)** - the code repo
> branch `chore/post-audit-fixes` carries the migration: wiki layout and
> generator (`scripts/gen_docs.py`, `make docs`), tracked hooks (`hooks/`,
> `make hooks`, `make hooks-check`), `make workflow-lint`, compose `docs` service
> and the `COVERAGE` passthrough, the `.claude/` guard layer (hook-skip,
> test-deletion and flow-docs guards, five skills), the removal of the Astro
> site (`docs/*`, `docs.yml`, `Doxyfile`) and the GitHub Actions security
> hardening (SHA pinning, per-job `permissions`, untrusted input only through
> `env:`, checksum-verified `yq`, pinned `gcovr`, no `|| true` on gates,
> `workflow-lint.yml`). `make workflow-lint` passes on every workflow.
> Sysmodule and overlay code unchanged.
>
> Open, flagged for the owner: `build-container.yml` still uses the long-lived
> `PAT_PKG` secret; `_build-base.yml` is called without `secrets:` so the
> coverage-badge secret is probably unavailable; `codeql.yml` runs in the
> unpinned `:latest` dev container image; tracked leftovers
> (correction: `sysmodule/source/ldn/ldn_icommunication.cpp.bak` is untracked and git-ignored by `*.bak`, so not a repo leftover) and
> `.github/agents/bmd-custom-core-bmad-master.agent.md`. Not yet proven: the
> hooks on a real commit, the compose `docs` service, the `.gdbinit` claims in
> Technique-Debugging.
>
> **Coverage**: every instrumented file under `sysmodule/source/` is at 100 % line coverage in the host unit tests (last full run, 0 files below 100). The pre-commit gate (`scripts/check-coverage.py`) was not run by the agent (guard blocks it); the real pre-commit run is the proof. Production edits made for testability are listed in Handoff-Decisions; none validated on a console. Open findings: double state callback on handshake completion, tick-0 handshake timeout sentinel.
>
> **Correction on coverage scope**: 100 % applies to the 24 files the host tests measure. 48 files (23 418 lines, 20 `.cpp`) are not compiled by the host tests and are outside the gate; bringing them under measurement needs host stubs for libnx/Stratosphere and is the next coverage ticket. Doc reference generator: a maintained standard exists (`moxygen` 2.2.x, Doxygen XML to Markdown, per-class pages); `doxybook2` is archived. Switching would change the page layout from per-source-file to per-class, so it awaits the owner's decision.
>
> **Coverage ticket in progress**: `bsd/ephemeral_port_pool.cpp` is measured and at 100 % (67/67 lines) via the host Stratosphere stand-in `tests/stubs/stratosphere.hpp`. 47 files remain unmeasured; the standalone copy-tests (shared_state, ldn_state_machine, config_ipc_service, upnp, p2p_*) exercise no production code and are to be replaced.
>
> **Coverage ticket**: `ldn/ldn_node_mapper.cpp` also at 100 % (69/69). 46 files remain unmeasured. A latent out-of-bounds write on a server-supplied node id was fixed there (see Technique-Changelog).
>
> **Coverage ticket**: `ldn/ldn_network_timeout.cpp` at 100 % (40/40). 45 files remain unmeasured.
>
> **Coverage ticket**: `ldn/ldn_proxy_buffer.cpp` at 100 % (83/83); a real overwrite defect in its ring buffer was fixed (see Technique-Changelog). Unmeasured files: 44.
>
> **Coverage ticket**: `ldn/ldn_state_machine.cpp`, `ldn/ldn_shared_state.cpp`, `ldn/ldn_client_process_monitor.cpp`, `config/game_whitelist.cpp`, `ldn/ldn_config_service.cpp` and `config/config_ipc_service.cpp` at 100 % (see Technique-Changelog). Unmeasured `.cpp` files: 10 (`p2p/upnp_port_mapper`, `network/dns_wrap`, `bsd/proxy_socket`, `bsd/proxy_socket_manager`, `p2p/p2p_proxy_client`, `p2p/p2p_proxy_server`, `ldn/ldn_mitm_service`, `ldn/ldn_icommunication`, `bsd/bsd_mitm_service`, `main`); the earlier counts above were wrong.

> **Coverage ticket**: `p2p/p2p_proxy_server.cpp` at 100 % (662/662, see Technique-Changelog); defects fixed there, including a forged-source delivery to the host. Remaining unmeasured `.cpp` files: `ldn/ldn_mitm_service`, `ldn/ldn_icommunication`, `bsd/bsd_mitm_service`, `main`. Open ticket after those: lint, docstring and style gates equivalent to the reference project, and the move of the reference generator to moxygen (owner accepted per-class page names).

> **Coverage ticket**: `ldn/ldn_mitm_service.cpp` at 100 % (34/34, `test-ldn-mitm-service`); the host-build `Mutex` shim in `network/tcp_client.hpp` (heap overflow) is gone. Remaining below 100 %: `ldn/ldn_icommunication.cpp`, `bsd/bsd_mitm_service.cpp`, `main.cpp`.

> **Coverage ticket**: `ldn/ldn_icommunication.cpp` is now compiled and measured (`test-ldn-icommunication-real`, 83 tests): about 90 % of its lines, 113 still missed (unreachable-through-client cases, allocation-failure branches, error paths). Real defect fixed: the inactivity timeout relocked the non-recursive `g_active_service_mutex` (see Technique-Changelog). Still to do for 100 %: those lines, then `bsd/bsd_mitm_service.cpp` and `main.cpp`.

- 2026-11-24: PR #104 lint red on iservice.hpp:49 reproduced and fixed locally via `.clang-tidy` AllowedTypes; Test & Build runs once lint is green. Ticket-flow (tk alias host / owners / tk.yml) fix still awaits owner go.

- 2026-11-24: lint green on 3da3f24; Tests job failed at `docker compose pull` (lint image is build-only), fixed in `_build-base.yml`; awaiting the next run.

- 2026-11-24: CI integration-test build fixed (stub include paths); next: follow Tests & Coverage on the PR.

- 2026-11-24: integration flake (86/87 after a server restart) fixed in `tcp_check` / `wait-for-server.sh`, proven 3x 87/87 locally; next: follow Tests & Coverage on the PR (coverage step unverified: gcovr absent locally).

- 2026-11-24: ticket CI `tk.yml` installed; tickets are worked on `<type>/<ticket-id>` branches and CI decides review/done.

- 2026-11-24: ticket tk-9e6033 (branch fix/tk-9e6033-thread-safety): stub Mutex annotated; next: GUARDED_BY on shared members, then enable -Wthread-safety in the gate.

- tk-9e6033 in progress: -Wthread-safety pilot done on ldn_node_mapper; remaining 16 mutex-holding headers to convert with ryu::ScopedLock + RYU_GUARDED_BY.

- tk-9e6033 in progress: thread_safety.hpp tidy fix pushed; 16 headers still to convert.
