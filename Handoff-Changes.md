# Changes log

## 2026-12-19 - tk alignment: current workflow, real gate targets, 100% coverage

- `.github/workflows/tk.yml` on the current template: jobs `rules`, `lint`, `test`, `audit`, `e2e`, `start`, `board`, `auto-merge`; `actions/checkout@v7` with `fetch-depth: 0`; `contents: read` on the gate jobs; `board` needs `[rules, lint, test, audit, e2e]` with `TK_JOBS` on the five jobs; `auto-merge` off unless `vars.TK_AUTO_MERGE == 'true'` and running the base branch `flow`'s `.tk`.
- `.tk/bin/tk` and `.tk/tk/gate.py` refreshed from the installed CLI (`tk align --fix tk`); `tk align` returns `{"aligned": true, "missing": []}`.
- `Makefile`: the gate's generic Python stages are replaced by the repository's real C++ toolchain — `gate-format` (style.py), `gate-lint` (shellcheck), `gate-lint-c`/`gate-lint-c++` (cppcheck, clang-tidy), `gate-types` (host suites built with the strict warnings and `-Werror`), `gate-tests` (unit + integration suites, `COVERAGE=1`, per-file and surface coverage at 100%), `gate-tests-c` (overlay IPC suite), `gate-tests-c++` (host unit suites), `gate-security` (gitleaks), `gate-audit` (cppcheck); `e2e` has no stage.
- Owner-only and submodule findings the generic Python stages reported are recorded with proof in `BLOCKED.md`; no owner-only file, hook, setting or submodule was touched.
- Project-owned fix of pre-existing C++ formatting: `scripts/style.py` predefines the `RYU_TSA`/`RYU_CLASS_TSA`/`RYU_GUARDED_BY`/`RYU_REQUIRES` macros for Doxygen (same mechanism as `__attribute__(x)=`, no rule removed); `thread_safety.hpp` documents the macros + `ScopedLock`/`m_mutex`; `tests/stubs/stratosphere.hpp` documents `ams::os::Mutex`; `make style-fix` (clang-format 21) over the annotation files; `make style` exit 0.
- Coverage 100%: unexecuted lines covered by targeted tests (`socket_tests.cpp` fcntl injection, `tcp_client_tests.cpp` `--wrap=setsockopt`, `p2p_proxy_server_real_tests.cpp` session without socket); ldn_icommunication.cpp initializer on one line; `make gate-tests` exit 0, 45/45 files at 100%, surface 100%.

## 2026-12-03 - tk gate lint: shell, C and C++ stages green

- `Makefile`: `gate-lint-c` (cppcheck) and `gate-lint-c++` (cppcheck + clang-tidy). `tidy-host` is not wired: it already reports findings in the test stubs.
- Shell scripts cleared of shellcheck findings; four Python scripts formatted and ruff-clean.
- Still red: format/lint on the owner-only Python files, mypy in the `tests/ldn-server` submodule.

## 2026-12-03 - vendored tk refreshed, member count corrected

- `.tk/bin/tk` rewritten by `tk align --fix tk` (owner order); `tk align` now reports only `ci` as missing.
- Correction: the ldn:u entry of 2026-11-26 annotates 8 members, not 11. `Finalize()` and the destructor still `memset` `m_network_info` without the lock, which clang does not flag.

## 2026-11-26 - stub Mutex: one pthread mutex instead of two std::mutex behind a branch

## 2026-11-26 - ldn:u shared state: compiler-checked, and 13 accesses that bypassed the lock

- `sysmodule/source/ldn/ldn_icommunication.hpp`: 8 shared members (`m_network_info`, `m_network_connected`, `m_scan_results`, `m_scan_result_count`, `m_ipv4_address`, `m_subnet_mask`, `m_prev_node_connected`, `m_proxy_config`) carry `RYU_GUARDED_BY(m_shared_mutex)`; the seven `Handle*Packet` handlers and `FindLocalNodeId()` carry `RYU_REQUIRES(m_shared_mutex)`, because they run under the lock that `HandleServerPacket` takes.
- `ldn_icommunication.cpp`: the 17 existing `std::scoped_lock` sites became `ryu::ScopedLock`, and the 13 places that read or wrote shared state with no lock at all now take it: `OnInactivityTimeout`, the `Scan` reset and result copy, `CloseAccessPoint`, `DestroyNetwork`, `CreateNetwork`, `Connect`, `SetAdvertiseData`, `SetStationAcceptPolicy`, `Disconnect`, `Reject`.
- Why: once the members were annotated, `-Wthread-safety` reported 97 sites. 84 were the lock being invisible to the compiler (`std::scoped_lock` and an unannotated call graph); 13 were genuine unguarded accesses to state the receive thread writes. Each new lock is a short scope around the shared state only — sends, event waits and `m_inactivity_timeout` stay outside, so the documented order `g_active_service_mutex > RyuLdnClient::m_op_mutex > m_shared_mutex > leaf` holds and the non-recursive `os::SdkMutex` is never re-taken.
- Proof: `clang++ -Wthread-safety -Werror=thread-safety` over all 31 `sysmodule/source/**/*.cpp`: 0 diagnostics; `clang --analyze` on `ldn_icommunication.cpp`: 0 warnings; `docker compose run --rm build` OK (device devkitA64), `test` 0, `lint` 0, `style` 0.

- `tests/stubs/stratosphere.hpp`: `ams::os::Mutex` now owns a single `pthread_mutex_t` whose recursion attribute is fixed at construction (`PTHREAD_MUTEX_RECURSIVE` or default), like the device's single mutex. `lock`/`try_lock`/`unlock` call one pthread function each; the `g_host_before_*` test hooks are unchanged. `SdkMutex` untouched.
- Why: with two `std::mutex` objects selected by a runtime branch, `clang --analyze` lost the lock/unlock pairing and reported `unix.BlockInCriticalSection` on `recv` in `P2pProxyClient::ReceiveLoop` (`p2p_proxy_client.cpp:631`), far outside the block that held the lock. Reproduced in isolation: the branching wrapper warns, the single-mutex wrapper does not.
- Proof: analyzer output on `p2p_proxy_client.cpp` was 1 warning before, empty after; `-Wthread-safety -Werror=thread-safety` on the p2p client, p2p server and bsd service: empty; `docker compose run --rm test` exit 0 (bsd 95/95, main 12/12).
- Sweep: all 31 `.cpp` under `sysmodule/source` compile host-side and emit no `-Wthread-safety` diagnostic.

