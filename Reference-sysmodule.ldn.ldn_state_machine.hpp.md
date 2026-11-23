# `sysmodule/source/ldn/ldn_state_machine.hpp`

LDN Communication State Machine.

Thread-safe state machine for managing LDN communication states with proper transition validation.

**Copyright:** Copyright (c) 2026 ryu_ldn_nx contributors @license GPL-2.0-or-later

## class `ams::mitm::ldn::LdnStateMachine`

LDN State Machine.

Manages the LDN communication state with thread-safe transitions and automatic event signaling on state changes.

State Diagram+------+ | None | +------+ | Initialize v +-------------+ | Initialized | +-------------+ / \ OpenAccessPoint OpenStation / \ v v +-------------+ +---------+ | AccessPoint | | Station | +-------------+ +---------+ | | CreateNetwork Connect v v +--------------------+ +------------------+ | AccessPointCreated | | StationConnected | +--------------------+ +------------------+

Any state can transition to Error on fatal errors. Finalize from any state returns to None.

### `StateCallback`

```cpp
using ams::mitm::ldn::LdnStateMachine::StateCallback =
void (*)(CommState old_state, CommState new_state, void* user_data)
```

State change callback.

**Parameters**

- `old_state` — State being left.
- `new_state` — State being entered.
- `user_data` — Opaque pointer given at registration.

### `LdnStateMachine`

```cpp
LdnStateMachine()
```

Constructor.

@gdb{tag="LDN:STATE", msg="LdnStateMachine: constructor"}

### `~LdnStateMachine`

```cpp
~LdnStateMachine()=default
```

Destructor.

@gdb{tag="LDN:STATE", msg="LdnStateMachine: destructor"}

### `LdnStateMachine`

```cpp
LdnStateMachine(const LdnStateMachine &)=delete
```

### `operator=`

```cpp
LdnStateMachine & operator=(const LdnStateMachine &)=delete
```

### `GetState`

```cpp
CommState GetState() const
```

Get current state.

**Returns:** Current CommState @gdb{tag="LDN:STATE", msg="GetState"}

### `IsInState`

```cpp
bool IsInState(CommState state) const
```

Check if in a specific state.

**Parameters**

- `state` — State to check

**Returns:** true if in the specified state @gdb{tag="LDN:STATE", msg="IsInState"}

### `IsInitialized`

```cpp
bool IsInitialized() const
```

Check if initialized (not None or Error).

**Returns:** true if service is initialized @gdb{tag="LDN:STATE", msg="IsInitialized"}

### `IsNetworkActive`

```cpp
bool IsNetworkActive() const
```

Check if in a connected state (AccessPointCreated or StationConnected).

**Returns:** true if connected to a network @gdb{tag="LDN:STATE", msg="IsNetworkActive"}

### `Initialize`

```cpp
StateTransitionResult Initialize()
```

Initialize the service (None -> Initialized).

**Returns:** Transition result @gdb{tag="LDN:STATE", msg="Initialize → Initialized"}

### `Finalize`

```cpp
StateTransitionResult Finalize()
```

Finalize the service (Any -> None).

**Returns:** Transition result @gdb{tag="LDN:STATE", msg="Finalize → None"}

### `OpenAccessPoint`

```cpp
StateTransitionResult OpenAccessPoint()
```

Open access point mode (Initialized -> AccessPoint).

**Returns:** Transition result @gdb{tag="LDN:STATE", msg="OpenAccessPoint → AccessPoint"}

### `CloseAccessPoint`

```cpp
StateTransitionResult CloseAccessPoint()
```

Close access point mode (AccessPoint/AccessPointCreated -> Initialized).

**Returns:** Transition result @gdb{tag="LDN:STATE", msg="CloseAccessPoint → Initialized"}

### `CreateNetwork`

```cpp
StateTransitionResult CreateNetwork()
```

Create network (AccessPoint -> AccessPointCreated).

**Returns:** Transition result @gdb{tag="LDN:STATE", msg="CreateNetwork → AccessPointCreated"}

### `DestroyNetwork`

```cpp
StateTransitionResult DestroyNetwork()
```

Destroy network (AccessPointCreated -> AccessPoint).

**Returns:** Transition result @gdb{tag="LDN:STATE", msg="DestroyNetwork → AccessPoint"}

### `OpenStation`

```cpp
StateTransitionResult OpenStation()
```

Open station mode (Initialized -> Station).

**Returns:** Transition result @gdb{tag="LDN:STATE", msg="OpenStation → Station"}

### `CloseStation`

```cpp
StateTransitionResult CloseStation()
```

Close station mode (Station/StationConnected -> Initialized).

**Returns:** Transition result @gdb{tag="LDN:STATE", msg="CloseStation → Initialized"}

### `Connect`

```cpp
StateTransitionResult Connect()
```

Connect to network (Station -> StationConnected).

**Returns:** Transition result @gdb{tag="LDN:STATE", msg="Connect → StationConnected"}

### `Disconnect`

```cpp
StateTransitionResult Disconnect()
```

Disconnect from network (StationConnected -> Station).

**Returns:** Transition result @gdb{tag="LDN:STATE", msg="Disconnect → Station"}

### `SetError`

```cpp
StateTransitionResult SetError()
```

Set error state (Any -> Error).

**Returns:** Transition result @gdb{tag="LDN:STATE", msg="SetError → error state"}

### `GetStateChangeEventHandle`

```cpp
os::NativeHandle GetStateChangeEventHandle() const
```

Get the state change event handle.

**Returns:** Event handle for state changes @gdb{tag="LDN:STATE", msg="GetStateChangeEventHandle"}

### `SetStateCallback`

```cpp
void SetStateCallback(StateCallback callback, void *user_data)
```

Set callback for state changes.

**Parameters**

- `callback` — Callback function (can be nullptr)
- `user_data` — User data passed to callback @gdb{tag="LDN:STATE", msg="SetStateCallback: callback=%p", args="$x0"}

### `SignalStateChange`

```cpp
void SignalStateChange()
```

Manually signal state change event.

Call this when external events (like server packets) indicate a state-relevant change that games should be notified about. @gdb{tag="LDN:STATE", msg="SignalStateChange: signaling event"}

### `StateToString`

```cpp
const char * StateToString(CommState state)
```

Convert state to string for logging.

**Parameters**

- `state` — State to convert

**Returns:** Human-readable state name @gdb{tag="LDN:STATE", msg="StateToString"}

### `ResultToString`

```cpp
const char * ResultToString(StateTransitionResult result)
```

Convert transition result to string.

**Parameters**

- `result` — Result to convert

**Returns:** Human-readable result name @gdb{tag="LDN:STATE", msg="ResultToString"}
