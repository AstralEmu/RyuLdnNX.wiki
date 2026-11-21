# `sysmodule/source/protocol/types.hpp`

RyuLdn Protocol Types - Binary-compatible with C# server.

This file defines all data structures used in the RyuLdn protocol for communication between Nintendo Switch clients and the ryu_ldn server.

Binary Compatibility**CRITICAL**: All structures must maintain exact binary layout matching the C# server implementation. This is achieved through:

1. `__attribute__((packed))` - Prevents compiler padding/alignment 2. `static_assert` - Compile-time verification of structure sizes 3. Fixed-size arrays - No dynamic allocation or pointers

Any modification to these structures MUST be verified against: - C# server source: LdnServer/Network/RyuLdnProtocol.cs - Ryujinx client: Ryujinx.HLE/HOS/Services/Ldn/Types/

Byte OrderAll multi-byte integers are in LITTLE-ENDIAN format, matching the native byte order of both x86/x64 (server) and ARM (Switch).

Structure Categories1. **Basic Types**: MacAddress, SessionId, NetworkId, Ssid 2. **Network Info**: NodeInfo, CommonNetworkInfo, LdnNetworkInfo, NetworkInfo 3. **Messages**: InitializeMessage, PingMessage, DisconnectMessage 4. **Requests**: CreateAccessPointRequest, ConnectRequest, ScanFilterFull 5. **Proxy Types**: ProxyDataHeader, ProxyConnectRequest, ProxyConnectResponse

Usage Example// Create an initialize message InitializeMessage msg{}; std::memcpy(msg.id.data, client_uuid, 16); std::memcpy(msg.mac_address.data, mac, 6); // Encode to buffer uint8_t buffer[256]; size_t size; encode(buffer, sizeof(buffer), PacketId::Initialize, msg, size);

**See:** ryu_protocol.hpp for encoding/decoding functions **See:** packet_buffer.hpp for TCP stream handling **Copyright:** Ported from ryu_ldn (MIT License) @license MIT Reference: LdnServer/Network/RyuLdnProtocol.cs

## struct `ryu_ldn::protocol::ExternalProxyConnectionState`

External Proxy Connection State - 0x08 bytes (8 bytes).

Indicates a change in connection state for the given client. Is sent to notify the master server when connection is first established. Can be sent by the external proxy to the master server to notify it of a proxy disconnect.

Note: Pack=4 alignment means 3 bytes padding after the bool.

### `ip_address`

```cpp
uint32_t ip_address
```

IP address of the client.

### `connected`

```cpp
uint8_t connected
```

Connection state (0=disconnected, 1=connected).

### `_pad`

```cpp
uint8_t _pad[3]
```

Padding for Pack=4 alignment.
