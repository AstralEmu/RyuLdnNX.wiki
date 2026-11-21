# `sysmodule/source/ldn/ldn_proxy_handler.hpp`

LDN Proxy Handler - Manages P2P connections tunneled through RyuLDN.

This module provides a handler for P2P proxy connections. The Nintendo Switch LDN protocol normally uses direct local communication, but when playing online through RyuLDN, connections are tunneled through the server.

Architecture+------------------+ +--------------------+ +------------------+ | Game (Switch) | --> | LdnProxyHandler | --> | RyuLDN Server | | send_to(peer) | | (tunnel via TCP) | | (relay to peer) | +------------------+ +--------------------+ +------------------+

Connection ModelThe proxy handler maintains a table of virtual P2P connections: - Each connection is identified by (src_ip, src_port, dest_ip, dest_port, protocol) - ProxyConnect establishes a new virtual connection - ProxyData sends/receives game data through the tunnel - ProxyDisconnect tears down the virtual connection

Protocol Flow1. Server sends ProxyConfig with virtual network settings 2. When game wants to connect to peer: - Client sends ProxyConnect request - Server relays to peer - Peer responds with ProxyConnectReply 3. Game data flows through ProxyData packets 4. Connection ends with ProxyDisconnect

**See:** ldn_packet_dispatcher.hpp for packet routing **See:** protocol/types.hpp for ProxyInfo, ProxyDataHeader structures

## class `ryu_ldn::ldn::LdnProxyHandler`

LDN Proxy Handler.

Manages P2P connections tunneled through the RyuLDN server. Maintains a table of active virtual connections and provides callbacks for connection events and data reception.

Memory ModelThe connection table is a fixed-size `std::array<ProxyConnection, 64>` with an active-count tracker. No dynamic allocation — the sysmodule runs on a 384 KB expanded heap and cannot afford `std::vector` growth. The 64-entry cap matches the maximum number of proxy sockets.

Thread SafetyNOT thread-safe. All methods should be called from the same thread.

