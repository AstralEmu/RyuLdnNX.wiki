# `sysmodule/source/p2p/p2p_proxy_server.hpp`

P2P Proxy Server - Direct TCP server for hosting P2P sessions.

This file defines the P2pProxyServer class which allows a Nintendo Switch to host direct P2P connections from other players, bypassing the relay server for reduced latency.

Architecture┌─────────────────────┐ │ RyuLDN Server │ │ (Master Server) │ └──────────┬──────────┘ │ ExternalProxyToken ┌──────────▼──────────┐ │ P2pProxyServer │◄────── Joiner P2pProxyClient │ (Switch Host) │ │ TCP:39990-39999 │◄────── Joiner P2pProxyClient └─────────────────────┘

Flow1. Host calls Start() - begins listening on TCP port 2. Host calls NatPunch() - UPnP opens public port 3. Master server sends ExternalProxyToken for each joiner 4. Joiner connects via TCP, sends ExternalProxyConfig 5. TryRegisterUser() validates token, assigns virtual IP 6. ProxyData/ProxyConnect/etc routed between sessions

Ryujinx CompatibilityThis implementation mirrors Ryujinx's P2pProxyServer: - Port range: 39990-39999 - Lease duration: 60 seconds - Lease renewal: 50 seconds - Auth timeout: 1 second

**Copyright:** Copyright (c) 2026 ryu_ldn_nx contributors @license GPL-2.0-or-later

## class `ams::mitm::p2p::P2pProxyServer`

P2P Proxy Server.

TCP server that hosts direct P2P connections for LDN multiplayer. When a Switch creates a network (hosts), this server accepts connections from other players who join via P2P instead of through the relay server.

Thread SafetyAll public methods are thread-safe. Internal state is protected by mutex.

Lifecycle1. Create server 2. Start(port) - begin listening 3. NatPunch() - open UPnP port (optional but recommended) 4. Accept connections, validate tokens 5. Route proxy messages between sessions 6. Stop() - cleanup and close

### `HostProxyDataCallback`

```cpp
using ams::mitm::p2p::P2pProxyServer::HostProxyDataCallback = void (*)(
       uint32_t source_ip,
       uint16_t source_port,
       uint32_t dest_ip,
       uint16_t dest_port,
       ryu_ldn::protocol::ProtocolType protocol,
       const uint8_t* data,
       size_t data_len,
       void* user_data)
```

Callback invoked when an inbound proxy packet is destined to the host (its virtual IP or broadcast). Same shape as the relay-mode ProxyData handler in ldn_icommunication.cpp.

### `PRIVATE_PORT_BASE`

```cpp
uint16_t PRIVATE_PORT_BASE
```

First local port tried when listening.

### `PRIVATE_PORT_RANGE`

```cpp
int PRIVATE_PORT_RANGE
```

Number of consecutive local ports tried from PRIVATE_PORT_BASE.

### `PUBLIC_PORT_BASE`

```cpp
uint16_t PUBLIC_PORT_BASE
```

First external port tried for the UPnP mapping.

### `PUBLIC_PORT_RANGE`

```cpp
int PUBLIC_PORT_RANGE
```

Number of consecutive external ports tried from PUBLIC_PORT_BASE.

### `PORT_LEASE_LENGTH`

```cpp
int PORT_LEASE_LENGTH
```

UPnP port mapping lease duration in seconds.

### `PORT_LEASE_RENEW`

```cpp
int PORT_LEASE_RENEW
```

Interval in seconds between lease renewals (before it expires).

### `AUTH_WAIT_SECONDS`

```cpp
int AUTH_WAIT_SECONDS
```

Seconds a new connection may wait for its token to be registered.

### `MAX_PLAYERS`

```cpp
int MAX_PLAYERS
```

Maximum number of authenticated sessions (players).

### `P2pProxyServer`

```cpp
P2pProxyServer(MasterSendCallback master_callback=nullptr, void *user_data=nullptr)
```

Constructor.

Constructor - initializes server state.

server. Used to notify about client disconnections. Can be nullptr if notifications aren't needed.

The constructor initializes all member variables to safe defaults: - Socket file descriptor to -1 (invalid) - Ports to 0 (not yet bound) - Session array to all nullptr - Token queue to empty

**Parameters**

- `master_callback` — Callback to send data to master server
- `user_data` — User data passed to callback

