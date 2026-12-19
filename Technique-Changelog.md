# Technical changelog

## 2026-12-19 - tk gate wired on the C++ toolchain

- `Makefile` targets `gate-format`, `gate-lint`, `gate-types`, `gate-tests{,-c,-c++}`, `gate-security`, `gate-audit`: the generic Python stages (ruff, mypy, pytest, bandit) no longer judge this C++ repository's owner-only tooling or submodules.
- Coverage threshold: 100% per file (`check-coverage.py --min 100`) and surface 100% (`check-coverage-surface.py --min 100`) over the unit + integration suites, raised from the old 80% gate; a line the unit tests cannot reach must be covered by the integration tests.
- Workflow `tk.yml` = current template (jobs rules/lint/test/audit/e2e/start/board/auto-merge, `.tk` from the repo, `contents: read` for gates, auto-merge on `vars.TK_AUTO_MERGE` with the flow branch's tk).
- Project-owned fix of pre-existing C++ formatting: `scripts/style.py` predefines the `RYU_TSA`/`RYU_CLASS_TSA`/`RYU_GUARDED_BY`/`RYU_REQUIRES` macros for Doxygen (same mechanism as `__attribute__(x)=`, no rule removed); `thread_safety.hpp` documents the macros + `ScopedLock`/`m_mutex`; `tests/stubs/stratosphere.hpp` documents `ams::os::Mutex`; `make style-fix` (clang-format 21) over the annotation files; `make style` exit 0.
- Coverage 100%: missing lines covered by targeted tests (`socket_tests.cpp` fcntl injection, `tcp_client_tests.cpp` `--wrap=setsockopt`, `p2p_proxy_server_real_tests.cpp` session without socket); ldn_icommunication.cpp initializer on one line; `make gate-tests` exit 0, 45/45 files at 100%, surface 100%.

## 2026-12-03 - gate lint targets

- New `make gate-lint-c` / `gate-lint-c++`; shellcheck clean.

## 2026-12-03 - vendored tk refreshed

- The CI copy of tk matches the current CLI.

## 2026-11-26 - host Mutex stub modelled like the device

## 2026-11-26 - ldn:u shared state guarded by the compiler

- `-Wthread-safety` now covers the whole LDN service: `m_shared_mutex` guards 8 members, the packet handlers declare the requirement instead of relying on a lock the compiler could not see. A future access without the lock fails the host check.

- One backing mutex with a recursion attribute, so the analyzer sees one pthread lock/unlock pair. The stub is closer to `os::Mutex` (one object, a recursion flag) than the previous two-object dispatch.

## 2026-11-24 - P2pProxyClient annotated for -Wthread-safety

- `GetProxyConfig()` returns by value (callers use `.field` or `const auto&`, both unchanged). The descriptor is closed only after the receive thread is joined.

## 2026-11-24 - OpMutex annotated for -Wthread-safety

- Annotations only (no-op on GCC); no behaviour change.

## 2026-11-24 - tk gate checkout with submodules

- The gate builds the test image, which needs `sysmodule/Atmosphere-libs`. No device behaviour change.

## 2026-11-24 - tk CLI vendored in scripts/

- The ticket CI no longer depends on a tk installed on the runner. No device behaviour change.

## 2026-11-24 - -Wthread-safety on TcpClient

- clang checks both buffers against their lock. The unlocked reset in `disconnect()` was a real race with `receive_packet`; the reset now lives in `connect()`.

## 2026-11-24 - -Wthread-safety on ProxySocket

- clang now checks every access to the receive/accept queues and option table against `m_queue_mutex`. No device behaviour change.

## 2026-11-24 - -Wthread-safety on ProxySocketManager

- The recursive manager mutex is now checked by clang: unlocked access to the socket table or pending ring fails the clang build. No device behaviour change.

## 2026-11-24 - attribute macros must expand to a literal attribute

- A repo attribute macro must be defined as `__attribute__`/`[[...]]` itself, not through another macro, or the regress-guard parser sees a syntax error.

## 2026-11-24 - -Wthread-safety on two more classes

- `ryu::ScopedLock` (util/thread_safety.hpp) now guards `EphemeralPortPool` and `NetworkTimeout`; members are `RYU_GUARDED_BY`, so an unlocked access fails the clang build. No behaviour change on device (macros expand to nothing under GCC).

## 2026-11-24 - clang-analyzer BlockInCriticalSection on the stub Mutex

- Cause proved with minimal probes (LLVM 21.1.8 of the lint image): a lock class whose `lock()`/`unlock()` call the mutex under an `if` (the recursive branch) makes the analyzer believe the lock stays held, so any `recv()` after it in a loop is reported; with the call outside any branch there is 0 alert. `std::scoped_lock` vs `ryu::ScopedLock` made no difference. Fix: one `std::recursive_mutex`, non-recursive relock detected by a depth counter.
- `ThreadType` must keep `{}`-free members to stay trivial like the kernel struct, so the host thread is kept in a side table rather than a `new`ed `std::thread` (`cppcoreguidelines-owning-memory`). A template class cannot declare a virtual (`portability-template-virtual-member-function`): the hook sits in a non-template base.

## 2026-11-23 - no DCO gate

- The sign-off check re-verified a text line anyone can write, and as a `needs` of `lint` and `base` its failure silenced the real checks (clang-tidy, tests). The real gates are the lint and the tests; `git commit -s` stays a habit, not a CI gate.

## 2026-11-23 - exit-status-specific fallbacks in the hooks

- A blanket fallback inside a command substitution hides every failure of the command, not just the expected one. `git symbolic-ref --quiet` documents exit 1 for "not a symbolic ref", so `|| [ $? -eq 1 ]` keeps that case and lets exit 128 (not a repository, corrupt ref) abort under `set -e`.

## 2026-11-23 - test seam instead of a unity build

- A test that includes a `.cpp` compiles it into the test object and hides the real link; with an `*_internal.hpp` header the source is its own translation unit and the test reaches its state through `extern` declarations. Link order matters: the source `.o` goes before the test `.o` so static initialisers run in the same order as on the console.
- `os::ThreadType` is a C struct: without `{}` a constructor leaves it indeterminate until the thread is created; the default member initialiser zeroes it for every constructor.

## 2026-11-23 - default arguments on virtual functions

- A default argument is bound to the static type of the call, not to the dynamic one, so an override that repeats or changes it behaves differently through a base reference (google-default-arguments). The interface now has one pure virtual per operation and non-virtual overloads that forward the defaults; derived classes re-declare the convenience overloads explicitly because an override hides every base overload of the same name (a `using` declaration works but Doxygen cannot document it).
- User-defined literal operators must take `unsigned long long`; google-runtime-int flags that signature and cannot be satisfied.

## 2026-11-23 - unchecked receive timeout in the DNS resolver

- Without `SO_RCVTIMEO` the resolver's `recvfrom()` blocks until a reply arrives, and a lost UDP datagram never ends the wait. A `setsockopt` failure used to be ignored; it now aborts the lookup with `-EAI_FAIL` (the same code as a failed `socket()`), so the caller sees a failed resolution instead of a hung thread. The success path is unchanged.
- gitleaks 8.30.1 (archive checksum verified at image build) scans the whole history through `docker compose run --rm secrets`.

## 2026-11-23 - valgrind memcheck and a replaced operator new

- memcheck redirects `operator new`/`delete` in every loaded object, including the executable. A probe defining its own `operator new` reports 1 call directly and 0 under valgrind, so the three suites that own the allocator (main_tests, ldn_icommunication_real_tests, p2p_proxy_server_real_tests) cannot be judged by it: counters stay at zero and injected allocation failures never fire. ASan/LSan/UBSan keep the program's allocator and pass on all 49 suites, so they remain the memory gate.

## 2026-11-23 - PIE and RELRO for the host test binaries

- The suites used to link `-no-pie`; they now link as a position-independent executable with full RELRO and eager binding. The libc interposers (socket, send/recv, sendto/recvfrom) keep taking effect: a suite that expects an injected failure would fail loudly if they did not, and all 49 suites pass.

## 2026-11-23 - fuzzing the protocol and INI parsers

- Two libFuzzer targets run under ASan+UBSan with clang 21: arbitrary bytes split into arbitrary recv() chunks through `PacketBuffer` (peek, extract, resync), and arbitrary file content through `load_config`. 60 s each: 13.7 M and 0.9 M executions, no crash.
- The whitelist loader is not fuzzed: `LoadWhitelist` latches its result per process, so a libFuzzer loop would only exercise one load; its chunk/line parsing is covered by `tests/game_whitelist_tests.cpp`.

## 2026-11-23 - zizmor findings 52 -> 5

- Checkouts no longer persist the token in `.git/config` except in the three jobs that `git push` (`issue-automation.yml`, `submodule-updater.yml`, `tag-release.yml`). Remaining: floating `latest` CI image in `codeql.yml`, `issue_comment` trigger.
- flawfinder level >= 3: `srand(time)`/`rand()` build the `Ryujinx-xxxxxxxx` passphrase in three places; fix proposed in `BLOCKED.md` (`randomGet` / `getrandom`), not applied.

## 2026-11-23 - -fanalyzer measurement

- GCC `-fanalyzer` (C++) reports `config.hpp:332` leaks of `open_stream()` although a `unique_ptr<FILE>` owns the result (still reported with a named `fclose` functor deleter, so not a deleter-visibility issue) and a NULL `this` on a captureless lambda call stub at `ldn_icommunication.cpp:3201`. Not wired as a gate.

## 2026-11-23 - lint image: clang 21

- `lint.Dockerfile` installs `clang-21` next to clang-tidy 21 and clang-format 21 and links `/usr/local/bin/clang++`. `-Wthread-safety` has nothing to check: no `GUARDED_BY`/`REQUIRES`/`ACQUIRE`/capability anywhere in `sysmodule/source` or `tests/stubs`.

## 2026-11-23 - clang-tidy cleanup

- `scripts/style.py` `_BYPASS`: analyzer suppression attributes added.

- `config/config.cpp`: INI file handles owned by `std::unique_ptr<FILE, deleter>`.
- `ldn/ldn_icommunication.hpp`: scalar members grouped by size (padding); `ldn_state_machine.hpp`: defaulted destructor; `p2p/p2p_proxy_server.*`: constant socket descriptor.
- `lint.Dockerfile`: analyser virtualenv (`/opt/analysers`) with flawfinder, semgrep, zizmor; valgrind from apt.

## 2026-11-23 - concurrency fixes and clang-tidy pass

- `network/client.{hpp,cpp}`: `OpMutex` (non-movable wrapper around `ams::os::Mutex`) taken by `connect()`, `disconnect()` and `update()`; `send_*`, getters and move operations never take it.
- `ldn/ldn_icommunication.{hpp,cpp}`: `m_shared_mutex` extended to every reader and writer of the proxy configuration, virtual address, disconnect reason and node snapshot; atomic `m_server_connected`. Lock order: `g_active_service_mutex` > `RyuLdnClient::m_op_mutex` > `m_shared_mutex` > leaf locks.
- Atomics in `bsd/proxy_socket.hpp`, `p2p/*`, `network/connection_state.*`, `network/socket.*`; `ReadBe16` helper in `dns_wrap.cpp`.
- Include guards named from the repo-relative path (`SYSMODULE_SOURCE_PROTOCOL_TYPES_HPP_`) in place of `#pragma once` (`portability-avoid-pragma-once`); `modernize-use-scoped-lock`, `modernize-use-equals-default`, `modernize-use-equals-delete`, `readability-duplicate-include`, `cppcoreguidelines-pro-type-member-init` applied tree-wide; build and 49 suites green.
- tests: the proxy-config tear test polls until the first pair is observed (bounded) instead of stopping with the sender; wire-format and fixture records are value-initialized at the declaration.
- clang-tidy automatic fixes across `sysmodule/source`, `tests`, `tests/stubs`; `[[nodiscard]]` results handled in `socket.cpp` and `tcp_client.cpp`.
- Tooling: `.clang-tidy`, `scripts/tidy-host.sh`, compose service `tidy-host`, `make tidy-host`, `SANITIZE` variable on the `test` service.
- Tooling: one check list only. `scripts/lint.sh` drops its 75-entry copy and reads the versioned `.clang-tidy`; `scripts/style.py` gains `config_violations()`, which fails the style gate if that file loses a family, stops turning warnings into errors, narrows the header filter, excludes a product path, inherits a parent configuration, or if a runner passes `--checks`/`--config`.
- Dead code removed from the overlay IPC wrapper (`overlay/source/ryu_ldn_ipc.{c,h}`): `ryuLdnIsServiceActive`, `ryuLdnGetLastRtt`, `ryuLdnForceReconnect`, `ryuLdnGetActiveProcessId`, `ryuLdnSetServerAddress`, `ryuLdnStateToString` had no caller anywhere in the tree (`git grep` over every source, header and test). The matching `ryu:cfg` commands stay served by the sysmodule; only the unused client wrappers go.

## 2026-11-23 - cppcheck gate

- Source: STL algorithms instead of raw search loops, `const` on non-mutating members, atomics for the P2P server flags shared between threads, `Locks& operator=(Locks&&) = delete`.
- Tooling: `scripts/cppcheck.sh`, compose service `cppcheck`, `make cppcheck`; the gate fails on any finding.
- Test stubs: explicit `Result(std::uint32_t)`, `ams::detail::AsResult` behind `R_THROW` / `R_RETURN` / `R_ABORT_UNLESS`.

## 2026-11-23 - strict warnings gate

- Source fixes: sign conversions at the `TimeSpan`/tick boundaries (`proxy_socket.cpp`, `ldn_network_timeout.cpp`), `vsnprintf` remaining size in `debug/log.cpp`, `IsWouldBlock` helper in `network/socket.cpp`, redundant casts dropped, `std::move` of the session copy in `main.cpp`. Switch-visible behaviour unchanged by construction; the cross build passes, nothing run on a console.
- Test stubs: `MAKERESULT` no longer casts (same as the SDK macro), `TimeSpan::FromMilliSeconds` takes `s64`, `netdb.h` stub under `stubs/system` (`-isystem`).
- Build: `tests/Makefile` `STRICT_WARNINGS` + `-Werror`; `sysmodule/Makefile` global `-Wno-*` removed.

## 2026-11-23 - CodeQL local gate and its fixes

- `scripts/codeql.sh` + compose service `codeql`: database over `make -C tests COVERAGE=1 test` and the sysmodule build, `security-and-quality`, SARIF filtered by the config `paths-ignore`, exit 1 on any result. The bundle is mounted read-only from `CODEQL_HOME`; npdm is generated before tracing (tracer breaks npdmtool).
- `config.hpp`: host-only `open_stream(path, flags, mode)` (`open` with 0644 then `fdopen`), used by `save_config` and `Logger` host branches. Switch code paths untouched.
- Protocol decoders `decode_with_data`/`decode_create_access_point`/`decode_proxy_data` now give `extra_offset`/`advertise_offset`/`data_offset` (no pointer escapes through an out-parameter). Wire format unchanged; none has a production caller.
- Switch-visible behaviour is unchanged by construction (case bodies moved verbatim into methods); nothing run on a console.

## 2026-11-22 - Ownership instead of NOLINT

- `dns_wrap.cpp`: `StoragePtr = unique_ptr<AddrinfoStorage, void (*)(void*)>` with `&std::free`; `__wrap_freeaddrinfo` re-wraps the list node. The C ABI still receives one malloc'd block per node, freed by a single `free`.
- `upnp_port_mapper`: `unique_ptr` members, constructor `noexcept` (no exceptions on the console build). `p2p_proxy_server`: zombie queue holds `unique_ptr`; when the pool is full the session is deliberately kept alive through a named `release()`. `bsd_mitm_service`: `RegisterClient` takes ownership of the transfer-memory handle then `Detach()`es it.
- `style.py` `_BYPASS` extended (NOLINT family, cppcheck-suppress, NOSONAR, lgtm, diagnostic pragmas, sanitizer/thread-safety opt-outs). No behaviour change intended on a Switch; nothing run on a console.


## 2026-11-22 - Coverage surface gate

- `scripts/check-coverage-surface.py` lists tracked sources with `git ls-files` and compares them with the gcovr JSON of everything instrumented: an unmeasured file or a zero-count line is an error, there is no exemption list.
- `p2p_proxy_server.cpp`: the destructor releases its stack slot unconditionally (release ignores -1). `debug/log.cpp`: `output_message` calls `open_file()` unconditionally (idempotent). `config.cpp`: `parse_bool` lowercases only the input char. `LogBuffer::get_all` no longer tests a pointer that cannot be null. No behaviour change on a Switch.

## 2026-11-22 - Documentation sweep

- Comments, formatting and test renames only, plus the `dns_wrap.cpp` unused-parameter attribute; `.gitignore` ignores `__pycache__/`.
- `tests/dns_wrap_tests.cpp` redeclares the `__wrap_*` functions with a `@brief` only: Doxygen merges declarations with the definitions in `dns_wrap.cpp`, which hold the `@param`/`@return`.

## 2026-11-22 - style.py: bypass check, doc context

- New `Style.bypass_violations` and the `_BYPASS` regex; run by `run_check` between the width and the Doxygen checks.
- `Style.doc_violations(files, context=None)`: Doxygen `INPUT` is `context` (all tracked files by default) plus `files`; lines naming another tracked file are dropped, path-less `<name>:1:` lines are kept.
- `_doxyfile`: `ENABLE_PREPROCESSING`, `MACRO_EXPANSION`, `EXPAND_ONLY_PREDEF` and `PREDEFINED = __attribute__(x)= AMS_SF_DEFINE_INTERFACE(a,b,c,d)=`.

## 2026-11-22 - Workflow secrets, style service user

- `style.py check` accepts file paths (`run_check(only)`), used by the pre-commit hook on staged files.
- `build-container.yml`: `password: ${{ secrets.GITHUB_TOKEN }}` (job has `packages: write`); `PAT_PKG` no longer used.
- `_build-base.yml` `workflow_call.secrets.GIST_BADGE_SECRET` (optional); `build.yml` and `release.yml` pass it explicitly on the `badge-always` job.
- compose base `user: "${DOCS_UID:-1000}:${DOCS_GID:-1000}"` + `HOME=/tmp` for all services; Makefile exports `DOCS_UID`/`DOCS_GID`; `_build-base.yml` (test, build) and `build.yml` (lint) write them to `$GITHUB_ENV` first.
- `style.py`: `GENERATE_HTML = YES` (output in the temp dir) to avoid Doxygen 1.9.x false "not documented" warnings.

## 2026-11-22 - Style gate

- `scripts/style.py check|format [--dry-run]`: clang-format (`--dry-run --Werror`), 80-column width, Doxygen warning log. Doxygen config is built in the script (same approach as `gen_docs.py`).
- `lint.Dockerfile` installs `clang-format-21`; compose services `lint` and `style` use the image tag `ryu_ldn_nx-lint:local`.
- `gdb_codegen.py`: `join_annotations()` folds wrapped `@gdb{}` comments onto their last line before scanning; line numbers are preserved.
- Sources reformatted with `.clang-format`; verified by the host suites and the devkitA64 build.

## 2026-11-22 - Boot code under host tests

- New suite `test-main`: `main.cpp` unity-included in `tests/main_tests.cpp`, linked with the real LDN, BSD, config and network sources. The stand-ins added to `tests/stubs/stratosphere.hpp` and `switch/services/bsd.h`: `lmem` expanded heap (malloc, with creation/allocation counters), `sf::hipc::ServerManager` (records registrations and accepted sessions, `LoopProcess` returns at once), `sm`, `fs` mount/allocator calls, `init::InitializeAllocator`, nifm/bsd/socket init and exit, `AMS_ABORT` (throws `ams::HostAbort`), `os::HostThreadExit` (ends a thread whose entry loops forever, swallowed by `StartThread`), `svc::g_host_before_sleep_thread`.
- Defect fixed in the host-only branch: `os::InitializeSdkMutex(std::addressof(mitm::g_heap_init_mutex))` (the mutex lives in `ams::mitm`). Not compiled on the console (`__SWITCH__`).
- Boot writes the default configuration through the real `config.cpp`; the test runs in a temporary directory holding `sdmc:/config/ryu_ldn_nx`.

## 2026-11-22 - Template instantiation coverage

- `RouteMessage` is instantiated per message type; each control handler now runs the zero-source, spoof-drop and `0xc0a800ff` broadcast translation paths in the P2P server suite.
- `encode<T>` instantiations are exercised for success and `BufferTooSmall` in the protocol suite. No source change.

## 2026-11-22 - BSD MITM service under host tests

- New suite `test-bsd-mitm-service`: the real `bsd/bsd_mitm_service.cpp` (unity include) with the real proxy socket manager; bsd:u is `host_mitm::g_dispatch_hook`, which records command id, input, buffers and flags of every forwarded call. 95 tests, 968/968 lines by gcov.
- Race-only branches (Connect/SendTo auto-bind refused, abandoned table refilled, proxy appearing during the real select/poll wait) are staged with the stand-in lock hooks `g_host_before_recursive_lock` and the new `g_host_before_plain_lock`.
- Removed as provably dead: the `nullptr` guard of `EraseSocketInfoEntry` (callers: destructor loop over a table slot, `Close` after a null check).
- Observed, not changed: `Bind` does not release the allocated ephemeral or reserved port when `ProxySocket::Bind` fails (`Connect` does); proxy-bind and socket-option failures put a `Result` value in the errno output; specific ports below 49152 are never tracked as in use.

## 2026-11-22 - LDN MITM service under host tests, test-build ODR defect fixed

- New suite `test-ldn-icommunication-real`: the real `ldn/ldn_icommunication.cpp` with its real client, receive thread and a loopback fake of the Ryujinx LDN server plus a hand-driven P2P host; 124 tests, 100 % of the file's lines by gcov (1184/1184); 8 consecutive runs and 3 AddressSanitizer runs without failure.
- Defect fixed in `ldn/ldn_icommunication.cpp`: the entry shortcut `m_last_response_id == expected_id` of `WaitForResponse` was never reset, so after a join and a `Disconnect` the next `Connect` returned success at once with a silent server. Reproduced by `connecting_again_after_a_disconnect_waits_for_the_new_answer` (failed before, passes after); the `m_network_connected` checks cover the race the shortcut was meant for.
- Defect fixed: the P2P connect worker and the disconnect paths freed/used `m_p2p_client` concurrently (hang and SIGSEGV on the host, same code on the console). `m_p2p_client_mutex` guards it and only the worker frees the client while it runs. Interleaving not traced; symptoms gone (ASan 14/14).
- Defect fixed in `network/client.cpp`: `connect()` copied the host onto itself with `strncpy` (undefined behaviour, found by ASan).
- Removed as provably dead: the `PacketId::Disconnect` case of `HandleServerPacket` (the client layer consumes it) and `SetGameVersion` (no caller).
- Defect fixed in `ldn/ldn_icommunication.cpp`: `g_active_service_mutex` was non-recursive but `OnInactivityTimeout` holds it while `DisconnectFromServer` takes it again. Reproduced: the receive thread blocks forever in the idle-timeout path (futex wait) and `Finalize()` never returns; with the mutex put back to non-recursive the suite hangs again. It is now `os::Mutex{true}`. On Atmosphere a relocked non-recursive mutex aborts; not validated on a console. Note `.claude/debug/inactivity-timeout-self-deadlock.md`.
- Test harness note: `TEST()` bodies run from static initializers, so the test object is linked last for this suite and the wait divisor is set from a prioritized constructor.
- Observed, not changed: `RyuLdnClient` consumes the server `Disconnect` and `Ping` packets itself, so the matching cases of `HandleServerPacket` are not reachable through it.

- New suite `test-ldn-mitm-service`: the real `ldn/ldn_mitm_service.cpp` linked with the real communication service, shared state, whitelist and network stack on the host stand-ins; 9 tests, 34/34 lines by gcov.
- Host stand-in extended (`tests/stubs/stratosphere.hpp`) with the MITM process info, `ProgramId`/`ProcessId`, `::Service` and the `sf` shared-pointer/out types.
- Defect fixed in `network/tcp_client.hpp`: a `#ifdef TEST_BUILD` shim redefined `Mutex` with a different size than the stand-in used by other translation units (ODR violation); `TcpClient`'s constructor overflowed the heap (AddressSanitizer: heap-buffer-overflow). The shim is removed, the header always includes `<stratosphere.hpp>`. The Switch build never compiled the shim, so its behaviour is unchanged.
- `bsd/bsd_mitm_service.cpp` is not hostable yet: the suite defines the one function of it that the communication service calls (`CleanupAbandonedServices`), to be dropped once that file has its own suite.

## 2026-11-21 - P2P, proxy sockets, UPnP and DNS under test; four defects fixed

- New host stand-ins: `tests/stubs/miniupnpc/miniupnpc.h` (scripted answers, recorded calls, same ownership contract as the real control URL) and `tests/stubs/netdb.h` (positive `EAI_*` values; not checked against the devkitPro headers). `tests/stubs/stratosphere.hpp` gains `os::Event` (generation based), `TimeSpan` incl. `GetNanoSeconds`, `ConditionVariable`, `ThreadType` and the thread functions, `Mutex::Lock/Unlock`, `LowestThreadPriority`, `SetThreadNamePointer`, `svc::SleepThread`, `armGetSystemTick`, `AMS_UNUSED`, `R_ABORT_UNLESS`.
- New suites: `test-upnp-port-mapper`, `test-dns-wrap`, `test-proxy-socket`, `test-p2p-client-real`, `test-p2p-server-real`. The two P2P suites link the real sources with `-Wl,--wrap` fault injection on the socket calls (and `--wrap=malloc` for the client). The Makefile has no header dependencies: delete the `.o` files after editing a header.
- `P2pProxyServer`, three reproduced defects (ASAN/gdb, see `.claude/debug/reap-zombie-use-after-free.md` in the code repo): zombie sessions were freed while their thread ran and then deleted a second time; `OnSessionDisconnected` deleted the session from its own thread and kept using it; `Stop()` deadlocked against a receive thread waiting for the same mutex. `Stop()` now hands sessions to the zombie queue and waits (bounded by `STOP_SESSION_WAIT_MS`) before reaping.
- `P2pProxyServer`, leak: with the 8-slot stack pool exhausted the accepted session (64 KB) and its fd were never released; `AcceptLoop` now frees it.
- `P2pProxyServer`, use after free: a peer that never authenticated had a receive thread owned by nobody, so `Stop()` could not end it and it later called into the freed server (crash seen in gdb). Every started session is now tracked in `m_live_sessions[]`; `AcceptLoop` registers and starts under the lock, `Stop()` disconnects and waits for all of them.
- `P2pProxyServer`, security: a ProxyData whose source IP was forged was dropped for the other joiners but still delivered to the host callback. `RouteMessage` now returns false on a rejected spoof and `HandleProxyData` stops. The legacy-broadcast branch of `HostShouldReceive` was reachable only through that bug and is removed.
- `new (std::nothrow)` in `UpnpPortMapper` and `P2pProxyServer::AcceptLoop`: the sysmodule heap returns nullptr under pressure and the build has no `-fcheck-new`.
- `RouteConnectRequest` deadlock in the proxy socket manager fixed with a recursive mutex; proven-dead code removed from `proxy_socket*`, and the dead guards of `dns_wrap` replaced by a `static_assert`.
- Measured by gcov in this change: `p2p/p2p_proxy_server.cpp` 662/662 lines (instantiations of `RouteMessage` merged). Not validated on a console or against a live server.
- Observed, left unchanged: `HandleConnectResponse` never changes the socket state; `P2pProxyClient::Disconnect` after a host-initiated close does not join the thread; address comparisons in `RouteConnect*` are inconsistent.

## 2026-11-21 - ryu:cfg ConfigService under test

- `tests/stubs/stratosphere.hpp`: `sf::Out::operator->`, `R_THROW`, `R_DEFINE_NAMESPACE_RESULT_MODULE`, `R_DEFINE_ERROR_RESULT` (same bit packing as the real Result), `AMS_SF_METHOD_INFO` accepts the version-range arguments.
- New suite `test-config-ipc-service-real` (`config_ipc_service_real_tests.cpp`): version/status, flag round trips, validation rejects (control and non-ASCII characters, `; | & \``, level above 4), runtime state getters, save/reload/initialize against `CONFIG_PATH` (absent file, written file, directory in place of the file).
- Production: `SetPassphrase` validates against `buf.size() - 1` (was `MAX_PASSPHRASE_LENGTH`, one past the IPC buffer); `SetServerAddress` validates against `sizeof(host) - 1` (was `MAX_HOST_LENGTH`, larger than the 64-byte IPC field); null guards of `ValidatePassphrase`/`ValidateHost` removed (unreachable).

## 2026-11-21 - State machine, shared state, process monitor, whitelist, config service under test

- `tests/stubs/stratosphere.hpp`: `sf::LargeData`, `sf::ClientProcessId`, `sf::Out<T>`, `os::SystemEvent` (stable distinct handle, signal count), `ams::fs` (one in-memory file with open/size/read failure injection), `R_FAILED`, `R_SUCCEED`, and `AMS_SF_*` macros that check method existence. Host build is `-std=c++20`.
- `tests/test_harness.hpp`: shared `TEST`/`ASSERT_*`/`test_report`; the earlier four host suites now use it.
- New suites: `test-ldn-state-machine-real`, `test-ldn-shared-state-real`, `test-ldn-client-process-monitor`, `test-game-whitelist` (one process per scenario because the whitelist is a load-once latch, `WHITELIST_SCENARIO`), `test-ldn-config-service`.
- Production: `LdnStateMachine::TransitionTo`/`IsValidTransition` removed (dead); `ParseHexId` guard removed (dead); `LdnConfigService::ToIpcResult` factors the two result switches (public static, declared in the header which now includes `config/config.hpp`).
- Known quirks left unchanged to protect the console build: double state-callback notification at handshake completion, tick-0 handshake-timeout sentinel, `min(m_pending_ping_count, 0)` always 0, `Socket::send` zero-length behaviour.
- Finding: the standalone copy-tests (`shared_state_tests`, `ldn_state_machine_tests`, `config_ipc_service_tests`, `upnp_tests`, `p2p_*`) compile private copies of the logic and exercise no production code; they are being replaced by tests of the real sources.

## 2026-11-21 - LdnProxyBuffer tests and ring-buffer overwrite fix

- `ldn_proxy_buffer.cpp`: `Write` computes the start of unread data (`head`, the oldest queued packet's offset) and refuses a packet that would reach it, including after the write position wrapped. The old wrap test compared against the end of the last *read* packet, which is not where the unread data starts.
- `tests/ldn_proxy_buffer_tests.cpp` (new), `tests/Makefile` target `test-ldn-proxy-buffer`; includes the regression test `unread_packets_are_never_overwritten_after_the_writer_wraps` (fails on the previous code).

## 2026-11-21 - NetworkTimeout tests

- `tests/stubs/stratosphere.hpp`: `os::Tick`, `os::TimeSpan`, `os::GetSystemTick`, `os::ConvertToTimeSpan` driven by `os::g_host_tick_ms`.
- `tests/ldn_network_timeout_tests.cpp` (new), `tests/Makefile` target `test-ldn-network-timeout`.

## 2026-11-21 - LdnNodeMapper tests, node id bounds check

- `tests/stubs/stratosphere.hpp`: libnx scalar aliases (`u8`..`s64`), `os::SdkMutex`, `sf::LargeData`, `sf::PrefersPointerTransferMode`.
- `tests/ldn_node_mapper_tests.cpp` (new), `tests/Makefile` target `test-ldn-node-mapper`.
- `ldn_node_mapper.cpp`: `UpdateFromNetworkInfo` skips entries whose `nodeId` is not in `[0, MaxNodes)`; before, a negative or `>= 8` id wrote outside `m_nodes`. Not validated on a console.
- Removed `PROMPT.md`; `AGENTS.md` suite list extended.

## 2026-11-21 - BMAD scaffolding removed

- Deleted `_bmad/` (manifests, customize files) and `.github/agents/bmd-custom-core-bmad-master.agent.md`; `git grep _bmad` found no other reference.

## 2026-11-21 - host Stratosphere stand-in and EphemeralPortPool tests

- `tests/stubs/stratosphere.hpp` (new): host `ams::os::Mutex` (Lockable, recursive flag), grown only with what tested code uses; never on the sysmodule build path.
- `tests/Makefile`: `-Istubs`, target `test-ephemeral-port-pool`, included in `all`, `test` and `clean`.
- `tests/ephemeral_port_pool_tests.cpp` (new): links the real `ephemeral_port_pool.cpp`; covers round-robin, per-protocol bitsets, specific ports, out-of-range ports, exhaustion, release, `ReleaseAll`.

## 2026-11-21 - docs to the GitHub wiki, tracked hooks, Makefile and compose additions

- `scripts/gen_docs.py` (new): renders the C++ reference from Doxygen XML, one flat `Reference-<root>.<path>.md` page per source file, plus `Reference.md`, `Design.md`, `_Sidebar.md`, `_Footer.md` and the `gen:toc` region of `Home.md`. Doxygen runs on the host when installed, otherwise in the `docs` compose service (`--xml-only`, runs as `DOCS_UID:DOCS_GID`, writes `.cache/doxygen-xml`). The tracked `Doxyfile` is removed; its configuration is generated in `WikiDocs._config()`.
- `Makefile`: new targets `hooks`, `hooks-check`, `workflow-lint` (actionlint + shellcheck, image pinned by `ACTIONLINT_IMAGE`) and `docs`; `test` and `lint` depend on `hooks-check`.
- `hooks/` (new, tracked): `pre-commit`, `pre-push`, `docs-pre-commit`, `lib.sh`; `scripts/hooks_path.py` backs `hooks-check`. `scripts/hooks/` is removed.
- `docker-compose.yml`: new `docs` service; `test` now passes `COVERAGE` through, so `COVERAGE=1 make test` reaches the container.
- Workflows: all `uses:` pinned by SHA (tag kept as comment); top-level `permissions: contents: read` with per-job elevation (`issue-automation.yml` included); `${{ }}` removed from `run:` and `github-script` bodies; `_build-base.yml` verifies `yq` v4.54.2 with `sha256sum --check --strict` and pins `gcovr` 8.7; `|| true` and swallowed errors removed from `build.yml`, `_build-base.yml`, `codeql.yml`, `issue-automation.yml`, `game-hub-manager.yml`; `tag-release.yml` checks out the merge commit and dispatches `release.yml`; `release.yml` validates semver, passes `tag_name` and expands the version in the changelog; `submodule-updater.yml` builds the PR body with `--body-file`. New `workflow-lint.yml` (actionlint image pinned by digest). `make workflow-lint` is clean.
- `.claude/` (new, tracked except `settings.local.json`): `settings.json`, four PreToolUse guards in `.claude/hooks/` (`guard-protected-files.py` forbids agent writes to hooks, coverage checker, guards and settings), five skills in `.claude/skills/`.
- Removed: the Astro/Starlight site (`docs/` in the code repo), `docs.yml`, `Doxyfile`.

## 2026-11-21 - unit coverage closed at 100 % per file

- Tests added or extended: `protocol`, `config`, `config_manager`, `log`, `connection_state`, `reconnect`, `tcp_client`, `socket`, `ldn_packet_dispatcher`, `ldn_proxy_handler`, `ldn_session_handler`, `client`. `tests/mock_tcp_client.hpp` gains `use_initialize_result` / `next_initialize_result` so `send_initialize` can fail alone.
- Production, behaviour-identical: `packet_buffer.hpp` (dead arm merged), `config.cpp` (redundant `continue` dropped), `tcp_client.cpp/.hpp` (`encode_fixed<T>` with a `static_assert` on buffer size, single `socket_to_client_result` mapping, dead branch removed). `reconnect.cpp` `calculate_delay` now multiplies in `uint64_t`: this fixes a real 32-bit overflow for `max_delay_ms` above ~42.9 M ms.
- Findings left unchanged (not risk-free on hardware): `process_handshake_response` and `handle_handshaking_state` both invoke the state callback on handshake completion (double notification); `is_handshake_timeout` never fires when the handshake starts at tick 0 (0 is the sentinel); `m_pending_ping_count = min(m_pending_ping_count, 0)` is always 0; `Socket::send` zero-length quirk.

## 2026-11-21 - wire-compatibility proof and coverage scope

- `tests/tcp_client_tests.cpp`: new `connected_fixed_size_messages_are_byte_identical_to_the_reference_encoder` sends all nine fixed-size messages (`Initialize`, `Passphrase`, `Ping`, `Disconnect`, `Connect`, `ConnectPrivate`, `Scan`, `SetAcceptPolicy`, `Reject`) with a distinct-byte payload through the real `TcpClient` and compares the bytes on the wire with `protocol::encode()`. It passes (89/89) on the refactored `tcp_client.cpp` and on the pre-refactor one (HEAD~1), so the refactor changed no byte sent to the Ryujinx server. No protocol type, header or padding was touched.
- Coverage scope, stated plainly: the host test build compiles 11 implementation files; the coverage report covers 24 source files, all at 100 % lines. 48 files under `sysmodule/source/` (20 `.cpp`, 23 418 lines: `bsd/`, `p2p/`, `ldn_icommunication.cpp`, `main.cpp`, `dns_wrap.cpp`, `config_ipc_service.cpp`, ...) are not built by the host tests and therefore neither measured nor enforced by the gate. The earlier "all files at 100 %" only held for the measured set.

- 2026-11-24: lint fix: `.clang-tidy` AllowedTypes `(^|::)Out$` for the SF-macro-imposed by-value `sf::Out<SharedPointer<>>`; no behaviour change.

- 2026-11-24: CI pull step scoped to the service each job uses; no code change.

- 2026-11-24: integration test build finds the host Stratosphere stubs again (include paths and C++20 aligned with the unit Makefile).

- 2026-11-24: integration test server readiness requires an idle connection for 1 s (Docker port proxy accepts before the application listens); no sysmodule change.

- 2026-11-24: CI workflow `tk.yml` added; its gate job runs `make test` (no `gate`/`check` target).

- 2026-11-24: `tests/stubs/stratosphere.hpp` `Mutex` annotated for clang `-Wthread-safety`; host tests 12/12 pass.

- 2026-11-24: thread-safety annotations pilot (`util/thread_safety.hpp`, `ryu::ScopedLock`); std::scoped_lock is unannotated so guarded members must use ScopedLock. Next classes follow the ldn_node_mapper pattern.

- 2026-11-24 tk-9e6033: thread_safety.hpp uses  (tidy concise-preprocessor-directives); no behaviour change.
