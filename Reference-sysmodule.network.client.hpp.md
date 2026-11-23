# `sysmodule/source/network/client.hpp`

RyuLdn Network Client - High-level client for ryu_ldn server communication.

This module provides the main network client that assembles all lower-level components (Socket, TcpClient, ConnectionStateMachine, ReconnectManager) into a complete, production-ready client for communicating with ryu_ldn servers.

Architecture+------------------+ | RyuLdnClient | <-- High-level API +------------------+ | v +------------------+ +---------------------+ | TcpClient | <-> | ConnectionStateMachine | | (protocol layer) | | (state management) | +------------------+ +---------------------+ | | v v +------------------+ +---------------------+ | Socket | | ReconnectManager | | (transport) | | (backoff logic) | +------------------+ +---------------------+

Features- Automatic connection management with exponential backoff - State machine for tracking connection lifecycle - Protocol handshake handling - Keepalive/ping support - Packet send/receive with callbacks - Thread-safe design (when used with external synchronization)

Usage ExampleRyuLdnClient client; // Set up callbacks client.set_state_callback([](ConnectionState state) { printf("State: %s\n", ConnectionStateMachine::state_to_string(state)); }); client.set_packet_callback([](PacketId id, const uint8_t* data, size_t size) { // Handle received packet }); // Connect to server client.connect("192.168.1.100", 30456); // Main loop while (running) { client.update(); // Process events, handle reconnection if (client.is_ready()) { // Send packets client.send_scan_request(filter); } } client.disconnect();

Thread SafetyThis class is designed to be used from a single thread. For multi-threaded use, external synchronization is required. The update() method should be called from the same thread that calls other methods.

**Copyright:** Copyright (c) 2026 ryu_ldn_nx contributors @license GPL-2.0-or-later

## class `ryu_ldn::network::RyuLdnClient`

High-level RyuLdn network client.

This is the main client class that applications should use to communicate with ryu_ldn servers. It handles all the complexity of connection management, state tracking, and protocol handling.

Lifecycle1. Create client with configuration 2. Set up callbacks for state changes and packets 3. Call connect() to initiate connection 4. Call update() regularly to process events 5. Send packets when is_ready() returns true 6. Call disconnect() when done

State TransitionsThe client maintains an internal state machine:

- **Disconnected**: Initial state, call connect() to start - **Connecting**: TCP connection in progress - **Connected**: TCP connected, handshake starting - **Handshaking**: Protocol handshake in progress - **Ready**: Fully connected and operational - **Backoff**: Waiting before retry after failure - **Retrying**: Retry attempt in progress - **Disconnecting**: Graceful disconnect in progress - **Error**: Fatal error, call disconnect() and retry

### `RyuLdnClient`

```cpp
RyuLdnClient()
```

Constructor with default configuration.

Creates a client with default settings. Call set_config() before connecting to customize behavior. @gdb{tag="NETWORK:LIFECYCLE", msg="Client constructor"}

Creates a client ready to connect. Socket initialization is deferred until first connection attempt.

### `RyuLdnClient`

```cpp
RyuLdnClient(const RyuLdnClientConfig &config)
```

Constructor with custom configuration.

The configuration includes the server address; `config` is documented on the declaration.

**Parameters**

- `config` — Client configuration

### `RyuLdnClient`

```cpp
RyuLdnClient(const RyuLdnClientConfig &config, std::unique_ptr< ITcpClient > tcp_client)
```

Constructor with injected ITcpClient (for testing).

**Parameters**

- `config` — Client configuration
- `tcp_client` — Injected TCP client implementation

### `~RyuLdnClient`

```cpp
~RyuLdnClient()
```

Destructor - ensures clean disconnect.

@gdb{tag="NETWORK:LIFECYCLE", msg="Client destructor"}

Disconnects from server if connected and cleans up resources.

### `RyuLdnClient`

```cpp
RyuLdnClient(const RyuLdnClient &)=delete
```

### `operator=`

```cpp
RyuLdnClient & operator=(const RyuLdnClient &)=delete
```

### `RyuLdnClient`

```cpp
RyuLdnClient(RyuLdnClient &&other) noexcept
```

Move constructor.

Transfers ownership of all resources from other client.

**Parameters**