### `~P2pProxyServer`

```cpp
~P2pProxyServer()
```

Destructor - stops server and cleans up.

Destructor - cleanup all resources.

Ensures clean shutdown: 1. Stop() - Closes listen socket, disconnects sessions, stops accept thread 2. ReleaseNatPunch() - Stops lease thread, deletes UPnP port mapping 3. Sets m_disposed flag to prevent further operations

### `P2pProxyServer`

```cpp
P2pProxyServer(const P2pProxyServer &)=delete
```

### `operator=`

```cpp
P2pProxyServer & operator=(const P2pProxyServer &)=delete
```

### `Start`

```cpp
bool Start(uint16_t port=0)
```

Start the TCP server.

Start the TCP server and begin accepting connections.

**Note:** Tries ports 39990-39999 if port is 0 @gdb{tag="P2P:SERVER", msg="Server starting"}

Socket Creation Flow1. ::socket(AF_INET, SOCK_STREAM, 0) │ ├─ AF_INET = IPv4 ├─ SOCK_STREAM = TCP (reliable, ordered) └─ Protocol 0 = default for stream (TCP) 2. setsockopt(SO_REUSEADDR) │ └─ Allow bind to recently-closed port (Important for quick restart after crash) 3. setsockopt(TCP_NODELAY) │ └─ Disable Nagle's algorithm (Critical for low-latency game traffic) 4. bind(port) │ └─ Try ports 39990-39999 until one succeeds 5. listen(backlog=8) │ └─ Allow up to 8 pending connections 6. Create accept thread │ └─ Thread loops calling accept()

**Parameters**

- `port` — Port to listen on (default: auto-select from range)

**Returns:** true if server started successfully

### `Stop`

```cpp
void Stop()
```

Stop the server and disconnect all sessions.

Stop the server and disconnect all clients.

@gdb{tag="P2P:SERVER", msg="Server stopping"}

Performs clean shutdown: 1. Sets m_running = false to signal threads to exit 2. Closes listen socket (wakes accept thread from blocking accept()) 3. Disconnects all sessions 4. Clears waiting tokens 5. Waits for accept thread to finish

Thread-safe: Can be called from any thread.

### `IsRunning`

```cpp
bool IsRunning() const
```

Check if server is running.

Check if the server is currently running.

@gdb{tag="P2P:SERVER", msg="Server state queried"}

**Returns:** true if running, false if stopped

### `GetPrivatePort`

```cpp
uint16_t GetPrivatePort() const
```

Get the private (local) port.

**Returns:** Local TCP port the server listens on

### `GetPublicPort`

```cpp
uint16_t GetPublicPort() const
```

Get the public (UPnP) port.

**Returns:** Externally mapped port advertised to peers

### `NatPunch`

```cpp
uint16_t NatPunch()
```

Open a public port via UPnP.

Open a public port via UPnP for NAT traversal.

Attempts to open a port mapping on the router using UPnP. Tries ports 39990-39999 until one succeeds.

If successful, starts a lease renewal thread.

UPnP Port Mapping FlowSwitch Router (IGD) Internet │ │ │ │ SSDP Discovery ──────────►│ │ │◄──────── IGD Response ────│ │ │ │ │ │ AddPortMapping ──────────►│ │ │ (39990, TCP, 60s) │ │ │◄──────── Success ─────────│ │ │ │ │ │ [Now port 39990 on router forwards to us] │ │ │ │ │ │◄──── TCP Connect ───────│ │◄──────────────────────────│ (to router:39990) │ │ │ │

Why Try Multiple Ports?A port might be: 1. Already mapped by another device on the network 2. Blocked by router firewall rules 3. Reserved by the router itself

By trying 39990-39999, we increase the chance of finding an available port.

**Returns:** Public port number, or 0 if UPnP failed

### `ReleaseNatPunch`

```cpp
void ReleaseNatPunch()
```

Release UPnP port mapping.

Release the UPnP port mapping and stop lease renewal.

@gdb{tag="P2P:NAT", msg="Releasing NAT punch"}

Called during server shutdown to: 1. Stop the lease renewal thread 2. Delete the port mapping from the router

Important: We clean up our mappings to be a good network citizen. Abandoned mappings waste router resources and can cause issues for other applications.

### `AddWaitingToken`

```cpp
void AddWaitingToken(const ryu_ldn::protocol::ExternalProxyToken &token)
```

