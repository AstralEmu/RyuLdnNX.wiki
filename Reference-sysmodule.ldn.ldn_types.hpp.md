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

### `macAddress`

```cpp
MacAddress macAddress
```

### `reserved`

```cpp
u16 reserved
```

## struct `ams::mitm::ldn::AddressList`

Address list for private networks (up to 8 entries).

### `addresses`

```cpp
AddressEntry addresses[8]
```

## struct `ams::mitm::ldn::CommonNetworkInfo`

Common network information.

### `bssid`

```cpp
MacAddress bssid
```

### `ssid`

```cpp
Ssid ssid
```

### `channel`

```cpp
s16 channel
```

### `linkLevel`

```cpp
s8 linkLevel
```

### `networkType`

```cpp
u8 networkType
```

### `_unk`

```cpp
u32 _unk
```

## struct `ams::mitm::ldn::ConnectNetworkData`

Connection data for Connect().

### `securityConfig`

```cpp
SecurityConfig securityConfig
```

### `userConfig`

```cpp
UserConfig userConfig
```

### `localCommunicationVersion`

```cpp
u32 localCommunicationVersion
```

### `option`

```cpp
u32 option
```

## struct `ams::mitm::ldn::CreateNetworkConfig`

Combined configuration for CreateNetwork().

### `securityConfig`

```cpp
SecurityConfig securityConfig
```

### `userConfig`

```cpp
UserConfig userConfig
```

### `_unk`

```cpp
u8 _unk[4]
```

### `networkConfig`

```cpp
NetworkConfig networkConfig
```

## struct `ams::mitm::ldn::LdnNetworkInfo`

LDN-specific network information.

### `unkRandom`

```cpp
u8 unkRandom[16]
```

### `securityMode`

```cpp
u16 securityMode
```

### `stationAcceptPolicy`

```cpp
u8 stationAcceptPolicy
```

### `_unk1`

```cpp
u8 _unk1[3]
```

### `nodeCountMax`

```cpp
u8 nodeCountMax
```

### `nodeCount`

```cpp
u8 nodeCount
```

### `nodes`

```cpp
NodeInfo nodes[NodeCountMax]
```

### `_unk2`

```cpp
u16 _unk2
```

### `advertiseDataSize`

```cpp
u16 advertiseDataSize
```

### `advertiseData`

```cpp
u8 advertiseData[AdvertiseDataSizeMax]
```

### `_unk3`

```cpp
u8 _unk3[148]
```

## struct `ams::mitm::ldn::MacAddress`

MAC address structure.

### `raw`

```cpp
u8 raw[6]
```

### `operator==`

```cpp
bool operator==(const MacAddress &b) const
```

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

### `nodeCountMax`

```cpp
u8 nodeCountMax
```

### `_unk1`

```cpp
u8 _unk1
```

### `localCommunicationVersion`

```cpp
u16 localCommunicationVersion
```

### `_unk2`

```cpp
u8 _unk2[10]
```

## struct `ams::mitm::ldn::NetworkInfo`

Complete network information.

Returned by Scan() and used for Connect().

### `networkId`

```cpp
NetworkId networkId
```

### `common`

```cpp
CommonNetworkInfo common
```

### `ldn`

```cpp
LdnNetworkInfo ldn
```

## struct `ams::mitm::ldn::NodeInfo`

Information about a node (player) in the network.

### `ipv4Address`

```cpp
u32 ipv4Address
```

### `macAddress`

```cpp
MacAddress macAddress
```

### `nodeId`

```cpp
s8 nodeId
```

### `isConnected`

```cpp
s8 isConnected
```

### `userName`

```cpp
char userName[UserNameBytesMax+1]
```

### `_unk1`

```cpp
u8 _unk1
```

### `localCommunicationVersion`

```cpp
s16 localCommunicationVersion
```

### `_unk2`

```cpp
u8 _unk2[16]
```

## struct `ams::mitm::ldn::NodeLatestUpdate`

Node update notification.

### `stateChange`

```cpp
u8 stateChange
```

### `_unk`

```cpp
u8 _unk[7]
```

## struct `ams::mitm::ldn::SecurityConfig`

Security configuration.

### `securityMode`

```cpp
u16 securityMode
```

### `passphraseSize`

```cpp
u16 passphraseSize
```

### `passphrase`

```cpp
u8 passphrase[PassphraseLengthMax]
```

## struct `ams::mitm::ldn::SecurityParameter`

Security parameters from a network.

### `unkRandom`

```cpp
u8 unkRandom[16]
```

### `sessionId`

```cpp
SessionId sessionId
```

## struct `ams::mitm::ldn::SessionId`

Session identifier.

Stored as raw bytes to avoid alignment issues in packed IPC structures. The Switch IPC expects structures packed without padding.

### `raw`

```cpp
u8 raw[16]
```

### `operator==`

```cpp
bool operator==(const SessionId &b) const
```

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

### `raw`

```cpp
char raw[SsidLengthMax+1]
```

### `operator==`

```cpp
bool operator==(const Ssid &b) const
```

### `operator=`

```cpp
Ssid & operator=(const char *s)
```

## struct `ams::mitm::ldn::UserConfig`

User configuration (player name).

### `userName`

```cpp
char userName[UserNameBytesMax+1]
```

### `_unk`

```cpp
u8 _unk[15]
```
