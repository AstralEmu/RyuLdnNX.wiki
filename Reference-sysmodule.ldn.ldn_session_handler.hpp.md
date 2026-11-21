# `sysmodule/source/ldn/ldn_session_handler.hpp`

LDN Session Handler - Manages LDN session state and packet processing.

This module provides a high-level handler for LDN session management. It processes incoming packets and maintains session state (network info, node list, connection status, etc.).

ArchitectureThe session handler sits between the packet dispatcher and the application:

+------------------+ +---------------------+ +---------------+ | PacketDispatcher | --> | LdnSessionHandler | --> | Application | | (routing) | | (state management) | | (game logic) | +------------------+ +---------------------+ +---------------+

Session States (matching RyuLDN client)- **None**: Not initialized, no server connection - **Initialized**: Connected to server, handshake complete - **Station**: Joined a network as client - **StationConnected**: Fully connected as station (deprecated, use Station) - **AccessPoint**: Created a network as host - **AccessPointCreated**: Network created (deprecated, use AccessPoint) - **Error**: Error state, needs reset

Usage ExampleLdnSessionHandler session; session.set_state_callback([](LdnSessionState old, LdnSessionState new) { printf("State: %d -> %d\n", old, new); }); session.set_network_updated_callback([](const NetworkInfo& info) { printf("Network updated: %d players\n", info.ldn.node_count); }); // Packets are routed from dispatcher to handler methods: session.handle_initialize(header, msg); session.handle_connected(header, info); session.handle_sync_network(header, info);

**See:** ldn_packet_dispatcher.hpp for packet routing **See:** LdnSession.cs in RyuLDN server for reference

## class `ryu_ldn::ldn::LdnSessionHandler`

LDN Session Handler.

Manages LDN session state and processes incoming packets from the server. Maintains network info, node list, and provides callbacks for state changes.

Thread SafetyNOT thread-safe. All methods should be called from the same thread.

### `LdnSessionHandler`

```cpp
LdnSessionHandler()
```

Default constructor.

Construct a new LdnSessionHandler.

Creates handler in None state. @gdb{tag="LDN:SESSION_HANDLER", msg="Handler created"}

Initializes all state to defaults: - State: None - Not host - No node ID assigned - No callbacks registered

### `~LdnSessionHandler`

```cpp
~LdnSessionHandler()=default
```

Destructor.

### `LdnSessionHandler`

```cpp
LdnSessionHandler(const LdnSessionHandler &)=delete
```

### `operator=`

```cpp
LdnSessionHandler & operator=(const LdnSessionHandler &)=delete
```

### `set_state_callback`

```cpp
void set_state_callback(SessionStateCallback callback)
```

Set callback for state changes.

The callback is invoked whenever the session state changes. Useful for updating UI or triggering application logic.

**Parameters**

- `callback` — Function to call on state change (nullptr to disable) @gdb{tag="LDN:SESSION_HANDLER", msg="State callback registered"}
- `callback` — Function pointer or nullptr to disable

### `set_network_updated_callback`

```cpp
void set_network_updated_callback(NetworkUpdatedCallback callback)
```

Set callback for network info updates.

Called when: - Successfully joined a network (Connected) - Network state changes (SyncNetwork)

**Parameters**

- `callback` — Function to call when network info changes @gdb{tag="LDN:SESSION_HANDLER", msg="Network updated callback registered"}
- `callback` — Function pointer or nullptr to disable

### `set_scan_result_callback`

```cpp
void set_scan_result_callback(ScanResultCallback callback)
```

Set callback for scan results.

Called once for each network found during scan operation. Application should collect these until scan_completed is called.

**Parameters**

- `callback` — Function to call for each scan result @gdb{tag="LDN:SESSION_HANDLER", msg="Scan result callback registered"}
- `callback` — Function pointer or nullptr to disable

### `set_scan_completed_callback`

