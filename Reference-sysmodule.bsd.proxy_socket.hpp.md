# `sysmodule/source/bsd/proxy_socket.hpp`

Proxy Socket for LDN Traffic Routing.

This file defines the ProxySocket class which represents a virtual socket for LDN network communication. Instead of using real network sockets, ProxySockets route data through ProxyData packets to the Ryujinx LDN server.

DesignProxySocket mimics the behavior of a real BSD socket but: - Sends data by encoding it as ProxyData packets to the server - Receives data from a local queue populated by incoming ProxyData packets - Tracks local/remote addresses in the virtual 10.114.x.x network

Data FlowGame calls Send() ─────► ProxySocket.Send() ─────► ProxyData packet ─────► Server Server ─────► ProxyData packet ─────► ProxySocket.IncomingData() ─────► Queue │ Game calls Recv() ◄───── ProxySocket.Recv() ◄─────────────────────────────┘

Thread SafetyThe receive queue is protected by a mutex. The receive event can be used to block until data is available (for blocking Recv calls).

Lifecycle1. Create: Socket() creates a new ProxySocket (unbound, unconnected) 2. Bind: Bind() assigns a local address/port 3. Connect: Connect() sets the remote address (sends ProxyConnect to server) 4. Data: Send()/Recv() transfer data via ProxyData packets 5. Close: Close() cleans up and sends ProxyDisconnect

**Copyright:** Copyright (c) 2026 ryu_ldn_nx contributors @license GPL-2.0-or-later

## class `ams::mitm::bsd::ProxySocket`

Proxy Socket for LDN Network Communication.

This class represents a virtual socket that routes traffic through the Ryujinx LDN server via ProxyData packets instead of using real network sockets.

Key Features- Mimics BSD socket API (bind, connect, send, recv) - Routes data via ProxyData protocol to server - Maintains receive queue for incoming data - Supports both UDP and TCP semantics - Thread-safe receive queue

Example Usage// Create and bind a UDP proxy socket auto socket = std::make_unique<ProxySocket>(SocketType::Dgram, ProtocolType::Udp); socket->Bind(local_addr); // Send data to a peer socket->SendTo(data, data_len, remote_addr); // Receive data (blocking if no data available) socket->RecvFrom(buffer, buffer_size, &from_addr);

### `ProxySocket`

```cpp
ProxySocket(ryu_ldn::bsd::SocketType type, ryu_ldn::bsd::ProtocolType protocol)
```

Construct a new proxy socket.

Creates an unbound, unconnected proxy socket of the specified type.

**Parameters**

- `type` — Socket type (Stream for TCP, Dgram for UDP)
- `protocol` — Protocol type (Tcp or Udp) @gdb{tag="BSD:ALIGN", msg="ProxySocket constructed: type=%d protocol=%d", args="$x0, $x1"}

### `~ProxySocket`

```cpp
~ProxySocket()
```

Destructor.

Cleans up resources. Does NOT send ProxyDisconnect - call Close() first. @gdb{tag="BSD:ALIGN", msg="ProxySocket destroyed"}

### `ProxySocket`

```cpp
ProxySocket(const ProxySocket &)=delete
```

Non-copyable (socket identity is unique).

### `operator=`

```cpp
ProxySocket & operator=(const ProxySocket &)=delete
```

### `ProxySocket`

```cpp
ProxySocket(ProxySocket &&)=delete
```

Non-movable: the socket owns an atomic, a mutex and events.

Moving was already implicitly deleted because those members are non-movable. Sockets are owned through std::unique_ptr and never moved.

### `operator=`

```cpp
ProxySocket & operator=(ProxySocket &&)=delete
```

Move assignment is deleted for the same reason as the constructor.

**Returns:** This socket.

### `GetState`

```cpp
ProxySocketState GetState() const
```

Get the current socket state.

**Returns:** Current state (Created, Bound, Connected, etc.)

### `GetType`

```cpp
ryu_ldn::bsd::SocketType GetType() const
```

Get the socket type.

**Returns:** Socket type (Stream or Dgram)

### `GetProtocol`

```cpp
ryu_ldn::bsd::ProtocolType GetProtocol() const
```

Get the protocol type.

**Returns:** Protocol type (Tcp or Udp)

### `IsNonBlocking`

```cpp
bool IsNonBlocking() const
```

Check if socket is non-blocking.

**Returns:** true if non-blocking mode is enabled

### `SetNonBlocking`

```cpp
void SetNonBlocking(bool non_blocking)
```

Set non-blocking mode.

**Parameters**

- `non_blocking` — true to enable non-blocking mode

### `Bind`

```cpp
Result Bind(const ryu_ldn::bsd::SockAddrIn &addr)
```

Bind the socket to a local address.

Assigns a local address and port to the socket. If the port is 0, the caller should allocate an ephemeral port before calling this.

**Note:** Does not validate that the address is actually ours - caller must check @gdb{tag="BSD:ALIGN", msg="ProxySocket::Bind"}

**Parameters**

