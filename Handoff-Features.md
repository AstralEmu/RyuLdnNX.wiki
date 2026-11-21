# Handoff — Features

```dsl
ldn_mitm: ldn:u intercepted & Initialize,CreateNetwork,OpenAccessPoint,Scan,Connect,SendTo=forwarded_to_ryujinx_server & synthesized_NetworkInfo
bsd_mitm: bsd:u intercepted & 10.114.x.x_sockets=proxy_sockets & rest=passthrough
proxy_relay: gameplay_udp,tcp -> ProxyData -> server_relay & broadcast_fanout=all_matching_sockets
p2p: optional & upnp_port_mapping(miniupnpc) & disable_p2p=1_by_default(relay_only)
reconnect: fast_first_retry & exp_backoff & jitter & max_reconnect_attempts(0=off)
keepalive: tcp(30s,10s,5)
passphrase: private_rooms & empty=public
whitelist: baked_in_game_list(~40kb) & gating_by_title
config: ini(fixed_buffer_parser) & default_on_failure & sections=server,network,ldn,debug & file=sd:/config/ryu_ldn_nx/config.ini
logging: levels=0..3 & log_to_file -> sd:/config/ryu_ldn_nx/ryu_ldn_nx.log
overlay: tesla(.ovl) & talks=ryu:cfg & live_status,config_edit,diagnostics
boot: boot2 & titleid=4200000000000010
debug: gdb_tracepoints_generated(scripts/gdb_codegen.py @gdb{} annotations) & make debug IP=<switch>
ci: build,test,codeql,release,tag-release,submodule-updater,game-hub-manager
```
