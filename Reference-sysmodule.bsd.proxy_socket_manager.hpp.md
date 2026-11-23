# `sysmodule/source/bsd/proxy_socket_manager.hpp`

Proxy Socket Manager - Central Registry for LDN Proxy Sockets.

This file defines the ProxySocketManager class which manages all proxy sockets for LDN communication. It acts as a bridge between the BSD MITM service and the LDN protocol layer.

Responsibilities1. **Socket Registry**: Maps file descriptors to ProxySocket instances 2. **Port Allocation**: Manages ephemeral port pool for proxy sockets 3. **Data Routing**: Routes incoming ProxyData packets to the correct socket 4. **LDN Detection**: Determines if an address belongs to the LDN network

Architecture┌─────────────────────────────────────────────────────────────────────────┐ │ BSD MITM Service │ │ Bind(fd, 10.114.x.x) ──┐ │ │ Connect(fd, 10.114.x.x)├──► ProxySocketManager │ │ Send(fd) ──────────────┤ │ │ │ Recv(fd) ◄─────────────┘ │ │ │ ▼ │ │ ┌──────────┐ │ │ │ Registry │ fd → ProxySocket │ │ └──────────┘ │ │ │ │ │ ▼ │ │ ┌────────────────┐ │ │ │ EphemeralPorts │ │ │ └────────────────┘ │ └─────────────────────────────────────────────────────────────────────────┘ ┌─────────────────────────────────────────────────────────────────────────┐ │ LDN MITM Service │ │ ProxyData packet ────────► ProxySocketManager.RouteIncomingData() │ │ │ │ │ ▼ │ │ ProxySocket.IncomingData() │ └─────────────────────────────────────────────────────────────────────────┘

Thread SafetyAll public methods are thread-safe. The manager uses a mutex to protect the socket registry. Individual ProxySocket instances have their own synchronization for receive queues.

Singleton PatternThe manager is a singleton because: - There's only one BSD service being MITMed - The LDN MITM needs to route data to the same registry - File descriptors are global to the process

**Copyright:** Copyright (c) 2026 ryu_ldn_nx contributors @license GPL-2.0-or-later

## class `ams::mitm::bsd::ProxySocketManager`

Proxy Socket Manager.

Central registry for all proxy sockets. Manages the mapping between BSD file descriptors and ProxySocket instances.

Key Operations- CreateProxySocket: Allocate a new proxy socket for an fd - GetProxySocket: Look up a proxy socket by fd - CloseProxySocket: Clean up a proxy socket - RouteIncomingData: Route ProxyData packets to the correct socket

File Descriptor StrategyWe use the game's real file descriptors (from Socket() calls to the real BSD service) as keys. When we detect an LDN address in Bind/Connect, we create a ProxySocket associated with that fd. Subsequent Send/Recv calls check if the fd has an associated ProxySocket and route accordingly.

### `SendProxyDataCallback`

```cpp
using ams::mitm::bsd::ProxySocketManager::SendProxyDataCallback = bool (*)(
       uint32_t source_ip,
       uint16_t source_port,
       uint32_t dest_ip,
       uint16_t dest_port,
       ryu_ldn::bsd::ProtocolType protocol,
       const void* data,
       size_t data_len)
```

Callback type for sending ProxyData to the LDN server.

This callback is invoked when a proxy socket needs to send data. The LDN MITM service registers this callback to handle sending.

**Parameters**

- `source_ip` — Source IP (host byte order)
- `source_port` — Source port (host byte order)
- `dest_ip` — Destination IP (host byte order)
- `dest_port` — Destination port (host byte order)
- `protocol` — Protocol type (TCP/UDP)
- `data` — Packet payload
- `data_len` — Payload length

**Returns:** true if data was sent successfully, false otherwise

### `SendProxyConnectCallback`