- `other` — Source client to move from

### `operator=`

```cpp
RyuLdnClient & operator=(RyuLdnClient &&other) noexcept
```

Move assignment operator.

**Parameters**

- `other` — Source client to move from

**Returns:** Reference to this

### `set_config`

```cpp
void set_config(const RyuLdnClientConfig &config)
```

Update client configuration.

Can be called while disconnected to change settings.

Also forwards the reconnect settings to the reconnect manager.

**Parameters**

- `config` — New configuration @gdb{tag="NETWORK:LIFECYCLE", msg="Configuration set"}

### `get_config`

```cpp
const RyuLdnClientConfig & get_config() const
```

Get current configuration.

**Returns:** Reference to current configuration @gdb{tag="NETWORK:CONNECTION", msg="get_config"}

### `set_state_callback`

```cpp
void set_state_callback(ClientStateCallback callback, void *user_data=nullptr)
```

Set callback for state changes.

**Parameters**

- `callback` — Function to call on state change (nullptr to disable) @gdb{tag="NETWORK:STATE_CALLBACKS", msg="set_state_callback: cb=%p user_data=%p", args="$x1, $x2"}
- `user_data` — Opaque pointer handed back to the callback on every state change (null by default).

### `set_packet_callback`

```cpp
void set_packet_callback(ClientPacketCallback callback, void *user_data=nullptr)
```

Set callback for received packets.

The callback is invoked for each received packet; the context pointer is stored and passed back with every call.

**Parameters**

- `callback` — Function to call on packet receive (nullptr to disable)
- `user_data` — User-provided context pointer passed to callback @gdb{tag="NETWORK:STATE_CALLBACKS", msg="set_packet_callback: cb=%p user_data=%p", args="$x1, $x2"}

### `connect`

```cpp
ClientOpResult connect()
```

Initiate connection to server.

Starts the connection process. The connection is asynchronous - call update() regularly and check is_ready() or use the state callback to know when connected.

Uses host/port from configuration.

**Returns:** ClientOpResult::Success if connection started

### `connect`

```cpp
ClientOpResult connect(const char *host, uint16_t port)
```

Initiate connection with specific host/port.

Overrides configuration for this connection attempt.

Updates configuration and starts connection process.

**Parameters**

- `host` — Server hostname or IP
- `port` — Server port

**Returns:** ClientOpResult indicating success or failure @gdb{tag="NETWORK:CONNECTION", msg="Connect initiated"}

### `disconnect`

```cpp
void disconnect()
```

Gracefully disconnect from server.

Disconnect from server.

Sends disconnect message and closes connection. @gdb{tag="NETWORK:STATE_CALLBACKS", msg="disconnect: entering"}

Sends disconnect message (if connected) and closes connection.

### `update`

```cpp
void update(uint64_t current_time_ms)
```

Update client - must be called regularly.

This method: - Processes incoming packets - Handles reconnection logic - Sends keepalive pings - Updates state machine

Call this from your main loop, ideally every frame or tick.

Handles all client maintenance tasks, driven by the monotonic clock value passed as `current_time_ms` (documented on the declaration).

**Parameters**

- `current_time_ms` — Current time in milliseconds (for timing) @gdb{tag="NETWORK:STATE_CALLBACKS", msg="update: state=%d tick", args="$x1"}

### `get_state`

```cpp
ConnectionState get_state() const
```

Get current connection state.

**Returns:** Current state @gdb{tag="NETWORK:CONNECTION", msg="get_state"}

### `is_connected`

```cpp
bool is_connected() const
```

Check if connected (TCP established).

**Returns:** true if TCP is connected (may not be ready for packets) @gdb{tag="NETWORK:CONNECTION", msg="is_connected queried"}

### `is_ready`

```cpp
bool is_ready() const
```

Check if fully ready (handshake complete).

Check if fully ready.

**Returns:** true if ready to send/receive packets @gdb{tag="NETWORK:CONNECTION", msg="is_ready queried"}

### `is_transitioning`

```cpp
bool is_transitioning() const
```

Check if in transitional state.

**Returns:** true if connecting, disconnecting, or in backoff @gdb{tag="NETWORK:CONNECTION", msg="is_transitioning queried"}

