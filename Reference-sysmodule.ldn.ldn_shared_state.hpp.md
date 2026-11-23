# `sysmodule/source/ldn/ldn_shared_state.hpp`

Shared runtime state singleton for LDN information.

This module provides a thread-safe singleton for sharing runtime LDN state between the MITM service (ldn:u) and the configuration service (ryu:cfg).

The MITM service updates the state when: - A game initializes/finalizes LDN - LDN state transitions occur - Session info changes (players join/leave) - RTT measurements are received

The configuration service reads the state to: - Report game active status to the overlay - Provide runtime LDN info (state, session, latency) - Handle force reconnect requests

**Copyright:** Copyright (c) 2026 ryu_ldn_nx contributors @license GPL-2.0-or-later

## class `ams::mitm::ldn::SharedState`

Shared runtime state singleton.

This class provides a thread-safe singleton for sharing runtime LDN state between the MITM service (which updates the state) and the ryu:cfg service (which exposes it to the overlay).

All methods are thread-safe and use a mutex for synchronization.

Example: // In MITM service (ICommunicationService) auto& state = SharedState::GetInstance(); state.SetGameActive(true, client_process_id); state.SetLdnState(CommState::Initialized); // In config service (ryu:cfg) auto& state = SharedState::GetInstance(); if (state.IsGameActive()) { CommState ldn_state = state.GetLdnState(); // Return to overlay }

### `GetInstance`

```cpp
SharedState & GetInstance()
```

Get the singleton instance.

**Returns:** Reference to the global SharedState instance @gdb{tag="LDN:STATE", msg="SharedState: constructor"}

### `Reset`

```cpp
void Reset()
```

Reset all state to defaults.

Used for testing and cleanup. @gdb{tag="LDN:STATE", msg="SharedState: Reset"}

### `SetGameActive`

```cpp
void SetGameActive(bool active, u64 process_id)
```

Set game active state.

Called by MITM service when a game initializes or finalizes LDN. When set to false, also resets all runtime state.

**Parameters**

- `active` — True if a game is using LDN
- `process_id` — Process ID of the game (0 when inactive) @gdb{tag="LDN:STATE", msg="SetGameActive: active=%d pid=%lu", args="$x1, $x2"}

### `IsGameActive`

```cpp
bool IsGameActive() const
```

Check if a game is actively using LDN.

**Returns:** True if a game is using LDN @gdb{tag="LDN:STATE", msg="IsGameActive"}

### `GetActiveProcessId`

```cpp
u64 GetActiveProcessId() const
```

Get the process ID of the active game.

**Returns:** Process ID, or 0 if no game is active @gdb{tag="LDN:STATE", msg="GetActiveProcessId"}

### `SetLdnPid`

```cpp
void SetLdnPid(u64 pid)
```

Set the PID that has opened ldn:u service.

Called immediately when LdnMitMService is created, BEFORE Initialize(). This allows BSD MITM to know which process to intercept even before the game calls Initialize().

**Parameters**

- `pid` — Process ID that opened ldn:u, or 0 to clear @gdb{tag="LDN:STATE", msg="SetLdnPid: pid=%lu", args="$x1"}

### `GetLdnPid`

```cpp
u64 GetLdnPid() const
```

Get the PID that has opened ldn:u service.

**Returns:** Process ID, or 0 if no process has opened ldn:u @gdb{tag="LDN:STATE", msg="GetLdnPid"}

### `IsLdnPid`

```cpp
bool IsLdnPid(u64 pid) const
```

Check if a PID has opened ldn:u.

**Parameters**

- `pid` — Process ID to check

**Returns:** true if this PID has opened ldn:u @gdb{tag="LDN:STATE", msg="IsLdnPid: pid=%lu", args="$x1"}

### `LoadLdnWhitelist`

```cpp
void LoadLdnWhitelist(const std::vector< u64 > &game_ids)
```

Load the LDN game whitelist.

Called at startup to load the list of games that support LDN. This replaces any existing whitelist.

**Parameters**

- `game_ids` — Vector of program IDs that support LDN @gdb{tag="LDN:STATE", msg="LoadLdnWhitelist"}

### `IsLdnGame`

```cpp
bool IsLdnGame(u64 program_id) const
```

Check if a program_id is in the LDN whitelist.

Called by BSD ShouldMitm to decide whether to intercept.

**Parameters**

- `program_id` — The program ID to check

