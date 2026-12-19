# User changelog

## 2026-12-19 - internal CI change

No user-visible change. The code-category CI (tk) now runs the repository's real C++ gate at 100% coverage.

## 2026-12-03 - internal build tooling change

No user-visible change.

## 2026-12-03 - internal CI change

No user-visible change.

## 2026-11-26 - internal change

## 2026-11-26 - internal change

No user-visible change.

No user-visible change.

## 2026-11-24 - internal change

No user-visible change.

## 2026-11-24 - internal change

No user-visible change.

## 2026-11-24 - internal CI change

No user-visible change.

## 2026-11-24 - internal CI change

No user-visible change.

## 2026-11-24 - internal annotations

No user-visible change.

## 2026-11-24 - internal annotations

No user-visible change.

## 2026-11-24 - internal annotations

No user-visible change.

## 2026-11-24 - internal macro

No user-visible change.

## 2026-11-24 - internal annotations

No user-visible change.

## 2026-11-24 - host test stubs

Internal test-stub change only; no change on the console.

## 2026-11-23 - CI sign-off check removed

Internal CI change only; no change on the console.

## 2026-11-23 - hook error handling

Internal developer-hook change only; no change on the console.

## 2026-11-23 - code-quality fixes

No user-visible change.

## 2026-11-23 - static-analysis cleanup

Internal code-quality cleanup; no change on the console.

## 2026-11-23 - DNS lookup robustness

A DNS lookup whose socket cannot take its 5-second reply timeout now fails cleanly instead of risking an endless wait.

## 2026-11-23 - memory-check tooling

Internal analysis tooling only; no change on the console.

## 2026-11-23 - test binary hardening

Internal hardening of the test binaries; no change on the console.

## 2026-11-23 - robustness checks

Internal robustness testing of the network buffer and the configuration file parser; no change on the console.

## 2026-11-23 - CI hardening

Internal CI hardening only (workflow permissions and credentials); no change on the console.

## 2026-11-23 - internal analysis

Internal analysis notes only; no change on the console.

## 2026-11-23 - internal tooling

Internal tooling only (analysis image gains a compiler); no change on the console.

## 2026-11-23 - internal code quality (static analysis)

Internal clean-up only; no change of protocol, settings or behaviour on the console.

The project's own checks now also reject analyzer-suppression attributes, so warnings must be fixed in the code.

## 2026-11-23 - internal code quality (thread safety)

Fixes rare data races between the game-facing IPC thread, the network receive thread and the P2P worker (virtual address, node list, connection flag). No change of protocol or settings.

## 2026-11-23 - internal code quality (static analysis)

No visible change on the console. A shared flag of the P2P server is now accessed atomically between threads. Static-analysis cleanups (include guards, lock wrappers, value-initialized buffers) change nothing that a game or a server can observe. The analysis settings of the project are now checked by the same gate that checks the code, so a check can no longer be quietly dropped.

## 2026-11-23 - internal code quality (warnings)

No visible change on the console. The code now compiles without any compiler warning under a much stricter set of checks.

## 2026-11-23 - internal code quality

No visible change on the console. On a PC build, the configuration and log files are no longer created writable by every user.

## 2026-11-22 - internal code quality

No visible change: memory ownership in the network and P2P code is now explicit and checked by the static analysis.


## 2026-11-22 - test coverage

No change to the software: the tests now have to execute every line of the sysmodule.

## 2026-11-22 - code documentation

No change to the software: every function, type and test in the source is now documented.

## 2026-11-22 - commit checks

No change to the software: the commit checks now also reject comments or markers that only hide a documentation or formatting problem.

## 2026-11-22 - commit checks

No change to the software: commits are now checked for formatting and documentation of the files they touch.

## 2026-11-22 - build pipeline

No change to the software: the container publishing step no longer needs a personal access token, and the coverage badge secret now reaches the build workflow.

## 2026-11-22 - code formatting

No change to the software: the source code is now formatted uniformly and checked by an automated style gate.

## 2026-11-22 - boot tests

No change to the software: the start-up and shutdown code is now covered by automated tests.

## 2026-11-22 - test coverage

No change to the software: more automated tests of the packet encoding and the peer-to-peer relay.

## 2026-11-22 - socket service tests

No change to the software: the socket (bsd) interception code is now covered by automated tests.

## 2026-11-22 - internal test coverage

Fixed: if a game sat idle on the LDN service until its inactivity timeout, the sysmodule could lock up instead of disconnecting from the server. Found by the new automated tests of the communication service; not yet confirmed on a console.

Fixed: joining a second network right after leaving the first could report success before the server had answered. Fixed: a rare crash or freeze when a peer-to-peer connection attempt was cancelled while still in progress. Not yet confirmed on a console.

No change to the software: the LDN game-selection and service-creation code is now covered by automated tests.

## 2026-11-21 - hosting fixes

When hosting, a player could send game packets with another player's address as their source and have them delivered to the host; they are now dropped. Stopping or leaving a hosted network no longer risks a crash from a player who had connected without finishing authentication, and a rejected extra player no longer leaks memory.

## 2026-11-21 - overlay input checks

The overlay service now rejects a passphrase or server host that fills its whole transfer field without an end marker, instead of reading past it. Valid values behave as before.

## 2026-11-21 - internal test coverage

No change to the software: the LDN state machine, shared state, game list loader and configuration service are now covered by automated tests.

## 2026-11-21 - robustness fix

Under sustained traffic, the buffer holding incoming game packets could overwrite a packet the game had not read yet. It now drops the new packet instead.

## 2026-11-21 - internal test coverage

No change to the software: the idle-disconnect timer is now covered by automated tests.

## 2026-11-21 - robustness fix

A malformed network description received from the server can no longer corrupt the sysmodule's node table: node ids outside 0-7 are ignored. Normal sessions are unaffected.

## 2026-11-21 - internal test coverage

No change to the software: more of the sysmodule's source is now covered by automated tests.

## 2026-11-21 - documentation now lives in the wiki

The project documentation moved from the old documentation website to this wiki: installation, configuration, overlay guide and troubleshooting are under the **User** section of the sidebar. The software itself is unchanged by this move; see the repository's `CHANGELOG.md` for releases.

Release publishing is also fixed behind the scenes: merging a release-labelled pull request now reliably starts the release build, and the release notes show the right version.

## 2026-11-21 - internal test coverage

The automated test suite now covers every line of the sysmodule's testable code. One internal fix: the reconnect delay calculation no longer overflows for extremely large configured maximum delays. No change in normal behaviour.

## 2026-11-21 - compatibility check

An automated test now confirms that the messages the sysmodule sends to the Ryujinx LDN server are byte-for-byte what the protocol requires. No behaviour change.

- 2026-11-24: no user-visible change (lint configuration only).

- 2026-11-24: no user-visible change (CI only).

- 2026-11-24: no user-visible change (test build fix).

- 2026-11-24: no user-visible change (test harness fix).

- 2026-11-24: no user-visible change.

- 2026-11-24: no user-visible change.

- 2026-11-24: no user-visible change.

- 2026-11-24: no user-visible change.