```cpp
void set_scan_completed_callback(ScanCompletedCallback callback)
```

Set callback for scan completion.

Called when ScanReplyEnd is received, indicating no more scan results will be sent for the current scan operation.

**Parameters**

- `callback` — Function to call when scan ends @gdb{tag="LDN:SESSION_HANDLER", msg="Scan completed callback registered"}
- `callback` — Function pointer or nullptr to disable

### `set_disconnected_callback`

```cpp
void set_disconnected_callback(DisconnectedCallback callback)
```

Set callback for disconnection events.

Called when: - Another player disconnects from the session - We are kicked from the session - Host closes the session

**Parameters**

- `callback` — Function to call on disconnect @gdb{tag="LDN:SESSION_HANDLER", msg="Disconnected callback registered"}
- `callback` — Function pointer or nullptr to disable

### `set_error_callback`

```cpp
void set_error_callback(ErrorCallback callback)
```

Set callback for errors.

Set callback for error events.

Called when NetworkError packet is received from server. Application should check the error code and handle appropriately.

**Parameters**

- `callback` — Function to call on error @gdb{tag="LDN:SESSION_HANDLER", msg="Error callback registered"}
- `callback` — Function pointer or nullptr to disable

### `set_rejected_callback`

```cpp
void set_rejected_callback(RejectedCallback callback)
```

Set callback for rejection events.

Called when a player is rejected/kicked from the session.

**Parameters**

- `callback` — Function to call when a player is rejected @gdb{tag="LDN:SESSION_HANDLER", msg="Rejected callback registered"}
- `callback` — Function pointer or nullptr to disable

### `set_accept_policy_changed_callback`

```cpp
void set_accept_policy_changed_callback(AcceptPolicyChangedCallback callback)
```

Set callback for accept policy changes.

Called when accept policy is confirmed changed.

**Parameters**

- `callback` — Function to call when accept policy changes @gdb{tag="LDN:SESSION_HANDLER", msg="Accept policy callback registered"}
- `callback` — Function pointer or nullptr to disable

### `handle_initialize`

```cpp
void handle_initialize(const protocol::LdnHeader &header, const protocol::InitializeMessage &msg)
```

Handle Initialize response from server.

Called when server responds to our Initialize with assigned ID/MAC. Transitions to Initialized state.

The server sends Initialize in response to our Initialize request. This response contains: - Assigned session ID (may be same as requested or server-generated) - Assigned MAC address (may be same as requested or server-generated)

After receiving this, we are ready to scan, create, or join networks.

**Parameters**

- `header` — Packet header
- `msg` — Initialize message with assigned values @gdb{tag="LDN:SESSION_HANDLER", msg="handle_initialize"}
- `header` — Packet header (unused but kept for consistency)
- `msg` — Initialize message containing assigned ID and MAC

### `handle_connected`

```cpp
void handle_connected(const protocol::LdnHeader &header, const protocol::NetworkInfo &info)
```

Handle Connected packet (join success).

Called when successfully joined a network. Transitions to Station state.

Server sends Connected when we successfully join a network. The packet contains full NetworkInfo with: - Network ID and configuration - List of all connected nodes - Our assigned node ID (determined by position in node list)

**Parameters**

- `header` — Packet header
- `info` — Network info of joined network @gdb{tag="LDN:SESSION_HANDLER", msg="handle_connected"}
- `header` — Packet header (unused)
- `info` — Complete network information

### `handle_sync_network`

```cpp
void handle_sync_network(const protocol::LdnHeader &header, const protocol::NetworkInfo &info)
```

Handle SyncNetwork packet.

Called when network state changes (player join/leave, etc.). Updates stored network info and notifies callback.

Server broadcasts SyncNetwork to all clients when network state changes: - Player joins - Player leaves - Host changes settings - Advertise data updated

This packet is also sent when we successfully create an access point, confirming we are now the host.

**Parameters**

