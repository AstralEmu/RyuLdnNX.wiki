# `sysmodule/source/ldn/ldn_config_service.hpp`

Configuration IPC service for Tesla overlay.

Provides a custom IPC interface exposed through the ldn:u MITM service for the Tesla overlay to query status and change configuration.

IPC InterfaceThe service is obtained via command 65000 on ldn:u and exposes:

Basic Commands (65001-65010)- 65001: GetVersion - Returns sysmodule version string - 65002: GetConnectionStatus - Returns server connection state - 65003: GetLdnState - Returns current LDN state - 65004: GetSessionInfo - Returns current session information - 65005: GetServerAddress - Returns configured server address - 65006: SetServerAddress - Changes server address - 65007: GetDebugEnabled - Returns debug logging state - 65008: SetDebugEnabled - Enables/disables debug logging - 65009: ForceReconnect - Forces server reconnection - 65010: GetLastRtt - Returns last ping RTT

Extended Config Commands (65011-65030)- 65011: GetPassphrase / 65012: SetPassphrase - 65013: GetLdnEnabled / 65014: SetLdnEnabled - 65017: GetConnectTimeout / 65018: SetConnectTimeout - 65019: GetPingInterval / 65020: SetPingInterval - 65021: GetReconnectDelay / 65022: SetReconnectDelay - 65023: GetMaxReconnectAttempts / 65024: SetMaxReconnectAttempts - 65025: GetDebugLevel / 65026: SetDebugLevel - 65027: GetLogToFile / 65028: SetLogToFile - 65029: SaveConfig - Save current config to file - 65030: ReloadConfig - Reload config from file

**Copyright:** Copyright (c) 2026 ryu_ldn_nx contributors @license GPL-2.0-or-later

## struct `ams::mitm::ldn::DebugSettings`

Debug settings structure for batch retrieval.

### `enabled`

```cpp
u32 enabled
```

Bool as u32.

### `level`

```cpp
u32 level
```

0-3

### `log_to_file`

```cpp
u32 log_to_file
```

Bool as u32.

### `reserved`

```cpp
u32 reserved
```

Reserved for future use.

## class `ams::mitm::ldn::LdnConfigService`

Configuration service for Tesla overlay.

This service is created per-session when the overlay requests it via command 65000 on the ldn:u MITM service.

### `LdnConfigService`

```cpp
LdnConfigService(ICommunicationService *communication)
```

Constructor.

**Parameters**

- `communication` — Pointer to parent ICommunicationService service @gdb{tag="LDN:LIFECYCLE", msg="ConfigService constructor"}

### `GetVersion`

```cpp
Result GetVersion(sf::Out< std::array< char, 32 > > out)
```

Get sysmodule version string.

**Parameters**

- `out` — Output buffer for version string (32 bytes)

**Returns:** Always succeeds @gdb{tag="LDN:LIFECYCLE", msg="Version queried"}

### `GetConnectionStatus`

```cpp
Result GetConnectionStatus(sf::Out< ConnectionStatus > out)
```

Get current connection status.

**Parameters**

- `out` — Output connection status

**Returns:** Always succeeds @gdb{tag="LDN:LIFECYCLE", msg="Connection status queried"}

### `GetLdnState`

```cpp
Result GetLdnState(sf::Out< u32 > out)
```

Get current LDN state.

**Parameters**

- `out` — Output LDN state (as u32)

**Returns:** Always succeeds @gdb{tag="LDN:LIFECYCLE", msg="LDN state queried"}

### `GetSessionInfo`

```cpp
Result GetSessionInfo(sf::Out< SessionInfo > out)
```

Get session information.

**Parameters**

- `out` — Output session info structure

**Returns:** Always succeeds @gdb{tag="LDN:LIFECYCLE", msg="Session info queried"}

### `GetServerAddress`

```cpp
Result GetServerAddress(sf::Out< ServerAddress > out)
```

Get server address.

**Parameters**

- `out` — Output server address structure

**Returns:** Always succeeds @gdb{tag="LDN:CONFIG", msg="GetServerAddress"}

### `SetServerAddress`

```cpp
Result SetServerAddress(const ServerAddress &address)
```

Set server address.

**Parameters**

- `address` — New server address

**Returns:** ResultSuccess on success @gdb{tag="LDN:CONFIG", msg="SetServerAddress"}

