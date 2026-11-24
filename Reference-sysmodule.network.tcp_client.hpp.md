# `sysmodule/source/network/tcp_client.hpp`

TCP Client for RyuLdn Protocol Communication.

This module provides a high-level TCP client that combines the Socket wrapper with the RyuLdn protocol encoder/decoder. It handles:

- Connection management (connect, reconnect, disconnect) - Protocol message encoding and sending - Protocol message receiving and decoding - Packet buffering for TCP stream reassembly - Ping/keepalive handling

Architecture+----------------+ +---------------+ +----------------+ | TcpClient | --> | Socket | --> | TCP/IP | | (protocol) | | (transport) | | Network | +----------------+ +---------------+ +----------------+ | v +----------------+ | PacketBuffer | | (reassembly) | +----------------+

Thread SafetyTcpClient is NOT thread-safe. If multiple threads need to use the client, external synchronization is required.

Usage Example#include "network/tcp_client.hpp" using namespace ryu_ldn::network; TcpClient client; // Connect to server if (client.connect("ldn.astralemu.com", 30456, 5000) == ClientResult::Success) { // Send initialize message InitializeMessage init{}; client.send_initialize(init); // Receive response PacketId type; uint8_t payload[1024]; size_t payload_size; if (client.receive_packet(type, payload, sizeof(payload), payload_size, 5000) == ClientResult::Success) { // Handle response... } client.disconnect(); }

**See:** socket.hpp for low-level socket operations **See:** protocol/ryu_protocol.hpp for message encoding/decoding **See:** protocol/packet_buffer.hpp for TCP stream reassembly **See:** Epic 2, Story 2.3 for requirements

## class `ryu_ldn::network::TcpClient`

High-level TCP client for RyuLdn protocol.

Combines Socket transport with protocol encoding/decoding and packet buffering for stream reassembly.

Lifecycle1. Create TcpClient instance 2. Call connect() to establish connection 3. Send/receive messages using send_* and receive_packet methods 4. Call disconnect() when done

ReconnectionAfter disconnection (intentional or due to error), call connect() again to re-establish connection. Previous session state is NOT preserved - send Initialize again after reconnecting.

### `send_create_access_point`

```cpp
ClientResult send_create_access_point(const protocol::CreateAccessPointRequest &request)
```

Create an access point without advertise data.

Forwards to the full-arity override with a null advertise buffer.

**Parameters**

- `request` — Request configuration

**Returns:** ClientResult indicating success or failure

### `send_create_access_point_private`

```cpp
ClientResult send_create_access_point_private(const protocol::CreateAccessPointPrivateRequest &request)
```

Create a private access point without advertise data.

Forwards to the full-arity override with a null advertise buffer.

**Parameters**

- `request` — Request configuration

**Returns:** ClientResult indicating success or failure

### `connect`

```cpp
ClientResult connect(const char *host, uint16_t port)
```

Connect with the default timeout.

Forwards to the full-arity override with ITcpClient::kDefaultConnectTimeoutMs.

**Parameters**

- `host` — Server hostname or IP address
- `port` — Server port number

**Returns:** ClientResult indicating success or failure

### `receive_packet`

```cpp
ClientResult receive_packet(protocol::PacketId &type, void *payload, size_t payload_buffer_size, size_t &payload_size)
```

Receive a packet without a timeout.

Forwards to the full-arity override with timeout_ms = -1.

**Parameters**

- `type` — Received packet identifier
- `payload` — Buffer receiving the payload
- `payload_buffer_size` — Size of payload buffer
- `payload_size` — Actual size of received payload

**Returns:** ClientResult indicating success or failure

### `TcpClient`

```cpp
TcpClient()
```

Default constructor.

Default constructor - creates disconnected client.

Creates a disconnected client. Call connect() to establish connection.

Member buffers are zero-initialized via their `= {}` value-initialization in the header (LINT-22). m_send_buffer is overwritten on every send path before being transmitted, so the zero state is never observable on the wire; the initialization is defensive — it guarantees no uninitialized bytes leak if a future code path reads the buffer before writing it.

### `~TcpClient`

```cpp
~TcpClient() override
```

Destructor.

Destructor - ensures clean disconnection.