### `get_retry_count`

```cpp
uint32_t get_retry_count() const
```

Get retry count since last successful connection.

Get retry count.

**Returns:** Number of connection attempts @gdb{tag="NETWORK:CONNECTION", msg="get_retry_count"}

### `get_last_error_code`

```cpp
protocol::NetworkErrorCode get_last_error_code() const
```

Get last error code from server.

Returns the error code from the most recent NetworkError message. Useful for diagnosing connection failures.

**Returns:** Last error code (NetworkErrorCode::None if no error) @gdb{tag="NETWORK:CONNECTION", msg="get_last_error_code"}

### `get_last_rtt_ms`

```cpp
uint64_t get_last_rtt_ms() const
```

Get last measured round-trip time.

Returns the RTT from the most recent ping/pong exchange. Useful for monitoring connection quality.

**Returns:** RTT in milliseconds (0 if no ping completed yet) @gdb{tag="NETWORK:CONNECTION", msg="get_last_rtt_ms"}

### `send_scan`

```cpp
ClientOpResult send_scan(const protocol::ScanFilterFull &filter)
```

Send a scan request to find networks.

Send scan request.

**Parameters**

- `filter` — Scan filter parameters

**Returns:** ClientOpResult indicating success or failure @gdb{tag="NETWORK:STATE_CALLBACKS", msg="send_scan"}

### `send_create_access_point`

```cpp
ClientOpResult send_create_access_point(const protocol::CreateAccessPointRequest &request, const uint8_t *advertise_data=nullptr, size_t advertise_size=0)
```

Send request to create an access point.

Send create access point request.

**Parameters**

- `request` — Access point parameters
- `advertise_data` — Advertise data blob sent with the request; may be null when `advertise_size` is 0.
- `advertise_size` — Size of `advertise_data` in bytes.

**Returns:** ClientOpResult indicating success or failure @gdb{tag="NETWORK:STATE_CALLBACKS", msg="send_create_access_point"}

### `send_connect`

```cpp
ClientOpResult send_connect(const protocol::ConnectRequest &request)
```

Send request to connect to a network.

Send connect request.

**Parameters**

- `request` — Connection parameters

**Returns:** ClientOpResult indicating success or failure @gdb{tag="NETWORK:STATE_CALLBACKS", msg="send_connect"}

### `send_create_access_point_private`

```cpp
ClientOpResult send_create_access_point_private(const protocol::CreateAccessPointPrivateRequest &request)
```

Send request to create a private access point.

Send create access point private request.

**Parameters**

- `request` — Access point parameters with security settings

**Returns:** ClientOpResult indicating success or failure

### `send_connect_private`

```cpp
ClientOpResult send_connect_private(const protocol::ConnectPrivateRequest &request)
```

Send request to connect to a private network.

Send connect private request.

**Parameters**

- `request` — Connection parameters with security settings

**Returns:** ClientOpResult indicating success or failure

### `send_proxy_data`

```cpp
ClientOpResult send_proxy_data(const protocol::ProxyDataHeader &header, const uint8_t *data, size_t size)
```

Send proxy data to another client.

Send proxy data.

**Parameters**

- `header` — Proxy header with destination info
- `data` — Data to send
- `size` — Size of data

**Returns:** ClientOpResult indicating success or failure @gdb{tag="NETWORK:STATE_CALLBACKS", msg="send_proxy_data"}

### `send_ping`

```cpp
ClientOpResult send_ping()
```

Send a ping to keep connection alive.

Send ping.

Normally called automatically by update(), but can be called manually if needed.

**Returns:** ClientOpResult indicating success or failure @gdb{tag="NETWORK:STATE_CALLBACKS", msg="send_ping"}

### `send_ping_response`

```cpp
ClientOpResult send_ping_response(uint8_t ping_id)
```

Send a ping response to echo back a server ping.

**Parameters**

- `ping_id` — The ping ID from the server's ping request

**Returns:** ClientOpResult indicating success or failure @gdb{tag="NETWORK:STATE_CALLBACKS", msg="send_ping_response: ping_id=%u", args="$x1"}

### `send_disconnect_network`

```cpp
ClientOpResult send_disconnect_network()
```

Send disconnect notification to server.

