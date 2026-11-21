# Handoff — Current state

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
> `sysmodule/source/ldn/ldn_icommunication.cpp.bak` and
> `.github/agents/bmd-custom-core-bmad-master.agent.md`. Not yet proven: the
> hooks on a real commit, the compose `docs` service, the `.gdbinit` claims in
> Technique-Debugging.
