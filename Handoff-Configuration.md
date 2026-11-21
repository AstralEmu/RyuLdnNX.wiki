# Handoff — Configuration

```dsl
file: sd:/config/ryu_ldn_nx/config.ini & parser=fixed_buffer,no_heap & failure=defaults
server: host,port & defaults=see User-Configuration
network: connect_timeout=5000ms & ping_interval=parsed_unused & reconnect_delay=3000ms & max_reconnect_attempts=5(0=disabled)
ldn: enabled=1 & passphrase=empty_public & interface=parsed_unused(auto_detect) & disable_p2p=1
debug: enabled=0 & level=1(0=err,1=warn,2=info,3=verbose) & log_to_file=0
perf: section=dead(no_Section::Perf)
bools: 1,0 accepted forms=see User-Configuration
apply: ryu:cfg IPC from overlay & restart_needed_keys=see User-Configuration
build: DEBUG_HEX_DUMP=not_defined_by_default & COVERAGE=1(tests,passed_through_compose)
docker: image=ghcr.io/ethiquema/ryu_ldn_nx & services=build,build-local,clean,clean-local,test,docs,debugger,lint,codeql-create,codeql-analyze,shell
make: targets=build,test,clean,dist,lint,shell,debug,hooks,hooks-check,workflow-lint,docs
hooks: core.hooksPath=hooks & wiki_pre_commit=installed_by_make_hooks
env: DOCKER_COMPOSE,ACTIONLINT_IMAGE,IP,PID,DOCS_UID,DOCS_GID
```
