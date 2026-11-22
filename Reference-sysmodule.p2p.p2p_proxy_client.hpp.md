# `sysmodule/source/p2p/p2p_proxy_client.hpp`

P2P Proxy Client - Direct TCP client for joining P2P sessions.

This file defines the P2pProxyClient class which allows a Nintendo Switch to connect directly to another player hosting a P2P session, bypassing the relay server for reduced latency.

Architecture┌─────────────────────┐ │ RyuLDN Server │ │ (Master Server) │ └──────────┬──────────┘ │ ExternalProxyConfig ▼ ┌─────────────────────┐ │ P2pProxyClient │───────► P2pProxyServer (Host) │ (Switch Joiner) │ TCP:39990-39999 └─────────────────────┘

Flow1. Master server sends ExternalProxyConfig to joiner 2. Joiner creates P2pProxyClient and calls Connect() 3. Client sends ExternalProxyConfig for authentication 4. Host validates token and sends ProxyConfig 5. Client is now ready for direct P2P communication

Ryujinx CompatibilityThis implementation mirrors Ryujinx's P2pProxyClient: - Auth timeout: 4 seconds (FAILURE_TIMEOUT) - Same packet format for ExternalProxyConfig - Same ProxyConfig response handling

**Copyright:** Copyright (c) 2026 ryu_ldn_nx contributors @license GPL-2.0-or-later

## class `ams::mitm::p2p::P2pProxyClient`

P2P Proxy Client.

TCP client that connects to a P2P host for direct LDN multiplayer. When a Switch joins a network with P2P enabled, this client establishes a direct connection to the host instead of going through the relay server.

Security / EncryptionP2P traffic is carried **in cleartext** over the direct TCP connection. There is no TLS, no DTLS, and no application-layer encryption of proxy packets. This is a deliberate architectural choice:

- It is consistent with the rest of the sysmodule: the relay-server path (RyuLdnClient → Ryujinx LDN server) is plain raw TCP (the LDN protocol carries no confidentiality guarantees — it transports PIA mesh frames that the game layer is responsible for protecting if needed). - Adding TLS to the P2P leg would require a shared trust anchor between peers that the current server-mediated auth (ExternalProxyConfig token) does not provide; it would also push the sysmodule past its memory budget (mbedTLS context + buffers). - The threat model is "LDN multiplayer traffic between consenting peers on a trusted network", not "confidential payload over an untrusted link". Peers who need confidentiality should use a VPN at the OS level.

Anyone reusing this code in a context where the P2P link crosses an untrusted network MUST add transport encryption — do not assume the cleartext default is safe for arbitrary deployments.

Thread SafetyAll public methods are thread-safe. Internal state is protected by mutex.

Lifecycle1. Create client with packet callback 2. Connect(address, port) - establish TCP connection 3. PerformAuth(config) - send authentication 4. EnsureProxyReady() - wait for ProxyConfig 5. Send/receive proxy messages 6. Disconnect() - cleanup

### `FAILURE_TIMEOUT_MS`

```cpp
int FAILURE_TIMEOUT_MS
```

Timeout for authentication and ready wait (milliseconds).

### `CONNECT_TIMEOUT_MS`

```cpp
int CONNECT_TIMEOUT_MS
```

Connection timeout (milliseconds).

### `P2pProxyClient`

```cpp
P2pProxyClient(ProxyPacketCallback packet_callback=nullptr)
```

Constructor.

Initializes client state but does not establish a connection. Call Connect() to connect to a host. The callback parameter is documented with the declaration.

**Parameters**

- `packet_callback` — Callback for forwarding received packets

### `~P2pProxyClient`

```cpp
~P2pProxyClient()
```

Destructor - disconnects and cleans up.

Destructor.

Ensures clean shutdown of socket and receive thread.

### `P2pProxyClient`

```cpp
P2pProxyClient(const P2pProxyClient &)=delete
```

### `operator=`

```cpp
P2pProxyClient & operator=(const P2pProxyClient &)=delete
```

### `Connect`

```cpp
bool Connect(const char *address, uint16_t port)
```

Connect to a P2P host.

Connect to a P2P host using string address.

Establishes a TCP connection to the P2P host server. Does not perform authentication - call PerformAuth() after connecting. @gdb{tag="P2P:CLIENT", msg="Client connecting"}

The address is a dotted decimal string (e.g. "192.168.1.100"). Parameters and return value are documented with the declaration.

Implementation Notes1. Parse IP address using inet_pton() 2. Create TCP socket 3. Set socket options (TCP_NODELAY for low latency) 4. Connect with timeout 5. Start receive thread

**Parameters**

- `address` — Host IP address (dotted decimal string)
- `port` — Host port number

**Returns:** true if connection established

### `Connect`

```cpp
bool Connect(const uint8_t *ip_bytes, size_t ip_len, uint16_t port)
```

Connect to a P2P host using IP bytes.

This overload is used when we have the IP address from ExternalProxyConfig.

**Parameters**

- `ip_bytes` — IP address as byte array (network order)
- `ip_len` — Length of IP address (4 for IPv4)
- `port` — Host port number

