# `sysmodule/source/ldn/ldn_node_mapper.hpp`

Node ID to IP address mapping for LDN proxy.

Manages the mapping between LDN node IDs (0-7) and their corresponding IPv4 addresses for data routing.

**Copyright:** Copyright (c) 2026 ryu_ldn_nx contributors @license GPL-2.0-or-later

## class `ams::mitm::ldn::LdnNodeMapper`

Node mapper for LDN proxy data routing.

Maps node IDs to their network information for routing proxy data. Thread-safe using SdkMutex.

### `MaxNodes`

```cpp
size_t MaxNodes
```

Maximum number of nodes in LDN network.

### `BroadcastNodeId`

```cpp
u32 BroadcastNodeId
```

Broadcast destination node ID.

### `LdnNodeMapper`

```cpp
LdnNodeMapper()
```

Constructor - initializes empty node map.

Sets up all node entries with default values: - node_id: index (0-7) - ipv4_address: 0 - is_connected: false

### `AddNode`

```cpp
void AddNode(u32 node_id, u32 ipv4)
```

Add or update a node in the map.

Called when a new player joins the network or when network info is synchronized. If the node already exists, its IP is updated.

**Parameters**

- `node_id` — Node ID (0-7)
- `ipv4` — IPv4 address
- `node_id` — Node ID (0-7), ignored if >= MaxNodes
- `ipv4` — IPv4 address in network byte order

### `RemoveNode`

```cpp
void RemoveNode(u32 node_id)
```

Remove a node from the map.

Called when a player disconnects from the network. The entry is marked as disconnected but IP is preserved for potential reconnection scenarios.

**Parameters**

- `node_id` — Node ID to remove
- `node_id` — Node ID to remove, ignored if >= MaxNodes

### `IsNodeConnected`

```cpp
bool IsNodeConnected(u32 node_id) const
```

Check if a node is connected.

Used before attempting to route data to a node.

**Parameters**

- `node_id` — Node ID to check
- `node_id` — Node ID to check

**Returns:** true if connected

### `GetNodeIp`

```cpp
u32 GetNodeIp(u32 node_id) const
```

Get node's IPv4 address.

Returns the IPv4 address for routing packets to this node.

**Parameters**

- `node_id` — Node ID
- `node_id` — Node ID

**Returns:** IPv4 address (0 if not found)

### `GetConnectedCount`

```cpp
size_t GetConnectedCount() const
```

Get number of connected nodes.

Counts all nodes marked as connected. Used for statistics and to determine broadcast target count.

**Returns:** Connected node count

### `Clear`

```cpp
void Clear()
```

Clear all nodes.

Resets the mapper to initial state. Called when: - Finalize() is called - CloseStation() or CloseAccessPoint() is called - Network connection is lost

### `UpdateFromNetworkInfo`

```cpp
void UpdateFromNetworkInfo(const NetworkInfo &info)
```

Update from NetworkInfo structure.

Synchronizes the node map with the NetworkInfo received from the server. This replaces all existing node data.

Mapping- NetworkInfo.ldn.nodes[i].nodeId → m_nodes index - NetworkInfo.ldn.nodes[i].ipv4Address → m_nodes[].ipv4_address - NetworkInfo.ldn.nodes[i].isConnected → m_nodes[].is_connected

**Parameters**

- `info` — Network info containing node list
- `info` — Network info containing node list

### `ShouldRouteToNode`

```cpp
bool ShouldRouteToNode(u32 dest_node_id, u32 source_node_id, u32 target_node_id) const
```

Check if packet should be routed to a specific node.

Determines whether a proxy data packet should be forwarded to a particular node based on the packet's destination and routing rules.

Routing Rules
Broadcast (dest_node_id == BroadcastNodeId)- Route to ALL connected nodes EXCEPT the source node - Prevents echo back to sender

Unicast (specific dest_node_id)- Route ONLY to the destination node - Destination must be connected

**Parameters**

- `dest_node_id` — Destination node ID from packet (or BroadcastNodeId)
- `source_node_id` — Source node ID from packet
- `target_node_id` — Node to check for routing
- `dest_node_id` — Destination from packet header (or BroadcastNodeId for broadcast)
- `source_node_id` — Source from packet header (used to avoid echo)
- `target_node_id` — The node we're considering routing to

**Returns:** true if packet should be sent to target_node_id

### `GetLocalNodeId`

```cpp
u8 GetLocalNodeId() const
```

Get local node ID (this client's node).

**Returns:** Local node ID (0xFF if not set)

### `SetLocalNodeId`

```cpp
void SetLocalNodeId(u8 node_id)
```

Set local node ID.

**Parameters**

- `node_id` — Local node ID

## struct `ams::mitm::ldn::LdnNodeMapper::NodeEntry`

Node entry containing connection info.

### `node_id`

```cpp
u32 node_id
```

Node ID (0-7).

### `ipv4_address`

```cpp
u32 ipv4_address
```

IPv4 address (network byte order).

### `is_connected`

```cpp
bool is_connected
```

Connection status.
