# `sysmodule/source/p2p/upnp_port_mapper.hpp`

UPnP Port Mapper - NAT Traversal for P2P Connections.

This file defines the UpnpPortMapper class which handles UPnP IGD (Internet Gateway Device) discovery and port mapping for P2P connections.

PurposeWhen hosting a P2P game session, the Switch needs to be reachable from the internet. UPnP allows automatic port forwarding on compatible routers.

Usageauto& mapper = UpnpPortMapper::GetInstance(); // Discover UPnP gateway (blocking, ~2.5s timeout) if (mapper.Discover()) { // Open port for P2P server if (mapper.AddPortMapping(39990, 39990, "ryu_ldn_nx P2P")) { // Port is now forwarded char external_ip[16]; mapper.GetExternalIPAddress(external_ip, sizeof(external_ip)); } } // Cleanup when done mapper.DeletePortMapping(39990);

Ryujinx CompatibilityConstants and behavior match Ryujinx's Open.NAT implementation: - Port range: 39990-39999 - Lease duration: 60 seconds - Lease renewal: every 50 seconds - Discovery timeout: 2500ms

**Copyright:** Copyright (c) 2026 ryu_ldn_nx contributors @license GPL-2.0-or-later

## class `ams::mitm::p2p::UpnpPortMapper`

UPnP Port Mapper.

Manages UPnP IGD discovery and port mapping for P2P connections. This is a singleton class as there's only one network interface.

Thread SafetyAll methods are thread-safe. Discovery and port mapping operations are protected by a mutex.

Error HandlingAll methods return bool indicating success/failure. Detailed error information is logged but not exposed to callers.

### `GetInstance`

```cpp
UpnpPortMapper & GetInstance()
```

Get the singleton instance.

**Returns:** Reference to the global UpnpPortMapper

### `UpnpPortMapper`

```cpp
UpnpPortMapper(const UpnpPortMapper &)=delete
```

Deleted copy constructor.

### `operator=`

```cpp
UpnpPortMapper & operator=(const UpnpPortMapper &)=delete
```

### `Discover`

```cpp
bool Discover()
```

Discover UPnP IGD on the network.

Performs SSDP discovery to find a UPnP-enabled router. This is a blocking operation with a 2.5 second timeout.

**Note:** Thread-safe **Note:** Must be called before any port mapping operations @gdb{tag="P2P:NAT", msg="UPnP discovery initiated"}

**Returns:** true if an IGD was found, false otherwise

### `IsAvailable`

```cpp
bool IsAvailable() const
```

Check if UPnP is available.

**Returns:** true if Discover() succeeded and IGD is available @gdb{tag="P2P:NAT", msg="Checking UPnP availability"}

### `AddPortMapping`

```cpp
bool AddPortMapping(uint16_t internal_port, uint16_t external_port, const char *description, int lease_duration=PORT_LEASE_DURATION)
```

Add a TCP port mapping.

Opens a port on the router, forwarding external traffic to this device.

**Note:** Thread-safe **Note:** Requires Discover() to have succeeded @gdb{tag="P2P:NAT", msg="Adding port mapping"}

**Parameters**

- `internal_port` — Local port to forward to (host byte order)
- `external_port` — External port to open (host byte order)
- `description` — Human-readable description for the mapping
- `lease_duration` — Mapping duration in seconds (0 = permanent)

**Returns:** true if mapping was created, false on error

### `DeletePortMapping`

```cpp
bool DeletePortMapping(uint16_t external_port)
```

Delete a TCP port mapping.

Removes a previously created port mapping.

**Note:** Thread-safe @gdb{tag="P2P:NAT", msg="Deleting port mapping"}

**Parameters**

- `external_port` — External port to close (host byte order)

**Returns:** true if mapping was deleted, false on error

### `RefreshPortMapping`

```cpp
bool RefreshPortMapping(uint16_t internal_port, uint16_t external_port, const char *description)
```

Refresh an existing port mapping lease.

Should be called periodically (every PORT_LEASE_RENEW seconds) to keep the mapping active.

**Parameters**

- `internal_port` — Local port
- `external_port` — External port
- `description` — Description (must match original)

**Returns:** true if lease was refreshed, false on error @gdb{tag="P2P:NAT", msg="Refreshing port mapping"}

### `GetExternalIPAddress`

```cpp
bool GetExternalIPAddress(char *ip_out, size_t ip_len)
```

Get the external (public) IP address.

**Note:** Thread-safe @gdb{tag="P2P:NAT", msg="Getting external IP"}

**Parameters**

- `ip_out` — Buffer to receive IP address string
- `ip_len` — Size of buffer (should be at least 16 bytes)

**Returns:** true if IP was retrieved, false on error

### `GetLocalIPAddress`

```cpp
bool GetLocalIPAddress(char *ip_out, size_t ip_len)
```

Get the local (LAN) IP address.

**Parameters**

- `ip_out` — Buffer to receive IP address string
- `ip_len` — Size of buffer (should be at least 16 bytes)

**Returns:** true if IP was retrieved, false on error @gdb{tag="P2P:NAT", msg="Getting local IP"}

### `GetLocalIPv4`

```cpp
uint32_t GetLocalIPv4() const
```

Get the local IP as a 32-bit value.

**Returns:** Local IP in host byte order, or 0 if not available

### `Cleanup`

```cpp
void Cleanup()
```

Release UPnP resources.

Frees internal UPnP structures. Called automatically on destruction but can be called manually to release resources early.

**Note:** Thread-safe @gdb{tag="P2P:NAT", msg="UPnP cleanup"}
