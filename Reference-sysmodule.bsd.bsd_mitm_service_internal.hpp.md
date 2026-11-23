# `sysmodule/source/bsd/bsd_mitm_service_internal.hpp`

Test seam of the BSD MITM service (bsd/bsd_mitm_service.cpp).

The host tests (tests/bsd_mitm_service_tests.cpp) stage the exact states the service defends against: the socket tracking table, the per-PID session counters and the abandoned forward services. The fixed-size types and caps are defined here, and the tables and find helpers are declared here, so the test links against bsd_mitm_service.cpp as an ordinary translation unit instead of pulling the implementation in with an include.

**Copyright:** Copyright (c) 2026 ryu_ldn_nx contributors @license GPL-2.0-or-later

## struct `ams::mitm::bsd::AbandonedServiceEntry`

One slot of the abandoned forward services table.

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

One slot of the per-PID BSD session counter table.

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

Needed because when Bind/Connect is called later, the socket type and protocol are required to create the ProxySocket.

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

One slot of the socket info tracking table.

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
