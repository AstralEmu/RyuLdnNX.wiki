# `overlay/source/ryu_ldn_ipc.h`

IPC client for ryu_ldn_nx sysmodule.

Provides functions to communicate with the ryu_ldn_nx sysmodule for retrieving status information and changing configuration.

Service NameThe sysmodule exposes a standalone IPC service: ryu:cfg

IPC Command IDs (ryu:cfg service)Command IDs match ConfigCmd in config_ipc_service.hpp.

Sysmodule Status (0-8)ID Command Description 0 GetVersion Get sysmodule version string 1 GetConnectionStatus Get current connection state 2 IsServiceActive Ping to check service is running 3 IsGameActive Check if game is using LDN 4 GetLdnState Get current LDN CommState (0-6) 5 GetSessionInfo Get session info struct 6 GetLastRtt Get last measured RTT (ms) 7 ForceReconnect Request MITM to reconnect 8 GetActiveProcessId Get PID of active game (debug)

Sysmodule General Settings (9-14)ID Command Description 9 GetDebugEnabled Check debug logging state 10 SetDebugEnabled Toggle debug logging 11 GetDebugLevel Get log verbosity (0-3) 12 SetDebugLevel Set log verbosity 13 SaveConfig Persist config to SD card 14 ReloadConfig Reload config from SD card

Sysmodule Configuration Manager (15-24)ID Command Description 15 GetServerAddress Get server host and port 16 SetServerAddress Set server host and port 17 GetLdnEnabled Check if LDN emulation is on 18 SetLdnEnabled Toggle LDN emulation 19 GetDisableP2p Check P2P proxy disabled state 20 SetDisableP2p Set P2P proxy disabled state 21 GetUsePassphrase Check passphrase filtering state 22 SetUsePassphrase Toggle passphrase filtering 23 GetPassphrase Get room passphrase 24 SetPassphrase Set room passphrase

**Copyright:** Copyright (c) 2026 ryu_ldn_nx contributors @license GPL-2.0-or-later

## struct `RyuLdnConfigService`

Configuration service handle.

### `s`

```cpp
Service s
```

libnx service session to the ryu:cfg port

## struct `RyuLdnSessionInfo`

Session information structure.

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

### `RyuLdnConnectionStatus`

```cpp
enum RyuLdnConnectionStatus
```

Connection status enumeration.

- `RyuLdnStatus_Disconnected` — Not connected to server.
- `RyuLdnStatus_Connecting` — Connection in progress.
- `RyuLdnStatus_Connected` — Connected, handshake pending.
- `RyuLdnStatus_Ready` — Fully connected and ready.
- `RyuLdnStatus_Error` — Connection error.

### `RyuLdnState`

```cpp
enum RyuLdnState
```

LDN communication state.

Mirrors the CommState enum from the sysmodule.

- `RyuLdnState_None` — Not initialized.
- `RyuLdnState_Initialized` — Initialized, ready to open AP or Station.
- `RyuLdnState_AccessPoint` — Access point mode, ready to create network.
- `RyuLdnState_AccessPointCreated` — Network created, accepting connections.
- `RyuLdnState_Station` — Station mode, ready to scan/connect.
- `RyuLdnState_StationConnected` — Connected to a network.
- `RyuLdnState_Error` — Error state.

### `RyuLdnConfigResult`

```cpp
enum RyuLdnConfigResult
```

Configuration operation result.

- `RyuLdnConfigResult_Success`
- `RyuLdnConfigResult_FileNotFound`
- `RyuLdnConfigResult_ParseError`
- `RyuLdnConfigResult_IoError`
- `RyuLdnConfigResult_InvalidValue`

### `ryuLdnInitialize`

```cpp
Result ryuLdnInitialize(void)
```

Initialize connection to ryu:cfg service.

This opens a connection to the standalone ryu:cfg service. Call ryuLdnExit() when done.

**Returns:** Result code (0 on success)

### `ryuLdnExit`

```cpp
void ryuLdnExit(void)
```

Close connection to ryu:cfg service.

### `ryuLdnGetService`

```cpp
RyuLdnConfigService * ryuLdnGetService(void)
```

Get the configuration service handle.

