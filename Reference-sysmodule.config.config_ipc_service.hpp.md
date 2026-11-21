# `sysmodule/source/config/config_ipc_service.hpp`

Standalone IPC service for configuration (ryu:cfg).

This service is registered independently and can be accessed by the Tesla overlay without requiring a game to use ldn:u.

Service name: ryu:cfg

**Copyright:** Copyright (c) 2026 ryu_ldn_nx contributors @license GPL-2.0-or-later

## struct `RyuCfgPassphraseString`

### `buf`

```cpp
std::array< char, 64 > buf
```

### `size`

```cpp
size_t size()
```

## struct `RyuCfgVersionString`

### `buf`

```cpp
std::array< char, 32 > buf
```

### `size`

```cpp
size_t size()
```

## class `ryu_ldn::ipc::ConfigService`

Configuration IPC service implementation.

### `ConfigService`

```cpp
ConfigService()=default
```

### `GetVersion`

```cpp
ams::Result GetVersion(RyuCfgOutVersionString out)
```

Get the sysmodule version string.

@gdb{tag="CONFIG:IPC", msg="GetVersion"}

Returns the current version of the ryu_ldn_nx sysmodule. Format: "MAJOR.MINOR.PATCH" (e.g., "1.0.0")

**Parameters**

- `out` — Output buffer for version string (32 bytes, null-terminated)

**Returns:** Always succeeds

### `GetConnectionStatus`

```cpp
ams::Result GetConnectionStatus(ams::sf::Out< u32 > out)
```

Get connection status (0 = service running).

Get the current connection status.

@gdb{tag="CONFIG:IPC", msg="GetConnectionStatus"}

Returns status code indicating the sysmodule's operational state.

Status codes: - 0: Service running and ready - 1: Connecting to server (future) - 2: Connected (future) - 3: Connection error (future)

**Parameters**

- `out` — Output status code

**Returns:** Always succeeds

### `IsServiceActive`

```cpp
ams::Result IsServiceActive(ams::sf::Out< u32 > out)
```

Check if the IPC service is active.

@gdb{tag="CONFIG:IPC", msg="IsServiceActive"}

Simple ping to verify the service is responding. If this call succeeds, the sysmodule is loaded and the IPC service is operational.

**Parameters**

- `out` — Output: 1 = active, 0 = inactive (never returned)

**Returns:** Always succeeds

### `IsGameActive`

```cpp
ams::Result IsGameActive(ams::sf::Out< u32 > out)
```

Check if a game is actively using LDN.

**Parameters**

- `out` — 1 if a game is using LDN, 0 otherwise @gdb{tag="CONFIG:IPC", msg="IsGameActive"}

### `GetLdnState`

```cpp
ams::Result GetLdnState(ams::sf::Out< u32 > out)
```

Get current LDN CommState.

**Parameters**

- `out` — CommState value (0=None, 1=Initialized, 2=AccessPoint, 3=AccessPointCreated, 4=Station, 5=StationConnected) @gdb{tag="CONFIG:IPC", msg="GetLdnState"}

### `GetSessionInfo`

```cpp
ams::Result GetSessionInfo(RyuCfgOutSessionInfo out)
```

Get session information.

**Parameters**

- `out` — SessionInfoIpc struct (node count, max, local ID, is_host) @gdb{tag="CONFIG:IPC", msg="GetSessionInfo"}

### `GetLastRtt`

```cpp
ams::Result GetLastRtt(ams::sf::Out< u32 > out)
```

Get last measured RTT.

**Parameters**

- `out` — RTT in milliseconds @gdb{tag="CONFIG:IPC", msg="GetLastRtt"}

### `ForceReconnect`

```cpp
ams::Result ForceReconnect()
```

Request the MITM service to reconnect.

@gdb{tag="CONFIG:IPC", msg="ForceReconnect"}

### `GetActiveProcessId`

```cpp
ams::Result GetActiveProcessId(ams::sf::Out< u64 > out)
```

Get the process ID of the active game.

**Parameters**

- `out` — Process id (for debugging) @gdb{tag="CONFIG:IPC", msg="GetActiveProcessId"}

### `GetDebugEnabled`

```cpp
ams::Result GetDebugEnabled(ams::sf::Out< u32 > out)
```

Get whether debug logging is enabled.

@gdb{tag="CONFIG:IPC", msg="GetDebugEnabled"}

### `SetDebugEnabled`