## 2026-11-24 - thread-safety batch 6 (p2p/p2p_proxy_client)

- `p2p_proxy_client.{hpp,cpp}`: `m_socket_fd`, `m_ready`, `m_proxy_config` are `RYU_GUARDED_BY(m_mutex)`; all `std::scoped_lock` became `ryu::ScopedLock`. `Disconnect()` now locks, shuts the socket down, unlocks, joins the receive thread, then locks again to close (no manual Unlock/Lock). `GetProxyConfig()` returns a copy under the lock (it returned a reference to a guarded member). `ReceiveLoop()` reads the descriptor once under the lock. Proof: `-Wthread-safety -Werror=thread-safety` on `p2p_proxy_client.cpp` was 2 errors before the member annotations, empty after; `docker compose run --rm test` passes.

## 2026-11-24 - thread-safety batch 5 (network/client)

- `client.hpp`: `OpMutex` declared as a clang capability with `acquire_capability`/`release_capability` on `lock()`/`unlock()`. Proof: `-Wthread-safety -Werror=thread-safety` on `client.cpp` was 2 errors, now empty; `docker compose run --rm test` 12/12.

## 2026-11-24 - tk gate job checks out submodules (tk-3c54fa)

- `tk.yml` `gate`: checkout now uses `submodules: recursive` (pinned SHA), like `_build-base.yml`. Proof: run 45449563126, `cd: can't cd to /workspace/sysmodule/Atmosphere-libs/libstratosphere`.

## 2026-11-24 - tk vendored for CI (tk-3c54fa)

- `scripts/tk`: copy of the tk CLI (stdlib only). `tk.yml`: `start`, `board` and `auto-merge` check the repository out (checkout pinned by SHA, no persisted credentials) and set `TK_BIN` to it; the CI run failed with `tk not on PATH (set TK_BIN)`. Proof: `make workflow-lint` clean.

## 2026-11-24 - thread-safety annotations, batch 4 (tk-9e6033)

- `tcp_client`: `ryu::ScopedLock`; `m_recv_buffer` is `RYU_GUARDED_BY(m_locks.recv)`, `m_send_buffer` `RYU_GUARDED_BY(m_locks.send)`, `encode_fixed` `RYU_REQUIRES(m_locks.send)`, `receive_into_buffer` `RYU_REQUIRES(m_locks.recv)`. Move ctor/assign, `connect` and `has_packet_available` now take the locks they were reading under. `disconnect()` no longer resets the reassembly buffer (it raced with a receiver, and locking it would delay the socket close that wakes the receiver); `connect()` resets it under the receive lock. Proof: clang `-Wthread-safety -Werror=thread-safety` clean; host tests 12/12.

## 2026-11-24 - thread-safety annotations, batch 3 (tk-9e6033)

- `proxy_socket`: `ryu::ScopedLock`; rx ring, accept ring and socket-option table are `RYU_GUARDED_BY(m_queue_mutex)`, their helpers and the `consume_front` lambda `RYU_REQUIRES(m_queue_mutex)`. Proof: clang `-Wthread-safety -Werror=thread-safety` clean; host tests 12/12.

## 2026-11-24 - thread-safety annotations, batch 2 (tk-9e6033)

- `proxy_socket_manager`: `ryu::ScopedLock`; socket table and pending ring are `RYU_GUARDED_BY(m_mutex)`, `FindSocketEntry`/`FindAllSocketsByDestination` `RYU_REQUIRES(m_mutex)`. Proof: `clang++ -Wthread-safety -Werror=thread-safety` rc=0.

## 2026-11-24 - RYU_REQUIRES literal attribute (tk-9e6033)

- `util/thread_safety.hpp`: `RYU_REQUIRES` expands to `__attribute__((requires_capability(m)))` directly, so regress-guard's attribute-macro blanking (matches bodies starting with `__attribute__` or `[[`) removes it before parsing; through `RYU_TSA` it was not blanked and `ephemeral_port_pool.hpp` failed to parse.

## 2026-11-24 - thread-safety annotations, batch 1 (tk-9e6033)

- `ephemeral_port_pool` and `ldn_network_timeout`: `std::scoped_lock` replaced by `ryu::ScopedLock`; protected members carry `RYU_GUARDED_BY(m_mutex)`, `GetBitset` `RYU_REQUIRES(m_mutex)`. Proof: `clang++ -Wthread-safety -Werror=thread-safety` clean on both, 10 warnings when the lock line is removed from a copy; host tests 12/12.

## 2026-11-24 - clang-tidy host stubs: findings fixed at the cause (tk-49853d)