```cpp
using ams::mitm::bsd::ProxySocketManager::SendProxyConnectCallback = bool (*)(
       uint32_t source_ip,
       uint16_t source_port,
       uint32_t dest_ip,
       uint16_t dest_port,
       ryu_ldn::bsd::ProtocolType protocol)
```

Callback type for sending ProxyConnect to the LDN server.

This callback is invoked when a TCP proxy socket calls Connect().

**Parameters**

- `source_ip` — Source IP (host byte order)
- `source_port` — Source port (host byte order)
- `dest_ip` — Destination IP (host byte order)
- `dest_port` — Destination port (host byte order)
- `protocol` — Protocol type (TCP)

**Returns:** true if request was sent successfully, false otherwise

### `SendProxyConnectReplyCallback`

```cpp
using ams::mitm::bsd::ProxySocketManager::SendProxyConnectReplyCallback = bool (*)(
       uint32_t source_ip,
       uint16_t source_port,
       uint32_t dest_ip,
       uint16_t dest_port,
       ryu_ldn::bsd::ProtocolType protocol)
```

Callback type for sending ProxyConnectReply to the LDN server.

This callback is invoked when a listening TCP socket accepts a connection.

### `SendProxyDisconnectCallback`

```cpp
using ams::mitm::bsd::ProxySocketManager::SendProxyDisconnectCallback = bool (*)(
       uint32_t source_ip,
       uint16_t source_port,
       uint32_t dest_ip,
       uint16_t dest_port,
       ryu_ldn::bsd::ProtocolType protocol)
```

Callback type for sending ProxyDisconnect to the LDN server.

This callback is invoked when a TCP proxy socket is closed.

### `GetInstance`

```cpp
ProxySocketManager & GetInstance()
```

Get the singleton instance.

**Returns:** Reference to the global ProxySocketManager

### `IsLdnAddress`

```cpp
bool IsLdnAddress(uint32_t ip)
```

Check if an IP address is in the LDN network.

**Parameters**

- `ip` — IP address in host byte order

**Returns:** true if ip is in 10.114.0.0/16

### `IsLdnAddress`

```cpp
bool IsLdnAddress(const ryu_ldn::bsd::SockAddrIn &addr)
```

Check if a sockaddr_in is in the LDN network.

**Parameters**

- `addr` — Address to check

**Returns:** true if address is in 10.114.0.0/16

### `ProxySocketManager`

```cpp
ProxySocketManager(const ProxySocketManager &)=delete
```

Deleted copy constructor.

### `operator=`

```cpp
ProxySocketManager & operator=(const ProxySocketManager &)=delete
```

### `CreateProxySocket`

```cpp
ProxySocket * CreateProxySocket(s32 fd, ryu_ldn::bsd::SocketType type, ryu_ldn::bsd::ProtocolType protocol)
```

Create a new proxy socket for the given file descriptor.

Called when we detect that a socket should be proxied (LDN address in Bind or Connect).

**Note:** Thread-safe **Note:** Returns nullptr if fd already has a proxy socket @gdb{tag="BSD:SOCKET", msg="CreateProxySocket: fd=%d type=%d protocol=%d", args="$x1, $x2, $x3"}

**Parameters**

- `fd` — File descriptor from the real BSD service
- `type` — Socket type (Stream or Dgram)
- `protocol` — Protocol type (Tcp or Udp)

**Returns:** Pointer to the created ProxySocket, or nullptr if failed

### `GetProxySocket`

```cpp
ProxySocket * GetProxySocket(s32 fd)
```

Get the proxy socket for a file descriptor.

**Note:** Thread-safe **Note:** The returned pointer is valid as long as the socket is not closed @gdb{tag="BSD:SOCKET", msg="GetProxySocket: fd=%d", args="$x1"}

**Parameters**

- `fd` — File descriptor to look up

**Returns:** Pointer to the ProxySocket, or nullptr if not a proxy socket

### `IsProxySocket`

```cpp
bool IsProxySocket(s32 fd) const
```

Check if a file descriptor has an associated proxy socket.