Notifies the server that we're leaving the network.

**Returns:** ClientOpResult indicating success or failure @gdb{tag="NETWORK:STATE_CALLBACKS", msg="send_disconnect_network"}

### `send_set_accept_policy`

```cpp
ClientOpResult send_set_accept_policy(protocol::AcceptPolicy policy)
```

Send SetAcceptPolicy request (host only).

Changes the accept policy for new connections.

**Parameters**

- `policy` — New accept policy

**Returns:** ClientOpResult indicating success or failure

### `send_set_advertise_data`

```cpp
ClientOpResult send_set_advertise_data(const uint8_t *data, size_t size)
```

Send SetAdvertiseData request (host only).

Updates the advertise data for the network.

**Parameters**

- `data` — Advertise data buffer
- `size` — Size of data (max 384 bytes)

**Returns:** ClientOpResult indicating success or failure

### `send_reject`

```cpp
ClientOpResult send_reject(uint32_t node_id, protocol::DisconnectReason reason)
```

Send Reject request (host only).

Rejects/kicks a player from the network.

**Parameters**

- `node_id` — Node ID of player to reject
- `reason` — Disconnect reason

**Returns:** ClientOpResult indicating success or failure

### `send_raw_packet`

```cpp
ClientOpResult send_raw_packet(const void *data, size_t size)
```

Send raw pre-encoded packet.

Sends a packet that has already been encoded. Used by P2P components to forward notifications to the master server.

**Parameters**

- `data` — Encoded packet data
- `size` — Packet size

**Returns:** ClientOpResult indicating success or failure

## class `ryu_ldn::network::RyuLdnClient::OpMutex`

Serializes connect(), disconnect() and update(). Non-recursive: the send_*() methods and getters never take it (HandleServerPacket calls send_ping_response() from inside update()). Callbacks run under this lock and must not call connect(), disconnect() or update(). Lock order: g_active_service_mutex > m_op_mutex > m_shared_mutex > leaf. Not touched by move construction/assignment.

### `OpMutex`

```cpp
OpMutex()=default
```

### `OpMutex`

```cpp
OpMutex(OpMutex &&)=delete
```

### `operator=`

```cpp
OpMutex & operator=(OpMutex &&)=delete
```

### `lock`

```cpp
void lock()
```

Acquire the lock.

### `unlock`

```cpp
void unlock()
```

Release the lock.

## struct `ryu_ldn::network::RyuLdnClientConfig`

Configuration for RyuLdnClient.

### `host`

```cpp
char host[config::MAX_HOST_LENGTH+1]
```

Server hostname or IP address.

### `port`

```cpp
uint16_t port
```

Server port number.

### `connect_timeout_ms`

```cpp
uint32_t connect_timeout_ms
```

Connection timeout in milliseconds.

### `recv_timeout_ms`

```cpp
uint32_t recv_timeout_ms
```

Receive timeout in milliseconds.

### `ping_interval_ms`

```cpp
uint32_t ping_interval_ms
```

Ping interval in milliseconds (0 to disable).

### `reconnect`

```cpp
ReconnectConfig reconnect
```

Reconnection configuration.

### `auto_reconnect`

```cpp
bool auto_reconnect
```

Whether to automatically reconnect on disconnect.

### `passphrase`

```cpp
char passphrase[config::MAX_PASSPHRASE_LENGTH+1]
```

Room passphrase for filtering (empty = public rooms).

Format: "Ryujinx-[0-9a-f]{8}" or empty string

### `RyuLdnClientConfig`

```cpp
RyuLdnClientConfig()
```

Default constructor with sensible defaults.

Initializes configuration with: - Host: "127.0.0.1" (localhost) - Port: 30456 (default ryu_ldn port) - Connect timeout: 5000ms - Recv timeout: 20ms (short poll for quick burst draining) - Ping interval: 0ms (disabled — server-initiated pings only) - Auto reconnect: enabled

### `RyuLdnClientConfig`

```cpp
RyuLdnClientConfig(const config::Config &cfg)
```

Constructor from Config structure.

Constructor from application Config.

Translates application-level configuration to client configuration. The source is the application Config parsed from the INI file (`cfg` is documented on the declaration).

**Parameters**

- `cfg` — Application configuration
