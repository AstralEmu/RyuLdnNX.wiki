# Roadmap

The planned path, in order. Items come from [Known issues](Handoff-Known-Issues) and the open items of [Current state](Handoff-Current-State); nothing here is a promise of a date.

1. **CI security hardening.** SHA-pinned actions, least-privilege `permissions`, untrusted input through `env:`, verified downloads, no `|| true` gate; proven by `make workflow-lint`.
2. **Dead configuration.** Either implement or remove `ping_interval`, the `interface` key and the commented-out `[perf]` section, so the documented config equals the effective config.
3. **Repository hygiene.** Remove tracked build leftovers (`ldn_icommunication.cpp.bak`) and unused agent configuration.
4. **Coverage.** Raise the per-file coverage gate on the networking and proxy code paths that today rely on hardware tests.