- `header` — Packet header
- `info` — Updated network info @gdb{tag="LDN:SESSION_HANDLER", msg="handle_sync_network"}
- `header` — Packet header (unused)
- `info` — Updated network information

### `handle_scan_reply`

```cpp
void handle_scan_reply(const protocol::LdnHeader &header, const protocol::NetworkInfo &info)
```

Handle ScanReply packet.

Called for each network found during scan.

Server sends one ScanReply for each network that matches the scan filter. Multiple ScanReply packets may be received before ScanReplyEnd.

The application should collect these results until scan_completed is called.

**Parameters**

- `header` — Packet header
- `info` — Network found @gdb{tag="LDN:SESSION_HANDLER", msg="handle_scan_reply"}
- `header` — Packet header (unused)
- `info` — Network information for one found network

### `handle_scan_reply_end`

```cpp
void handle_scan_reply_end(const protocol::LdnHeader &header)
```

Handle ScanReplyEnd packet.

Called when scan is complete.

Server sends this after all ScanReply packets to indicate the scan operation is complete. No more networks will be reported for this scan.

**Parameters**

- `header` — Packet header @gdb{tag="LDN:SESSION_HANDLER", msg="handle_scan_reply_end"}
- `header` — Packet header (unused)

### `handle_ping`

```cpp
bool handle_ping(const protocol::LdnHeader &header, const protocol::PingMessage &msg)
```

Handle Ping packet.

Processes ping from server or response to our ping.

Ping packets serve two purposes: 1. Server keepalive (requester=0): Server checks if we're still alive. We must echo the ping back immediately. 2. Our ping response (requester=1): Response to a ping we sent. Indicates connection is alive.

**Parameters**

- `header` — Packet header
- `msg` — Ping message
- `header` — Packet header (unused)
- `msg` — Ping message with requester and ID

**Returns:** true if echo should be sent (server requested), false otherwise @gdb{tag="LDN:SESSION_HANDLER", msg="handle_ping"}

### `handle_disconnect`

```cpp
void handle_disconnect(const protocol::LdnHeader &header, const protocol::DisconnectMessage &msg)
```

Handle Disconnect packet.

Called when a client disconnects from the session.

Disconnect packets indicate a client left the session. The disconnect_ip field identifies who disconnected.

If the disconnecting IP matches our IP, we've been kicked or the session was closed.

**Parameters**

- `header` — Packet header
- `msg` — Disconnect message @gdb{tag="LDN:SESSION_HANDLER", msg="handle_disconnect"}
- `header` — Packet header (unused)
- `msg` — Disconnect message with client IP

### `handle_network_error`

```cpp
void handle_network_error(const protocol::LdnHeader &header, const protocol::NetworkErrorMessage &msg)
```

Handle NetworkError packet.

Called when server reports an error.

Server sends NetworkError when something goes wrong: - Failed to join (session full, rejected, etc.) - Protocol error - Internal server error

The application should check the error code and handle appropriately. Some errors are recoverable, others may require reconnection.

**Parameters**

- `header` — Packet header
- `msg` — Error message @gdb{tag="LDN:SESSION_HANDLER", msg="handle_network_error"}
- `header` — Packet header (unused)
- `msg` — Error message with code

### `handle_reject`

```cpp
void handle_reject(const protocol::LdnHeader &header, const protocol::RejectRequest &req)
```

Handle Reject packet.

Called when a player is rejected/kicked from the session. If we are the rejected player, we leave the session.

Reject packets are sent when a player is kicked/rejected from the session. This can be initiated by the host or by the server.

If the rejected node_id matches our local node ID, we have been kicked and should leave the session.

**Parameters**

- `header` — Packet header
- `req` — Reject request with node_id and reason @gdb{tag="LDN:SESSION_HANDLER", msg="handle_reject"}
- `header` — Packet header (unused)
- `req` — Reject request containing node_id and reason

### `handle_set_accept_policy`

