# Handoff — Known issues

```dsl
tags: verified=confirmed_in_code_or_log & carried=from_project_claude_md
trap find_local_node_id: returns=0xFF(not_found) & 0=valid_host_node & check=!=0xFF
trap p2p_timing: CreateNetwork presets m_ipv4_address=0x0A720001(predicted_host) before p2p_worker_done & Connected_handler@receive_thread can call FindLocalNodeId before update
trap relay_timing: ProxyConfig arrives before Connected & only_response_types_signal m_response_event
trap network_info_race: HandleServerPacket writes m_network_info & ipc_readers=must_hold m_shared_mutex
fixed double_connect: update() must_not try_connect() in Connecting|Retrying & connect()=synchronous & duplicate -> EISCONN,corrupt_tcp_state
fixed wait_spurious_timeout: unexpected response-type in WaitForResponse -> continue & fall_through=false_timeout
dead ping_interval: parsed,stored,never_consumed_by_client
dead perf_section: keys=commented_out & Section::Perf=absent & runtime_effect=0
semantic max_reconnect_attempts=0: disables_auto_reconnect & infinite=not_meant
hygiene tracked_artifacts: sysmodule/source/ldn/ldn_icommunication.cpp.bak & .github/agents/*bmad* -> review_for_removal
build host_ide: devkitpro_only_in_container & host_ide_diagnostics=noise(<stratosphere.hpp>)
wire padding: csharp_default_structlayout & load_bearing & investigate_elsewhere_first(game,proxy_routing,state_machine)
suspect tcp_disconnect_unlocked: TcpClient::disconnect() (tcp_client.cpp:154) runs without m_locks.send & handle_connection_lost(false) reachable from send_* without lock & status=unproven(no_repro)
suspect network_connected_unlocked: m_network_connected written without m_shared_mutex at ldn_icommunication.cpp:1156,1427,1451,1664,1701,2319 & read at :113,:1475,:1495,:1947,:2889 & OnInactivityTimeout reads_unlocked & status=unproven(no_repro)
suspect dtor_wait: ICommunicationService destructor may wait up_to CONNECT_TIMEOUT_MS & status=unproven
```
