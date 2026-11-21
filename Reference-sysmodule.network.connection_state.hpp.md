# `sysmodule/source/network/connection_state.hpp`

Connection state machine for managing network connection lifecycle.

**Copyright:** Copyright (c) 2026 ryu_ldn_nx contributors @license GPL-2.0-or-later

## class `ryu_ldn::network::ConnectionStateMachine`

Connection state machine.

Manages the connection lifecycle with well-defined states and transitions. Thread-safe when using the provided atomic operations.

State diagram: Connect Disconnected ──────────────► Connecting ▲ │ │ Success│Fail │ ▼ │ Disconnect Connected ◄──────────────────── │ │ Handshake │ ▼ │ Handshaking │ │ │ Success │ Fail │ ▼ ▼ │ Ready Backoff │ │ │ │ ConnectionLost │ │ BackoffExpired │ ▼ ▼ ◄────────────────── Backoff ► Retrying ──► Connecting

### `ConnectionStateMachine`

```cpp
ConnectionStateMachine()
```

Constructor - starts in Disconnected state.

Constructor initializes state machine in Disconnected state.

@gdb{tag="NETWORK:STATE_MACHINE", msg="State transition"}

The state machine starts in the Disconnected state with no callback registered and zero retry count.

### `get_state`

```cpp
ConnectionState get_state() const
```

Get current connection state.

**Returns:** Current state

### `is_connected`

```cpp
bool is_connected() const
```

Check if currently connected (Connected, Handshaking, or Ready).

Check if currently in a connected state.

A connection is considered "connected" if TCP is established, regardless of whether handshake is complete.

**Returns:** true if in a connected state @gdb{tag="NETWORK:STATE_MACHINE", msg="is_connected"}

### `is_ready`

```cpp
bool is_ready() const
```

Check if fully ready (handshake complete).

**Returns:** true if in Ready state

### `is_transitioning`

```cpp
bool is_transitioning() const
```

Check if in a transitional state (Connecting, Handshaking, etc.).

Check if in a transitional (non-stable) state.

Transitional states are intermediate states where the connection is neither fully established nor fully disconnected.

**Returns:** true if transitioning @gdb{tag="NETWORK:STATE_MACHINE", msg="is_transitioning"}

### `process_event`

```cpp
TransitionResult process_event(ConnectionEvent event)
```

Process an event and perform state transition.

Process an event and perform state transition if valid.

This is the main entry point for driving the state machine. Events are validated against the current state, and if a valid transition exists, it is executed.

**Parameters**

- `event` — Event to process
- `event` — Event to process

**Returns:** Result of the transition attempt @gdb{tag="NETWORK:STATE_MACHINE", msg="Processing event"}

### `set_state_change_callback`

```cpp
void set_state_change_callback(StateChangeCallback callback)
```

Set callback for state changes.

Set callback for state change notifications.

The callback will be invoked after each successful state transition with the old state, new state, and triggering event.

**Parameters**

- `callback` — Function to call on state change (nullptr to disable) @gdb{tag="NETWORK:STATE_MACHINE", msg="set_state_change_callback: cb=%p", args="$x0"}
- `callback` — Function pointer to callback, or nullptr to disable

### `get_retry_count`

```cpp
uint32_t get_retry_count() const
```

Get retry count since last successful connection.

**Returns:** Number of retry attempts

### `reset_retry_count`

```cpp
void reset_retry_count()
```

Reset retry count (call on successful connection).

### `force_state`

```cpp
void force_state(ConnectionState state)
```

Force state (use with caution, bypasses transition validation).

Force state machine into a specific state.

This method bypasses all transition validation and directly sets the state. Use with caution - primarily for testing or error recovery scenarios.

**Warning:** Does not invoke the state change callback **Warning:** Does not update retry count

**Parameters**

- `state` — State to force @gdb{tag="NETWORK:STATE_MACHINE", msg="force_state: new=%d", args="$x1"}
- `state` — State to force

### `state_to_string`

```cpp
const char * state_to_string(ConnectionState state)
```

Convert state to string for logging.

Convert ConnectionState enum to human-readable string.

**Parameters**

- `state` — State to convert
- `state` — State to convert

**Returns:** Human-readable state name

### `event_to_string`

```cpp
const char * event_to_string(ConnectionEvent event)
```

Convert event to string for logging.

Convert ConnectionEvent enum to human-readable string.

**Parameters**

- `event` — Event to convert
- `event` — Event to convert

**Returns:** Human-readable event name
