# `sysmodule/source/ldn/ldn_icommunication.hpp`

LDN Communication Service implementation header.

This service handles all the LDN IPC commands and communicates with the RyuLdn server via our TCP client.

**Copyright:** Copyright (c) 2026 ryu_ldn_nx contributors @license GPL-2.0-or-later

## class `ams::mitm::ldn::ICommunicationService`

LDN Communication Service implementation.

This class implements the IUserLocalCommunicationService interface, handling all LDN operations and forwarding them to our RyuLdn server via the network client.

State ManagementThe service maintains an LDN state machine: - None → Initialize → Initialized - Initialized → OpenAccessPoint → AccessPoint - AccessPoint → CreateNetwork → AccessPointCreated - Initialized → OpenStation → Station - Station → Connect → StationConnected

State changes are notified via the state change event.

### `ICommunicationService`

```cpp
ICommunicationService(ncm::ProgramId program_id)
```

Constructor.

**Parameters**

- `program_id` — Program ID of the client process (used to replace LocalCommunicationId=-1) @gdb{tag="LDN:LIFECYCLE", msg="Communication service created"}

### `~ICommunicationService`

```cpp
~ICommunicationService()
```

Destructor.

@gdb{tag="LDN:LIFECYCLE", msg="Communication service destroyed"}

### `GetState`

```cpp
Result GetState(ams::sf::Out< u32 > state) const
```

Get current communication state.

**Parameters**

- `state` — Output state value

**Returns:** Result code @gdb{tag="LDN:OPS", msg="GetState"}

### `GetNetworkInfo`

```cpp
Result GetNetworkInfo(ams::sf::Out< NetworkInfo > buffer)
```

Get current network information.

**Parameters**

- `buffer` — Output network info

**Returns:** Result code @gdb{tag="LDN:OPS", msg="GetNetworkInfo"}

### `GetIpv4Address`

```cpp
Result GetIpv4Address(ams::sf::Out< u32 > address, ams::sf::Out< u32 > mask) const
```

Get assigned IPv4 address.

**Parameters**

- `address` — Output IP address (host byte order)
- `mask` — Output subnet mask (host byte order)

**Returns:** Result code @gdb{tag="LDN:OPS", msg="GetIpv4Address"}

### `GetDisconnectReason`

```cpp
Result GetDisconnectReason(ams::sf::Out< u32 > reason) const
```

Get last disconnect reason.

**Parameters**

- `reason` — Output disconnect reason

**Returns:** Result code @gdb{tag="LDN:OPS", msg="GetDisconnectReason"}

### `GetSecurityParameter`

```cpp
Result GetSecurityParameter(ams::sf::Out< SecurityParameter > out)
```

Get security parameters.

**Parameters**

- `out` — Output security parameter

**Returns:** Result code @gdb{tag="LDN:OPS", msg="GetSecurityParameter"}

### `GetNetworkConfig`

```cpp
Result GetNetworkConfig(ams::sf::Out< NetworkConfig > out)
```

Get network configuration.

**Parameters**

- `out` — Output network config

**Returns:** Result code @gdb{tag="LDN:OPS", msg="GetNetworkConfig"}

### `AttachStateChangeEvent`

```cpp
Result AttachStateChangeEvent(ams::sf::Out< ams::sf::CopyHandle > handle)
```

Attach to state change event.

**Parameters**

- `handle` — Output event handle

**Returns:** Result code @gdb{tag="LDN:OPS", msg="AttachStateChangeEvent"}

### `GetNetworkInfoLatestUpdate`

```cpp
Result GetNetworkInfoLatestUpdate(ams::sf::Out< NetworkInfo > buffer, ams::sf::OutArray< NodeLatestUpdate > pUpdates)
```

Get network info with node updates.

**Parameters**

- `buffer` — Output network info
- `pUpdates` — Output node update array

**Returns:** Result code @gdb{tag="LDN:OPS", msg="GetNetworkInfoLatestUpdate"}

### `Scan`

```cpp
Result Scan(ams::sf::Out< u32 > count, ams::sf::OutAutoSelectArray< NetworkInfo > buffer, u16 channel, const ScanFilter &filter)
```

Scan for available networks.

**Parameters**

- `count` — Output number of networks found
- `buffer` — Output network info array
- `channel` — Channel to scan (0 for all)
- `filter` — Scan filter

**Returns:** Result code @gdb{tag="LDN:OPS", msg="Scan"}

### `OpenAccessPoint`

```cpp
Result OpenAccessPoint()
```

Open as access point (host mode).

**Returns:** Result code @gdb{tag="LDN:OPS", msg="OpenAccessPoint"}

### `CloseAccessPoint`

```cpp
Result CloseAccessPoint()
```

Close access point.

**Returns:** Result code @gdb{tag="LDN:OPS", msg="CloseAccessPoint"}

### `CreateNetwork`

```cpp
Result CreateNetwork(const CreateNetworkConfig &data)
```

Create a network.

**Parameters**

- `data` — Network creation configuration

**Returns:** Result code @gdb{tag="LDN:OPS", msg="CreateNetwork"}

### `DestroyNetwork`

```cpp
Result DestroyNetwork()
```

Destroy the network.

