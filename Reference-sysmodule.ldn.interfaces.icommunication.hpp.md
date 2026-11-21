# `sysmodule/source/ldn/interfaces/icommunication.hpp`

LDN Communication interface definition (IUserLocalCommunicationService).

This file defines the IPC interface for the LDN communication service, which handles all the actual LDN operations like scanning, connecting, etc.

Command IDs based on switchbrew and ldn_mitm documentation: [https://switchbrew.org/wiki/LDN_services](https://switchbrew.org/wiki/LDN_services)

**Copyright:** Copyright (c) 2026 ryu_ldn_nx contributors @license GPL-2.0-or-later

## Functions and declarations

### `AMS_RYU_LDN_ICOMMUNICATION`

```cpp
#define AMS_RYU_LDN_ICOMMUNICATION(C, H)
```

Interface definition for ICommunicationInterface.

This macro defines all the IPC commands for the LDN communication service. Note: Must be defined outside any namespace.
