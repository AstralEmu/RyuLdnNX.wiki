# `sysmodule/source/network/itcp_client.hpp`

Abstract interface for TcpClient operations.

Enables dependency injection so RyuLdnClient can be tested with a mock TcpClient instead of hitting real sockets.

This file also defines the ClientResult enum, which is shared between ITcpClient and TcpClient.

## class `ryu_ldn::network::ITcpClient`

Abstract interface for TcpClient operations.

Defines the full contract that RyuLdnClient depends on for TCP communication. The concrete TcpClient implements this interface for production use; test code substitutes a MockTcpClient.

Dependency InjectionRyuLdnClient accepts an ITcpClient via constructor injection. In production, a TcpClient is created automatically. In tests, a MockTcpClient is injected to control return values and verify call counts without real sockets.

**See:** TcpClient for the production implementation **See:** MockTcpClient for the test double

### `kDefaultConnectTimeoutMs`

```cpp
uint32_t kDefaultConnectTimeoutMs
```

Default connection timeout (ms) used by the short connect() overload.

### `~ITcpClient`

```cpp
~ITcpClient()=default
```

Virtual destructor.

### `initialize`

```cpp
bool initialize()=0
```

Initialize the underlying socket subsystem.

Called once before the first connect() attempt. For TcpClient, this calls socket_init(). For MockTcpClient, this is a no-op unless configured to fail.

**Returns:** true if initialization succeeded

### `connect`

```cpp
ClientResult connect(const char *host, uint16_t port, uint32_t timeout_ms)=0
```

Connect to a remote server.

**Parameters**

- `host` — Server hostname or IP address
- `port` — Server port number
- `timeout_ms` — Connection timeout in milliseconds

**Returns:** ClientResult indicating success or failure

### `connect`

```cpp
ClientResult connect(const char *host, uint16_t port)
```

Connect to a remote server with the default 5000 ms timeout.

Non-virtual convenience overload; forwards to the full-arity connect().

**Parameters**

- `host` — Server hostname or IP address
- `port` — Server port number

**Returns:** ClientResult indicating success or failure

### `disconnect`

```cpp
void disconnect()=0
```

Disconnect from the server.

Safe to call even if not connected.

### `is_connected`

```cpp
bool is_connected() const =0
```

Check if the TCP connection is established.

**Returns:** true if connected

### `send_packet`

```cpp
ClientResult send_packet(protocol::PacketId type, const void *payload, size_t payload_size)=0
```

Send a raw protocol packet with header encoding.

**Parameters**

- `type` — Packet type identifier
- `payload` — Packet payload data
- `payload_size` — Size of payload in bytes

**Returns:** ClientResult indicating success or failure

### `send_raw`

```cpp
ClientResult send_raw(const void *data, size_t size)=0
```

Send pre-encoded data (used by P2P components).

**Parameters**

- `data` — Encoded packet data
- `size` — Size of data in bytes

**Returns:** ClientResult indicating success or failure

### `send_initialize`

```cpp
ClientResult send_initialize(const protocol::InitializeMessage &msg)=0
```

Send Initialize handshake message.

**Parameters**

- `msg` — Initialize message with session ID and MAC

**Returns:** ClientResult indicating success or failure

### `send_passphrase`

```cpp
ClientResult send_passphrase(const protocol::PassphraseMessage &msg)=0
```

Send Passphrase message (struct overload).

**Parameters**

- `msg` — Passphrase message with room password

**Returns:** ClientResult indicating success or failure

### `send_passphrase`

```cpp
ClientResult send_passphrase(const char *passphrase)=0
```

Send Passphrase message (string overload).

**Parameters**

- `passphrase` — Null-terminated passphrase string

**Returns:** ClientResult indicating success or failure

### `send_ping`

```cpp
ClientResult send_ping(const protocol::PingMessage &msg)=0
```

Send Ping keepalive message.

**Parameters**

- `msg` — Ping message with requester and ID

**Returns:** ClientResult indicating success or failure

### `send_disconnect`

```cpp
ClientResult send_disconnect(const protocol::DisconnectMessage &msg)=0
```

Send Disconnect notification to server.

**Parameters**

- `msg` — Disconnect message with reason code

**Returns:** ClientResult indicating success or failure

### `send_create_access_point`

```cpp
ClientResult send_create_access_point(const protocol::CreateAccessPointRequest &request, const uint8_t *advertise_data, size_t advertise_size)=0
```

Send CreateAccessPoint request (host mode).

**Parameters**

- `request` — Access point configuration
- `advertise_data` — Optional advertise data buffer
- `advertise_size` — Size of advertise data

**Returns:** ClientResult indicating success or failure

### `send_create_access_point`

