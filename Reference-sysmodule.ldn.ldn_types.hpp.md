# `sysmodule/source/ldn/ldn_types.hpp`

Nintendo LDN (Local Data Network) protocol types.

This module defines the data structures used by Nintendo's LDN service for local wireless communication between Switch consoles. These types are used by games when calling the ldn:u service.

Based on reverse engineering from ldn_mitm and switchbrew documentation.

**Copyright:** Copyright (c) 2026 ryu_ldn_nx contributors @license GPL-2.0-or-later

## struct `ams::mitm::ldn::AddressEntry`

Address entry for private networks.

### `ipv4Address`

```cpp
u32 ipv4Address
```

IPv4 address of the node.

### `macAddress`

```cpp
MacAddress macAddress
```

MAC address of the node.

### `reserved`

```cpp
u16 reserved
```

Reserved padding.

## struct `ams::mitm::ldn::AddressList`

Address list for private networks (up to 8 entries).

### `addresses`

```cpp
AddressEntry addresses[8]
```

Entries, one per possible node.

## struct `ams::mitm::ldn::CommonNetworkInfo`

Common network information.

### `bssid`

```cpp
MacAddress bssid
```

BSSID of the access point.

### `ssid`

```cpp
Ssid ssid
```

Network name.

### `channel`

```cpp
s16 channel
```

Wi-Fi channel number.

### `linkLevel`

```cpp
s8 linkLevel
```

Signal quality level reported to the game.

### `networkType`

```cpp
u8 networkType
```

Network type (LDN).

### `_unk`

```cpp
u32 _unk
```

Unknown, layout padding to keep the 48-byte IPC size.

## struct `ams::mitm::ldn::ConnectNetworkData`

Connection data for Connect().

### `securityConfig`

```cpp
SecurityConfig securityConfig
```

Security settings.

### `userConfig`

```cpp
UserConfig userConfig
```

Joining player settings.

### `localCommunicationVersion`

```cpp
u32 localCommunicationVersion
```

Local communication version of the application.

### `option`

```cpp
u32 option
```

Connect option flags.

## struct `ams::mitm::ldn::CreateNetworkConfig`

Combined configuration for CreateNetwork().

### `securityConfig`

```cpp
SecurityConfig securityConfig
```

Security settings.

### `userConfig`

```cpp
UserConfig userConfig
```

Host player settings.

### `_unk`

```cpp
u8 _unk[4]
```

Unknown, padding aligning networkConfig to 8 bytes.

### `networkConfig`

```cpp
NetworkConfig networkConfig
```

Network parameters.

## struct `ams::mitm::ldn::LdnNetworkInfo`

LDN-specific network information.

### `unkRandom`

```cpp
u8 unkRandom[16]
```

Unknown random bytes.

### `securityMode`

```cpp
u16 securityMode
```

Security mode of the network.

### `stationAcceptPolicy`

```cpp
u8 stationAcceptPolicy
```

Whether new stations are accepted (accept policy).

### `_unk1`

```cpp
u8 _unk1[3]
```

Unknown, layout padding.

### `nodeCountMax`

```cpp
u8 nodeCountMax
```

Maximum number of nodes allowed (at most NodeCountMax).

### `nodeCount`

```cpp
u8 nodeCount
```

Number of nodes currently in the network.

### `nodes`

```cpp
NodeInfo nodes[NodeCountMax]
```

Node table; the first nodeCount entries are meaningful.

### `_unk2`

```cpp
u16 _unk2
```

Unknown, layout padding.

### `advertiseDataSize`

```cpp
u16 advertiseDataSize
```

Valid bytes in advertiseData.

### `advertiseData`

```cpp
u8 advertiseData[AdvertiseDataSizeMax]
```

Game-defined advertise payload.

### `_unk3`

```cpp
u8 _unk3[148]
```

Unknown, layout padding.

## struct `ams::mitm::ldn::MacAddress`

MAC address structure.

### `raw`

```cpp
u8 raw[6]
```

The six address bytes, in transmission order.

### `operator==`

```cpp
bool operator==(const MacAddress &b) const
```

**Parameters**

- `b` — Address to compare with.

**Returns:** True when all six bytes are equal.

## struct `ams::mitm::ldn::NetworkConfig`

Network configuration for creating a network.

### `intentId`

```cpp
IntentId intentId
```

16 bytes

### `channel`

```cpp
u16 channel
```

Requested Wi-Fi channel.

### `nodeCountMax`

```cpp
u8 nodeCountMax
```

Maximum number of nodes requested.

### `_unk1`

```cpp
u8 _unk1
```

