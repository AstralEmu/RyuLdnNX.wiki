# `sysmodule/source/bsd/interfaces/ibsd_mitm_service.hpp`

BSD MITM Service interface definition (bsd:u).

This file defines the IPC interface for the BSD socket MITM service. We intercept bsd:u to detect and proxy LDN traffic through the RyuLdn server.

StrategyUnlike the LDN MITM which replaces the entire service, the BSD MITM: 1. Forwards most calls to the real bsd:u service transparently 2. Tracks sockets that bind/connect to LDN addresses (10.114.x.x) 3. Proxies send/recv for tracked sockets via ProxyData packets

IPC Format NotesIMPORTANT: nnSdk sends RegisterClient data as RAW INLINE data, not as buffers. The input is a 48-byte struct: LibraryConfigData(32) + pid_placeholder(8) + tmem_size(8) Reference: libnx bsd.c _bsdRegisterClient()

**Copyright:** Copyright (c) 2026 ryu_ldn_nx contributors @license GPL-2.0-or-later

## Functions and declarations

### `AMS_RYU_BSD_MITM_SERVICE`

```cpp
#define AMS_RYU_BSD_MITM_SERVICE(C, H)
```

Interface definition for IBsdMitmService.

This macro defines all the IPC commands we intercept from the BSD service. We use AMS_SF_DEFINE_MITM_INTERFACE to create a MITM-capable interface.

Key intercepted commands: - Socket: Track new sockets - Bind: Detect LDN address binding - Connect: Detect LDN address connections - Send/SendTo: Proxy outgoing data - Recv/RecvFrom: Proxy incoming data - Close: Clean up tracked sockets
