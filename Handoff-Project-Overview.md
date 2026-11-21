# Handoff — Project overview

```dsl
goal: atmosphere_sysmodule & bridges=nintendo_ldn -> ryujinx_ldn_server@tcp & replaces=ldn_mitm,lanplay,pcap & zero_config
goal: runs_natively_on_switch_hardware & port_of=ryu_ldn(ryujinx_emulator) & target=lowest_spec_switch
ship: titleid=4200000000000010 & boot2 & artifacts=sysmodule(.nsp),overlay(.ovl),dist_zip
stack: lang=c++17 & toolchain=devkita64(docker) & libs=libstratosphere(atmosphere-libs_submodule),libnx,miniupnpc & overlay=tesla,libultrahand
services: three_ipc=ldn:u_mitm,bsd:u_mitm,ryu:cfg(custom,overlay_facing)
threads: three_pools=mitm_server,config_server,log_maintenance & heap=384kb_expanded & new_delete=routed_to_it
budget: total_sysmodule_memory=~10mb_across_all_switch_sysmodules & grow_buffers=prove_needed
wire: mirrors=csharp_structlayout(no_pack1) & header=12b(datasize@8) & verified_vs_ryujinx & padding=not_questioned_without_ryujinx_source_evidence
proxy: subnet=10.114.x.x & bind,connect_to_it -> proxy_socket & traffic=tunneled(ProxyData)
mesh: pia_broadcast_udp -> FindAllSocketsByDestination & single_delivery=broke_pia(smash_bros)
alloc: hot_paths=fixed_buffers,constinit_statics,stack_work_areas & dynamic=absent
verify: make=only(docker_compose_services) & tests=host_g++(-DTEST_BUILD) & coverage=per_file_gate(check-coverage.py)
docs: wiki=github_wiki(flat) & generated=reference+nav(make docs) & prose=hand_written
commit: dco(-s) & atomic & ai_attribution=absent & identity=repo_git_config(never_hardcoded)
ai_issue_handling: absent & decision=Handoff-Decisions
```