```cpp
ams::Result SetDebugEnabled(u32 enabled)
```

Enable or disable debug logging.

**Parameters**

- `enabled` — 1 to enable, 0 to disable @gdb{tag="CONFIG:IPC", msg="SetDebugEnabled"}

### `GetDebugLevel`

```cpp
ams::Result GetDebugLevel(ams::sf::Out< u32 > out)
```

Get the debug log level (0=errors, 1=warnings, 2=info, 3=verbose).

@gdb{tag="CONFIG:IPC", msg="GetDebugLevel"}

### `SetDebugLevel`

```cpp
ams::Result SetDebugLevel(u32 level)
```

Set the debug log level.

**Parameters**

- `level` — 0=errors, 1=warnings, 2=info, 3=verbose @gdb{tag="CONFIG:IPC", msg="SetDebugLevel"}

### `SaveConfig`

```cpp
ams::Result SaveConfig(RyuCfgOutConfigResult out)
```

Save current configuration to disk.

**Parameters**

- `out` — Result of the save operation @gdb{tag="CONFIG:IPC", msg="SaveConfig"}

### `ReloadConfig`

```cpp
ams::Result ReloadConfig(RyuCfgOutConfigResult out)
```

Reload configuration from disk.

**Parameters**

- `out` — Result of the reload operation @gdb{tag="CONFIG:IPC", msg="ReloadConfig"}

### `GetServerAddress`

```cpp
ams::Result GetServerAddress(RyuCfgOutServerAddress out)
```

Get the configured server address (host + port).

Get the server address (host and port).

@gdb{tag="CONFIG:IPC", msg="GetServerAddress"}

Returns the Ryujinx LDN server address currently configured.

**Parameters**

- `out` — Output structure with host (64 bytes) and port (u16)

**Returns:** Always succeeds

### `SetServerAddress`

```cpp
ams::Result SetServerAddress(RyuCfgInServerAddress address)
```

Set the server address (host + port).

Set the server address (host and port).

Changes the server address in memory. Call SaveConfig to persist. Requires restart/reconnect to take effect.

Validates that the host string is at most MAX_HOST_LENGTH characters long and does not contain shell-injection metacharacters (`;`, `|`, `&`, backtick). Returns `result::ResultInvalidIpcInput` if the input is rejected; in that case the in-memory host is left untouched.

**Parameters**

- `address` — New server address to use @gdb{tag="CONFIG:IPC", msg="SetServerAddress"}
- `address` — New server address structure

**Returns:** Success or `result::ResultInvalidIpcInput` on validation failure

### `GetLdnEnabled`

```cpp
ams::Result GetLdnEnabled(ams::sf::Out< u32 > out)
```

Get whether LDN emulation is enabled.

Check if LDN emulation is enabled.

@gdb{tag="CONFIG:IPC", msg="GetLdnEnabled"}

When disabled, the sysmodule does not intercept LDN calls.

**Parameters**

- `out` — Output: 1 = enabled, 0 = disabled

**Returns:** Always succeeds

### `SetLdnEnabled`

```cpp
ams::Result SetLdnEnabled(u32 enabled)
```

Enable or disable LDN emulation.

Changes the setting in memory. Call SaveConfig to persist.

**Parameters**

- `enabled` — 1 to enable, 0 to disable @gdb{tag="CONFIG:IPC", msg="SetLdnEnabled"}
- `enabled` — 1 = enable, 0 = disable

**Returns:** Always succeeds

### `GetDisableP2p`

```cpp
ams::Result GetDisableP2p(ams::sf::Out< u32 > out)
```

Get whether P2P proxy is disabled.

**Parameters**

- `out` — 1 if P2P proxy is disabled, 0 if enabled @gdb{tag="CONFIG:IPC", msg="GetDisableP2p"}

### `SetDisableP2p`

```cpp
ams::Result SetDisableP2p(u32 disabled)
```

Set P2P proxy disabled state.

**Parameters**

- `disabled` — 1 to disable P2P proxy, 0 to enable @gdb{tag="CONFIG:IPC", msg="SetDisableP2p"}

### `GetUsePassphrase`

```cpp
ams::Result GetUsePassphrase(ams::sf::Out< u32 > out)
```

Get whether passphrase filtering is enabled When use_passphrase is true, LDN rooms are filtered by the configured passphrase. When false, the sysmodule connects to public rooms regardless of the passphrase value.

**Parameters**