**Returns:** true if connection established @gdb{tag="P2P:CLIENT", msg="Client connecting (IP bytes)"}

### `Disconnect`

```cpp
void Disconnect()
```

Disconnect from the host.

@gdb{tag="P2P:CLIENT", msg="Client disconnecting"}

Stops the receive thread and closes the socket. Safe to call multiple times.

### `IsConnected`

```cpp
bool IsConnected() const
```

Check if connected to host.

**Returns:** true while the TCP connection to the host is established (read under the client mutex). @gdb{tag="P2P:CLIENT", msg="Connection state queried"}

### `PerformAuth`

```cpp
bool PerformAuth(const ryu_ldn::protocol::ExternalProxyConfig &config)
```

Perform P2P authentication.

Sends the ExternalProxyConfig to the host for token validation. The host will respond with ProxyConfig if authentication succeeds.

**Note:** Call EnsureProxyReady() after this to wait for the response. @gdb{tag="P2P:CLIENT", msg="Performing authentication"} Sends the ExternalProxyConfig packet to the host. The host validates the authentication token and responds with ProxyConfig on success.

The config comes from the master server (see the declaration for the parameter and return value).

Ryujinx Referencepublic bool PerformAuth(ExternalProxyConfig config) { _connected.WaitOne(FailureTimeout); SendAsync(_protocol.Encode(PacketId.ExternalProxy, config)); return true; }

**Parameters**

- `config` — ExternalProxyConfig from master server

**Returns:** true if auth packet sent successfully

### `EnsureProxyReady`

```cpp
bool EnsureProxyReady(int timeout_ms=FAILURE_TIMEOUT_MS)
```

Wait for proxy to be ready.

Blocks until the host sends ProxyConfig (authentication success) or timeout expires. @gdb{tag="P2P:CLIENT", msg="Ensuring proxy ready"}

Blocks until the host sends ProxyConfig (indicating successful authentication) or timeout expires.

See the declaration for the timeout and return value.

Ryujinx Referencepublic bool EnsureProxyReady() { return _ready.WaitOne(FailureTimeout); }

**Parameters**

- `timeout_ms` — Timeout in milliseconds (default: FAILURE_TIMEOUT_MS)

**Returns:** true if ProxyConfig received within timeout

### `IsReady`

```cpp
bool IsReady() const
```

Check if proxy is ready (authenticated).

Check if proxy is ready.

@gdb{tag="P2P:CLIENT", msg="Ready state queried"}

**Returns:** true once ProxyConfig was received from the host (cleared when the receive thread exits with an error).

### `GetProxyConfig`

```cpp
const ryu_ldn::protocol::ProxyConfig & GetProxyConfig() const
```

Get the received ProxyConfig.

**Returns:** ProxyConfig from host (valid after EnsureProxyReady returns true)

### `GetVirtualIp`

```cpp
uint32_t GetVirtualIp() const
```

Get our virtual IP address.

**Returns:** Virtual IP assigned by host (valid after ready)

### `SendProxyData`

```cpp
bool SendProxyData(const ryu_ldn::protocol::ProxyDataHeader &header, const uint8_t *data, size_t data_len)
```

Send ProxyData to the host.

Send ProxyData to host.

**Parameters**

- `header` — ProxyData header with routing info
- `data` — Payload data
- `data_len` — Payload length

**Returns:** true if sent successfully @gdb{tag="P2P:MSG", msg="Client sending proxy data"}

### `SendProxyConnect`

```cpp
bool SendProxyConnect(const ryu_ldn::protocol::ProxyConnectRequest &request)
```

Send ProxyConnect request to the host.

Send ProxyConnect request to host.

**Parameters**

- `request` — Connect request with destination info

**Returns:** true if sent successfully @gdb{tag="P2P:MSG", msg="Client sending proxy connect"}

### `SendProxyConnectReply`

```cpp
bool SendProxyConnectReply(const ryu_ldn::protocol::ProxyConnectResponse &response)
```

Send ProxyConnectReply to the host.

Send ProxyConnectReply to host.

**Parameters**

- `response` — Connect response

**Returns:** true if sent successfully @gdb{tag="P2P:MSG", msg="Client sending connect reply"}

### `SendProxyDisconnect`

```cpp
bool SendProxyDisconnect(const ryu_ldn::protocol::ProxyDisconnectMessage &message)
```

Send ProxyDisconnect to the host.

Send ProxyDisconnect to host.

**Parameters**

- `message` — Disconnect message

**Returns:** true if sent successfully @gdb{tag="P2P:MSG", msg="Client sending disconnect"}

### `Send`

```cpp
bool Send(const void *data, size_t size)
```

Send raw packet data.

Send raw packet data to host.

**Parameters**

- `data` — Encoded packet
- `size` — Packet size

**Returns:** true if sent successfully @gdb{tag="P2P:CLIENT", msg="Sending data"}

### `ClientRecvThreadEntry`

```cpp
void ClientRecvThreadEntry(void *arg)
```

@gdb{tag="P2P:CLIENT", msg="Receive thread started"}

This thread continuously receives data from the P2P host and processes incoming packets.

**Parameters**

- `arg` — Pointer to P2pProxyClient instance
