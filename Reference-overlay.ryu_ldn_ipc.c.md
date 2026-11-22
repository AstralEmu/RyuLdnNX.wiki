# `overlay/source/ryu_ldn_ipc.c`

IPC client implementation for ryu_ldn_nx sysmodule.

Connects to the standalone ryu:cfg IPC service provided by the sysmodule. Command IDs match ConfigCmd in config_ipc_service.hpp.

Defensive measures- **NULL service guard (M6)**: every public function that takes a `RyuLdnConfigService*` parameter returns `RyuLdn_ResultInvalidArg` immediately when the pointer is NULL. This prevents a NULL-deref crash in `serviceDispatch*` if the overlay code forgot to call `ryuLdnInitialize()` first or if the service handle could not be obtained. - **Zero-initialized output buffers (M5)**: every local buffer passed to `serviceDispatchOut` is `memset` to zero before the dispatch call. The IPC server may only partially fill the buffer (e.g., a shorter version string, a struct with reserved padding); without zeroing, the unfilled bytes would carry uninitialized stack data back to the caller, which could then leak into the overlay UI or be memcpy'd into a larger structure. Zeroing guarantees deterministic, leak-free output.

**Copyright:** Copyright (c) 2026 ryu_ldn_nx contributors @license GPL-2.0-or-later

## Functions and declarations

### `RyuLdn_ResultInvalidArg`

```cpp
#define RyuLdn_ResultInvalidArg MAKERESULT(1, 2)
```

Result code returned when a public IPC function is called with a NULL service pointer.

Uses libnx module 1 (Kernel) description 2 (InvalidArg). Any non-zero value is sufficient — the overlay checks success via R_SUCCEEDED(rc), which treats any non-zero Result as failure.

### `@214232044121310137222370132012372000375235103221`

```cpp
enum @214232044121310137222370132012372000375235103221
```

IPC Command IDs for ryu:cfg service

These match the ConfigCmd enum in config_ipc_service.hpp.

- `RyuCfgCmd_GetVersion`
- `RyuCfgCmd_GetConnectionStatus`
- `RyuCfgCmd_IsServiceActive`
- `RyuCfgCmd_IsGameActive`
- `RyuCfgCmd_GetLdnState`
- `RyuCfgCmd_GetSessionInfo`
- `RyuCfgCmd_GetLastRtt`
- `RyuCfgCmd_ForceReconnect`
- `RyuCfgCmd_GetActiveProcessId`
- `RyuCfgCmd_GetDebugEnabled`
- `RyuCfgCmd_SetDebugEnabled`
- `RyuCfgCmd_GetDebugLevel`
- `RyuCfgCmd_SetDebugLevel`
- `RyuCfgCmd_SaveConfig`
- `RyuCfgCmd_ReloadConfig`
- `RyuCfgCmd_GetServerAddress`
- `RyuCfgCmd_SetServerAddress`
- `RyuCfgCmd_GetLdnEnabled`
- `RyuCfgCmd_SetLdnEnabled`
- `RyuCfgCmd_GetDisableP2p`
- `RyuCfgCmd_SetDisableP2p`
- `RyuCfgCmd_GetUsePassphrase`
- `RyuCfgCmd_SetUsePassphrase`
- `RyuCfgCmd_GetPassphrase`
- `RyuCfgCmd_SetPassphrase`

### `g_ryuCfgService`

```cpp
RyuLdnConfigService g_ryuCfgService
```

Global service handle.

### `g_ryuCfgInitialized`

```cpp
bool g_ryuCfgInitialized
```

True between a successful ryuLdnInitialize() and ryuLdnExit().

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