Add a waiting token for an expected joiner.

Called when master server notifies us someone is about to connect. @gdb{tag="P2P:SESSION", msg="Token added to waiting list"}

Token FlowWhen a player wants to join via P2P, the master server: 1. Assigns them a virtual IP (e.g., 10.114.0.2) 2. Generates an auth token (16 bytes of random data) 3. Sends ExternalProxyToken to the host with: - VirtualIP: The IP to assign to the joiner - Token: The auth token - PhysicalIP: The joiner's real IP (for validation) 4. Sends ExternalProxyConfig to the joiner with connection info

When the joiner connects, they send the same token in ExternalProxyConfig. We match tokens to validate the connection and assign the virtual IP.

Queue Full HandlingIf the token queue is full (MAX_WAITING_TOKENS = 16), we drop the oldest token. This handles edge cases like: - Master server sends tokens for disconnected clients - Network issues cause token accumulation

**Parameters**

- `token` — Token from master server

### `TryRegisterUser`

```cpp
bool TryRegisterUser(P2pProxySession *session, const ryu_ldn::protocol::ExternalProxyConfig &config, uint32_t remote_ip)
```

Try to register a connecting user.

Try to authenticate a connecting client.

Called by P2pProxySession when a client sends ExternalProxyConfig. Validates the token, assigns virtual IP, and adds to player list. @gdb{tag="P2P:SESSION", msg="User registration attempt"}

Authentication Process1. Wait up to AUTH_WAIT_SECONDS (1 second) for a matching token 2. For each waiting token, check: - Physical IP match (or all-zeros for private IPs) - Auth token match (16 bytes) 3. If match found: - Remove token from queue - Assign virtual IP to session - Send ProxyConfig response - Add session to player list

Private IP HandlingThe master server sends all-zeros for PhysicalIP if the client has a private IP address (192.168.x.x, 10.x.x.x, etc.). This allows clients behind NAT to connect without IP validation.

Thread SafetyUses condition variable (m_token_cv) to efficiently wait for new tokens. The thread sleeps until either: - A new token arrives (signaled by AddWaitingToken) - Timeout expires (AUTH_WAIT_SECONDS)

**Parameters**

- `session` — The session attempting to register
- `config` — The auth config sent by the client
- `remote_ip` — Remote IP address (for validation)

**Returns:** true if registration succeeded

### `HandleExternalProxyStateChange`

```cpp
void HandleExternalProxyStateChange(uint32_t virtual_ip, bool connected)
```

Apply a master-originated ExternalProxyState change.

