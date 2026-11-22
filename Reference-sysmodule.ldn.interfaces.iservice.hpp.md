# `sysmodule/source/ldn/interfaces/iservice.hpp`

LDN MITM service interface definition (ldn:u).

This file defines the IPC interface for the ldn:u service using Atmosphere's sf (service framework) macros.

**Copyright:** Copyright (c) 2026 ryu_ldn_nx contributors @license GPL-2.0-or-later

## Functions and declarations

### `AMS_RYU_LDN_MITM_SERVICE`

```cpp
#define AMS_RYU_LDN_MITM_SERVICE(C, H) AMS_SF_METHOD_INFO(                                             \
    C,                                                          \
    H,                                                          \
    0,                                                          \
    Result,                                                     \
    CreateUserLocalCommunicationService,                        \
    (ams::sf::Out<ams::sf::SharedPointer<                       \
         ams::mitm::ldn::ICommunicationInterface>> out),        \
    (out))                                                      \
AMS_SF_METHOD_INFO(                                             \
    C,                                                          \
    H,                                                          \
    1,                                                          \
    Result,                                                     \
    CreateClientProcessMonitor,                                 \
    (ams::sf::Out<ams::sf::SharedPointer<                       \
         ams::mitm::ldn::IClientProcessMonitorInterface>> out), \
    (out))
```

Interface definition for ILdnMitMService.

Commands: - 0: CreateUserLocalCommunicationService - Creates the communication interface - 1: CreateClientProcessMonitor - Creates the process monitor (required for FW 18.0.0+)
