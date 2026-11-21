# `sysmodule/source/ldn/ldn_mitm_service.hpp`

LDN MITM Service - Main service class for ldn:u interception.

This service intercepts calls to the Nintendo ldn:u service and redirects them to our RyuLdn server implementation instead of local wireless.

**Copyright:** Copyright (c) 2026 ryu_ldn_nx contributors @license GPL-2.0-or-later

## class `ams::mitm::ldn::LdnMitMService`

LDN MITM Service implementation.

This class implements the ldn:u MITM service. When a game opens ldn:u, this service intercepts the calls and creates our custom ICommunicationService instead of the original Nintendo service.

### `LdnMitMService`

```cpp
LdnMitMService(std::shared_ptr<::Service > &&s, const sm::MitmProcessInfo &c)
```

Constructor.

**Parameters**

- `s` — Shared pointer to the original service
- `c` — MITM process info for the client @gdb{tag="LDN:LIFECYCLE", msg="MitMService constructor"}

### `~LdnMitMService`

```cpp
~LdnMitMService()
```

Destructor.

@gdb{tag="LDN:LIFECYCLE", msg="MitMService destructor"}

### `CreateUserLocalCommunicationService`

```cpp
Result CreateUserLocalCommunicationService(sf::Out< sf::SharedPointer< ICommunicationInterface > > out)
```

Create the communication service.

This is the main entry point for games. When they call CreateUserLocalCommunicationService, we create our custom ICommunicationService that communicates with the RyuLdn server.

**Parameters**

- `out` — Output pointer for the created service

**Returns:** Result code

### `ShouldMitm`

```cpp
bool ShouldMitm(const sm::MitmProcessInfo &client_info)
```

Determine if we should MITM this process.

This is called by Atmosphere to determine if we should intercept calls from a specific process. We always return true to intercept all LDN calls.

**Parameters**

- `client_info` — Process information for the client

**Returns:** true Always intercept @gdb{tag="LDN:LIFECYCLE", msg="ShouldMitm check"}

### `CreateClientProcessMonitor`

```cpp
Result CreateClientProcessMonitor(sf::Out< sf::SharedPointer< IClientProcessMonitorInterface > > out)
```

Create the client process monitor.

Required for firmware 18.0.0+ compatibility. This is a stub implementation - games require it but don't use it.

**Parameters**

- `out` — Output pointer for the created monitor

**Returns:** Result code