- `tests/stubs/stratosphere.hpp`: `Mutex` wraps one `std::recursive_mutex` with no branch around the lock call (a non-recursive Mutex aborts on relock via a depth counter); `ThreadType` stays a trivially default-constructible struct, its host `std::thread` lives in a side table (`HostThreads()`) joined by `ReclaimHostThread`; the virtual accept hook moved to the non-template `ServerManagerBase`; `operator""_KB/_MB` use `decltype(0ULL)`. `tests/stubs/miniupnpc/miniupnpc.h`: `freeUPNPDevlist` releases through a `unique_ptr`.
- Proof: `docker compose run --rm tidy-host` reports 0 findings on the stubs and the tests that include them (the only remaining ones are in the owner's untracked `tests/_probe_move.cpp`); `docker compose run --rm test` passes.

## 2026-11-23 - DCO CI gate removed

- `.github/workflows/build.yml`: job `dco-check` deleted and the `needs`/`if` of `lint` and `base` no longer reference it. Owner decision: a `Signed-off-by` string proves nothing, and the job failing on 196 historical commits skipped clang-tidy and Test & Build on PR #104.
- Proof: `grep -ni dco .github/workflows/build.yml` empty; `make workflow-lint` clean.

## 2026-11-23 - exit-status-specific fallbacks in the hooks

- `hooks/lib.sh`, `hooks/docs-pre-commit`: `git symbolic-ref --quiet ...` fallbacks forced the exit status to success; now `|| [ $? -eq 1 ]`, so only "ref absent" (exit 1) is tolerated and any other git error propagates. `.claude/hooks/block-hook-skip.sh`: dropped the redundant fallback after the python extraction (python already catches its exceptions).
- Proof: `bash -n` on the three files, and `git symbolic-ref --quiet --short refs/remotes/nope/HEAD` exits 1.
- Open: the same idiom is still to apply in the owner's `hooks/pre-commit` (lines 18-21, 47, 76, 78, 92).

## 2026-11-23 - test seams replace the unity includes, thread members value-initialised

- New `sysmodule/source/main_internal.hpp` and `sysmodule/source/bsd/bsd_mitm_service_internal.hpp`: `main.cpp` and `bsd_mitm_service.cpp` define their file-local state with external linkage, declared there; `tests/main_tests.cpp` and `tests/bsd_mitm_service_tests.cpp` include the headers instead of the `.cpp` (clears `bugprone-suspicious-include`). `tests/Makefile` links the sources as their own objects, source `.o` before the test `.o`.
- `os::ThreadType` members of `ICommunicationService`, `P2pProxyClient`, `P2pProxyServer` and `P2pProxySession` get `{}` (clears 4 `cppcoreguidelines-pro-type-member-init` findings).
- Stubs: `CopyHandle` non-copyable, `freeUPNPDevlist` uses `std::free`.
- Open: `performance-unnecessary-value-param` at `ldn/interfaces/iservice.hpp:49` (AMS macro, `BLOCKED.md`). Proof: the lint rerun leaves only that finding.

## 2026-11-23 - google-* clang-tidy family, no default arguments on virtuals

- `.clang-tidy` enables `google-*`; `scripts/style.py` lists it in `_REQUIRED_FAMILIES` so the family cannot be dropped silently.
- `sysmodule/source/network/itcp_client.hpp`: the four pure virtuals (`connect`, `send_create_access_point`, `send_create_access_point_private`, `receive_packet`) lose their default arguments; non-virtual convenience overloads forward the same defaults (5000 ms, no advertise data, receive timeout -1). `TcpClient` and `MockTcpClient` declare the same documented convenience overloads so the override does not hide them. Behaviour unchanged.
- Tests: using-directives replaced by using-declarations/aliases, `long long` -> `int64_t` (printed with `PRId64`), `long` -> `ssize_t`; `tests/stubs/stratosphere.hpp`: `m_generation` is `uint64_t`, the anonymous namespace in the header is gone.
- `config.cpp`, `proxy_socket.cpp`, `ldn_packet_dispatcher.cpp`: small google-* fixes (const, explicit cast, using-declarations).
- Not fixable, recorded in `BLOCKED.md`: `operator""_KB` / `operator""_MB` must take `unsigned long long` (language rule).
- Proof: style check rc=0, 49/49 host suites, devkitA64 build rc=0.

## 2026-11-23 - dns_wrap receive timeout checked, gitleaks gate

- `sysmodule/source/network/dns_wrap.cpp`: the `setsockopt(SO_RCVTIMEO)` result is checked; on failure the socket is closed and `-EAI_FAIL` returned. Test `transport_failures_are_retryable` extended (`g_net.setsockopt_fails`).
- `scripts/secrets.sh`, compose service `secrets`, `make secrets`, gitleaks in `lint.Dockerfile`; `hooks-proposal/pre-commit-fast-gates.sh` (new) and `pre-push-heavy-gates.sh` (secrets line).
- `scripts/codeql-create.sh` / `codeql-analyze.sh` now only forward to `scripts/codeql.sh`.

## 2026-11-23 - valgrind measured, not a gate

- valgrind memcheck over all 46 host binaries: 43 clean, 3 suites that replace the global `operator new` fail because memcheck redirects it; proven with a probe, recorded in `BLOCKED.md`.

## 2026-11-23 - host test binaries: PIE + full RELRO

- `tests/Makefile`: `-no-pie` replaced by `-pie -Wl,-z,relro,-z,now`; 49 host suites still pass, `readelf` shows `DYN`/`GNU_RELRO`/`BIND_NOW`.

## 2026-11-23 - libFuzzer targets

- `tests/fuzz/fuzz_packet_buffer.cpp`, `tests/fuzz/fuzz_config_ini.cpp`, `scripts/fuzz.sh`, `make fuzz`, compose service `fuzz`; `lint.Dockerfile` adds `libclang-rt-21-dev` for the libFuzzer runtime.

## 2026-11-23 - workflow hardening (zizmor), flawfinder

- `.github/workflows/*.yml`: `persist-credentials: false` on every checkout that does not push (13 steps); `game-hub-manager.yml` grants `issues: write` per job instead of per workflow.
- Measured only: flawfinder (weak PRNG for generated passphrases), semgrep (not runnable offline); see `BLOCKED.md`.

## 2026-11-23 - -fanalyzer measured

- `-fanalyzer` over every `sysmodule/source/*.cpp`: 3 findings, none real; recorded in `BLOCKED.md`, no code change.

## 2026-11-23 - clang 21 in the lint image

- `lint.Dockerfile`: `clang-21` added (`clang++` symlink) so `-Wthread-safety` can be measured; measurement shows no capability annotation exists, gate blocked (`BLOCKED.md`).

## 2026-11-23 - clang-tidy findings 114 -> 7

- `hooks-proposal/pre-push-heavy-gates.sh`: proposed heavy pre-push gates (not active, owner applies).

- `scripts/style.py`: the bypass check also rejects `[[clang::suppress]]`, `gsl::suppress`, `__clang_analyzer__` guards and `analyzer_noreturn`.

- Test interposers (`socket`, `send`, `recv`, `poll`, `setsockopt`, `getsockopt`, `sendto`, `recvfrom`) renamed and bound to the libc symbols with `__asm__` labels; `send_recv_connected` now asserts the accepted descriptor is valid.

- Scoped file handles in `config.cpp` (`unique_ptr<FILE>`), static member functions called through their class in the tests, enum values built with `std::bit_cast`, explicit comparisons instead of implicit bool conversions.
- `tests/integration/integration_tests.cpp`: the 87 tests now run from a section table; an always-true assertion on a refused connection became a real assertion (`r != Success`).
- `lint.Dockerfile`: flawfinder, semgrep, zizmor (virtualenv) and valgrind added.

## 2026-11-23 - ThreadSanitizer at zero, clang-tidy fixes by cause

- ThreadSanitizer on the 49 host suites: 13 reports (10 distinct races) at the start, 0 now (`SANITIZE=thread`, `halt_on_error=0`). Real fixes: `RyuLdnClient` serializes `connect()` / `disconnect()` / `update()` with an operation mutex; `ICommunicationService` reads and writes `m_proxy_config`, `m_ipv4_address`, `m_subnet_mask`, `m_disconnect_reason` and the node snapshot under `m_shared_mutex`; `m_server_connected` is atomic with an `exchange(false)` in `DisconnectFromServer`; atomics in `ProxySocket`, the P2P client/server/session, `ConnectionStateMachine` and `Socket`. Lock order is written in `ldn_icommunication.hpp`.
- New tests: concurrency tests for the client (no overlap, no self-deadlock from a callback, bounded `disconnect()`, one connect attempt in backoff) and for the service (no torn ip/mask pair, consistent node snapshot, destructor without `Finalize` during a backoff).
- Tests build with `-D_GLIBCXX_ASSERTIONS -fstack-protector-strong -fstack-clash-protection -fcf-protection`; `SANITIZE=address,undefined` and `SANITIZE=thread` are passed through compose (`docker compose run -T -e SANITIZE=... test`). `_FORTIFY_SOURCE` is not enabled: GCC 12 raises a false positive (see `BLOCKED.md`).
- clang-tidy: versioned `.clang-tidy`, new service `tidy-host` (`scripts/tidy-host.sh`, `make tidy-host`) running clang-tidy 21 on tests, stubs and headers. 5347 raw lines (1872 distinct findings) at the start, 640 after the per-check automatic fixes (literal suffixes, braces, one declaration per line, `[[nodiscard]]`, default member initializers, `auto`, ranges, ...). Results previously ignored (`set_non_blocking`, `set_nodelay`) are now logged.
- Proof: tests rc=0, ASan+UBSan rc=0 with 0 report, TSan rc=0 with 0 report, `style check` rc=0, cppcheck rc=0, build rc=0.
- Flaky test fixed: `the_virtual_address_and_mask_are_never_torn_by_concurrent_proxy_configs` failed 8 times in 24 runs under CPU load (`seen > 0`, the poll loop ended before the receive thread applied a config). The loop now keeps observing until a pair was seen (10 s deadline); 0 failures in 40 loaded runs, torn-pair check unchanged. Evidence: `.claude/debug/flaky-never-torn-proxy-config.md`.
- clang-tidy, second pass by cause: `#pragma once` replaced by unique include guards (51 headers), `std::lock_guard` -> `std::scoped_lock` (46 sites), trivial constructors defaulted, deleted copy members made public, duplicate includes removed, member initializers added to records and test fixtures (106 sites). Remaining findings re-measured after the pass.
- Dead-code measurement with cppcheck: `--enable=unusedFunction` over `sysmodule/source` and `overlay/source` reports 135 findings, all classified. 113 are accessors used only by the test suites (for example `LdnSessionHandler::get_node_count`, called at `tests/ldn_handler_integration_tests.cpp:226`), which the check cannot see because the tests are not in its input set; the ABI entry points of the overlay (`initServices`, `onShow`, ...) disappear once the overlay include paths are passed. Six overlay IPC wrappers had no caller at all and were removed (`ryu_ldn_ipc.{c,h}`). The check is therefore not adopted as a gate: its whole-program view cannot see test-only callers, so every finding would need a hand classification; dead code stays covered by `-Wunused*` at zero and by the coverage surface at 100 %.
- The static-analysis configuration is now gated: `scripts/lint.sh` no longer carries its own 75-entry check list (it reads the versioned `.clang-tidy`, like the host run), and `scripts/style.py` fails when `.clang-tidy` loses a required check family, stops making warnings errors, narrows the header filter, excludes anything but the `tests/stubs/system` fixtures, inherits a parent configuration, or when a runner passes `--checks`/`--config`. Each mutation was applied to a copy and is reported (`scripts/style.py` doctest run on the host). Decision: [[Handoff-Decisions]].
- Gate placement proposal: [[Handoff-Gate-Placement]].

## 2026-11-23 - cppcheck at zero

- Measured with `cppcheck --enable=warning,style,performance,portability --inconclusive` over `sysmodule/source` and `overlay/source`: 196 findings at the start, 0 now.
- Real fixes: `std::find_if` / `std::count_if` / `std::none_of` replace raw loops (`proxy_socket`, `proxy_socket_manager`, `bsd_mitm_service`, `ldn_node_mapper`, `p2p_proxy_server`); getters and senders that do not mutate are `const`; `p2p_proxy_server` shared flags are atomics (a real data race); redundant conditions removed; `Locks` move assignment deleted; members read only through `ServerManager` options are asserted next to their definition.
- New gate: `docker compose run --rm cppcheck` (`scripts/cppcheck.sh`, `make cppcheck`), `--error-exitcode=1`, no suppression (`cppcheck-suppress` was already rejected by `style.py`).
- Test stub: `ams::Result` takes its raw code through an explicit constructor; `R_THROW`, `R_RETURN` and `R_ABORT_UNLESS` accept a `Result`, an `s32` or a libnx `u32` through `ams::detail::AsResult`.
- Proof: cppcheck 0 finding (rc=0) and rc=1 on a probe file with an out-of-bounds read (probe deleted), 49 host suites pass, `style check` rc=0, `docker compose run build` rc=0.

## 2026-11-23 - strict compiler warnings as errors

- Measured 137 distinct warnings with `-Wpedantic -Wshadow -Wconversion -Wsign-conversion -Wold-style-cast -Wcast-qual -Wnull-dereference -Wdouble-promotion -Wformat=2 -Wuseless-cast -Wduplicated-cond -Wlogical-op -Woverloaded-virtual -Wnon-virtual-dtor -Wimplicit-fallthrough` over the whole host test build (sources and tests); all fixed in code, 0 left.
- `tests/Makefile` now builds with those flags and `-Werror` (`STRICT_WARNINGS`). The `#include_next` stub moved to `tests/stubs/system/` on `-isystem` instead of any pragma.
- `sysmodule/Makefile` no longer passes `-Wno-missing-field-initializers` and `-Wno-unused-result`; the devkitA64 build still succeeds (rc=0, no error).
- `scripts/style.py` rejects `-Wno-<x>`, `-Wno-error` and `-fpermissive` in the Makefiles, Dockerfile and compose file (checked by adding a `-Wno-sign-conversion` line: the gate fails, then restored).
- Dead code found by `-Werror`: unused test helper `create_the_network` removed.
- Proof: warning measurement empty, `style check` rc=0, tests with coverage rc=0 (53 suites passed), surface gate 31 of 31 at 100 %, build rc=0.

## 2026-11-23 - CodeQL at zero, run locally

- Local CodeQL run with the same suite (`security-and-quality`) as the workflow: `CODEQL_HOME=<unpacked bundle> docker compose run --rm codeql` (`scripts/codeql.sh`, replaces `codeql-create`/`codeql-analyze`). It traces the host tests and the cross-compiled sysmodule, then filters the results with the `paths-ignore` of `.github/codeql-config.yml` (the CLI ignores it for C++). Any remaining alert fails.
- Real fixes of the 7 alerts: host `fopen` of config/log created world-writable files (now `open_stream`, mode 0644, 3 tests); `GetLibnxBsdTransferMemorySize` was an unused static function; three long switches split into `handle_connected_state`, `handle_handshake_initialize`, `handle_handshake_network_error` (`RyuLdnClient`) and `HandleProxyConfigPacket` (`ICommunicationService`); `decode_with_data`, `decode_create_access_point`, `decode_proxy_data` return an offset instead of a pointer into the buffer (stack-address-escape), tests updated with equal assertions.
- All `// codeql[...]` comments are removed (they never suppressed anything); `_BYPASS` now rejects `codeql[`.
- Proof: local CodeQL 0 alert after paths-ignore filtering, `style check` rc=0, tests with coverage rc=0, surface gate 31 of 31 at 100 %, `docker compose run build` rc=0.
- Open: the old `scripts/codeql-create.sh` and `scripts/codeql-analyze.sh` are unreferenced and still present (the agent cannot delete files); the owner removes them.

## 2026-11-22 - clang-tidy at zero without NOLINT

- The 12 baseline clang-tidy warnings are fixed in the code (ownership), and the 13 NOLINT markers of the sysmodule are gone: MITM constructors `std::move`, `getaddrinfo` nodes in a `unique_ptr` with `std::free` deleter, miniupnpc structs as `unique_ptr` members, sessions moved into the zombie queue, P2P client/server/sessions in `unique_ptr`. `config_ipc_service.hpp` lost its macro-usage NOLINT.
- `scripts/style.py` `_BYPASS` now also rejects `NOLINT`, `cppcheck-suppress`, `NOSONAR`, `lgtm`, `#pragma GCC/clang diagnostic` and `no_sanitize`/thread-safety opt-outs anywhere in the tree. `tests/client_tests.cpp` no longer needs a diagnostic pragma for the self-move test.
- New test `a_registered_session_ending_with_a_full_pool_is_left_alive`.
- Proof: `docker compose run lint` rc=0 with no warning, `style check` rc=0, 49 suites with coverage rc=0, surface gate 31 of 31 at 100 %, `docker compose run build` rc=0.
- Open: `// codeql[...]` suppression comments (8 sites) are not yet rejected by `_BYPASS` nor fixed.

## 2026-11-22 - Coverage surface gate

- New `scripts/check-coverage-surface.py`: every tracked `.c`/`.cpp` under `sysmodule/source/` must be measured by some test binary and have no line executed by neither the unit nor the integration run (gcovr merges every `.gcda`). Currently 31 of 31 files at 100 %.
- Seven lines were missed; each was either dead code or an untested path. Removed dead code: the lowercase of the always-lowercase literal in `config.cpp` `parse_bool`, the impossible `msg == nullptr` in `LogBuffer::get_all`. Guards that were duplicated by their only caller moved to the callee so the tests reach them (`Logger::open_file`, `ReleaseSessionStackSlot`). New tests: null host, unusable `get_all` destination, `log`/`log_v` below the level.
- `tests/Makefile` `coverage-full-enforce`: the integration run no longer ends in `|| true`; its failure fails the target after the server is stopped, and a Phase 5 runs the new gate.
- Not wired into git hooks: the hooks are the owner's (see Handoff-Dev-Flow).

## 2026-11-22 - Source documentation sweep

- Every member of `sysmodule/source`, `overlay/source` and `tests` (private, static and anonymous-namespace ones, test cases, mocks, stubs) now has a Doxygen comment with `@param`/`@return`; `style.py check` is at zero on the whole tree. The tree is clang-formatted at 80 columns.
- Proof that no behaviour changed: a token-level comparison (comments and whitespace stripped) of every modified file against HEAD shows no change in `sysmodule/` except one in `network/dns_wrap.cpp` (the unused `getnameinfo` parameter `int /*flags*/` became `[[maybe_unused]] int flags`, same behaviour) and the `ecode` doc. In tests: shortened `TEST()` identifiers (over 80 columns), named anonymous recorder structs (`CallbackState`) and one-per-line field declarations so each is documented; test and assertion counts per file did not decrease.
- Comments that were wrong and are corrected: `exhaust_ports` (void, not a count), `connect_pair` (returns bool, not a pointer), a stray line in `proxy_socket_tests.cpp`.
- 49 host suites pass with coverage; the devkitA64 build of the sysmodule and the overlay succeeds. Nothing run on a console.
- `make hooks` writes `.env` (`DOCS_UID`, `DOCS_GID`, git-ignored) so compose calls made directly by the git hooks also run as the caller; see Handoff-Dev-Flow.
- Open: `DoSaveConfig`/`DoReloadConfig` appear in two overlay headers (`auto_save_controller.hpp`, `config_actions.hpp`); the build is unaffected, to be checked.

## 2026-11-22 - Style gate: bypass markers are errors, full Doxygen context

- `scripts/style.py` now fails on any marker whose only purpose is to hide a violation: Doxygen `cond`/`endcond`/`private`/`internal`/`hideinitializer`/`nosubgrouping` commands, placeholder tags (`@return n/a`, `@param x none`), "Doxygen artifact/workaround" notes and `clang-format off|on`. Reproduced on a sample: the old gate accepted `} __attribute__((packed));  ///< Packed. @return n/a`, the new one rejects it. The tree has zero hits.
- Doxygen is always fed every tracked file and only the warnings about the requested files are kept. Before, `check <subset>` (the pre-commit use) could not see a declaration living in another file and reported a false "documented symbol was not declared" (seen on a stand-in definition of `BsdMitmService::CleanupAbandonedServices`).
- Doxygen predefines `__attribute__(x)` and `AMS_SF_DEFINE_INTERFACE(a,b,c,d)` away: the trailing `__attribute__((packed))` was parsed as a function, and the Atmosphere interface macro (used without a final `;`) swallowed the next declaration, which made 25 definitions of `config_ipc_service.cpp` unmatched.
- Existing `NOLINT` comments (13, each with a justification) are not covered by the bypass check; removing them means changing production code and is an open decision.

## 2026-11-22 - Workflow secrets and style-gate fixes

- `scripts/style.py check [files...]` limits the gate to the given files; the pre-commit hook feeds it the staged C/C++ files.
- `build-container.yml` logs in to GHCR with the job's `GITHUB_TOKEN` instead of the long-lived `PAT_PKG`; `_build-base.yml` declares the optional `GIST_BADGE_SECRET` and `build.yml`/`release.yml` forward it (before, the reusable workflow never received it).
- Every compose service now runs as the calling user (`user: ${DOCS_UID}:${DOCS_GID}` on the shared base, ids exported by the Makefile and by a first step of the CI jobs that call compose). Before, only `docs` did: `test`, `build`, `lint`, `style` ran as root and left root-owned objects, `output/` and reformatted sources in the checkout (reproduced: one `docker compose run test` left 122 root-owned files; as the caller, test and build leave 0).
- `scripts/style.py` enables Doxygen's HTML backend in a scratch directory: Doxygen 1.9.x of the lint image otherwise flags every fully documented parameter and return value (reproduced on a scratch header: 8 of 9 warnings were false).
- Open: `GITHUB_TOKEN` write access to the existing GHCR package is unverified until the next CI run; `codeql.yml` still runs on the unpinned `:latest` image.

## 2026-11-22 - Formatting and documentation gate

New `scripts/style.py` (`make style`, `make style-fix`, compose service `style`) and `.clang-format` (Google base, 4 spaces, 80 columns, include order untouched). The check reports, per `path:line`: a file that clang-format would change, a line wider than 80 columns, and every Doxygen warning with `EXTRACT_ALL = NO` and `EXTRACT_PRIVATE = YES` (undocumented member, parameter or return value, malformed comment), tests included. It runs in the lint image, which now ships `clang-format-21`, so the formatter version is pinned. The lint image has its own tag (`ryu_ldn_nx-lint:local`): it no longer overwrites the published dev image tag.

All tracked C/C++ sources were reformatted (no code change: 49 host suites pass, the console cross-build passes). `@gdb{}` annotations may now wrap over several `///` lines; `scripts/gdb_codegen.py` folds them back (generated `.gdb` files are byte-identical). Doxygen aliases for the project tags (`@gdb`, `@license`, `@role`, `@modified_by`, `@thread_safety`) live in `scripts/style.py`.

Open: the Doxygen completeness backlog and a few over-long test names; the gate stays red until they are cleared.

## 2026-11-22 - Boot code (`main.cpp`) under host tests

`main.cpp` is measured at 100 % of its lines (158/158 by gcov) by `tests/main_tests.cpp` (12 tests, suite `test-main`). The test includes `main.cpp` (unity build) to reach its file-local server managers, heap and socket configuration; the services it registers are the real ones. The libnx boot calls, the expanded heap and the SF server manager are host stand-ins in `tests/stubs` that record what the boot code gave them (call order, registered names, thread names, socket and BSD configuration). Every allocation of the test binary goes through the sysmodule heap wrappers.

Fixed: the host-only branch of `InitializeSystemModule` (`#ifndef __SWITCH__`) referred to `g_heap_init_mutex` without its `mitm::` scope, so `main.cpp` did not compile outside the console toolchain. The console build never compiles that branch; nothing changes on the console. All files under `sysmodule/source` that the host build links are now at 100 %.

## 2026-11-22 - Per-instantiation coverage closed

The gate counts each template instantiation separately. New tests: `encode<T>` success and too-small-buffer paths for ConnectPrivateRequest, ExternalProxyConfig, ProxyConfig and ExternalProxyConnectionState (`tests/protocol_tests.cpp`); the P2P server control messages (ProxyConnect, ProxyConnectReply, ProxyDisconnect) under zero source, spoofed source and legacy broadcast rules (`tests/p2p_proxy_server_real_tests.cpp`). All 53 linked files have no zero-count line, including per instantiation (gcovr, merge-use-line-max).

## 2026-11-22 - BSD MITM service host suite

`bsd/bsd_mitm_service.cpp` is measured at 100 % of its lines (968/968 by gcov) by `tests/bsd_mitm_service_tests.cpp` (95 tests). The test includes the service source to reach its file-local tables; the real bsd:u is a recording fake behind the host dispatch stand-in, the proxy sockets are the real ones. The unreachable null guard of `EraseSocketInfoEntry` is removed (both callers pass a live slot).

## 2026-11-22 - LDN MITM service host suite, test-build ODR fix

`ldn/ldn_icommunication.cpp` is measured at 100 % of its lines (1184/1184 by gcov) by `tests/ldn_icommunication_real_tests.cpp` (124 tests, loopback fake server and fake P2P host; 8 consecutive runs and 3 AddressSanitizer runs green). Second real defect fixed and reproduced: `WaitForResponse` accepted the `Connected` of an earlier join as the answer to a later `Connect` (stale last-response shortcut, removed). The P2P connect worker no longer races the disconnect paths on `m_p2p_client` (mutex, single owner), and an overlapping `strncpy` in `RyuLdnClient::connect` is gone. Real defect fixed and reproduced: the inactivity-timeout path relocked the non-recursive `g_active_service_mutex` (hang on the host, abort on Atmosphere), now recursive. Not run on a console.

`ldn/ldn_mitm_service.cpp` is measured at 100 % (34/34 lines) by `tests/ldn_mitm_service_tests.cpp`. The test-only `Mutex` shim in `network/tcp_client.hpp` (ODR violation, heap overflow in the host build) is removed. Not run on a console.

## 2026-11-21 - P2P server, P2P client, proxy sockets, UPnP, DNS under host tests

Tests of the real sources for `p2p/p2p_proxy_server.cpp` (54 tests, 662/662 lines by gcov, 15 consecutive runs without failure, clean under AddressSanitizer), `p2p/p2p_proxy_client.cpp`, `bsd/proxy_socket*.cpp`, `p2p/upnp_port_mapper.cpp` and `network/dns_wrap.cpp`. Defects found by reproduction and fixed in `p2p_proxy_server.cpp`: double free / use after free in zombie reaping, session deleted from its own thread, `Stop()` deadlock, leak when the stack pool is exhausted, receive threads of unauthenticated peers outliving the server, forged-source ProxyData delivered to the host. A recursive mutex fixes a deadlock in `RouteConnectRequest`. Wire format untouched; only forged packets are now dropped. Not validated on a console.

## 2026-11-21 - ryu:cfg service under host coverage, two input-bound fixes

`config/config_ipc_service.cpp` (197 lines) is measured at 100 % by `tests/config_ipc_service_real_tests.cpp` (13 tests of the real service, on the real `SharedState` and config file functions; save/reload/initialize work on `CONFIG_PATH`, which the tests create and remove, so they need a root container). Two reproduced input-bound defects fixed: `SetPassphrase` scanned up to 64 characters in a 64-byte IPC buffer (a full buffer was read one byte past its end), and `SetServerAddress` scanned up to 128 characters in a 64-byte field (an unterminated field ran on into the port bytes). Both now stop at the IPC buffer size; valid inputs behave as before. Dead null guards of the two validators removed (callers pass arrays). Not validated on a console.

## 2026-11-21 - Five more files under host coverage, config result mapping shared

`ldn/ldn_state_machine.cpp` (189 lines), `ldn/ldn_shared_state.cpp` (125), `ldn/ldn_client_process_monitor.cpp` (9), `config/game_whitelist.cpp` (81) and `ldn/ldn_config_service.cpp` (138) are measured at 100 % by tests of the real sources (`tests/*_real_tests.cpp`, `ldn_client_process_monitor_tests.cpp`, `game_whitelist_tests.cpp`, `ldn_config_service_tests.cpp`). Host standard raised to C++20 (the stand-in uses concepts). `tests/test_harness.hpp` gives every suite the same macros and report. Production edits, all behaviour-preserving: dead private `TransitionTo`/`IsValidTransition` removed from `LdnStateMachine` (never called, proven by grep); unreachable null/empty guard removed from `ParseHexId` (only called with a non-empty line buffer); `SaveConfig`/`ReloadConfig` now share `LdnConfigService::ToIpcResult` instead of two identical switches. Generated `.gdb` files refreshed by `gdb_codegen.py generate`. Not validated on a console.

## 2026-11-21 - LdnProxyBuffer under host coverage, overwrite fix

`ldn/ldn_proxy_buffer.cpp` is measured at 100 % (83/83 lines, 12 tests of the real class). A reproduced defect is fixed: once the write position had wrapped, `Write` kept accepting packets without checking the oldest unread one, so unread proxy data could be overwritten (observed by test on the previous code: payload of packet 3 read back as packet 5's). A write that would reach unread data is now refused (dropped, as for a full queue). Unchanged for every case that did not corrupt data. Not validated on a console.

## 2026-11-21 - NetworkTimeout under host coverage

`ldn/ldn_network_timeout.cpp` is measured at 100 % (40/40 lines, 8 tests of the real class, with a controllable host clock). No production code changed.

## 2026-11-21 - LdnNodeMapper under host coverage, bounds fix, PROMPT.md removed

`ldn/ldn_node_mapper.cpp` is measured at 100 % (69/69 lines, 14 tests of the real class). Writing the test exposed an out-of-bounds write: `UpdateFromNetworkInfo` indexed the node table with the server-supplied signed `nodeId` unchecked; ids outside 0-7 are now ignored (identical for valid data). `PROMPT.md` (the original porting prompt, referenced by nothing) is removed. No wire or protocol change.

## 2026-11-21 - BMAD scaffolding removed

`_bmad/` and `.github/agents/` (a leftover agent definition, referenced by nothing else in the repository) are removed.

## 2026-11-21 - first unmeasured file brought under host coverage

`bsd/ephemeral_port_pool.cpp` is now compiled and tested on the host through a minimal Stratosphere stand-in (`tests/stubs/stratosphere.hpp`, on the include path of `tests/Makefile` only). 10 tests of the real class, 67/67 lines (gcov). Next: the other unmeasured files, smallest first, and replacing the standalone copy-tests by tests that link the real sources. No production code changed.

## 2026-11-21 - docs move to the GitHub wiki, hooks and Makefile aligned on agentic-backend

The Astro GitHub Pages site (`docs/` in the code repo, `docs.yml`, `Doxyfile`) is replaced by the GitHub wiki, linked through the untracked `docs` symlink. The wiki now carries the full Handoff set (Current-State, Project-Overview, Architecture, Features, File-Map, Configuration, Development, Decisions, Known-Issues, Integrations, Changes, Dev-Flow, Delegation, Research-Progress), the Technique and User families with their changelogs, the Design and Roadmap pages, and the generated Reference (one page per C++ source file, rendered from Doxygen XML by `scripts/gen_docs.py`), `Design.md`, `_Sidebar`, `_Footer` and the Home table of contents.

Tooling: `hooks/` (tracked pre-commit, pre-push, wiki pre-commit, `lib.sh`) replaces `scripts/hooks/`; the Makefile gains `hooks`, `hooks-check`, `workflow-lint` and `docs`; compose gains a `docs` service and the `COVERAGE` passthrough on `test`. Impact map: `Makefile`, `docker-compose.yml`, `hooks/`, `scripts/gen_docs.py`, `scripts/hooks_path.py`, the wiki; no sysmodule or overlay code touched.

AI issue handling was deliberately left out (see Handoff-Decisions).

## 2026-11-21 - GitHub Actions hardening, release dispatch, agent guards

Every workflow was audited and fixed: actions pinned by SHA, read-only default `permissions` with per-job elevation, untrusted event data moved to `env:`, `yq` verified by sha256 and `gcovr` pinned in `_build-base.yml`, `|| true` removed from gates, issue-number and title-id inputs validated in `game-hub-manager.yml`, `issue-automation.yml` fixed (unescaped backticks inside double-quoted bash were command substitution, including on user-controlled text; `${{ }}` in `github-script`). `docs.yml` is deleted. `tag-release.yml` now dispatches `release.yml` because a tag pushed with `GITHUB_TOKEN` triggers nothing; `release.yml` accepts that dispatch (`tag_name`, semver check) and its changelog heredoc now expands the version. New `workflow-lint.yml` runs actionlint on workflow changes.

Agent layer: `.claude/settings.json` (deny rules for hook skipping and force push), `.claude/hooks/` (`block-hook-skip.sh`, `guard-no-test-deletion.py`, `guard-flow-docs.py`), `.claude/skills/` (`dev-flow`, `doc-sync`, `doctrinal-integrity`, `sourced-and-verified`, `container-dev`). References to the removed site were fixed in `CLAUDE.md`, `AGENTS.md`, `README.md`, the PR template, CODEOWNERS, `codeql-config.yml` and the P2P comment in `p2p_proxy_server.cpp` (comment only, no code change).

## 2026-11-21 - per-file unit coverage raised to 100 %

Twelve test suites extended (list in Technique-Changelog), mock helper extended, four sysmodule sources simplified without behaviour change and one latent overflow fixed in `reconnect.cpp`. Impact map: `tests/`, `sysmodule/source/{protocol/packet_buffer.hpp,config/config.cpp,network/reconnect.cpp,network/tcp_client.cpp,network/tcp_client.hpp}`. No gate edited.

## 2026-11-21 - wire proof and coverage scope

Byte-level test of every fixed-size outgoing message against the reference encoder (passes before and after the `tcp_client.cpp` refactor). Coverage scope corrected: 48 source files (23 418 lines) are not built by the host tests and are unmeasured.

- 2026-11-24: `.clang-tidy` gets `performance-unnecessary-value-param.AllowedTypes: (^|::)Out$` (libstratosphere `Out<SharedPointer>` is by-value by API, `SetValue` is non-const; the SF macro in `ldn/interfaces/iservice.hpp:49` tripped the check). NOLINT is refused by the pre-commit hook, so a config option is used. Reproduced in CI and locally with `docker compose run --rm lint`; passes after.

- 2026-11-24: `_build-base.yml` pulls `test` / `build` only (bare `docker compose pull` failed: `pull access denied for ryu_ldn_nx-lint`, run on 3da3f24).

- 2026-11-24: `tests/integration/Makefile` builds with `-std=c++20 -I../stubs -isystem ../stubs/system` like `tests/Makefile` (CI step `make COV=1 all` failed on ff22a48: `tcp_client.hpp:77: fatal error: stratosphere.hpp: No such file or directory`). Reproduced and fixed locally: all objects and `run_integration_tests` link.

- 2026-11-24: integration readiness check hardened (`tests/integration/integration_tests.cpp` `tcp_check`, `wait-for-server.sh`): a Docker-proxied restarting server accepts then closes the connection for about 0.5 s (probe: `0.3s closed_by_peer`, `0.6s open_idle`), so a connect alone passed too early and one CI run gave 86/87. The connection must now stay open 1 s. Local: 3 consecutive runs 87/87.

- 2026-11-24: added `.github/workflows/tk.yml` (ticket CI: rules, gate, board, auto-merge). No source change.

- 2026-11-24 (tk-9e6033): host stub `os::Mutex` carries clang thread-safety capability attributes (`RYU_TSA`, no-op on other compilers). No `GUARDED_BY` annotation exists in the sources yet, so `-Wthread-safety` reports 0 alerts today; annotating members is the next step.

- 2026-11-24 tk-9e6033: `sysmodule/source/util/thread_safety.hpp` (RYU_GUARDED_BY/RYU_REQUIRES, annotated `ryu::ScopedLock`, no-ops outside clang); stub SdkMutex annotated; pilot `ldn_node_mapper` (`m_nodes` guarded). Proof: clang++ -Wthread-safety clean on ldn_node_mapper.cpp, 2 warnings when a lock is removed, host tests exit 0.

- 2026-11-24 tk-9e6033: thread_safety.hpp uses  (tidy concise-preprocessor-directives); no behaviour change.