### `GetDebugEnabled`

```cpp
Result GetDebugEnabled(sf::Out< u32 > out)
```

Get debug logging state.

**Parameters**

- `out` — Output: 1 if enabled, 0 if disabled

**Returns:** Always succeeds @gdb{tag="LDN:CONFIG", msg="GetDebugEnabled"}

### `SetDebugEnabled`

```cpp
Result SetDebugEnabled(u32 enabled)
```

Set debug logging state.

**Parameters**

- `enabled` — 1 to enable, 0 to disable

**Returns:** Always succeeds @gdb{tag="LDN:CONFIG", msg="SetDebugEnabled"}

### `ForceReconnect`

```cpp
Result ForceReconnect()
```

Force server reconnection.

**Returns:** ResultSuccess on success @gdb{tag="LDN:OPS", msg="ForceReconnect"}

### `GetLastRtt`

```cpp
Result GetLastRtt(sf::Out< u32 > out)
```

Get last RTT in milliseconds.

**Parameters**

- `out` — Output RTT in ms

**Returns:** Always succeeds @gdb{tag="LDN:OPS", msg="GetLastRtt"}

### `GetPassphrase`

```cpp
Result GetPassphrase(sf::Out< Passphrase > out)
```

Get passphrase (65011).

**Parameters**

- `out` — Passphrase, truncated to 63 characters

**Returns:** Always succeeds @gdb{tag="LDN:CONFIG", msg="GetPassphrase"}

### `SetPassphrase`

```cpp
Result SetPassphrase(Passphrase passphrase)
```

Set passphrase (65012).

**Parameters**

- `passphrase` — New passphrase (null-terminated, 64-byte buffer)

**Returns:** Always succeeds (no validation is done here) @gdb{tag="LDN:CONFIG", msg="SetPassphrase"}

### `GetLdnEnabled`

```cpp
Result GetLdnEnabled(sf::Out< u32 > out)
```

Get LDN enabled state (65013).

**Parameters**

- `out` — 1 if LDN emulation is enabled, 0 otherwise

**Returns:** Always succeeds @gdb{tag="LDN:CONFIG", msg="GetLdnEnabled"}

### `SetLdnEnabled`

```cpp
Result SetLdnEnabled(u32 enabled)
```

Set LDN enabled state (65014).

**Parameters**

- `enabled` — Non-zero to enable LDN emulation, 0 to disable

**Returns:** Always succeeds @gdb{tag="LDN:CONFIG", msg="SetLdnEnabled"}

### `GetConnectTimeout`

```cpp
Result GetConnectTimeout(sf::Out< u32 > out)
```

Get connect timeout in ms (65017).

**Parameters**

- `out` — Timeout in ms (fixed value, not configurable)

**Returns:** Always succeeds @gdb{tag="LDN:CONFIG", msg="GetConnectTimeout"}

### `SetConnectTimeout`

```cpp
Result SetConnectTimeout(u32 timeout_ms)
```

Set connect timeout in ms (65018).

No-op kept for IPC protocol compatibility (the timeout is fixed).

**Parameters**

- `timeout_ms` — Ignored

**Returns:** Always succeeds @gdb{tag="LDN:CONFIG", msg="SetConnectTimeout"}

### `GetPingInterval`

```cpp
Result GetPingInterval(sf::Out< u32 > out)
```

Get ping interval in ms (65019).

**Parameters**

- `out` — Interval in ms (fixed at 0: the server drives pings)

**Returns:** Always succeeds @gdb{tag="LDN:CONFIG", msg="GetPingInterval"}

### `SetPingInterval`

```cpp
Result SetPingInterval(u32 interval_ms)
```

Set ping interval in ms (65020).

No-op kept for IPC protocol compatibility (the interval is fixed).

**Parameters**

- `interval_ms` — Ignored

**Returns:** Always succeeds @gdb{tag="LDN:CONFIG", msg="SetPingInterval"}

### `GetReconnectDelay`

```cpp
Result GetReconnectDelay(sf::Out< u32 > out)
```

Get reconnect delay in ms (65021).

**Parameters**

- `out` — Initial reconnect delay in ms (fixed value)

**Returns:** Always succeeds @gdb{tag="LDN:CONFIG", msg="GetReconnectDelay"}

### `SetReconnectDelay`

```cpp
Result SetReconnectDelay(u32 delay_ms)
```