**Returns:** true if this program is in the whitelist @gdb{tag="LDN:STATE", msg="IsLdnGame: program_id=0x%lx", args="$x1"}

### `GetWhitelistSize`

```cpp
size_t GetWhitelistSize() const
```

Get the number of games in the whitelist.

**Returns:** Number of games loaded @gdb{tag="LDN:STATE", msg="GetWhitelistSize"}

### `SetLdnState`

```cpp
void SetLdnState(CommState state)
```

Set current LDN communication state.

Called by MITM service on state transitions.

**Parameters**

- `state` — New LDN state @gdb{tag="LDN:STATE", msg="SetLdnState: state=%d", args="$x1"}

### `GetLdnState`

```cpp
CommState GetLdnState() const
```

Get current LDN communication state.

**Returns:** Current LDN state @gdb{tag="LDN:STATE", msg="GetLdnState"}

### `SetSessionInfo`

```cpp
void SetSessionInfo(u8 node_count, u8 max_nodes, u8 local_node_id, bool is_host)
```

Set session information.

Called by MITM service when network info is updated.

**Parameters**

- `node_count` — Current number of nodes
- `max_nodes` — Maximum nodes allowed
- `local_node_id` — This node's ID
- `is_host` — True if this node is the host @gdb{tag="LDN:STATE", msg="SetSessionInfo: node_count=%d max=%d local=%d is_host=%d", args="$x1, $x2, $x3, $x4"}

### `GetSessionInfo`

```cpp
void GetSessionInfo(u8 &node_count, u8 &max_nodes, u8 &local_node_id, bool &is_host) const
```

Get session information.

**Parameters**

- `node_count` — Current number of nodes
- `max_nodes` — Maximum nodes allowed
- `local_node_id` — This node's ID
- `is_host` — True if this node is the host @gdb{tag="LDN:STATE", msg="GetSessionInfo"}

### `GetSessionInfoStruct`

```cpp
SessionInfo GetSessionInfoStruct() const
```

Get session information as struct.

**Returns:** SessionInfo structure for IPC @gdb{tag="LDN:STATE", msg="GetSessionInfoStruct"}

### `SetLastRtt`

```cpp
void SetLastRtt(u32 rtt_ms)
```

Set last measured RTT.

Called by network client after ping response.

**Parameters**

- `rtt_ms` — Round-trip time in milliseconds @gdb{tag="LDN:STATE", msg="SetLastRtt: rtt=%u", args="$x1"}

### `GetLastRtt`

```cpp
u32 GetLastRtt() const
```

Get last measured RTT.

**Returns:** Round-trip time in milliseconds, or 0 if not measured @gdb{tag="LDN:STATE", msg="GetLastRtt"}

### `RequestReconnect`

```cpp
void RequestReconnect()
```

Request a reconnection.

Called by config service when user requests reconnect from overlay. The MITM service should periodically check and consume this flag. @gdb{tag="LDN:STATE", msg="RequestReconnect"}

### `ConsumeReconnectRequest`

```cpp
bool ConsumeReconnectRequest()
```

Consume reconnect request.

Called by MITM service to check and clear the reconnect flag.

**Returns:** True if reconnect was requested (flag is cleared) @gdb{tag="LDN:STATE", msg="ConsumeReconnectRequest"}

### `IncrementSessionCount`

```cpp
void IncrementSessionCount()
```

Increment the active IPC session count.

Called in the constructor of each MITM session (ldn:u and bsd:u). When the game dies, Atmosphere closes all sessions and the destructor decrements the counter for each one. @gdb{tag="LDN:STATE", msg="IncrementSessionCount"}

### `DecrementSessionCount`

```cpp
u32 DecrementSessionCount()
```

Decrement the active IPC session count.

Called in the destructor of each MITM session. When it reaches 0, no more sessions exist — the game has exited.

**Returns:** The new count after the decrement @gdb{tag="LDN:STATE", msg="DecrementSessionCount"}

### `GetActiveSessionCount`

```cpp
u32 GetActiveSessionCount() const
```

Get the current active session count.

**Returns:** Number of active IPC sessions (ldn:u + bsd:u) @gdb{tag="LDN:STATE", msg="GetActiveSessionCount"}

### `SharedState`

```cpp
SharedState(const SharedState &)=delete
```

### `operator=`

```cpp
SharedState & operator=(const SharedState &)=delete
```