**Returns:** Result code @gdb{tag="LDN:OPS", msg="DestroyNetwork"}

### `SetAdvertiseData`

```cpp
Result SetAdvertiseData(ams::sf::InAutoSelectBuffer data)
```

Set advertise data.

**Parameters**

- `data` — Advertise data buffer

**Returns:** Result code @gdb{tag="LDN:OPS", msg="SetAdvertiseData"}

### `SetStationAcceptPolicy`

```cpp
Result SetStationAcceptPolicy(u8 policy)
```

Set station accept policy.

**Parameters**

- `policy` — Accept policy

**Returns:** Result code @gdb{tag="LDN:OPS", msg="SetStationAcceptPolicy"}

### `OpenStation`

```cpp
Result OpenStation()
```

Open as station (client mode).

**Returns:** Result code @gdb{tag="LDN:OPS", msg="OpenStation"}

### `CloseStation`

```cpp
Result CloseStation()
```

Close station.

**Returns:** Result code @gdb{tag="LDN:OPS", msg="CloseStation"}

### `Connect`

```cpp
Result Connect(const ConnectNetworkData &dat, const NetworkInfo &data)
```

Connect to a network.

**Parameters**

- `dat` — Connection parameters (security config, user config, version, option)
- `data` — Network to connect to

**Returns:** Result code @gdb{tag="LDN:OPS", msg="Connect"}

### `Disconnect`

```cpp
Result Disconnect()
```

Disconnect from network.

**Returns:** Result code @gdb{tag="LDN:OPS", msg="Disconnect"}

### `Initialize`

```cpp
Result Initialize(const ams::sf::ClientProcessId &client_process_id)
```

Initialize the service.

**Parameters**

- `client_process_id` — Client process ID

**Returns:** Result code @gdb{tag="LDN:OPS", msg="Initialize"}

### `Finalize`

```cpp
Result Finalize()
```

Finalize the service.

**Returns:** Result code @gdb{tag="LDN:OPS", msg="Finalize"}

### `InitializeSystem2`

```cpp
Result InitializeSystem2(u64 unk, const ams::sf::ClientProcessId &client_process_id)
```

Initialize with system flags.

**Parameters**

- `unk` — Unknown parameter
- `client_process_id` — Client process ID

**Returns:** Result code @gdb{tag="LDN:OPS", msg="InitializeSystem2"}

### `ScanPrivate`

```cpp
Result ScanPrivate(ams::sf::Out< u32 > count, ams::sf::OutAutoSelectArray< NetworkInfo > buffer, u16 channel, const ScanFilter &filter)
```

Scan for private networks.

Same as Scan() but includes private networks in results.

**Parameters**

- `count` — Output number of networks found
- `buffer` — Output network info array
- `channel` — Channel to scan (0 for all)
- `filter` — Scan filter

**Returns:** Result code @gdb{tag="LDN:OPS", msg="ScanPrivate"}

### `CreateNetworkPrivate`

```cpp
Result CreateNetworkPrivate(const CreateNetworkPrivateConfig &data, ams::sf::InPointerBuffer addressList)
```

Create a private (password-protected) network.

**Parameters**

- `data` — Network configuration including security parameter
- `addressList` — Address list buffer

**Returns:** Result code @gdb{tag="LDN:OPS", msg="CreateNetworkPrivate"}

### `ConnectPrivate`

```cpp
Result ConnectPrivate(const ConnectPrivateData &data)
```

Connect to a private network.

**Parameters**

- `data` — Connection data including security parameter

**Returns:** Result code @gdb{tag="LDN:OPS", msg="ConnectPrivate"}

### `Reject`

```cpp
Result Reject(u32 nodeId)
```

Reject a node from the network.

**Parameters**

- `nodeId` — Node ID to reject

**Returns:** Result code @gdb{tag="LDN:OPS", msg="Reject: nodeId=%u", args="$x1"}

### `SendProxyDataToServer`

```cpp
ryu_ldn::network::ClientOpResult SendProxyDataToServer(const ryu_ldn::protocol::ProxyDataHeader &header, const void *data, size_t data_len)
```

Send ProxyData to server (for BSD MITM callback).

This method is called by the BSD MITM layer to send game socket data through the LDN server connection.

**Parameters**

- `header` — ProxyData header with addressing info
- `data` — Packet payload
- `data_len` — Payload length

**Returns:** ClientOpResult indicating success or failure @gdb{tag="LDN:OPS", msg="SendProxyDataToServer"}

### `SetWirelessControllerRestriction`

```cpp
Result SetWirelessControllerRestriction()
```

Set wireless controller restriction.

**Returns:** Result code (stub) @gdb{tag="LDN:OPS", msg="SetWirelessControllerRestriction"}

### `AddAcceptFilterEntry`

```cpp
Result AddAcceptFilterEntry()
```

Add entry to accept filter.

**Returns:** Result code (stub) @gdb{tag="LDN:OPS", msg="AddAcceptFilterEntry"}

### `ClearAcceptFilter`

```cpp
Result ClearAcceptFilter()
```

Clear accept filter.

**Returns:** Result code (stub) @gdb{tag="LDN:OPS", msg="ClearAcceptFilter"}
