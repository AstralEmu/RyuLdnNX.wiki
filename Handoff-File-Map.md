# Handoff — File map

```dsl
use: code_location_lookup & per_symbol=Reference-<root>.<path> (generated)
root sysmodule/source/: sysmodule_code & main.cpp=ipc_registration,heap,new_delete
root sysmodule/source/ldn/: ldn:u_mitm & ldn_icommunication(main_service),ldn_session_handler,ldn_proxy_handler,ldn_packet_dispatcher,ldn_node_mapper,ldn_network_timeout,ldn_proxy_buffer,ldn_state_machine,ldn_shared_state,ldn_config_service,ldn_client_process_monitor,ldn_mitm_service,ldn_types.hpp,interfaces/
root sysmodule/source/bsd/: bsd:u_mitm & bsd_mitm_service,bsd_types.hpp,proxy_socket,proxy_socket_manager,ephemeral_port_pool,interfaces/
root sysmodule/source/network/: server_link & tcp_client,client,connection_state,reconnect,socket,dns_wrap,itcp_client.hpp
root sysmodule/source/protocol/: wire_format & ryu_protocol.hpp,packet_buffer.hpp,types.hpp
root sysmodule/source/p2p/: optional_p2p & p2p_proxy_client,p2p_proxy_server,upnp_port_mapper
root sysmodule/source/config/: ryu:cfg & config(ini_parser),config_manager,config_ipc_service,game_whitelist
root sysmodule/source/debug/: log & sysmodule/source/util/: memory_config.hpp
root sysmodule/Makefile,res/: sysmodule_build,npdm,assets & Atmosphere-libs/=submodule
root overlay/: tesla_overlay & source/main.cpp,ryu_ldn_ipc.c|h(ryu:cfg_stubs),app/,utils/,views/ & libultrahand=submodule
root tests/: host_unit_tests(g++,-DTEST_BUILD) & *_tests.cpp,mock_tcp_client.hpp,Makefile(per_suite_targets,COVERAGE=1) & integration/(docker_compose,real_server) & ldn-server/(LanPlayServer_csharp)
root scripts/: check-coverage.py(per_file_gate) & lint.sh(clang-tidy) & gdb_codegen.py(@gdb{}->tracepoints) & gen_docs.py(wiki) & hooks_path.py(hooks-check) & ci/(check-submodules.sh,bulk-update-submodules.sh) & builder/(entrypoint-build.sh,entrypoint-clean.sh,build-wrapper.sh) & debugger/debug.sh & codeql-create.sh,codeql-analyze.sh & deep_clean.sh
root hooks/: pre-commit,pre-push,docs-pre-commit,lib.sh & wired=make_hooks
root .github/workflows/: build,_build-base,release,tag-release,codeql,build-container,submodule-updater,game-hub-manager,issue-automation
root Makefile,docker-compose.yml,Dockerfile,lint.Dockerfile: single_source=build,test,lint,docs,hooks
root docs: symlink -> ../RyuLdnNX.wiki(github_wiki_clone) & untracked_in_code_repo
root CHANGELOG.md,README.md,CLAUDE.md,AGENTS.md: repo_prose
```