- `out` — 1 if passphrase filtering is enabled, 0 if public @gdb{tag="CONFIG:IPC", msg="GetUsePassphrase"}

### `SetUsePassphrase`

```cpp
ams::Result SetUsePassphrase(u32 enabled)
```

Enable or disable passphrase filtering.

**Parameters**

- `enabled` — 1 to enable passphrase filtering, 0 for public rooms @gdb{tag="CONFIG:IPC", msg="SetUsePassphrase"}

### `GetPassphrase`

```cpp
ams::Result GetPassphrase(RyuCfgOutPassphraseString out)
```

Get the current LDN room passphrase.

Get the current room passphrase.

@gdb{tag="CONFIG:IPC", msg="GetPassphrase"}

Returns the passphrase used to filter LDN rooms. Empty string means public/no filtering.

**Parameters**

- `out` — Output buffer for passphrase (64 bytes, null-terminated)

**Returns:** Always succeeds

### `SetPassphrase`

```cpp
ams::Result SetPassphrase(RyuCfgPassphraseString passphrase)
```

Set the LDN room passphrase.

Set the room passphrase.

Changes the passphrase in memory. Call SaveConfig to persist.

Validates that the passphrase is at most MAX_PASSPHRASE_LENGTH characters long and contains only printable ASCII (0x20 .. 0x7E). Returns `result::ResultInvalidIpcInput` if the input is rejected; in that case the in-memory passphrase is left untouched.

**Parameters**

- `passphrase` — Null-terminated passphrase string (max 63 chars) @gdb{tag="CONFIG:IPC", msg="SetPassphrase"}
- `passphrase` — New passphrase (64 bytes, null-terminated)

**Returns:** Success or `result::ResultInvalidIpcInput` on validation failure

## struct `ryu_ldn::ipc::ServerAddressIpc`

Server address structure for IPC.

### `host`

```cpp
char host[64]
```

### `port`

```cpp
u16 port
```

### `padding`

```cpp
u16 padding
```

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
#define AMS_RYU_CFG_SERVICE_INTERFACE(C, H) \
AMS_SF_METHOD_INFO(C, H, 0,  ams::Result, GetVersion,         (RyuCfgOutVersionString out),                      (out),        ams::hos::Version_Min, ams::hos::Version_Max) \
AMS_SF_METHOD_INFO(C, H, 1,  ams::Result, GetConnectionStatus,(ams::sf::Out<u32> out),                              (out),        ams::hos::Version_Min, ams::hos::Version_Max) \
AMS_SF_METHOD_INFO(C, H, 2,  ams::Result, IsServiceActive,    (ams::sf::Out<u32> out),                              (out),        ams::hos::Version_Min, ams::hos::Version_Max) \
AMS_SF_METHOD_INFO(C, H, 3,  ams::Result, IsGameActive,       (ams::sf::Out<u32> out),                              (out),        ams::hos::Version_Min, ams::hos::Version_Max) \
AMS_SF_METHOD_INFO(C, H, 4,  ams::Result, GetLdnState,        (ams::sf::Out<u32> out),                              (out),        ams::hos::Version_Min, ams::hos::Version_Max) \
AMS_SF_METHOD_INFO(C, H, 5,  ams::Result, GetSessionInfo,     (RyuCfgOutSessionInfo out),                        (out),        ams::hos::Version_Min, ams::hos::Version_Max) \
AMS_SF_METHOD_INFO(C, H, 6,  ams::Result, GetLastRtt,         (ams::sf::Out<u32> out),                              (out),        ams::hos::Version_Min, ams::hos::Version_Max) \
AMS_SF_METHOD_INFO(C, H, 7,  ams::Result, ForceReconnect,     (),                                                   (),           ams::hos::Version_Min, ams::hos::Version_Max) \
AMS_SF_METHOD_INFO(C, H, 8,  ams::Result, GetActiveProcessId, (ams::sf::Out<u64> out),                              (out),        ams::hos::Version_Min, ams::hos::Version_Max) \
                                                                                                 \
