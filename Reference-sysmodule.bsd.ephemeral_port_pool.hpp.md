# `sysmodule/source/bsd/ephemeral_port_pool.hpp`

Ephemeral Port Pool for BSD Proxy Sockets.

This file implements a thread-safe ephemeral port allocator for proxy sockets. When games create sockets and bind to port 0 (requesting system-assigned port), we need to assign ports from the ephemeral range (49152-65535).

DesignThe pool maintains separate port allocations per protocol (UDP/TCP) since the same port can be used by both protocols simultaneously. Each allocation is tracked in a bitset for O(1) allocation checking and O(n) allocation where n is the range size in worst case.

UsageEphemeralPortPool pool; // Allocate a port for UDP uint16_t port = pool.AllocatePort(ProtocolType::Udp); if (port != 0) { // Use the port } // Release when done pool.ReleasePort(port, ProtocolType::Udp);

Thread SafetyAll methods are thread-safe and use a mutex for synchronization. This is necessary because multiple BSD IPC calls may run concurrently.

**Copyright:** Copyright (c) 2026 ryu_ldn_nx contributors @license GPL-2.0-or-later

## class `ams::mitm::bsd::EphemeralPortPool`

Ephemeral Port Pool for Proxy Sockets.

This class manages allocation of ephemeral ports for proxy sockets. It maintains separate pools for UDP and TCP since ports can be shared between protocols.

Allocation StrategyPorts are allocated using a simple linear search starting from the last allocated port (round-robin). This provides good distribution and avoids rapid reuse of recently freed ports.

Memory UsageUses two bitsets (one per protocol) of 16384 bits each = ~4KB total. This is acceptable for the sysmodule's memory budget.

### `EphemeralPortPool`

```cpp
EphemeralPortPool()=default
```

Default constructor.

Initializes the port pool with all ports available. Sets the allocation hint to the start of the range.

### `~EphemeralPortPool`

```cpp
~EphemeralPortPool()=default
```

Destructor.

No special cleanup needed - bitsets are value types.

### `EphemeralPortPool`

```cpp
EphemeralPortPool(const EphemeralPortPool &)=delete
```

Non-copyable.

### `operator=`

```cpp
EphemeralPortPool & operator=(const EphemeralPortPool &)=delete
```

### `AllocatePort`

```cpp
uint16_t AllocatePort(ryu_ldn::bsd::ProtocolType protocol)
```

Allocate an ephemeral port for the given protocol.

Searches for an available port starting from the last allocation point (round-robin strategy). This prevents rapid port reuse which can cause issues with TIME_WAIT states.

**Note:** Thread-safe. Uses internal mutex. **Note:** O(n) worst case where n = EPHEMERAL_PORT_COUNT @gdb{tag="BSD:SOCKET", msg="AllocatePort: protocol=%d", args="$x1"}

**Parameters**

- `protocol` — The protocol type (TCP or UDP)

**Returns:** The allocated port number in host byte order, or 0 if none available

### `AllocateSpecificPort`

```cpp
bool AllocateSpecificPort(uint16_t port, ryu_ldn::bsd::ProtocolType protocol)
```

Allocate a specific port for the given protocol.

Attempts to allocate a specific port. If the port is already allocated for this protocol, returns false.

**Note:** Thread-safe. Uses internal mutex. **Note:** O(1) operation @gdb{tag="BSD:SOCKET", msg="AllocateSpecificPort: port=%u protocol=%d", args="$x1, $x2"}

**Parameters**

- `port` — The port number to allocate (must be in ephemeral range)
- `protocol` — The protocol type (TCP or UDP)

**Returns:** true if allocation succeeded, false if already in use or invalid

### `ReleasePort`

```cpp
void ReleasePort(uint16_t port, ryu_ldn::bsd::ProtocolType protocol)
```

Release a previously allocated port.

Returns the port to the pool for future allocation. Releasing an unallocated port is a no-op (not an error).

**Note:** Thread-safe. Uses internal mutex. **Note:** O(1) operation @gdb{tag="BSD:SOCKET", msg="ReleasePort: port=%u protocol=%d", args="$x1, $x2"}

**Parameters**

- `port` — The port number to release (must be in ephemeral range)
- `protocol` — The protocol type (TCP or UDP)

### `IsPortAllocated`

```cpp
bool IsPortAllocated(uint16_t port, ryu_ldn::bsd::ProtocolType protocol) const
```

Check if a port is currently allocated.

**Note:** Thread-safe. Uses internal mutex. **Note:** O(1) operation

**Parameters**

- `port` — The port number to check
- `protocol` — The protocol type (TCP or UDP)

**Returns:** true if the port is allocated, false otherwise

### `GetAvailableCount`

```cpp
size_t GetAvailableCount(ryu_ldn::bsd::ProtocolType protocol) const
```

Get the number of available ports for a protocol.

**Note:** Thread-safe. Uses internal mutex.

**Parameters**

- `protocol` — The protocol type (TCP or UDP)

**Returns:** Number of ports still available for allocation

### `ReleaseAll`

```cpp
void ReleaseAll()
```

Release all allocated ports.

Useful for cleanup when the LDN session ends.

**Note:** Thread-safe. Uses internal mutex.