**Note:** Thread-safe

**Parameters**

- `fd` — File descriptor to check

**Returns:** true if fd is a proxy socket, false otherwise

### `CloseProxySocket`

```cpp
bool CloseProxySocket(s32 fd)
```

Close and remove a proxy socket.

Called when the game closes the socket.

**Note:** Thread-safe **Note:** Also releases any allocated ephemeral port @gdb{tag="BSD:SOCKET", msg="CloseProxySocket: fd=%d", args="$x1"}

**Parameters**

- `fd` — File descriptor to close

**Returns:** true if a proxy socket was closed, false if not found

### `CloseAllProxySockets`

```cpp
void CloseAllProxySockets()
```

Close all proxy sockets.

Called when the LDN session ends or during cleanup.

**Note:** Thread-safe @gdb{tag="BSD:SOCKET", msg="CloseAllProxySockets"}

### `Reset`

```cpp
void Reset()
```

Reset the entire manager state.

Closes all sockets, clears pending packets, resets local IP. Should be called when the LDN session ends to prevent memory leaks.

**Note:** Thread-safe

### `AllocatePort`

```cpp
uint16_t AllocatePort(ryu_ldn::bsd::ProtocolType protocol)
```

Allocate an ephemeral port.

**Note:** Thread-safe (delegated to EphemeralPortPool) @gdb{tag="BSD:SOCKET", msg="AllocatePort: protocol=%d", args="$x1"}

**Parameters**

- `protocol` — Protocol type (Tcp or Udp)

**Returns:** Allocated port in host byte order, or 0 if none available

### `ReservePort`

```cpp
bool ReservePort(uint16_t port, ryu_ldn::bsd::ProtocolType protocol)
```

Reserve a specific port.

Used when the game binds to a specific port.

**Note:** Thread-safe @gdb{tag="BSD:SOCKET", msg="ReservePort: port=%u protocol=%d", args="$x1, $x2"}

**Parameters**

- `port` — Port number in host byte order
- `protocol` — Protocol type

**Returns:** true if reserved, false if already in use

### `ReleasePort`

```cpp
void ReleasePort(uint16_t port, ryu_ldn::bsd::ProtocolType protocol)
```

Release a port back to the pool.

**Note:** Thread-safe @gdb{tag="BSD:SOCKET", msg="ReleasePort: port=%u protocol=%d", args="$x1, $x2"}

**Parameters**

- `port` — Port number in host byte order
- `protocol` — Protocol type

### `RouteIncomingData`

```cpp
bool RouteIncomingData(uint32_t source_ip, uint16_t source_port, uint32_t dest_ip, uint16_t dest_port, ryu_ldn::bsd::ProtocolType protocol, const void *data, size_t data_len)
```

Route incoming ProxyData to the correct socket.

Called by the LDN MITM service when a ProxyData packet is received. Finds the socket that matches the destination address/port and queues the data for that socket.

**Note:** Thread-safe @gdb{tag="BSD:DATA", msg="RouteIncomingData: dest_ip=0x%x dest_port=%u", args="$x3, $x4"}

**Parameters**

- `source_ip` — Source IP (host byte order)
- `source_port` — Source port (host byte order)
- `dest_ip` — Destination IP (host byte order)
- `dest_port` — Destination port (host byte order)
- `protocol` — Protocol type
- `data` — Packet payload
- `data_len` — Payload length

**Returns:** true if data was routed to a socket, false if no matching socket

### `SetSendCallback`

```cpp
void SetSendCallback(SendProxyDataCallback callback)
```

Set the callback for sending ProxyData to the LDN server.

Called by the LDN MITM service during initialization.

**Note:** Thread-safe @gdb{tag="BSD:CONFIG", msg="SetSendCallback"}

**Parameters**

- `callback` — Function to call when proxy sockets need to send data

### `SendProxyData`