Automatically disconnects if connected.

### `initialize`

```cpp
bool initialize() override
```

Initialize the underlying socket subsystem.

Called once before the first connect() attempt. For TcpClient, this calls socket_init(). For MockTcpClient, this is a no-op unless configured to fail.

**Returns:** true if initialization succeeded

### `TcpClient`

```cpp
TcpClient(const TcpClient &)=delete
```

### `operator=`

```cpp
TcpClient & operator=(const TcpClient &)=delete
```

### `TcpClient`

```cpp
TcpClient(TcpClient &&other) noexcept
```

Move constructor.

Transfers ownership of socket and buffers from other client.

**Parameters**

- `other` — Client to move from

### `operator=`

```cpp
TcpClient & operator=(TcpClient &&other) noexcept
```

Move assignment operator.

Disconnects current connection (if any) and takes ownership from other: socket, reassembly buffer and send buffer content all follow the moved connection. The locks stay with their object, since a lock protects the state of its owner rather than being part of the moved value.

**Parameters**

- `other` — Client to move from

**Returns:** Reference to this client

### `connect`

```cpp
ClientResult connect(const char *host, uint16_t port, uint32_t timeout_ms) override
```

Connect to RyuLdn server.

Establishes TCP connection to the specified server. After successful connection, the client is ready to send/receive protocol messages.

**Note:** After connection, you should send InitializeMessage **Note:** Recommended timeout: 5000ms (5 seconds) @gdb{tag="NETWORK:TCP", msg="TcpClient::connect"} Establishes TCP connection and prepares for protocol communication. The receive buffer is reset to ensure clean state.

**Parameters**

- `host` — Server hostname or IP address
- `port` — Server port number (default: 30456)
- `timeout_ms` — Connection timeout in milliseconds (0 = blocking)

**Returns:** ClientResult::Success on successful connection

### `disconnect`

```cpp
void disconnect() override
```

Disconnect from server.

Closes the connection and resets internal state. Safe to call even if not connected (no-op in that case).

**Note:** Does NOT send Disconnect message to server - call send_disconnect() first if you want to notify the server gracefully. @gdb{tag="NETWORK:TCP", msg="TcpClient::disconnect"} Closes socket and resets internal state.

### `is_connected`

```cpp
bool is_connected() const override
```

Check if client is connected.

Check connection status.

**Note:** This only checks local state. The server may have closed the connection; this will be detected on next send/receive. @gdb{tag="NETWORK:TCP", msg="TcpClient::is_connected"}

**Returns:** true if TCP connection is established

### `send_packet`

```cpp
ClientResult send_packet(protocol::PacketId type, const void *payload, size_t payload_size) override
```

Send a raw protocol packet.

Low-level send function for any packet type. The packet is encoded with the protocol header and sent over the socket.

Encodes the packet with header and sends over the socket. Uses internal send buffer for encoding.

**Parameters**

- `type` — Packet type (PacketId enum)
- `payload` — Packet payload data (can be nullptr if payload_size is 0)
- `payload_size` — Size of payload in bytes

**Returns:** ClientResult::Success if packet was sent

### `send_raw`

```cpp
ClientResult send_raw(const void *data, size_t size) override
```

Send raw pre-encoded data.

Sends data that has already been encoded with protocol header. Used by P2P components to forward notifications.

**Parameters**

- `data` — Pre-encoded packet data
- `size` — Size of data in bytes

**Returns:** ClientResult::Success if sent

### `send_initialize`

```cpp
ClientResult send_initialize(const protocol::InitializeMessage &msg) override
```

Send Initialize message.

First message to send after connecting. Identifies the client to the server with session ID and MAC address.

**Note:** Send with zeros for id/mac to request new session from server @gdb{tag="NETWORK:TCP", msg="send_initialize"}

**Parameters**

- `msg` — Initialize message with client ID and MAC

**Returns:** ClientResult indicating success or error

### `send_passphrase`

```cpp
ClientResult send_passphrase(const protocol::PassphraseMessage &msg) override
```

Send Passphrase message.

Sent when joining a private (password-protected) room.

**Parameters**

- `msg` — Passphrase message with room password