Set reconnect delay in ms (65022).

No-op kept for IPC protocol compatibility (the delay is fixed).

**Parameters**

- `delay_ms` — Ignored

**Returns:** Always succeeds @gdb{tag="LDN:CONFIG", msg="SetReconnectDelay"}

### `GetMaxReconnectAttempts`

```cpp
Result GetMaxReconnectAttempts(sf::Out< u32 > out)
```

Get max reconnect attempts (65023).

**Parameters**

- `out` — Attempts (fixed at 0, meaning auto-reconnect is off)

**Returns:** Always succeeds @gdb{tag="LDN:CONFIG", msg="GetMaxReconnectAttempts"}

### `SetMaxReconnectAttempts`

```cpp
Result SetMaxReconnectAttempts(u32 attempts)
```

Set max reconnect attempts (65024).

No-op kept for IPC protocol compatibility (the value is fixed).

**Parameters**

- `attempts` — Ignored

**Returns:** Always succeeds @gdb{tag="LDN:CONFIG", msg="SetMaxReconnectAttempts"}

### `GetDebugLevel`

```cpp
Result GetDebugLevel(sf::Out< u32 > out)
```

Get debug level 0-3 (65025).

**Parameters**

- `out` — Current log verbosity

**Returns:** Always succeeds @gdb{tag="LDN:CONFIG", msg="GetDebugLevel"}

### `SetDebugLevel`

```cpp
Result SetDebugLevel(u32 level)
```

Set debug level 0-3 (65026).

**Parameters**

- `level` — New log verbosity, passed to the ConfigManager as is

**Returns:** Always succeeds @gdb{tag="LDN:CONFIG", msg="SetDebugLevel"}

### `GetLogToFile`

```cpp
Result GetLogToFile(sf::Out< u32 > out)
```

Get log to file state (65027).

Maps to the debug.enabled config key.

**Parameters**

- `out` — 1 if debug logging is enabled, 0 otherwise

**Returns:** Always succeeds @gdb{tag="LDN:CONFIG", msg="GetLogToFile"}

### `SetLogToFile`

```cpp
Result SetLogToFile(u32 enabled)
```

Set log to file state (65028).

Maps to the debug.enabled config key.

**Parameters**

- `enabled` — Non-zero to enable debug logging, 0 to disable

**Returns:** Always succeeds @gdb{tag="LDN:CONFIG", msg="SetLogToFile"}

### `SaveConfig`

```cpp
Result SaveConfig(sf::Out< ConfigResult > out)
```

Save config to file (65029).

**Parameters**

- `out` — Result of save operation

**Returns:** Always succeeds; the operation outcome is in out @gdb{tag="LDN:CONFIG", msg="SaveConfig"}

### `ReloadConfig`

```cpp
Result ReloadConfig(sf::Out< ConfigResult > out)
```

Reload config from file (65030).

**Parameters**

- `out` — Result of reload operation

**Returns:** Always succeeds; the operation outcome is in out @gdb{tag="LDN:CONFIG", msg="ReloadConfig"}

### `ToIpcResult`

```cpp
ConfigResult ToIpcResult(ryu_ldn::config::ConfigResult result)
```

Map a config-file result to the IPC ConfigResult.

Shared by SaveConfig and ReloadConfig. Any value that has no IPC counterpart is reported as IoError.

**Parameters**

- `result` — Result returned by the ConfigManager

**Returns:** The matching IPC ConfigResult

## struct `ams::mitm::ldn::NetworkSettings`

Network settings structure for batch retrieval.

### `connect_timeout_ms`

```cpp
u32 connect_timeout_ms
```

Connection timeout in milliseconds.

### `ping_interval_ms`

```cpp
u32 ping_interval_ms
```

Ping interval in milliseconds.

### `reconnect_delay_ms`

```cpp
u32 reconnect_delay_ms
```

Initial reconnect delay in milliseconds.

### `max_reconnect_attempts`

```cpp
u32 max_reconnect_attempts
```

Max reconnect attempts (0 = no retry).

## struct `ams::mitm::ldn::Passphrase`

Passphrase structure for IPC.

### `passphrase`

```cpp
char passphrase[64]
```

Null-terminated passphrase (max 63 characters).

## struct `ams::mitm::ldn::ServerAddress`

Server address structure.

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