```cpp
void handle_set_accept_policy(const protocol::LdnHeader &header, const protocol::SetAcceptPolicyRequest &req)
```

Handle SetAcceptPolicy response.

Called when server confirms accept policy change.

SetAcceptPolicy response confirms that the accept policy was changed. This is sent back to the host who changed the policy.

**Parameters**

- `header` — Packet header
- `req` — Accept policy request @gdb{tag="LDN:SESSION_HANDLER", msg="handle_set_accept_policy"}
- `header` — Packet header (unused)
- `req` — Accept policy request containing new policy

### `get_state`

```cpp
LdnSessionState get_state() const
```

Get current session state.

**Returns:** Current state @gdb{tag="LDN:SESSION_HANDLER", msg="get_state"}

### `is_in_session`

```cpp
bool is_in_session() const
```

Check if in an active session.

**Returns:** true if in Station or AccessPoint state @gdb{tag="LDN:SESSION_HANDLER", msg="is_in_session"}

### `is_host`

```cpp
bool is_host() const
```

Check if we are the host.

**Returns:** true if we created the access point @gdb{tag="LDN:SESSION_HANDLER", msg="is_host"}

### `get_node_count`

```cpp
uint8_t get_node_count() const
```

Get current node count.

**Returns:** Number of connected players @gdb{tag="LDN:SESSION_HANDLER", msg="get_node_count"}

### `get_max_nodes`

```cpp
uint8_t get_max_nodes() const
```

Get maximum nodes for current session.

**Returns:** Maximum players allowed

### `get_local_node_id`

```cpp
int8_t get_local_node_id() const
```

Get our local node ID.

**Returns:** Our node ID (0-7), or -1 if not in session

### `set_local_node_id`

```cpp
void set_local_node_id(int8_t node_id)
```

Set our local node ID.

Called when we know our assigned node ID.

Called when the server assigns us a node ID or when we determine our node ID from the network info.

**Parameters**

- `node_id` — Node ID (0-7)
- `node_id` — Our node ID (0-7)

### `get_network_info`

```cpp
const protocol::NetworkInfo & get_network_info() const
```

Get current network info.

**Returns:** Reference to stored network info (may be stale if not in session)

### `get_last_ping_id`

```cpp
uint8_t get_last_ping_id() const
```

Get last ping ID received from server.

**Returns:** Last ping ID for echo response

### `get_session_id`

```cpp
const protocol::SessionId & get_session_id() const
```

Get assigned session ID.

**Returns:** Session ID assigned by server

### `get_mac_address`

```cpp
const protocol::MacAddress & get_mac_address() const
```

Get assigned MAC address.

**Returns:** MAC address assigned by server

### `get_accept_policy`

```cpp
protocol::AcceptPolicy get_accept_policy() const
```

Get current accept policy.

**Returns:** Current accept policy (only valid for host)

### `leave_session`

```cpp
void leave_session()
```

Leave current session.

Transitions back to Initialized state. @gdb{tag="LDN:SESSION_HANDLER", msg="leave_session"}

Clears session-specific state and returns to Initialized state. The application should send a Disconnect packet before calling this.

### `reset`

```cpp
void reset()
```

Reset handler to initial state.

Clears all state and returns to None. @gdb{tag="LDN:SESSION_HANDLER", msg="reset"}

Clears all state and callbacks. Use this when disconnecting from the server entirely.

### `handle_reject_reply`

```cpp
void handle_reject_reply(const protocol::LdnHeader &header)
```

Handle RejectReply packet.

Called when server confirms a rejection was processed. Usually sent back to the host who initiated the rejection.

RejectReply is sent by the server to confirm that a rejection request was processed. This is typically sent back to the host who initiated the rejection.

**Parameters**

- `header` — Packet header @gdb{tag="LDN:SESSION_HANDLER", msg="handle_reject_reply"}
- `header` — Packet header (unused)