```cpp
bool SendProxyData(uint32_t source_ip, uint16_t source_port, uint32_t dest_ip, uint16_t dest_port, ryu_ldn::bsd::ProtocolType protocol, const void *data, size_t data_len) const
```

Send data through a proxy socket.

Called by ProxySocket::SendTo to actually transmit data via LDN.

**Note:** Thread-safe @gdb{tag="BSD:DATA", msg="SendProxyData: src=0x%x:%u -> dst=0x%x:%u", args="$x1, $x2, $x3, $x4"}

**Parameters**

- `source_ip` — Source IP (host byte order)
- `source_port` — Source port (host byte order)
- `dest_ip` — Destination IP (host byte order)
- `dest_port` — Destination port (host byte order)
- `protocol` — Protocol type
- `data` — Packet payload
- `data_len` — Payload length

**Returns:** true if data was sent, false if no callback registered or send failed

### `SetProxyConnectCallback`

```cpp
void SetProxyConnectCallback(SendProxyConnectCallback callback)
```

Set the callback for sending ProxyConnect to the LDN server.

Called by the LDN MITM service during initialization.

**Note:** Thread-safe @gdb{tag="BSD:CONFIG", msg="SetProxyConnectCallback"}

**Parameters**

- `callback` — Function to call when TCP proxy sockets call Connect()

### `SendProxyConnect`

```cpp
bool SendProxyConnect(uint32_t source_ip, uint16_t source_port, uint32_t dest_ip, uint16_t dest_port, ryu_ldn::bsd::ProtocolType protocol) const
```

Send ProxyConnect request for TCP connection handshake.

Called by ProxySocket::Connect for TCP sockets.

**Note:** Thread-safe @gdb{tag="BSD:DATA", msg="SendProxyConnect: src=0x%x:%u -> dst=0x%x:%u", args="$x1, $x2, $x3, $x4"}

**Parameters**

- `source_ip` — Source IP (host byte order)
- `source_port` — Source port (host byte order)
- `dest_ip` — Destination IP (host byte order)
- `dest_port` — Destination port (host byte order)
- `protocol` — Protocol type (TCP)

**Returns:** true if request was sent, false if no callback or send failed

### `SetProxyConnectReplyCallback`

```cpp
void SetProxyConnectReplyCallback(SendProxyConnectReplyCallback callback)
```

Set the callback for sending ProxyConnectReply to the LDN server.

**Parameters**

- `callback` — Function to call when TCP proxy sockets accept connections

### `SendProxyConnectReply`

```cpp
bool SendProxyConnectReply(uint32_t source_ip, uint16_t source_port, uint32_t dest_ip, uint16_t dest_port, ryu_ldn::bsd::ProtocolType protocol) const
```

Send ProxyConnectReply for accepted TCP connection.

Called by ProxySocket::Accept to confirm a connection was accepted.

**Parameters**

- `source_ip` — Our IP (host byte order)
- `source_port` — Our port (host byte order)
- `dest_ip` — Remote IP (host byte order)
- `dest_port` — Remote port (host byte order)
- `protocol` — Protocol type (TCP)

**Returns:** true if reply was sent, false if no callback or send failed

### `SetProxyDisconnectCallback`

```cpp
void SetProxyDisconnectCallback(SendProxyDisconnectCallback callback)
```

Set the callback for sending ProxyDisconnect to the LDN server.

**Parameters**

- `callback` — Function to call when TCP proxy sockets are closed

### `SendProxyDisconnect`

```cpp
bool SendProxyDisconnect(uint32_t source_ip, uint16_t source_port, uint32_t dest_ip, uint16_t dest_port, ryu_ldn::bsd::ProtocolType protocol) const
```

Send ProxyDisconnect for closed TCP connection.

Called by ProxySocket::Close to notify peer of connection close.

**Parameters**

- `source_ip` — Our IP (host byte order)
- `source_port` — Our port (host byte order)
- `dest_ip` — Remote IP (host byte order)
- `dest_port` — Remote port (host byte order)
- `protocol` — Protocol type (TCP)