Unknown, layout padding.

### `localCommunicationVersion`

```cpp
u16 localCommunicationVersion
```

Local communication version of the application.

### `_unk2`

```cpp
u8 _unk2[10]
```

Unknown, layout padding.

## struct `ams::mitm::ldn::NetworkInfo`

Complete network information.

Returned by Scan() and used for Connect().

### `networkId`

```cpp
NetworkId networkId
```

Intent and session identifiers.

### `common`

```cpp
CommonNetworkInfo common
```

Fields shared with other Nintendo network types.

### `ldn`

```cpp
LdnNetworkInfo ldn
```

LDN-specific fields including the node table.

## struct `ams::mitm::ldn::NodeInfo`

Information about a node (player) in the network.

### `ipv4Address`

```cpp
u32 ipv4Address
```

Virtual LDN IPv4 address of the node (Ryujinx format, 10.114.x.x).

### `macAddress`

```cpp
MacAddress macAddress
```

MAC address of the node.

### `nodeId`

```cpp
s8 nodeId
```

Node index in the network (0 is the host).

### `isConnected`

```cpp
s8 isConnected
```

Non-zero while the node is connected.

### `userName`

```cpp
char userName[UserNameBytesMax+1]
```

Player name, NUL terminated.

### `_unk1`

```cpp
u8 _unk1
```

Unknown, layout padding.

### `localCommunicationVersion`

```cpp
s16 localCommunicationVersion
```

Local communication version advertised by the node.

### `_unk2`

```cpp
u8 _unk2[16]
```

Unknown, layout padding.

## struct `ams::mitm::ldn::NodeLatestUpdate`

Node update notification.

### `stateChange`

```cpp
u8 stateChange
```

A NodeStateChange value.

### `_unk`

```cpp
u8 _unk[7]
```

Unknown, layout padding.

## struct `ams::mitm::ldn::SecurityConfig`

Security configuration.

### `securityMode`

```cpp
u16 securityMode
```

Requested security mode.

### `passphraseSize`

```cpp
u16 passphraseSize
```

Valid bytes in passphrase.

### `passphrase`

```cpp
u8 passphrase[PassphraseLengthMax]
```

Passphrase bytes (not NUL terminated).

## struct `ams::mitm::ldn::SecurityParameter`

Security parameters from a network.

### `unkRandom`

```cpp
u8 unkRandom[16]
```

Unknown random bytes.

### `sessionId`

```cpp
SessionId sessionId
```

Session identifier of the network.

## struct `ams::mitm::ldn::SessionId`

Session identifier.

Stored as raw bytes to avoid alignment issues in packed IPC structures. The Switch IPC expects structures packed without padding.

### `raw`

```cpp
u8 raw[16]
```

The 16 opaque identifier bytes.

### `operator==`

```cpp
bool operator==(const SessionId &b) const
```

**Parameters**

- `b` — Session id to compare with.

**Returns:** True when all 16 bytes are equal.

## struct `ams::mitm::ldn::SessionInfo`

Session information for IPC with overlay.

Contains information about the current LDN session, exposed via ryu:cfg. Matches RyuLdnSessionInfo in overlay/source/ryu_ldn_ipc.h

### `node_count`

```cpp
u8 node_count
```

Number of players in session.

### `node_count_max`

```cpp
u8 node_count_max
```

Maximum players allowed.

### `local_node_id`

```cpp
u8 local_node_id
```

Our node ID in the session.

### `is_host`

```cpp
u8 is_host
```

1 if we are the host, 0 if client

### `reserved`

```cpp
u8 reserved[4]
```

Reserved for future use.

## struct `ams::mitm::ldn::Ssid`

Network SSID (name).

### `length`

```cpp
u8 length
```

Number of meaningful characters in raw (0 to SsidLengthMax).

### `raw`

```cpp
char raw[SsidLengthMax+1]
```

SSID characters, NUL terminated at raw[length] by operator=.

### `operator==`

```cpp
bool operator==(const Ssid &b) const
```

**Parameters**

- `b` — SSID to compare with.

**Returns:** True when lengths match and the first length bytes are equal.

### `operator=`

```cpp
Ssid & operator=(const char *s)
```

Assigns from a C string, truncating to SsidLengthMax characters.

**Parameters**

- `s` — NUL-terminated string; must not be null.

**Returns:** This object.

## struct `ams::mitm::ldn::UserConfig`

User configuration (player name).

### `userName`

```cpp
char userName[UserNameBytesMax+1]
```

Player name, NUL terminated.

### `_unk`

```cpp
u8 _unk[15]
```

Unknown, layout padding.
