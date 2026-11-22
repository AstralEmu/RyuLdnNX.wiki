# `sysmodule/source/bsd/bsd_mitm_service.cpp`

BSD MITM Service implementation - Socket interception for LDN proxy.

OverviewThis file implements all BSD socket service commands with full forwarding to the real bsd:u service. The MITM service intercepts all IPC calls and transparently forwards them.

Forwarding ArchitectureThis MITM uses Atmosphere's `serviceMitmDispatch*` macros to forward IPC calls to the real bsd:u service. The macros handle:

- Buffer marshalling (InBuffer, OutBuffer, AutoSelectBuffer) - Handle forwarding (CopyHandle, MoveHandle) - PID override with MITM tag (0xFFFE prefix) - Response parsing and error propagation

Forward Service AccessThe `m_forward_service` member (inherited from MitmServiceImplBase) holds a session to the real bsd:u service. All forwarding calls use this session.

Buffer Attributes (from switchbrew)BSD service uses specific buffer types defined by SfBufferAttr: - SfBufferAttr_HipcMapAlias: Type-A (0x5) or Type-B (0x6) buffer - SfBufferAttr_HipcAutoSelect: Type-0x21 (in) or Type-0x22 (out) auto-select - SfBufferAttr_In: Input buffer - SfBufferAttr_Out: Output buffer

Command Reference[https://switchbrew.org/wiki/Sockets_services#bsd:u.2C_bsd:s](https://switchbrew.org/wiki/Sockets_services#bsd:u.2C_bsd:s)

LDN Interception Strategy (Future Stories)In Story 8.4+, we will add: 1. Socket tracking table to monitor all created sockets 2. LDN address detection in Bind/Connect (10.114.x.x) 3. ProxyData packet routing for LDN sockets 4. Virtual socket emulation for LDN traffic

**Copyright:** Copyright (c) 2026 ryu_ldn_nx contributors @license GPL-2.0-or-later

## struct `ams::mitm::bsd::AbandonedServiceEntry`

List of abandoned forward services (sessions that never got RegisterClient) — fixed-size flat array.

When a BSD MITM session is closed without ever receiving RegisterClient, we move its forward_service here instead of closing it. This prevents a system freeze that occurs when closing an unregistered bsd:u session.

These services will be cleaned up when the game process exits or when we explicitly clean them (e.g., on LDN disconnect).

### `service`

```cpp
std::shared_ptr<::Service > service
```

Kept-alive forward service of the abandoned session.

### `valid`

```cpp
bool valid
```

True when the slot is in use.

## struct `ams::mitm::bsd::MitmPidEntry`

Map of PIDs to session count for BSD MITM — fixed-size flat array.

Tracks how many BSD sessions have been intercepted per process. We intercept ALL BSD sessions from whitelisted games because some games (like Mario Kart 8) may use multiple sessions for different operations. Value: number of BSD sessions intercepted for this PID.

### `pid`

```cpp
u64 pid
```

Process id key.

### `count`

```cpp
u32 count
```

Number of BSD sessions intercepted for this pid.

### `valid`

```cpp
bool valid
```

True when the slot is in use.

## struct `ams::mitm::bsd::SocketInfo`

Info stored for each socket created via Socket().

We need to track this because when Bind/Connect is called later, we need to know the socket type and protocol to create the ProxySocket.

### `type`

```cpp
ryu_ldn::bsd::SocketType type
```

Socket type (stream or datagram) requested in Socket().

### `protocol`

```cpp
ryu_ldn::bsd::ProtocolType protocol
```

Protocol (TCP or UDP) requested in Socket().

### `is_proxy`

```cpp
bool is_proxy
```

True if this socket is an LDN proxy socket.

### `broadcast`

```cpp
bool broadcast
```

SO_BROADCAST option (tracked before proxy creation).

### `session_id`

```cpp
u32 session_id
```

Session ID that owns this socket (for cleanup on session close).

## struct `ams::mitm::bsd::SocketInfoEntry`

Socket info tracking table — fixed-size flat array.

Maps file descriptor to socket info. This is needed because Socket() creates the fd but Bind/Connect happens later, and we need the socket type/protocol to create the ProxySocket.

NOTE: This is a global static shared across all MITM clients. Access must be protected by g_socket_info_mutex. Different client processes may have the same fd values, but since we're in the sysmodule context, fd collisions are handled by the fact that each BsdMitmService instance forwards to a different real service session.

### `fd`

```cpp
s32 fd
```

File descriptor key, -1 when the slot is free.

### `info`

```cpp
SocketInfo info
```

Tracked type/protocol/proxy state of the fd.

### `valid`

```cpp
bool valid
```

True when the slot is in use.
