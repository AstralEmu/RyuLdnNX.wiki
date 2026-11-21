# Handoff — Integrations

```dsl
ryujinx_server: LdnServer(c#) & protocol=ryu_ldn_tcp & ref=~/GIT/ldn & test_server=tests/ldn-server(LanPlayServer)
ryujinx_client: emulator c# client & ref=~/GIT/ryujinx & wire_source=RyuLdnProtocol.cs
ldn_mitm: original switch sysmodule & ref=~/GIT/ldn_mitm
switchbrew: ldn,bsd service docs & nintendoclients_wiki
atmosphere: libstratosphere,libvapours=submodule(sysmodule/Atmosphere-libs) & prebuilt_in_image(/opt/ryu_ldn_nx) & build-local=mounts_local_checkout
libultrahand: overlay_ui=submodule & updater=.github/workflows/submodule-updater.yml
devkitpro: image=devkitpro/devkita64 & switch-dev,libnx,switch-curl,zlib,mbedtls,miniupnpc,gdb=preinstalled & dkp-pacman_-Syyu=forbidden(cloudflare_403)
codeql: standalone_cli(scripts/codeql-*.sh) & workflow=codeql.yml
actions: pinned_by_sha & permissions=least & untrusted_input=env_only & lint=make_workflow-lint(actionlint)
ghcr: image_publish=build-container.yml
wiki: github_wiki(RyuLdnNX.wiki) & symlink=docs -> sibling_clone & generated_by=scripts/gen_docs.py(doxygen_xml)
```