**Returns:** Pointer to internal service (valid after ryuLdnInitialize)

### `ryuLdnGetVersion`

```cpp
Result ryuLdnGetVersion(RyuLdnConfigService *s, char *version)
```

Get sysmodule version string.

**Parameters**

- `s` — Configuration service
- `version` — Output buffer (at least 32 bytes)

**Returns:** Result code

### `ryuLdnGetConnectionStatus`

```cpp
Result ryuLdnGetConnectionStatus(RyuLdnConfigService *s, RyuLdnConnectionStatus *status)
```

Get current connection status.

**Parameters**

- `s` — Configuration service
- `status` — Output status

**Returns:** Result code

### `ryuLdnIsServiceActive`

```cpp
Result ryuLdnIsServiceActive(RyuLdnConfigService *s, u32 *active)
```

Check if sysmodule is active.

**Parameters**

- `s` — Configuration service
- `active` — Output: 1 if active, 0 otherwise

**Returns:** Result code

### `ryuLdnIsGameActive`

```cpp
Result ryuLdnIsGameActive(RyuLdnConfigService *s, u32 *active)
```

Check if a game is actively using LDN.

**Parameters**

- `s` — Configuration service
- `active` — Output: 1 if game is active, 0 otherwise

**Returns:** Result code

### `ryuLdnGetLdnState`

```cpp
Result ryuLdnGetLdnState(RyuLdnConfigService *s, RyuLdnState *state)
```

Get current LDN communication state.

**Parameters**

- `s` — Configuration service
- `state` — Output LDN state

**Returns:** Result code

### `ryuLdnGetSessionInfo`

```cpp
Result ryuLdnGetSessionInfo(RyuLdnConfigService *s, RyuLdnSessionInfo *info)
```

Get session information.

**Parameters**

- `s` — Configuration service
- `info` — Output session info structure

**Returns:** Result code

### `ryuLdnGetLastRtt`

```cpp
Result ryuLdnGetLastRtt(RyuLdnConfigService *s, u32 *rtt_ms)
```

Get last measured round-trip time.

**Parameters**

- `s` — Configuration service
- `rtt_ms` — Output RTT in milliseconds

**Returns:** Result code

### `ryuLdnForceReconnect`

```cpp
Result ryuLdnForceReconnect(RyuLdnConfigService *s)
```

Request the MITM service to reconnect.

**Parameters**

- `s` — Configuration service

**Returns:** Result code

### `ryuLdnGetActiveProcessId`

```cpp
Result ryuLdnGetActiveProcessId(RyuLdnConfigService *s, u64 *pid)
```

Get process ID of the active game.

**Parameters**

- `s` — Configuration service
- `pid` — Output process ID (0 if no game active)

**Returns:** Result code

### `ryuLdnGetDebugEnabled`

```cpp
Result ryuLdnGetDebugEnabled(RyuLdnConfigService *s, u32 *enabled)
```

Get debug logging state.

**Parameters**

- `s` — Configuration service
- `enabled` — Output: 1 if enabled, 0 if disabled

**Returns:** Result code

### `ryuLdnSetDebugEnabled`

```cpp
Result ryuLdnSetDebugEnabled(RyuLdnConfigService *s, u32 enabled)
```

Enable/disable debug logging.

**Parameters**

- `s` — Configuration service
- `enabled` — 1 to enable, 0 to disable

**Returns:** Result code

### `ryuLdnGetDebugLevel`

```cpp
Result ryuLdnGetDebugLevel(RyuLdnConfigService *s, u32 *level)
```

Get debug level (0-3).

**Parameters**

- `s` — Configuration service
- `level` — Output level (0=Error, 1=Warn, 2=Info, 3=Verbose)

**Returns:** Result code

### `ryuLdnSetDebugLevel`

```cpp
Result ryuLdnSetDebugLevel(RyuLdnConfigService *s, u32 level)
```

Set debug level (0-3).

**Parameters**

- `s` — Configuration service
- `level` — Level (0=Error, 1=Warn, 2=Info, 3=Verbose)

**Returns:** Result code

### `ryuLdnSaveConfig`

```cpp
Result ryuLdnSaveConfig(RyuLdnConfigService *s, RyuLdnConfigResult *result)
```

