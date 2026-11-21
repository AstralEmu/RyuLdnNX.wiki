# `sysmodule/source/ldn/ldn_packet_dispatcher.hpp`

LDN Packet Dispatcher - Routes packets to handlers by type.

This module provides a dispatcher that routes incoming protocol packets to registered callback handlers based on PacketId.

Architecture (matching RyuLdnProtocol.cs)The dispatcher follows the same event-based pattern as the C# server: - Register handlers for specific packet types - Call dispatch() with received data - Dispatcher parses and routes to appropriate handler

Usage ExamplePacketDispatcher dispatcher; dispatcher.set_ping_handler([](const LdnHeader& h, const PingMessage& m) { // Handle ping }); dispatcher.set_connected_handler([](const LdnHeader& h, const NetworkInfo& i) { // Handle connection confirmation }); // In receive loop: dispatcher.dispatch(header, payload_data, payload_size);

**See:** RyuLdnProtocol.cs for reference implementation

## class `ryu_ldn::ldn::PacketDispatcher`

Packet dispatcher for routing received packets to handlers.

Routes incoming packets to registered callback handlers based on the packet type in the LdnHeader.

Thread SafetyNOT thread-safe. Do not call dispatch() from multiple threads simultaneously. Handler registration should be done before starting the receive loop.

### `PacketDispatcher`

```cpp
PacketDispatcher()
```

@gdb{tag="LDN:DISPATCHER", msg="Dispatcher created"}

Construct a new PacketDispatcher with no handlers registered.

All handler pointers are initialized to nullptr. Packets received before handlers are registered will be silently ignored.

### `~PacketDispatcher`

```cpp
~PacketDispatcher()=default
```

@gdb{tag="LDN:DISPATCHER", msg="Dispatcher destroyed"}

### `PacketDispatcher`

```cpp
PacketDispatcher(const PacketDispatcher &)=delete
```

### `operator=`

```cpp
PacketDispatcher & operator=(const PacketDispatcher &)=delete
```

### `set_initialize_handler`

```cpp
void set_initialize_handler(PacketHandler< protocol::InitializeMessage > handler)
```

Set handler for Initialize packets.

Register handler for Initialize packets (PacketId::Initialize).

@gdb{tag="LDN:DISPATCHER", msg="Set initialize handler"}

Initialize packets are sent by clients after TCP connection to identify themselves. Contains session ID and MAC address.

**Parameters**

- `handler` — Function to call when Initialize packet is received. Pass nullptr to unregister.

### `set_connected_handler`

```cpp
void set_connected_handler(PacketHandler< protocol::NetworkInfo > handler)
```

Set handler for Connected packets (join success).

Register handler for Connected packets (PacketId::Connected).

@gdb{tag="LDN:DISPATCHER", msg="Set connected handler"}

Connected packets are sent by server to confirm successful join. Contains full NetworkInfo with all session details.

**Parameters**

- `handler` — Function to call when Connected packet is received. Pass nullptr to unregister.

### `set_sync_network_handler`

```cpp
void set_sync_network_handler(PacketHandler< protocol::NetworkInfo > handler)
```

Set handler for SyncNetwork packets.

Register handler for SyncNetwork packets (PacketId::SyncNetwork).

@gdb{tag="LDN:DISPATCHER", msg="Set sync_network handler"}

SyncNetwork packets are broadcast to all clients when network state changes (player join/leave, host change, etc.).

**Parameters**

- `handler` — Function to call when SyncNetwork packet is received. Pass nullptr to unregister.

### `set_scan_reply_handler`

```cpp
void set_scan_reply_handler(PacketHandler< protocol::NetworkInfo > handler)
```

Set handler for ScanReply packets.

Register handler for ScanReply packets (PacketId::ScanReply).

@gdb{tag="LDN:DISPATCHER", msg="Set scan_reply handler"}

ScanReply packets are sent by server for each discovered network matching the scan filter. One packet per network.

**Parameters**

- `handler` — Function to call when ScanReply packet is received. Pass nullptr to unregister.

### `set_scan_reply_end_handler`

```cpp
void set_scan_reply_end_handler(EmptyPacketHandler handler)
```

Set handler for ScanReplyEnd packets.

Register handler for ScanReplyEnd packets (PacketId::ScanReplyEnd).

@gdb{tag="LDN:DISPATCHER", msg="Set scan_reply_end handler"}

ScanReplyEnd is sent after all ScanReply packets to indicate scan is complete. Has no payload.

**Parameters**

- `handler` — Function to call when ScanReplyEnd packet is received. Pass nullptr to unregister.

### `set_disconnect_handler`

```cpp
void set_disconnect_handler(PacketHandler< protocol::DisconnectMessage > handler)
```

Set handler for Disconnect packets.

Register handler for Disconnect packets (PacketId::Disconnect).

@gdb{tag="LDN:DISPATCHER", msg="Set disconnect handler"}

Disconnect packets are sent when a client leaves the session. Contains the IP address of the disconnecting client.

**Parameters**

- `handler` — Function to call when Disconnect packet is received. Pass nullptr to unregister.

### `set_ping_handler`

```cpp
void set_ping_handler(PacketHandler< protocol::PingMessage > handler)
```

Set handler for Ping packets.

Register handler for Ping packets (PacketId::Ping).

@gdb{tag="LDN:DISPATCHER", msg="Set ping handler"}

Ping packets are used for keepalive and latency measurement. Server sends Ping with requester=0, client must echo it back.

**Parameters**

- `handler` — Function to call when Ping packet is received. Pass nullptr to unregister.

### `set_network_error_handler`

```cpp
void set_network_error_handler(PacketHandler< protocol::NetworkErrorMessage > handler)
```

Set handler for NetworkError packets.

Register handler for NetworkError packets (PacketId::NetworkError).

@gdb{tag="LDN:DISPATCHER", msg="Set network_error handler"}

NetworkError packets report protocol or session errors. Contains error code indicating the failure type.

**Parameters**

- `handler` — Function to call when NetworkError packet is received. Pass nullptr to unregister.

### `set_proxy_config_handler`

```cpp
void set_proxy_config_handler(PacketHandler< protocol::ProxyConfig > handler)
```

Set handler for ProxyConfig packets.

Register handler for ProxyConfig packets (PacketId::ProxyConfig).

@gdb{tag="LDN:DISPATCHER", msg="Set proxy_config handler"}

ProxyConfig packets configure P2P proxy tunneling. Contains proxy IP and subnet mask for address assignment.

**Parameters**

- `handler` — Function to call when ProxyConfig packet is received. Pass nullptr to unregister.

### `set_proxy_connect_handler`

```cpp
void set_proxy_connect_handler(PacketHandler< protocol::ProxyConnectRequest > handler)
```

Set handler for ProxyConnect packets.

Register handler for ProxyConnect packets (PacketId::ProxyConnect).

@gdb{tag="LDN:DISPATCHER", msg="Set proxy_connect handler"}

ProxyConnect requests establish P2P connections through the server. Contains source/destination addressing info.

**Parameters**

- `handler` — Function to call when ProxyConnect packet is received. Pass nullptr to unregister.

### `set_proxy_connect_reply_handler`

```cpp
void set_proxy_connect_reply_handler(PacketHandler< protocol::ProxyConnectResponse > handler)
```

Set handler for ProxyConnectReply packets.

Register handler for ProxyConnectReply packets (PacketId::ProxyConnectReply).

@gdb{tag="LDN:DISPATCHER", msg="Set proxy_connect_reply handler"}

ProxyConnectReply confirms or denies P2P connection request.

**Parameters**

- `handler` — Function to call when ProxyConnectReply packet is received. Pass nullptr to unregister.

### `set_proxy_data_handler`

```cpp
void set_proxy_data_handler(ProxyDataHandler handler)
```

Set handler for ProxyData packets.

Register handler for ProxyData packets (PacketId::ProxyData).

@gdb{tag="LDN:DISPATCHER", msg="Set proxy_data handler"}

ProxyData packets carry game traffic through the server proxy. Contains ProxyDataHeader (20 bytes) followed by variable-length data.

**Parameters**

- `handler` — Function to call when ProxyData packet is received. Pass nullptr to unregister.

### `set_proxy_disconnect_handler`

```cpp
void set_proxy_disconnect_handler(PacketHandler< protocol::ProxyDisconnectMessage > handler)
```

Set handler for ProxyDisconnect packets.

Register handler for ProxyDisconnect packets (PacketId::ProxyDisconnect).

@gdb{tag="LDN:DISPATCHER", msg="Set proxy_disconnect handler"}

ProxyDisconnect notifies that a proxied P2P connection was closed. Contains connection info and disconnect reason.

**Parameters**

- `handler` — Function to call when ProxyDisconnect packet is received. Pass nullptr to unregister.

### `set_reject_handler`

```cpp
void set_reject_handler(PacketHandler< protocol::RejectRequest > handler)
```

Set handler for Reject packets.

Register handler for Reject packets (PacketId::Reject).

@gdb{tag="LDN:DISPATCHER", msg="Set reject handler"}

Reject packets are sent by host to kick/reject a player. Contains node ID and disconnect reason.

**Parameters**

- `handler` — Function to call when Reject packet is received. Pass nullptr to unregister.

### `set_reject_reply_handler`

```cpp
void set_reject_reply_handler(EmptyPacketHandler handler)
```

Set handler for RejectReply packets.

Register handler for RejectReply packets (PacketId::RejectReply).

@gdb{tag="LDN:DISPATCHER", msg="Set reject_reply handler"}

RejectReply confirms that rejection was processed. Has no payload.

**Parameters**

- `handler` — Function to call when RejectReply packet is received. Pass nullptr to unregister.

### `set_accept_policy_handler`

```cpp
void set_accept_policy_handler(PacketHandler< protocol::SetAcceptPolicyRequest > handler)
```

Set handler for SetAcceptPolicy packets.

Register handler for SetAcceptPolicy packets (PacketId::SetAcceptPolicy).

@gdb{tag="LDN:DISPATCHER", msg="Set accept_policy handler"}

SetAcceptPolicy changes who can join the session. Contains AcceptPolicy enum value.

**Parameters**

- `handler` — Function to call when SetAcceptPolicy packet is received. Pass nullptr to unregister.

### `dispatch`

```cpp
void dispatch(const protocol::LdnHeader &header, const uint8_t *data, size_t data_size)
```

Dispatch a received packet to the appropriate handler.

Parses the packet data and calls the registered handler for the packet type. If no handler is registered, the packet is silently ignored.

**Note:** If data_size is smaller than required for the packet type, the packet is silently ignored (invalid packet). @gdb{tag="LDN:DISPATCHER", msg="Dispatching packet"} Main dispatch entry point. Routes packets to handlers based on the packet type in header.type.

Supported Packet TypesPacketId Handler Type Payload Type Initialize PacketHandler InitializeMessage (22B) Connected PacketHandler NetworkInfo (0x480) SyncNetwork PacketHandler NetworkInfo (0x480) ScanReply PacketHandler NetworkInfo (0x480) ScanReplyEnd EmptyHandler (none) Disconnect PacketHandler DisconnectMessage (4B) Ping PacketHandler PingMessage (2B) NetworkError PacketHandler NetworkErrorMessage (4B) ProxyConfig PacketHandler ProxyConfig (8B) ProxyConnect PacketHandler ProxyConnectRequest (16B) ProxyConnectReply PacketHandler ProxyConnectResponse (16B) ProxyData ProxyDataHandler ProxyDataHeader + data ProxyDisconnect PacketHandler ProxyDisconnectMessage(20B) Reject PacketHandler RejectRequest (8B) RejectReply EmptyHandler (none) SetAcceptPolicy PacketHandler SetAcceptPolicyRequest (4B)

**Note:** Unknown packet types are silently ignored **Note:** Packets with insufficient data are silently ignored

**Parameters**

- `header` — The packet header (already parsed)
- `data` — Pointer to payload data (after header)
- `data_size` — Size of payload data in bytes
- `header` — The packet header (already parsed from wire format)
- `data` — Pointer to payload data following header
- `data_size` — Size of payload data in bytes