- `addr` — Local address to bind to (must be in LDN network 10.114.x.x)

**Returns:** Success or error (e.g., already bound, invalid address)

### `Connect`

```cpp
Result Connect(const ryu_ldn::bsd::SockAddrIn &addr)
```

Connect to a remote address.

For TCP, this initiates a connection to the remote peer. For UDP, this sets the default destination for Send().

**Note:** For TCP, this should trigger sending ProxyConnect to the server @gdb{tag="BSD:ALIGN", msg="ProxySocket::Connect"}

**Parameters**

- `addr` — Remote address to connect to

**Returns:** Success or error

### `GetSockName`

```cpp
Result GetSockName(ryu_ldn::bsd::SockAddrIn *out_addr) const
```

Get the local address.

**Parameters**

- `out_addr` — Output: local address

**Returns:** Success or error if not bound

### `GetPeerName`

```cpp
Result GetPeerName(ryu_ldn::bsd::SockAddrIn *out_addr) const
```

Get the remote address (connected sockets only).

**Parameters**

- `out_addr` — Output: remote address

**Returns:** Success or error if not connected

### `GetLocalAddr`

```cpp
const ryu_ldn::bsd::SockAddrIn & GetLocalAddr() const
```

Get the local address reference.

**Returns:** Reference to local address structure

### `GetRemoteAddr`

```cpp
const ryu_ldn::bsd::SockAddrIn & GetRemoteAddr() const
```

Get the remote address reference.

**Returns:** Reference to remote address structure

### `Send`

```cpp
s32 Send(const void *data, size_t len, s32 flags)
```

Send data (connected sockets only).

Sends data to the connected peer. Socket must be connected first.

**Parameters**

- `data` — Pointer to data to send
- `len` — Length of data
- `flags` — Send flags (currently ignored)

**Returns:** Bytes sent or negative errno on error @gdb{tag="BSD:DATA", msg="ProxySocket::Send"}

### `SendTo`

```cpp
s32 SendTo(const void *data, size_t len, s32 flags, const ryu_ldn::bsd::SockAddrIn &dest)
```

Send data to a specific address.

Sends data to the specified destination. Does not require connection.

**Parameters**

- `data` — Pointer to data to send
- `len` — Length of data
- `flags` — Send flags (currently ignored)
- `dest` — Destination address

**Returns:** Bytes sent or negative errno on error @gdb{tag="BSD:ALIGN", msg="ProxySocket::SendTo"}

### `Recv`

```cpp
s32 Recv(void *buffer, size_t len, s32 flags)
```

Receive data (connected sockets only).

Receives data from the connected peer.

**Parameters**

- `buffer` — Buffer to receive into
- `len` — Buffer size
- `flags` — Receive flags (currently supports MSG_PEEK, MSG_DONTWAIT)

**Returns:** Bytes received, 0 if connection closed, or negative errno on error @gdb{tag="BSD:DATA", msg="ProxySocket::Recv"}

### `RecvFrom`

```cpp
s32 RecvFrom(void *buffer, size_t len, s32 flags, ryu_ldn::bsd::SockAddrIn *from)
```

Receive data with source address.

Receives data and returns the source address.

**Parameters**

- `buffer` — Buffer to receive into
- `len` — Buffer size
- `flags` — Receive flags
- `from` — Output: source address (can be nullptr)

**Returns:** Bytes received, 0 if connection closed, or negative errno on error @gdb{tag="BSD:DATA", msg="ProxySocket::RecvFrom"}

### `IncomingData`

```cpp
void IncomingData(const void *data, size_t len, const ryu_ldn::bsd::SockAddrIn &from)
```

Queue incoming data from a ProxyData packet.

Called by the ProxySocketManager when a ProxyData packet arrives that matches this socket.

**Note:** Thread-safe. Signals the receive event. @gdb{tag="BSD:DATA", msg="ProxySocket::IncomingData"}

**Parameters**

- `data` — Packet payload
- `len` — Payload length
- `from` — Source address

### `SetSockOpt`

```cpp
Result SetSockOpt(s32 level, s32 optname, const void *optval, size_t optlen)
```

Set a socket option.

Most options are stored locally and don't affect real network behavior since we're proxying through the server.

**Parameters**

- `level` — Option level (SOL_SOCKET, etc.)
- `optname` — Option name
- `optval` — Option value
- `optlen` — Option value length

**Returns:** Success or error @gdb{tag="BSD:CONFIG", msg="ProxySocket::SetSockOpt"}

### `GetSockOpt`

```cpp
Result GetSockOpt(s32 level, s32 optname, void *optval, size_t *optlen) const
```

Get a socket option.

**Parameters**

- `level` — Option level
- `optname` — Option name
- `optval` — Output: option value
- `optlen` — Input/Output: option value length

**Returns:** Success or error @gdb{tag="BSD:CONFIG", msg="ProxySocket::GetSockOpt"}

### `Listen`

```cpp
Result Listen(s32 backlog)
```

Start listening for connections (TCP only).