Save configuration to file.

**Parameters**

- `s` — Configuration service
- `result` — Output operation result

**Returns:** Result code

### `ryuLdnReloadConfig`

```cpp
Result ryuLdnReloadConfig(RyuLdnConfigService *s, RyuLdnConfigResult *result)
```

Reload configuration from file.

**Parameters**

- `s` — Configuration service
- `result` — Output operation result

**Returns:** Result code

### `ryuLdnGetServerAddress`

```cpp
Result ryuLdnGetServerAddress(RyuLdnConfigService *s, char *host, u16 *port)
```

Get configured server address.

**Parameters**

- `s` — Configuration service
- `host` — Output host buffer (at least 64 bytes)
- `port` — Output port

**Returns:** Result code

### `ryuLdnSetServerAddress`

```cpp
Result ryuLdnSetServerAddress(RyuLdnConfigService *s, const char *host, u16 port)
```

Set server address.

**Parameters**

- `s` — Configuration service
- `host` — Server hostname
- `port` — Server port

**Returns:** Result code

### `ryuLdnGetLdnEnabled`

```cpp
Result ryuLdnGetLdnEnabled(RyuLdnConfigService *s, u32 *enabled)
```

Get LDN enabled state.

**Parameters**

- `s` — Configuration service
- `enabled` — Output: 1 if enabled, 0 if disabled

**Returns:** Result code

### `ryuLdnSetLdnEnabled`

```cpp
Result ryuLdnSetLdnEnabled(RyuLdnConfigService *s, u32 enabled)
```

Set LDN enabled state.

**Parameters**

- `s` — Configuration service
- `enabled` — 1 to enable, 0 to disable

**Returns:** Result code

### `ryuLdnGetDisableP2p`

```cpp
Result ryuLdnGetDisableP2p(RyuLdnConfigService *s, u32 *disabled)
```

Get P2P proxy disabled state.

When P2P is disabled, all traffic goes through the relay server. P2P proxy is disabled by default (disable_p2p = 1).

**Parameters**

- `s` — Configuration service
- `disabled` — Output: 1 if P2P proxy is disabled, 0 if enabled

**Returns:** Result code

### `ryuLdnSetDisableP2p`

```cpp
Result ryuLdnSetDisableP2p(RyuLdnConfigService *s, u32 disabled)
```

Set P2P proxy disabled state.

**Parameters**

- `s` — Configuration service
- `disabled` — 1 to disable P2P proxy, 0 to enable

**Returns:** Result code

### `ryuLdnGetUsePassphrase`

```cpp
Result ryuLdnGetUsePassphrase(RyuLdnConfigService *s, u32 *enabled)
```

Get passphrase filtering state.

When use_passphrase is true, LDN rooms are filtered by the passphrase — only players with the same passphrase can see and join each other's sessions.

**Parameters**

- `s` — Configuration service
- `enabled` — Output: 1 if passphrase filtering is enabled, 0 if disabled

**Returns:** Result code

### `ryuLdnSetUsePassphrase`

```cpp
Result ryuLdnSetUsePassphrase(RyuLdnConfigService *s, u32 enabled)
```

Set passphrase filtering state.

**Parameters**

- `s` — Configuration service
- `enabled` — 1 to enable passphrase filtering, 0 to disable

**Returns:** Result code

### `ryuLdnGetPassphrase`

```cpp
Result ryuLdnGetPassphrase(RyuLdnConfigService *s, char *passphrase)
```

Get passphrase.

**Parameters**

- `s` — Configuration service
- `passphrase` — Output buffer (at least 64 bytes)

**Returns:** Result code

### `ryuLdnSetPassphrase`

```cpp
Result ryuLdnSetPassphrase(RyuLdnConfigService *s, const char *passphrase)
```

Set passphrase.

**Parameters**

- `s` — Configuration service
- `passphrase` — Passphrase string (max 63 chars)

**Returns:** Result code

### `ryuLdnStateToString`

```cpp
const char * ryuLdnStateToString(RyuLdnState state)
```

Convert LDN state to human-readable string.

**Parameters**

- `state` — LDN state value

**Returns:** Static string describing the state
