# `sysmodule/source/ldn/interfaces/iclient_process_monitor.hpp`

Client Process Monitor interface definition.

Required for firmware 18.0.0+ compatibility.

**Copyright:** Copyright (c) 2026 ryu_ldn_nx contributors @license GPL-2.0-or-later

## Functions and declarations

### `AMS_ICLIENT_PROCESS_MONITOR_INTERFACE`

```cpp
#define AMS_ICLIENT_PROCESS_MONITOR_INTERFACE(C, H) AMS_SF_METHOD_INFO(                                      \
    C,                                                   \
    H,                                                   \
    0,                                                   \
    Result,                                              \
    RegisterClient,                                      \
    (const ams::sf::ClientProcessId& client_process_id), \
    (client_process_id))
```
