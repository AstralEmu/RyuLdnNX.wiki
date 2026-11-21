# Handoff — Development

```dsl
flow: authoritative=Handoff-Dev-Flow & this_page=command_reference
setup: docker+compose_only & devkitpro=in_container & make hooks=once_per_clone
build: make build (docker compose run --rm build) -> output/ & ryu_ldn_nx-release.zip
build_local: docker compose run --rm build-local & uses=./sysmodule/Atmosphere-libs
dist: make dist -> sd_card_layout+zip
clean: make clean | docker compose run --rm clean-local
test: make test (host g++ via compose) & per_suite: cd tests && make test-<suite> & COVERAGE=1 make coverage
coverage: scripts/check-coverage.py & per_file_gate & hook=pre-commit(staged_sources)
lint: make lint (clang-tidy, lint.Dockerfile) & workflow-lint: make workflow-lint(actionlint+shellcheck)
docs: make docs -> doxygen_xml -> docs/Reference-*.md,Design.md,_Sidebar,_Footer,Home(gen:toc) & prose=hand_written
hooks: make hooks(core.hooksPath=hooks + wiki pre-commit) & make hooks-check(in lint,test) & skip=impossible
debug: make debug IP=<switch> [PID=] -> gdb & tracepoints=python3 scripts/gdb_codegen.py generate|verify
logs: sd:/config/ryu_ldn_nx/ryu_ldn_nx.log -> tmp/logs/ryu_ldn_nx.log & read=deltas_per_run
codeql: docker compose run --rm codeql-create|codeql-analyze
doc_sync: code_change -> Handoff-Changes,Technique-Changelog,User-Changelog,Handoff-Current-State=all_move & capability_added|removed -> a_Technique_page_moves & commit_order=wiki_first_then_code
commit: git commit -s & atomic & no_ai_attribution & no_amend_published & no_force_push
```
