# Handoff — Delegation

```dsl
scope: how_agent_work_is_split_on_this_repo
main_session: orchestrator & answers,reads,small_edits=itself & spawn=absent_for_those
architect: complex_design(protocol,concurrency,security,data_model) & returns=design & never_implements
worker: routine_impl & codebase_enforced(hooks,tests,coverage)
bulk: mechanical_edits(unambiguous_rule)
scout,researcher: read_only_investigation(code_logs | web_docs)
reviewer: read_only_diff_review & after=worker|bulk
cap: running<=4 & opus<=1 (global hook, outside_repo)
model: never_a_spawn_param & agent_definition_owns_it
verify: result_received -> check_repo_state_actual & trust_after_verify
forbidden: ai_issue_handling(triage,labeling,auto_reply) & decision=Handoff-Decisions
```
