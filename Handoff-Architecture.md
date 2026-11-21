# Handoff — Architecture

```dsl
main: sysmodule/source/main.cpp=registers(ldn:u_mitm,bsd:u_mitm,ryu:cfg) & heap_handle,new_delete,sizing_constants=here
ldn: ldn/ & ICommunicationService=ldn_icommunication & CommState(None>Initialized>AccessPoint|Station>AccessPointCreated|StationConnected)
ldn forward: CreateNetwork,Scan,Connect,OpenAccessPoint,SendTo -> ryujinx_server@tcp & wifi=untouched
ldn synth: NetworkInfo,node_ids,advertise_data=built_from_server_responses
ldn split: session_handler,proxy_handler,packet_dispatcher,node_mapper,network_timeout,proxy_buffer,state_machine,shared_state,config_service,client_process_monitor
ldn shared: ldn_shared_state=shared(ICommunicationService,ConfigService) & overlay_sees=live_status
bsd: bsd/ & bsd_mitm_service=forward_most_calls_to_real_bsd & bind,connect@10.114.x.x -> proxy_socket
bsd mgr: proxy_socket_manager.RouteIncomingData -> FindAllSocketsByDestination(broadcast_fanout) & ephemeral_port_pool
config: config/ & config_ipc_service=ryu:cfg & config_manager & config.cpp=fixed_buffer_ini_parser(no_heap,default_on_failure) & game_whitelist=baked_in(~40kb)
network: network/ & tcp_client+client=bsd_socket_api_to_server & connection_state & reconnect_manager(fast_first_retry,exp_backoff,jitter) & dns_wrap & keepalive=30s/10s/5probes
protocol: protocol/ & ryu_protocol.hpp,packet_buffer.hpp,types.hpp & ported_from=LdnServer/Network/RyuLdnProtocol.cs
p2p: p2p/ & optional & upnp(miniupnpc) & proxy_client,proxy_server,upnp_port_mapper & purpose=cut_server_load_after_peer_discovery
debug: debug/log & util/memory_config.hpp
overlay: overlay/ & separate_build & .ovl & libultrahand & ipc_stubs=overlay/source/ryu_ldn_ipc.c -> ryu:cfg
flow pia: CreateNetwork|Connect -> GetIpv4Address(10.114.0.1) -> GetNetworkInfo -> own_node=match(ip,nodes[].ipv4Address) -> bsd_udp -> proxy_socket -> ProxyData -> tcp_tunnel -> server -> peer
signal: HandleServerPacket.signals(m_response_event)=only(Connected,ScanReply,ScanReplyEnd,RejectReply,ProxyConnectReply,NetworkError) & async(ProxyConfig,ProxyData,ExternalProxy,SyncNetwork,Ping)=no_signal
wait: WaitForResponse & unexpected_response_type -> continue_waiting & fall_through_to_timeout=bug(fixed)
byte_order: ldn_ip_fields(NetworkInfo,ProxyConfig,m_ipv4_address,GetIpv4Address)=ryujinx_fmt(big_endian_as_u32,10.114.0.1=0x0A720001) & sockaddr_in.sin_addr=network_order & GetAddr=bswap32 & Bind=no_bswap & double_convert=forbidden
race: m_network_info & writer=receive_thread(HandleServerPacket) & reader=ipc_threads & lock=m_shared_mutex
impact: ldn_icommunication -> ldn_*,network/*,protocol/* ; bsd_* -> proxy_socket*,ldn_shared_state ; protocol/types.hpp -> every_packet_user + tests/protocol_tests ; config/* -> overlay + ryu:cfg IPC
```
