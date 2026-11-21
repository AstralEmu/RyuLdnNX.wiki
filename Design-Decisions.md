# Design decisions

The standing design decisions of the project and why. Project-process decisions (docs, hooks, CI policy) are in [Handoff — Decisions](Handoff-Decisions).

- **Three IPC services in one process.** `ldn:u` and `bsd:u` MITM plus the custom `ryu:cfg`, sharing one 384 KB expanded heap: one sysmodule means one slot in the ~10 MB sysmodule budget.
- **Relay by default, P2P optional.** All gameplay traffic goes through the Ryujinx server (`disable_p2p = 1`); the UPnP P2P path only reduces server load once peers know each other. See [P2P local server hairpin](Design-P2P-Local-Server-Hairpin) and [P2P loopback auth fallback](Design-P2P-Loopback-Auth-Fallback).
- **Proxy sockets keyed on the LDN subnet.** Only `bind`/`connect` to `10.114.x.x` is intercepted; every other BSD call is forwarded untouched, so games keep working off-LDN.
- **Broadcast fans out to every matching socket.** PIA mesh discovery needs it; single delivery broke it.
- **Wire format copied from the C# server, padding included.** Interoperability with Ryujinx servers outranks tidiness.
- **Fixed buffers, no hot-path allocation.** The sysmodule targets the lowest-spec console.
- **Defaults on config failure.** The INI parser never fails the boot: a bad file yields defaults.