Usage ExampleLdnProxyHandler proxy; proxy.set_config_callback([](const ProxyConfig& cfg) { printf("Proxy IP: %08X\n", cfg.proxy_ip); }); proxy.set_data_callback([](const ProxyInfo& info, const uint8_t* data, size_t len) { // Forward to game }); // Handler is connected to packet dispatcher dispatcher.set_proxy_config_handler([&](auto& h, auto& c) { proxy.handle_proxy_config(h, c); });

### `MAX_PROXY_CONNECTIONS`

```cpp
size_t MAX_PROXY_CONNECTIONS
```

Maximum number of tracked proxy connections (matches max proxy sockets).

### `LdnProxyHandler`

```cpp
LdnProxyHandler()
```

Default constructor.

Construct a new LdnProxyHandler.

Creates handler in unconfigured state with no connections. @gdb{tag="LDN:PROXY_HANDLER", msg="Handler created"}

Initializes handler in unconfigured state with empty connection table. No callbacks are registered initially.

### `~LdnProxyHandler`

```cpp
~LdnProxyHandler()=default
```

Destructor.

### `LdnProxyHandler`

```cpp
LdnProxyHandler(const LdnProxyHandler &)=delete
```

### `operator=`

```cpp
LdnProxyHandler & operator=(const LdnProxyHandler &)=delete
```

### `set_config_callback`

```cpp
void set_config_callback(ProxyConfigCallback callback)
```

Set callback for proxy configuration.

The callback is invoked when ProxyConfig packet is received. Use this to initialize the virtual network interface.

**Parameters**

- `callback` — Function to call when config received (nullptr to disable) @gdb{tag="LDN:PROXY_HANDLER", msg="Config callback registered"}
- `callback` — Function pointer or nullptr to disable

### `set_connect_callback`

```cpp
void set_connect_callback(ProxyConnectCallback callback)
```

Set callback for incoming connect requests.

Called when a peer initiates a P2P connection to us. The application should prepare to receive data from this peer.

**Parameters**

- `callback` — Function to call for connect requests @gdb{tag="LDN:PROXY_HANDLER", msg="Connect callback registered"}
- `callback` — Function pointer or nullptr to disable

### `set_connect_reply_callback`

```cpp
void set_connect_reply_callback(ProxyConnectReplyCallback callback)
```

Set callback for connect replies.

Called when a peer responds to our connect request. A successful reply means the connection is established.

**Parameters**

- `callback` — Function to call for connect replies @gdb{tag="LDN:PROXY_HANDLER", msg="Connect reply callback registered"}
- `callback` — Function pointer or nullptr to disable

### `set_data_callback`

```cpp
void set_data_callback(ProxyDataCallback callback)
```

Set callback for proxy data.

Called when game data arrives through the proxy tunnel. This is the main data path for P2P communication.

**Parameters**

- `callback` — Function to call when data arrives @gdb{tag="LDN:PROXY_HANDLER", msg="Data callback registered"}
- `callback` — Function pointer or nullptr to disable

### `set_disconnect_callback`

```cpp
void set_disconnect_callback(ProxyDisconnectCallback callback)
```

Set callback for disconnect events.

Called when a proxied connection is closed by peer or server. The application should clean up resources for this connection.

**Parameters**

- `callback` — Function to call on disconnect @gdb{tag="LDN:PROXY_HANDLER", msg="Disconnect callback registered"}
- `callback` — Function pointer or nullptr to disable

### `handle_proxy_config`

```cpp
void handle_proxy_config(const protocol::LdnHeader &header, const protocol::ProxyConfig &config)
```

Handle ProxyConfig packet.

Configures the proxy with virtual network settings. Marks the handler as configured.

Server sends ProxyConfig when we join a session to tell us the virtual network settings: - proxy_ip: Our assigned IP on the virtual network - proxy_subnet_mask: Subnet mask for the virtual network

This information is used to configure the virtual network interface that the game communicates through.

**Parameters**

- `header` — Packet header
- `config` — Proxy configuration @gdb{tag="LDN:PROXY_HANDLER", msg="Handling proxy config"}
- `header` — Packet header (unused but kept for consistency)
- `config` — Proxy configuration with network settings

### `handle_proxy_connect`

```cpp
void handle_proxy_connect(const protocol::LdnHeader &header, const protocol::ProxyConnectRequest &req)
```

Handle ProxyConnect packet.

Handles incoming P2P connection request from peer. Adds entry to connection table.

Server sends ProxyConnect when a peer wants to establish a P2P connection to us. The info contains: - source_ipv4/port: Peer's address on virtual network - dest_ipv4/port: Our address (where peer is connecting) - protocol: TCP or UDP

We add this to our connection table to track the active connection.

**Parameters**

- `header` — Packet header
- `req` — Connect request @gdb{tag="LDN:PROXY_HANDLER", msg="Handling proxy connect"}
- `header` — Packet header (unused)
- `req` — Connect request with connection info

### `handle_proxy_connect_reply`

```cpp
void handle_proxy_connect_reply(const protocol::LdnHeader &header, const protocol::ProxyConnectResponse &resp)
```

Handle ProxyConnectReply packet.

Handles response to our connect request.

Server sends ProxyConnectReply in response to our connect request. The info echoes back the connection details, confirming establishment.

Note: We don't add to connection table here because we already added it when we sent the connect request.

**Parameters**

- `header` — Packet header
- `resp` — Connect response @gdb{tag="LDN:PROXY_HANDLER", msg="Handling proxy connect reply"}
- `header` — Packet header (unused)
- `resp` — Connect response with connection info

### `handle_proxy_data`

```cpp
void handle_proxy_data(const protocol::LdnHeader &header, const protocol::ProxyDataHeader &data_header, const uint8_t *payload, size_t payload_length)
```

Handle ProxyData packet.

Handles game data received through proxy tunnel.

Server relays game data from peers through ProxyData packets. Each packet contains: - data_header.info: Connection info (identifies sender) - data_header.data_length: Length of payload - payload: Actual game data

The application callback receives the raw payload to forward to the game's virtual network interface.

**Parameters**

- `header` — Packet header
- `data_header` — Proxy data header
- `payload` — Pointer to payload data
- `payload_length` — Length of payload in bytes @gdb{tag="LDN:PROXY_HANDLER", msg="Handling proxy data"}
- `header` — Packet header (unused)
- `data_header` — Proxy data header with connection info and length
- `payload` — Pointer to game data (may be nullptr if length is 0)
- `payload_length` — Length of payload in bytes

### `handle_proxy_disconnect`

```cpp
void handle_proxy_disconnect(const protocol::LdnHeader &header, const protocol::ProxyDisconnectMessage &msg)
```

Handle ProxyDisconnect packet.

Handles notification that a proxied connection was closed. Removes entry from connection table.

Server sends ProxyDisconnect when a P2P connection is closed: - Peer closed the connection - Network error - Session ended

We remove the connection from our table and notify the application.

**Parameters**

- `header` — Packet header
- `msg` — Disconnect message @gdb{tag="LDN:PROXY_HANDLER", msg="Handling proxy disconnect"}
- `header` — Packet header (unused)
- `msg` — Disconnect message with connection info and reason

### `is_configured`

```cpp
bool is_configured() const
```

Check if proxy is configured.

**Returns:** true if ProxyConfig has been received

### `get_proxy_ip`

```cpp
uint32_t get_proxy_ip() const
```

Get configured proxy IP.

**Returns:** Proxy server IP address (0 if not configured)

### `get_proxy_subnet_mask`

```cpp
uint32_t get_proxy_subnet_mask() const
```

Get configured subnet mask.

**Returns:** Proxy subnet mask (0 if not configured)

### `get_connection_count`

```cpp
size_t get_connection_count() const
```

Get number of active connections.

**Returns:** Count of entries in connection table

### `has_connection`

```cpp
bool has_connection(uint32_t src_ip, uint16_t src_port, uint32_t dest_ip, uint16_t dest_port, protocol::ProtocolType proto=protocol::ProtocolType::Udp) const
```

Check if a connection exists.

Check if a connection exists in the table.

Searches the connection table for an entry matching all parameters. Note that protocol type matters - TCP and UDP connections are distinct.

**Parameters**

- `src_ip` — Source IPv4 address
- `src_port` — Source port
- `dest_ip` — Destination IPv4 address
- `dest_port` — Destination port
- `proto` — Protocol type (default UDP)
- `src_ip` — Source IPv4 address
- `src_port` — Source port
- `dest_ip` — Destination IPv4 address
- `dest_port` — Destination port
- `proto` — Protocol type (default UDP)

**Returns:** true if connection exists in table

### `reset`

```cpp
void reset()
```

Reset handler to initial state.

Clears configuration and all connections. Does not clear callbacks. @gdb{tag="LDN:PROXY_HANDLER", msg="Reset handler"}

Clears: - Configuration (proxy_ip, subnet_mask) - All connections in the table

Does NOT clear callbacks - they persist across resets.

## struct `ryu_ldn::ldn::ProxyConnection`

Entry in the proxy connection table.

Represents a single virtual P2P connection being tunneled.

### `source_ipv4`

```cpp
uint32_t source_ipv4
```

Source IPv4 address.

### `source_port`

```cpp
uint16_t source_port
```

Source port.

### `dest_ipv4`

```cpp
uint32_t dest_ipv4
```

Destination IPv4 address.

### `dest_port`

```cpp
uint16_t dest_port
```

Destination port.

### `protocol`

```cpp
protocol::ProtocolType protocol
```

TCP or UDP.

### `matches`

```cpp
bool matches(uint32_t src_ip, uint16_t src_port, uint32_t dst_ip, uint16_t dst_port, protocol::ProtocolType proto=protocol::ProtocolType::Udp) const
```

Check if this connection matches the given parameters.

### `matches`

```cpp
bool matches(const protocol::ProxyInfo &info) const
```

Check if this connection matches a ProxyInfo.
