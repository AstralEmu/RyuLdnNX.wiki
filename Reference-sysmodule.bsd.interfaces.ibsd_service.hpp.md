# `sysmodule/source/bsd/interfaces/ibsd_service.hpp`

BSD Socket Service interface definition (bsd:u / bsd:s).

This file defines the IPC interface for the BSD socket service, which we intercept to proxy LDN traffic through the RyuLdn server.

MITM StrategyWe intercept bsd:u to detect and proxy sockets that: 1. Are bound to LDN addresses (10.114.x.x) 2. Connect to LDN addresses 3. Send/receive data to/from LDN addresses

Non-LDN sockets are forwarded to the real BSD service transparently.

Command Reference[https://switchbrew.org/wiki/Sockets_services](https://switchbrew.org/wiki/Sockets_services)

**Copyright:** Copyright (c) 2026 ryu_ldn_nx contributors @license GPL-2.0-or-later

## Functions and declarations

### `AMS_RYU_BSD_IBSD_SERVICE`

```cpp
#define AMS_RYU_BSD_IBSD_SERVICE(C, H)
```

Interface definition for IBsdService.

This macro defines all the IPC commands for the BSD socket service. We only implement the commands needed for socket operations.

Buffer types used: - InBuffer (0x5): Input buffer from client - OutBuffer (0x6): Output buffer to client - InAutoSelectBuffer: Automatically selected input buffer - OutAutoSelectBuffer: Automatically selected output buffer