**Returns:** ClientResult indicating success or error @gdb{tag="NETWORK:TCP", msg="send_passphrase"}

### `send_passphrase`

```cpp
ClientResult send_passphrase(const char *passphrase) override
```

Send Passphrase message.

Send Passphrase message (string convenience overload).

Sends passphrase for room filtering. Must be sent after TCP connection and before Initialize packet.

**Parameters**

- `passphrase` — Passphrase string (null-terminated)

**Returns:** ClientResult indicating success or error

### `send_ping`

```cpp
ClientResult send_ping(const protocol::PingMessage &msg) override
```

Send Ping message.

Keepalive message for connection health check.

**Note:** Server will echo back the ping when requester=0 @gdb{tag="NETWORK:TCP", msg="send_ping"}

**Parameters**

- `msg` — Ping message with requester and id

**Returns:** ClientResult indicating success or error

### `send_disconnect`

```cpp
ClientResult send_disconnect(const protocol::DisconnectMessage &msg) override
```

Send Disconnect message.

Notifies server that client is leaving the session gracefully.

**Note:** Call this before disconnect() for graceful shutdown @gdb{tag="NETWORK:TCP", msg="send_disconnect"}

**Parameters**

- `msg` — Disconnect message with reason code

**Returns:** ClientResult indicating success or error

### `send_create_access_point`

```cpp
ClientResult send_create_access_point(const protocol::CreateAccessPointRequest &request, const uint8_t *advertise_data, size_t advertise_size) override
```

Send CreateAccessPoint request.

Request to create a new network session (host mode).

**Parameters**

- `request` — Access point configuration
- `advertise_data` — Advertise data appended to the request (may be nullptr)
- `advertise_size` — Size of advertise_data in bytes

**Returns:** ClientResult indicating success or error @gdb{tag="NETWORK:TCP", msg="send_create_access_point"}

### `send_create_access_point_private`

```cpp
ClientResult send_create_access_point_private(const protocol::CreateAccessPointPrivateRequest &request, const uint8_t *advertise_data, size_t advertise_size) override
```

Send CreateAccessPointPrivate request.

Request to create a new private (password-protected) network session.

**Parameters**

- `request` — Private access point configuration
- `advertise_data` — Optional advertise data
- `advertise_size` — Size of advertise data

**Returns:** ClientResult indicating success or error @gdb{tag="NETWORK:TCP", msg="send_create_access_point_private"}

### `send_connect`

```cpp
ClientResult send_connect(const protocol::ConnectRequest &request) override
```

Send Connect request.

Request to join an existing network session.

**Parameters**

- `request` — Connection request with target network info

**Returns:** ClientResult indicating success or error @gdb{tag="NETWORK:TCP", msg="send_connect"}

### `send_connect_private`

```cpp
ClientResult send_connect_private(const protocol::ConnectPrivateRequest &request) override
```

Send ConnectPrivate request.

Request to join a private (password-protected) network session.

**Parameters**

- `request` — Private connection request

**Returns:** ClientResult indicating success or error @gdb{tag="NETWORK:TCP", msg="send_connect_private"}

### `send_scan`

```cpp
ClientResult send_scan(const protocol::ScanFilterFull &filter) override
```

Send Scan request.

Request to scan for available network sessions.

**Parameters**

- `filter` — Scan filter criteria

**Returns:** ClientResult indicating success or error @gdb{tag="NETWORK:TCP", msg="send_scan"}

### `send_proxy_data`

```cpp
ClientResult send_proxy_data(const protocol::ProxyDataHeader &header, const uint8_t *data, size_t data_size) override
```

Send proxy data.

Send game data through the proxy to another player.

Proxy data packets are special - they combine header + variable data. We need to encode them together in the send buffer.

**Parameters**

- `header` — Proxy header with source/destination nodes
- `data` — Game data to send
- `data_size` — Size of game data

**Returns:** ClientResult indicating success or error @gdb{tag="NETWORK:TCP", msg="send_proxy_data"}

### `send_set_accept_policy`

```cpp
ClientResult send_set_accept_policy(const protocol::SetAcceptPolicyRequest &request) override
```

Send SetAcceptPolicy request.

Host-only command to change the accept policy for new connections.

**Parameters**