```cpp
ClientResult send_create_access_point(const protocol::CreateAccessPointRequest &request)
```

Convenience overload without advertise data.

Non-virtual; forwards to the full-arity send_create_access_point() with a null advertise buffer of size 0.

**Parameters**

- `request` — Request configuration

**Returns:** ClientResult indicating success or failure

### `send_create_access_point_private`

```cpp
ClientResult send_create_access_point_private(const protocol::CreateAccessPointPrivateRequest &request, const uint8_t *advertise_data, size_t advertise_size)=0
```

Send CreateAccessPointPrivate request (private host mode).

**Parameters**

- `request` — Private access point configuration
- `advertise_data` — Optional advertise data buffer
- `advertise_size` — Size of advertise data

**Returns:** ClientResult indicating success or failure

### `send_create_access_point_private`

```cpp
ClientResult send_create_access_point_private(const protocol::CreateAccessPointPrivateRequest &request)
```

Convenience overload without advertise data.

Non-virtual; forwards to the full-arity send_create_access_point_private() with a null advertise buffer of size 0.

**Parameters**

- `request` — Request configuration

**Returns:** ClientResult indicating success or failure

### `send_connect`

```cpp
ClientResult send_connect(const protocol::ConnectRequest &request)=0
```

Send Connect request (join a network).

**Parameters**

- `request` — Connection request with target network info

**Returns:** ClientResult indicating success or failure

### `send_connect_private`

```cpp
ClientResult send_connect_private(const protocol::ConnectPrivateRequest &request)=0
```

Send ConnectPrivate request (join a private network).

**Parameters**

- `request` — Private connection request

**Returns:** ClientResult indicating success or failure

### `send_scan`

```cpp
ClientResult send_scan(const protocol::ScanFilterFull &filter)=0
```

Send Scan request (find available networks).

**Parameters**

- `filter` — Scan filter criteria

**Returns:** ClientResult indicating success or failure

### `send_proxy_data`

```cpp
ClientResult send_proxy_data(const protocol::ProxyDataHeader &header, const uint8_t *data, size_t data_size)=0
```

Send proxy data (game traffic relay).

**Parameters**

- `header` — Proxy header with source/destination nodes
- `data` — Game data to send
- `data_size` — Size of game data

**Returns:** ClientResult indicating success or failure

### `send_set_accept_policy`

```cpp
ClientResult send_set_accept_policy(const protocol::SetAcceptPolicyRequest &request)=0
```

Send SetAcceptPolicy request (host-only).

**Parameters**

- `request` — Accept policy request

**Returns:** ClientResult indicating success or failure

### `send_set_advertise_data`

```cpp
ClientResult send_set_advertise_data(const uint8_t *data, size_t size)=0
```

Send SetAdvertiseData request (host-only).

**Parameters**

- `data` — Advertise data buffer
- `size` — Size of advertise data

**Returns:** ClientResult indicating success or failure

### `send_reject`

```cpp
ClientResult send_reject(const protocol::RejectRequest &request)=0
```

Send Reject request (host-only, kick a player).

**Parameters**

- `request` — Reject request with node ID and reason

**Returns:** ClientResult indicating success or failure

### `receive_packet`

```cpp
ClientResult receive_packet(protocol::PacketId &type, void *payload, size_t payload_buffer_size, size_t &payload_size, int32_t timeout_ms)=0
```

Receive the next complete protocol packet.

Handles TCP stream reassembly internally.

**Parameters**

- `type` — Packet type of received packet
- `payload` — Buffer to receive payload data
- `payload_buffer_size` — Size of payload buffer
- `payload_size` — Actual size of received payload
- `timeout_ms` — Receive timeout in milliseconds (-1 = blocking)

**Returns:** ClientResult indicating success or failure

### `receive_packet`

```cpp
ClientResult receive_packet(protocol::PacketId &type, void *payload, size_t payload_buffer_size, size_t &payload_size)
```

Receive a packet, blocking until one arrives.

Non-virtual convenience overload; forwards to the full-arity receive_packet() with timeout_ms = -1.

**Parameters**

- `type` — Packet type of received packet
- `payload` — Buffer to receive payload data
- `payload_buffer_size` — Size of payload buffer
- `payload_size` — Actual size of received payload

**Returns:** ClientResult indicating success or failure

### `has_packet_available`

```cpp
bool has_packet_available() const =0
```

Check if a complete packet is buffered and available.

**Returns:** true if at least one complete packet is available

### `set_nodelay`

```cpp
ClientResult set_nodelay(bool enable)=0
```

Enable or disable TCP_NODELAY.

**Parameters**

- `enable` — true to disable Nagle's algorithm

**Returns:** ClientResult indicating success or failure