**Returns:** true if disconnect was sent, false if no callback or send failed

### `RouteConnectResponse`

```cpp
bool RouteConnectResponse(const ryu_ldn::protocol::ProxyConnectResponse &response)
```

Route incoming ProxyConnectReply to the connecting socket.

Called by the LDN MITM service when a ProxyConnectReply packet arrives.

**Note:** Thread-safe @gdb{tag="BSD:DATA", msg="RouteConnectResponse"}

**Parameters**

- `response` — The connect response

**Returns:** true if routed successfully, false if no matching socket

### `RouteConnectRequest`

```cpp
bool RouteConnectRequest(const ryu_ldn::protocol::ProxyConnectRequest &request)
```

Route incoming ProxyConnect to a listening socket (accept queue).

Called by the LDN MITM service when a ProxyConnect packet arrives for a listening socket (incoming TCP connection).

**Note:** Thread-safe @gdb{tag="BSD:DATA", msg="RouteConnectRequest"}

**Parameters**

- `request` — The connect request

**Returns:** true if routed successfully, false if no matching listener

### `SetLocalIp`

```cpp
void SetLocalIp(uint32_t ip)
```

Set the local LDN IP address.

Called when the game receives its IP from GetIpv4Address.

**Note:** Thread-safe @gdb{tag="BSD:CONFIG", msg="SetLocalIp: ip=0x%x", args="$x1"}

**Parameters**

- `ip` — Local IP address in host byte order (e.g., 0x0A720001 for 10.114.0.1)

### `GetLocalIp`

```cpp
uint32_t GetLocalIp() const
```

Get the local LDN IP address.

**Note:** Thread-safe

**Returns:** Local IP in host byte order, or 0 if not set

### `GetActiveSocketCount`

```cpp
size_t GetActiveSocketCount() const
```

Get the number of active proxy sockets.

**Returns:** Number of proxy sockets currently managed

### `GetAvailablePortCount`

```cpp
size_t GetAvailablePortCount(ryu_ldn::bsd::ProtocolType protocol) const
```

Get the number of available ephemeral ports.

**Parameters**

- `protocol` — Protocol type

**Returns:** Available port count

### `DeliverPendingPackets`

```cpp
void DeliverPendingPackets(ProxySocket *socket, uint16_t port, ryu_ldn::bsd::ProtocolType protocol)
```

Deliver pending packets to a newly bound socket.

Called after Bind() to deliver any packets that arrived before the socket was bound.

**Parameters**

- `socket` — The socket to deliver to
- `port` — The port the socket is bound to
- `protocol` — The protocol type

## struct `ams::mitm::bsd::ProxySocketManager::PendingPacket`

A packet received before any socket was bound to its destination.

### `source_ip`

```cpp
uint32_t source_ip
```

Source LDN IP.

### `source_port`

```cpp
uint16_t source_port
```

Source port.

### `dest_ip`

```cpp
uint32_t dest_ip
```

Destination LDN IP.

### `dest_port`

```cpp
uint16_t dest_port
```

Destination port.

### `len`

```cpp
uint16_t len
```

Valid bytes in data (<= PendingPayloadMax).

### `protocol`

```cpp
ryu_ldn::bsd::ProtocolType protocol
```

Transport protocol (TCP or UDP).

### `data`

```cpp
uint8_t data[PendingPayloadMax]
```

Payload bytes.

## struct `ams::mitm::bsd::ProxySocketManager::ProxySocketEntry`

Map of file descriptor to ProxySocket — fixed-size flat array.

No heap allocation per socket insert/remove. Linear scan is fine: the cap (MAX_PROXY_SOCKETS = 64) is small and game fds are mostly sequential.

### `fd`

```cpp
s32 fd
```

Virtual file descriptor, INVALID_FD when the slot is free.

### `socket`

```cpp
std::unique_ptr< ProxySocket > socket
```

Owned socket for this fd (null when the slot is free).