- `request` — Accept policy request

**Returns:** ClientResult indicating success or error @gdb{tag="NETWORK:TCP", msg="send_set_accept_policy"}

### `send_set_advertise_data`

```cpp
ClientResult send_set_advertise_data(const uint8_t *data, size_t size) override
```

Send SetAdvertiseData request.

Host-only command to update the advertise data for the network.

**Parameters**

- `data` — Advertise data buffer
- `size` — Size of advertise data (max 384 bytes)

**Returns:** ClientResult indicating success or error @gdb{tag="NETWORK:TCP", msg="send_set_advertise_data"}

### `send_reject`

```cpp
ClientResult send_reject(const protocol::RejectRequest &request) override
```

Send Reject request.

Host-only command to reject/kick a player from the network.

**Parameters**

- `request` — Reject request with node ID and reason

**Returns:** ClientResult indicating success or error @gdb{tag="NETWORK:TCP", msg="send_reject"}

### `receive_packet`

```cpp
ClientResult receive_packet(protocol::PacketId &type, void *payload, size_t payload_buffer_size, size_t &payload_size, int32_t timeout_ms) override
```

Receive next protocol packet.

Waits for and receives the next complete protocol packet from the server. Handles TCP stream reassembly internally using PacketBuffer.

**Note:** payload_size is set even on BufferTooSmall (indicates required size) @gdb{tag="NETWORK:TCP", msg="receive_packet: timeout=%d", args="$x5"} This function handles the complexity of TCP stream reassembly: 1. Check if a complete packet is already buffered 2. If not, receive more data from socket 3. Repeat until complete packet or timeout 4. Extract and return the packet

**Parameters**

- `type` — Packet type of received packet
- `payload` — Buffer to receive payload data
- `payload_buffer_size` — Size of payload buffer
- `payload_size` — Actual size of received payload
- `timeout_ms` — Receive timeout in milliseconds (0 = non-blocking, -1 = blocking)

**Returns:** ClientResult::Success if packet was received

### `has_packet_available`

```cpp
bool has_packet_available() const override
```

Check if a complete packet is available.

Non-blocking check for packet availability. Use this to poll for packets without blocking.

**Note:** Call receive_packet() after this returns true to get the packet

**Returns:** true if at least one complete packet is buffered

### `set_nodelay`

```cpp
ClientResult set_nodelay(bool enable) override
```

Enable TCP_NODELAY (disable Nagle's algorithm).

Enable/disable TCP_NODELAY.

Reduces latency for small packets at the cost of slightly higher network overhead. Recommended for gaming applications.

**Parameters**

- `enable` — true to disable Nagle, false to enable

**Returns:** ClientResult::Success on success

### `socket_to_client_result`

```cpp
ClientResult socket_to_client_result(SocketResult socket_result)
```

Convert SocketResult to ClientResult.

Maps low-level socket errors to higher-level client results. Pure function, public so the whole mapping table can be verified directly.

Maps low-level socket errors to appropriate client-level results. WouldBlock is mapped to Success because in non-blocking mode a recv/send returning EAGAIN/EWOULDBLOCK means "no data yet, try later" — the caller's polling loop treats this the same as a successful zero-byte read and retries on the next iteration.

**Parameters**

- `socket_result` — Socket operation result

**Returns:** Corresponding ClientResult

## struct `ryu_ldn::network::TcpClient::Locks`

(zero-initialized, LINT-22)

Buffer for encoding outgoing packets

The per-object locks, which are identity and never move

A lock protects the state of the object that owns it; it carries no value of its own, so it is neither copied nor moved. TcpClient's move assignment leaves the target's locks alone and assigns the rest.

### `send`

```cpp
mutable::ams::os::Mutex send
```

Guards m_send_buffer and socket send calls (non-recursive).

### `recv`

```cpp
mutable::ams::os::Mutex recv
```

Guards the receive buffer and socket recv calls (non-recursive).

### `Locks`

```cpp
Locks()=default
```

### `Locks`

```cpp
Locks(const Locks &)=delete
```

### `operator=`

```cpp
Locks & operator=(const Locks &)=delete
```

### `operator=`

```cpp
Locks & operator=(Locks &&)=delete
```
