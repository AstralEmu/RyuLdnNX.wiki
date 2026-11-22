# `sysmodule/source/ldn/ldn_client_process_monitor.hpp`

Client Process Monitor implementation.

Required for firmware 18.0.0+ compatibility. This is a stub implementation - the real functionality is not needed but the interface must exist for games to work.

**Copyright:** Copyright (c) 2026 ryu_ldn_nx contributors @license GPL-2.0-or-later

## class `ams::mitm::ldn::IClientProcessMonitor`

Stateless implementation of the client process monitor interface.

Exposed to games alongside the LDN communication service; it only logs the registration of the client process.

### `IClientProcessMonitor`

```cpp
IClientProcessMonitor()
```

@gdb{tag="LDN:LIFECYCLE", msg="ClientProcessMonitor created"}

### `~IClientProcessMonitor`

```cpp
~IClientProcessMonitor()
```

@gdb{tag="LDN:LIFECYCLE", msg="ClientProcessMonitor destroyed"}

### `RegisterClient`

```cpp
Result RegisterClient(const sf::ClientProcessId &client_process_id)
```

Registers the calling client process (logged only).

**Parameters**

- `client_process_id` — Process id of the client, from the IPC context.

**Returns:** Always ResultSuccess.