AMS_SF_METHOD_INFO(C, H, 9,  ams::Result, GetDebugEnabled,    (ams::sf::Out<u32> out),                              (out),        ams::hos::Version_Min, ams::hos::Version_Max) \
AMS_SF_METHOD_INFO(C, H, 10, ams::Result, SetDebugEnabled,    (u32 enabled),                                        (enabled),    ams::hos::Version_Min, ams::hos::Version_Max) \
AMS_SF_METHOD_INFO(C, H, 11, ams::Result, GetDebugLevel,      (ams::sf::Out<u32> out),                              (out),        ams::hos::Version_Min, ams::hos::Version_Max) \
AMS_SF_METHOD_INFO(C, H, 12, ams::Result, SetDebugLevel,      (u32 level),                                          (level),      ams::hos::Version_Min, ams::hos::Version_Max) \
AMS_SF_METHOD_INFO(C, H, 13, ams::Result, SaveConfig,         (RyuCfgOutConfigResult out),                       (out),        ams::hos::Version_Min, ams::hos::Version_Max) \
AMS_SF_METHOD_INFO(C, H, 14, ams::Result, ReloadConfig,       (RyuCfgOutConfigResult out),                       (out),        ams::hos::Version_Min, ams::hos::Version_Max) \
                                                                                            \
AMS_SF_METHOD_INFO(C, H, 15, ams::Result, GetServerAddress,   (RyuCfgOutServerAddress out),                      (out),        ams::hos::Version_Min, ams::hos::Version_Max) \
AMS_SF_METHOD_INFO(C, H, 16, ams::Result, SetServerAddress,   (RyuCfgInServerAddress address),                    (address),    ams::hos::Version_Min, ams::hos::Version_Max) \
AMS_SF_METHOD_INFO(C, H, 17, ams::Result, GetLdnEnabled,      (ams::sf::Out<u32> out),                              (out),        ams::hos::Version_Min, ams::hos::Version_Max) \
AMS_SF_METHOD_INFO(C, H, 18, ams::Result, SetLdnEnabled,      (u32 enabled),                                        (enabled),    ams::hos::Version_Min, ams::hos::Version_Max) \
AMS_SF_METHOD_INFO(C, H, 19, ams::Result, GetDisableP2p,      (ams::sf::Out<u32> out),                              (out),        ams::hos::Version_Min, ams::hos::Version_Max) \
AMS_SF_METHOD_INFO(C, H, 20, ams::Result, SetDisableP2p,      (u32 disabled),                                       (disabled),   ams::hos::Version_Min, ams::hos::Version_Max) \
AMS_SF_METHOD_INFO(C, H, 21, ams::Result, GetUsePassphrase,   (ams::sf::Out<u32> out),                              (out),        ams::hos::Version_Min, ams::hos::Version_Max) \
AMS_SF_METHOD_INFO(C, H, 22, ams::Result, SetUsePassphrase,   (u32 enabled),                                        (enabled),    ams::hos::Version_Min, ams::hos::Version_Max) \
AMS_SF_METHOD_INFO(C, H, 23, ams::Result, GetPassphrase,      (RyuCfgOutPassphraseString out),                   (out),        ams::hos::Version_Min, ams::hos::Version_Max) \
AMS_SF_METHOD_INFO(C, H, 24, ams::Result, SetPassphrase,      (RyuCfgPassphraseString passphrase),                 (passphrase), ams::hos::Version_Min, ams::hos::Version_Max)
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

### `RyuCfgOutPassphraseString`

```cpp
using RyuCfgOutPassphraseString = ams::sf::Out<RyuCfgPassphraseString>
```

### `RyuCfgOutSessionInfo`

```cpp
using RyuCfgOutSessionInfo = ams::sf::Out<ryu_ldn::ipc::SessionInfoIpc>
```

### `RyuCfgOutConfigResult`

```cpp
using RyuCfgOutConfigResult = ams::sf::Out<ConfigResult>
```

### `RyuCfgOutServerAddress`

```cpp
using RyuCfgOutServerAddress = ams::sf::Out<ryu_ldn::ipc::ServerAddressIpc>
```

### `RyuCfgInServerAddress`

```cpp
using RyuCfgInServerAddress = const ryu_ldn::ipc::ServerAddressIpc &
```

### `R_DEFINE_NAMESPACE_RESULT_MODULE`

```cpp
R_DEFINE_NAMESPACE_RESULT_MODULE(ryu_ldn::ipc::result, 353)
```

Result codes returned by IPC setters on invalid input.

The ryu_ldn_nx config IPC service uses libstratosphere module 353 (a value chosen to be clearly outside the official Horizon module range so it never collides with a real system error). Description 1 denotes an invalid argument passed by the IPC caller.

Returned by SetPassphrase / SetServerAddress / SetDebugLevel when the caller supplies out-of-range lengths, non-printable characters, or shell-injection metacharacters.