**Parameters**

- `backlog` — Maximum pending connections (currently ignored)

**Returns:** Success or error if not TCP or not bound @gdb{tag="BSD:CONNECT", msg="ProxySocket::Listen"}

### `Accept`

```cpp
std::unique_ptr< ProxySocket > Accept(ryu_ldn::bsd::SockAddrIn *out_addr)
```

Accept a connection (TCP only).

Blocks until a connection is available (unless non-blocking).

**Note:** The returned socket is owned by the caller @gdb{tag="BSD:CONNECT", msg="ProxySocket::Accept"}

**Parameters**

- `out_addr` — Output: connecting peer's address

**Returns:** New connected ProxySocket or nullptr on error

### `IncomingConnection`

```cpp
void IncomingConnection(const ryu_ldn::protocol::ProxyConnectRequest &request)
```

Queue an incoming connection request (TCP listen socket).

Called by ProxySocketManager when a ProxyConnect packet arrives for this listening socket.

**Parameters**

- `request` — The connection request info @gdb{tag="BSD:DATA", msg="ProxySocket::IncomingConnection"}

### `HandleConnectResponse`

```cpp
void HandleConnectResponse(const ryu_ldn::protocol::ProxyConnectResponse &response)
```

Handle connect response (for TCP connect handshake).

Called by ProxySocketManager when ProxyConnectReply arrives.

**Parameters**

- `response` — The connect response @gdb{tag="BSD:DATA", msg="ProxySocket::HandleConnectResponse"}

### `HasPendingConnections`

```cpp
bool HasPendingConnections() const
```

Check if accept queue has pending connections.

**Returns:** true if there are pending connections

### `IsBroadcastEnabled`

```cpp
bool IsBroadcastEnabled() const
```

Get broadcast flag.

**Returns:** true if SO_BROADCAST is enabled

### `SetBroadcastEnabled`

```cpp
void SetBroadcastEnabled(bool enabled)
```

Set broadcast flag (SO_BROADCAST).

**Parameters**

- `enabled` — true to enable broadcast reception

### `SetBroadcastAddress`

```cpp
void SetBroadcastAddress(uint32_t addr)
```

Set broadcast address for filtering.

**Parameters**

- `addr` — Broadcast address (e.g., 10.114.255.255)

### `Shutdown`

```cpp
Result Shutdown(ryu_ldn::bsd::ShutdownHow how)
```

Shutdown the socket.

**Parameters**

- `how` — How to shutdown (read, write, or both)

**Returns:** Success or error @gdb{tag="BSD:CONNECT", msg="ProxySocket::Shutdown"}

### `Close`

```cpp
Result Close()
```

Close the socket.

Marks the socket as closed and releases resources. For TCP, this may send ProxyDisconnect to the server.

**Returns:** Success or error @gdb{tag="BSD:SOCKET", msg="ProxySocket::Close"}

### `HasPendingData`

```cpp
bool HasPendingData() const
```

Check if data is available to read.

**Returns:** true if receive queue is not empty

### `GetPendingDataSize`

```cpp
size_t GetPendingDataSize() const
```

Get the number of bytes available to read.

**Returns:** Total bytes in receive queue

### `WaitForData`

```cpp
bool WaitForData(u64 timeout_ms)
```

Wait for data to be available.

Blocks until data is available or timeout expires.

**Parameters**

- `timeout_ms` — Timeout in milliseconds (0 = infinite)

**Returns:** true if data is available, false if timeout

### `GetReceiveEvent`

```cpp
os::Event & GetReceiveEvent()
```

Get the receive event handle.

Can be used with poll/select to wait for data.

**Returns:** Reference to the receive event

## struct `ams::mitm::bsd::ProxySocket::SocketOptionEntry`

Socket options storage — fixed-size array (no heap allocation).

Most options are stored locally since we're proxying. Format: (level << 16 | optname) -> value. Only integer options are stored (most common case). Linear search is fine: ≤32 entries.

### `key`

```cpp
uint32_t key
```

(level << 16 | optname), see MakeOptionKey().

### `value`

```cpp
s32 value
```

Stored integer option value.

### `valid`

```cpp
bool valid
```

True when the slot is in use.

## struct `ams::mitm::bsd::ReceivedPacket`

Received packet data with source information.

Stores a received ProxyData packet along with the source address for RecvFrom() calls. Fixed-size payload buffer so the enclosing ring queue can live inline in ProxySocket with zero heap allocations per packet — LDN traffic on real Switch cannot afford an alloc+free cycle per datagram (100+ pkts/s) on top of the internet round-trip.

### `from`

```cpp
ryu_ldn::bsd::SockAddrIn from
```

Source address.

### `len`

```cpp
uint16_t len
```

Payload length (<= PROXY_SOCKET_MAX_PAYLOAD).

### `_pad`

```cpp
uint16_t _pad
```

Alignment.

### `data`

```cpp
uint8_t data[PROXY_SOCKET_MAX_PAYLOAD]
```

Payload buffer.
