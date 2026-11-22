# `sysmodule/source/ldn/ldn_network_timeout.hpp`

Network inactivity timeout manager.

This class manages automatic disconnection from the server after a period of inactivity to conserve server resources. Mirrors Ryujinx's NetworkTimeout.

Usage Pattern- RefreshTimeout(): Called after Scan or network disconnection - DisableTimeout(): Called when entering a network (CreateNetwork, Connect) - After timeout expires, the callback disconnects from server

Ryujinx Compatibility- InactiveTimeout: 6000ms (6 seconds) - Same behavior: disconnect from server when idle

**Copyright:** Copyright (c) 2026 ryu_ldn_nx contributors @license GPL-2.0-or-later

## class `ams::mitm::ldn::NetworkTimeout`

Network inactivity timeout manager.

Manages automatic disconnection from the RyuLdn server after a period of inactivity (no active network session).

Thread SafetyAll methods are thread-safe via mutex protection.

### `DEFAULT_IDLE_TIMEOUT_MS`

```cpp
uint64_t DEFAULT_IDLE_TIMEOUT_MS
```

Default inactive timeout (matches Ryujinx).

### `NetworkTimeout`

```cpp
NetworkTimeout(uint64_t idle_timeout_ms, TimeoutCallback callback)
```

Constructor.

**Parameters**

- `idle_timeout_ms` — Timeout duration in milliseconds
- `callback` — Function to call when timeout expires

### `~NetworkTimeout`

```cpp
~NetworkTimeout()
```

Destructor - cancels any pending timeout.

### `NetworkTimeout`

```cpp
NetworkTimeout(const NetworkTimeout &)=delete
```

### `operator=`

```cpp
NetworkTimeout & operator=(const NetworkTimeout &)=delete
```

### `RefreshTimeout`

```cpp
bool RefreshTimeout()
```

Refresh the timeout (restart the timer).

Called after operations that keep the connection alive but don't require being in a network (e.g., Scan, DisconnectNetwork).

**Returns:** true always (for compatibility)

### `DisableTimeout`

```cpp
void DisableTimeout()
```

Disable the timeout (cancel any pending timer).

Called when entering a network session (CreateNetwork, Connect). The connection should stay alive while in a network.

### `CheckTimeout`

```cpp
bool CheckTimeout(uint64_t current_time_ms)
```

Check if timeout has expired.

Called periodically from update loop to check if timeout has elapsed and the callback should be invoked.

**Parameters**

- `current_time_ms` — Current time in milliseconds

**Returns:** true if timeout expired and callback was invoked

### `IsActive`

```cpp
bool IsActive() const
```

Check if timeout is currently active.

**Returns:** true while a timeout is armed