Mirrors Ryujinx P2pProxyServer.HandleStateChange. When the master tells us a player is no longer connected (because their join didn't complete or they dropped out without notifying us), we have to remove the matching waiting token AND disconnect the matching session — otherwise the zombie session keeps the recv thread alive and the token sits forever blocking the slot for retries.

**Parameters**

- `virtual_ip` — ExternalProxyConnectionState.IpAddress
- `connected` — ExternalProxyConnectionState.Connected

### `ReapZombieSessions`

```cpp
void ReapZombieSessions()
```

Free disconnected sessions queued by OnSessionDisconnected.

Called when a session disconnects.

Walks m_zombie_sessions, joins+destroys the recv thread of any session whose m_thread_done atomic has flipped to true, then `delete`s the session and shrinks the array. Called from AcceptLoop on every iteration and from Stop() so disconnected peers don't leak their 64 KB recv buffer (RECV_BUFFER_SIZE in the header).

Handles cleanup when a client disconnects: 1. Remove from session array 2. Notify master server (if was authenticated)

The master server notification allows it to: - Clean up its player list - Notify other players of the disconnection

**Parameters**

- `session` — The disconnected session

### `Configure`

```cpp
void Configure(const ryu_ldn::protocol::ProxyConfig &config)
```

Configure broadcast address from ProxyConfig.

Calculates the broadcast address for the virtual network. Formula: broadcast = IP | ~mask

Example for 10.114.0.1 with /16 mask: - proxy_ip = 0x0A720001 - proxy_subnet_mask = 0xFFFF0000 - ~mask = 0x0000FFFF - broadcast = 0x0A720001 | 0x0000FFFF = 0x0A72FFFF (10.114.255.255)

**Parameters**

- `config` — Configuration with subnet info @gdb{tag="P2P:SERVER", msg="Server configuration updated"}

### `SetHostVirtualIp`

```cpp
void SetHostVirtualIp(uint32_t virtual_ip)
```

Set the host's own virtual IP.

Packets whose dest matches this value or the configured broadcast address are dispatched to m_host_data_callback.

**Parameters**

- `virtual_ip` — Host virtual IP (same format as the session IPs)

### `SetHostDataCallback`

```cpp
void SetHostDataCallback(HostProxyDataCallback callback, void *user_data)
```

Register the in-process inbound sink.

Pass nullptr as callback to detach.

**Parameters**

- `callback` — Function invoked for host-bound proxy packets
- `user_data` — Opaque pointer handed back to the callback

### `BroadcastFromHost`

```cpp
bool BroadcastFromHost(ryu_ldn::protocol::ProxyDataHeader &header, const uint8_t *data, size_t data_len)
```

Broadcast a ProxyData packet from the host's local game.

Sent to every authenticated P2P session (or only the one whose virtual IP matches a unicast destination). The header's source_ipv4 is filled in with the host's virtual IP if the caller left it at 0 (mirrors the "bound on 0.0.0.0" handling in RouteMessage); a source that differs from the host's virtual IP is refused.

**Parameters**

- `header` — Proxy header; source and destination may be rewritten
- `data` — Payload bytes
- `data_len` — Payload size in bytes

**Returns:** true if at least one session was sent the packet; false if the host IP is unset, the source is spoofed, the encoding failed or no session matched

### `HandleProxyData`

```cpp
void HandleProxyData(P2pProxySession *sender, ryu_ldn::protocol::ProxyDataHeader &header, const uint8_t *data, size_t data_len)
```

Handle ProxyData message from a session.

Routes it to the matching joiner sessions and, when the packet is also addressed to the host, to the host data callback. A packet with a spoofed source is dropped entirely.

ProxyData is the main data transfer message used for UDP game traffic. Routes the data to the destination session(s) based on ProxyInfo and, when the destination also covers the host (see HostShouldReceive), hands it to the host callback. A spoofed source is dropped for everyone.

**Parameters**

- `sender` — Session that sent the packet
- `header` — Proxy header; source and destination may be rewritten
- `data` — Payload bytes
- `data_len` — Payload size in bytes @gdb{tag="P2P:ROUTE", msg="Proxy data handled (server)"}

### `HandleProxyConnect`

```cpp
void HandleProxyConnect(P2pProxySession *sender, ryu_ldn::protocol::ProxyConnectRequest &request)
```

Handle ProxyConnect message from a session.

@gdb{tag="P2P:ROUTE", msg="Proxy connect handled (server)"}

ProxyConnect initiates a virtual TCP connection between two players. The target responds with ProxyConnectReply (accept/reject).

**Parameters**

- `sender` — Session the request came from (spoof check in RouteMessage)
- `request` — Connect request; its ProxyInfo selects the target(s)

### `HandleProxyConnectReply`

```cpp
void HandleProxyConnectReply(P2pProxySession *sender, ryu_ldn::protocol::ProxyConnectResponse &response)
```

Handle ProxyConnectReply message from a session.

@gdb{tag="P2P:ROUTE", msg="Proxy connect reply handled (server)"}

Response to ProxyConnect - indicates whether the connection was accepted.

**Parameters**

- `sender` — Session the reply came from (spoof check in RouteMessage)
- `response` — Reply; its ProxyInfo selects the target(s)

### `HandleProxyDisconnect`

```cpp
void HandleProxyDisconnect(P2pProxySession *sender, ryu_ldn::protocol::ProxyDisconnectMessage &message)
```

Handle ProxyDisconnect message from a session.

@gdb{tag="P2P:ROUTE", msg="Proxy disconnect handled (server)"}

Notifies the target that a virtual connection has been closed.

**Parameters**

- `sender` — Session the message came from (spoof check in RouteMessage)
- `message` — Disconnect message; its ProxyInfo selects the target(s)

### `OnSessionDisconnected`

```cpp
void OnSessionDisconnected(P2pProxySession *session)
```

Called when a session disconnects.

Removes the session from the live and player tables and queues it for deletion by ReapZombieSessions().

**Parameters**

- `session` — Session that disconnected @gdb{tag="P2P:SESSION", msg="Session disconnected event"}

### `AcceptThreadEntry`

```cpp
void AcceptThreadEntry(void *arg)
```

@gdb{tag="P2P:SERVER", msg="Accept thread started"}

This thread continuously calls accept() on the listen socket, creating a new P2pProxySession for each incoming connection.

**Parameters**

- `arg` — Pointer to P2pProxyServer instance

### `LeaseThreadEntry`

```cpp
void LeaseThreadEntry(void *arg)
```

@gdb{tag="P2P:NAT", msg="Lease thread started"}

This thread wakes up every PORT_LEASE_RENEW seconds (50s) to refresh the UPnP port mapping, preventing it from expiring (which happens after PORT_LEASE_LENGTH seconds = 60s).

**Parameters**

- `arg` — Pointer to P2pProxyServer instance

## class `ams::mitm::p2p::P2pProxySession`

P2P Proxy Session.

Represents a single TCP connection from a P2P client. Handles protocol parsing and delegates to parent server.

### `P2pProxyServer`

```cpp
class P2pProxyServer
```

### `SessionRecvThreadEntry`

```cpp
void SessionRecvThreadEntry(void *arg)
```

@gdb{tag="P2P:SESSION", msg="Session thread started"}

Each P2pProxySession has its own receive thread that blocks on recv() and processes incoming packets.

**Parameters**

- `arg` — Pointer to P2pProxySession instance

### `P2pProxySession`

```cpp
P2pProxySession(P2pProxyServer *server, int socket_fd, uint32_t remote_ip)
```

Constructor.

Constructor - initialize session state.

**Parameters**

- `server` — Parent server
- `socket_fd` — Connected socket file descriptor
- `remote_ip` — Remote IP address

### `~P2pProxySession`

```cpp
~P2pProxySession()
```

Destructor.

Destructor - ensure disconnection.

### `P2pProxySession`

```cpp
P2pProxySession(const P2pProxySession &)=delete
```

### `operator=`

```cpp
P2pProxySession & operator=(const P2pProxySession &)=delete
```

### `GetVirtualIpAddress`

```cpp
uint32_t GetVirtualIpAddress() const
```

Get assigned virtual IP.

**Returns:** Virtual IP assigned to this session (0 before auth)

### `SetVirtualIp`

```cpp
void SetVirtualIp(uint32_t ip)
```

Set virtual IP (called after auth).

**Parameters**

- `ip` — Virtual IP to assign to this session

### `GetRemoteIp`

```cpp
uint32_t GetRemoteIp() const
```

Get remote (physical) IP.

**Returns:** Physical IP of the connected peer

### `IsAuthenticated`

```cpp
bool IsAuthenticated() const
```

Check if session is authenticated.

**Returns:** true once the peer has been authenticated

### `SetAuthenticated`

```cpp
void SetAuthenticated(bool auth)
```

Mark as authenticated.

**Parameters**

- `auth` — New authentication state

### `Start`

```cpp
void Start()
```

Start receive loop thread.

Start the receive thread.

@gdb{tag="P2P:SESSION", msg="Session started"}

Creates and starts a thread that loops calling recv() on the socket. The thread processes received data and dispatches to appropriate handlers.

### `Send`

```cpp
bool Send(const void *data, size_t size) const
```

Send data to the client.

Uses blocking send(). TCP guarantees delivery order and reliability.

**Parameters**

- `data` — Pointer to data buffer
- `size` — Size of data in bytes

**Returns:** true if send succeeded @gdb{tag="P2P:ROUTE", msg="Session send"}

### `Disconnect`

```cpp
void Disconnect(bool from_master=false)
```

Disconnect and stop.

Disconnect the session.

Closes the socket and optionally notifies the parent server. If from_master is true, we skip the notification (already handled).

**Parameters**

- `from_master` — true if disconnect was initiated by master server @gdb{tag="P2P:SESSION", msg="Session disconnecting"}

### `CloseSocket`

```cpp
void CloseSocket()
```

Release the socket descriptor (idempotent).

Disconnect() only shuts the socket down, which wakes the receive thread; closing it there would race with the thread's recv() and could hand the descriptor number to another socket. Only the receive thread (on exit) and the destructor (after the thread is done) call this.

### `IsConnected`

```cpp
bool IsConnected() const
```

Check if session is connected.

**Returns:** true while the peer connection is alive
