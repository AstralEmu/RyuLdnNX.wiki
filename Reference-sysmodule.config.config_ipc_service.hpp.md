# `sysmodule/source/config/config_ipc_service.hpp`

Standalone IPC service for configuration (ryu:cfg).

This service is registered independently and can be accessed by the Tesla overlay without requiring a game to use ldn:u.

Service name: ryu:cfg

**Copyright:** Copyright (c) 2026 ryu_ldn_nx contributors @license GPL-2.0-or-later

## struct `RyuCfgPassphraseString`

Fixed 64-byte buffer carrying the passphrase over IPC.

### `buf`

```cpp
std::array< char, 64 > buf
```

Null-terminated string storage.

### `size`

```cpp
size_t size()
```

**Returns:** Buffer capacity in bytes (64)

## struct `RyuCfgVersionString`

Fixed 32-byte buffer carrying the version string over IPC.

### `buf`

```cpp
std::array< char, 32 > buf
```

Null-terminated string storage.

### `size`

```cpp
size_t size()
```

**Returns:** Buffer capacity in bytes (32)

## struct `ryu_ldn::ipc::ServerAddressIpc`

Server address structure for IPC.

### `host`

```cpp
char host[64]
```

Null-terminated server host name.

### `port`

```cpp
u16 port
```

Server TCP port.

### `padding`

```cpp
u16 padding
```

Explicit padding so the struct is 68 bytes.

## struct `ryu_ldn::ipc::SessionInfoIpc`

Session information structure for IPC.

Contains runtime information about the current LDN session.

### `node_count`

```cpp
u8 node_count
```

Current number of nodes in session.

### `max_nodes`

```cpp
u8 max_nodes
```

Maximum nodes allowed in session.

### `local_node_id`

```cpp
u8 local_node_id
```

This node's ID in the session.

### `is_host`

```cpp
u8 is_host
```

1 if this node is the host, 0 otherwise

### `reserved`

```cpp
u8 reserved[4]
```

Reserved for future use.

## Functions and declarations

### `AMS_RYU_CFG_SERVICE_INTERFACE`

```cpp
#define AMS_RYU_CFG_SERVICE_INTERFACE(C, H)
```

SF interface macro for ryu:cfg service.

Defines all IPC commands (0-24) for the configuration service. Command IDs match ConfigCmd in this header. Groups: Status (0-8), General Settings (9-14), Config Manager (15-24). Uses 9-arg form of AMS_SF_METHOD_INFO with explicit version range.

### `ConfigCmd`

```cpp
enum ConfigCmd
```

IPC command IDs for ryu:cfg service.

- `GetVersion` — Get sysmodule version string.
- `GetConnectionStatus` — Get current connection state.
- `IsServiceActive` — Check if IPC service is active.
- `IsGameActive` — Returns 1 if a game is using LDN.
- `GetLdnState` — Returns CommState (0-6).
- `GetSessionInfo` — Returns SessionInfoIpc struct (8 bytes).
- `GetLastRtt` — Returns last RTT in milliseconds.
- `ForceReconnect` — Requests reconnection.
- `GetActiveProcessId` — Returns PID of active game (debug).
- `GetDebugEnabled` — Check debug logging state.
- `SetDebugEnabled` — Toggle debug logging.
- `GetDebugLevel` — Get log verbosity (0-3).
- `SetDebugLevel` — Set log verbosity.
- `SaveConfig` — Persist config to SD card.
- `ReloadConfig` — Reload config from SD card.
- `GetServerAddress` — Get server host and port.
- `SetServerAddress` — Set server host and port.
- `GetLdnEnabled` — Check if LDN emulation is on.
- `SetLdnEnabled` — Toggle LDN emulation.
- `GetDisableP2p` — Returns 1 if P2P proxy is disabled.
- `SetDisableP2p` — Sets P2P proxy disabled state.
- `GetUsePassphrase` — Check passphrase filtering state.
- `SetUsePassphrase` — Toggle passphrase filtering.
- `GetPassphrase` — Get room passphrase.
- `SetPassphrase` — Set room passphrase.

### `ConfigResult`

```cpp
enum ConfigResult
```

Configuration result enum.

- `Success`
- `FileNotFound`
- `ParseError`
- `IoError`
- `InvalidValue`

### `RyuCfgOutVersionString`

```cpp
using RyuCfgOutVersionString = ams::sf::Out<RyuCfgVersionString>
```

Output parameter alias for the version string (see SF macro note above).

### `RyuCfgOutPassphraseString`

```cpp
using RyuCfgOutPassphraseString = ams::sf::Out<RyuCfgPassphraseString>
```

Output parameter alias for the passphrase (see SF macro note above).

### `RyuCfgOutSessionInfo`

```cpp
using RyuCfgOutSessionInfo = ams::sf::Out<ryu_ldn::ipc::SessionInfoIpc>
```

Output parameter alias for SessionInfoIpc.

### `RyuCfgOutConfigResult`

```cpp
using RyuCfgOutConfigResult = ams::sf::Out<ConfigResult>
```

Output parameter alias for ConfigResult.

### `RyuCfgOutServerAddress`

```cpp
using RyuCfgOutServerAddress = ams::sf::Out<ryu_ldn::ipc::ServerAddressIpc>
```

Output parameter alias for ServerAddressIpc.

### `RyuCfgInServerAddress`

```cpp
using RyuCfgInServerAddress = const ryu_ldn::ipc::ServerAddressIpc&
```

Input parameter alias for ServerAddressIpc.

### `R_DEFINE_NAMESPACE_RESULT_MODULE`

```cpp
R_DEFINE_NAMESPACE_RESULT_MODULE(ryu_ldn::ipc::result, 353)
```

Result codes returned by IPC setters on invalid input.

The ryu_ldn_nx config IPC service uses libstratosphere module 353 (a value chosen to be clearly outside the official Horizon module range so it never collides with a real system error). Description 1 denotes an invalid argument passed by the IPC caller.

Returned by SetPassphrase / SetServerAddress / SetDebugLevel when the caller supplies out-of-range lengths, non-printable characters, or shell-injection metacharacters.
