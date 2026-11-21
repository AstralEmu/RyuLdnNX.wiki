# `sysmodule/source/bsd/bsd_mitm_service.hpp`

BSD MITM Service - Main service class for bsd:u interception.

This service intercepts calls to the Nintendo bsd:u service to detect and proxy LDN traffic through the RyuLdn server.

How It Works1. All BSD calls are intercepted 2. For sockets that don't target LDN addresses, calls are forwarded to the real bsd:u service transparently 3. For sockets that bind/connect to LDN addresses (10.114.x.x), we track them as "proxy sockets" 4. Send/Recv on proxy sockets are routed through ProxyData packets instead of real network traffic

**Copyright:** Copyright (c) 2026 ryu_ldn_nx contributors @license GPL-2.0-or-later

## class `ams::mitm::bsd::BsdMitmService`

BSD MITM Service implementation.

This class implements the bsd:u MITM service. It forwards most calls to the real service but intercepts and proxies LDN-related socket operations.

### `BsdMitmService`

```cpp
BsdMitmService(std::shared_ptr<::Service > &&s, const sm::MitmProcessInfo &c)
```

Constructor.

Construct BSD MITM service for a client process.

Called by Atmosphere's server manager when a process opens bsd:u and ShouldMitm() returns true.

Forward ServiceThe `s` parameter is a shared_ptr to a Service structure that represents an open session to the real bsd:u service. This is stored in the inherited `m_forward_service` member and used for all forwarding calls via `serviceMitmDispatch*` macros.

Client TrackingWe store the client's PID for logging and future socket tracking. Each client process gets its own BsdMitmService instance with its own forward service session.

**Parameters**

- `s` — Shared pointer to the original service
- `c` — MITM process info for the client @gdb{tag="BSD:LIFECYCLE", msg="Constructor: program_id=0x%lx, pid=%lu", args="$x2, $x1"}
- `s` — Shared pointer to the original bsd:u service session
- `c` — Process information for the client (PID, program ID, etc.)

### `~BsdMitmService`

```cpp
~BsdMitmService()
```

Destructor - cleanup tracked sockets.

Destroy BSD MITM service.

@gdb{tag="BSD:LIFECYCLE", msg="Destructor"}

Called when the client process closes its bsd:u session or terminates. The forward_service session is automatically closed by the shared_ptr.

Future Cleanup (Story 8.4)When socket tracking is implemented, this destructor will cleanup all tracked sockets for this client to prevent resource leaks.

### `RegisterClient`

```cpp
Result RegisterClient(sf::Out< u64 > out_result, const ryu_ldn::bsd::LibraryConfigData &config, const sf::ClientProcessId &client_pid, u64 tmem_size, sf::CopyHandle &&transfer_memory)
```

Register a BSD client with this MITM session.

Initialize BSD socket library for a client (Command 0).

Forwards to the real bsd:u RegisterClient and records the client's transfer memory + configuration so subsequent socket calls can be scoped to this process. Sessions that skip this call are moved to the abandoned list (see CleanupAbandonedServices).

First command called by games to initialize the socket library. This sets up buffer sizes and transfer memory for socket operations.

IPC Interface (from switchbrew)Input: [4] u32 config_size (should be 0x20 for LibraryConfigData) [0x21] Type-0x21 buffer (config data, auto-select) [0xA] Copy handle (transfer memory) ClientProcessId Output: [4] s32 errno (0 = success)

Transfer MemoryThe transfer_memory handle is a shared memory region used for socket buffers. We must forward it to the real service as a copy handle.

**Parameters**

- `out_result` — Output result code from the real service
- `config` — Library-side BSD configuration (version, flags)
- `client_pid` — Client process ID supplied by the framework
- `tmem_size` — Size of the client's transfer memory region
- `transfer_memory` — Handle to the client transfer memory
- `out_errno` — BSD errno on failure (0 on success)
- `config_size` — Size of config buffer (0x20 for LibraryConfigData)
- `config` — LibraryConfigData with socket buffer settings
- `client_pid` — Client's process ID
- `transfer_memory` — Handle to transfer memory for buffers

**Returns:** Result code @gdb{tag="BSD:LIFECYCLE", msg="RegisterClient: config_size=%u", args="$x2"}

### `StartMonitoring`

```cpp
Result StartMonitoring(sf::Out< s32 > out_errno, u64 pid)
```

Start monitoring a client process.

Start socket monitoring (Command 1).

Forwards to the real bsd:u StartMonitoring call. Used by the BSD service to track per-process resource usage. Marked with the LIFECYCLE tag because it is part of session bring-up.

Starts monitoring socket activity for a process.

IPC InterfaceInput: [8] u64 pid Output: [4] s32 errno

**Parameters**

- `out_errno` — Output errno value from the real service
- `pid` — Process ID to monitor
- `out_errno` — BSD errno on failure
- `pid` — Process ID to monitor

**Returns:** Result code @gdb{tag="BSD:LIFECYCLE", msg="StartMonitoring: pid=%lu", args="$x2"}

### `Socket`

```cpp
Result Socket(sf::Out< s32 > out_errno, sf::Out< s32 > out_fd, s32 domain, s32 type, s32 protocol)
```

Create a new socket.

Create a new socket (Command 2).

Forwards to the real bsd:u Socket. The returned file descriptor is tracked by ProxySocketManager only if a subsequent bind/connect targets the LDN subnet (10.114.x.x); otherwise it behaves exactly like a normal BSD socket.

Creates a new socket and returns its file descriptor. This is the primary entry point for socket creation.

IPC InterfaceInput: [4] s32 domain (AF_INET=2, AF_INET6=28) [4] s32 type (SOCK_STREAM=1, SOCK_DGRAM=2) [4] s32 protocol (0=auto, TCP=6, UDP=17) Output: [4] s32 errno [4] s32 fd

Socket Tracking (Future Story 8.4)After creating the socket, we'll register it in our tracking table. The socket is initially marked as "normal" and only becomes an LDN proxy socket when it binds/connects to 10.114.x.x.

**Parameters**

- `out_errno` — Output errno (0 on success)
- `out_fd` — Output file descriptor
- `domain` — Address family (AF_INET, etc.)
- `type` — Socket type (SOCK_STREAM, SOCK_DGRAM, etc.)
- `protocol` — Protocol number
- `out_errno` — BSD errno on failure (0 on success)
- `out_fd` — File descriptor for the new socket
- `domain` — Address family (AF_INET=2, AF_INET6=28)
- `type` — Socket type (SOCK_STREAM=1, SOCK_DGRAM=2)
- `protocol` — Protocol (0=default, TCP=6, UDP=17)

**Returns:** Result code @gdb{tag="BSD:SOCKET", msg="Socket: domain=%d type=%d protocol=%d", args="$x3, $x4, $x5"}

### `SocketExempt`

```cpp
Result SocketExempt(sf::Out< s32 > out_errno, sf::Out< s32 > out_fd, s32 domain, s32 type, s32 protocol)
```

Create a new exempt socket.

Create an exempt socket (Command 3).

Sockets created via SocketExempt are not subject to certain BSD resource limits. The MITM layer applies the same LDN-subnet detection logic as for Socket().

Creates a socket exempt from certain restrictions. Same interface and tracking logic as Socket.

IPC InterfaceSame as Socket (Command 2)

**Parameters**

- `out_errno` — Output errno (0 on success)
- `out_fd` — Output file descriptor
- `domain` — Address family
- `type` — Socket type
- `protocol` — Protocol number
- `out_errno` — BSD errno
- `out_fd` — File descriptor
- `domain` — Address family
- `type` — Socket type
- `protocol` — Protocol

**Returns:** Result code @gdb{tag="BSD:SOCKET", msg="SocketExempt: domain=%d type=%d protocol=%d", args="$x3, $x4, $x5"}

### `Open`

```cpp
Result Open(sf::Out< s32 > out_errno, sf::Out< s32 > out_fd, const sf::InBuffer &path)
```

Open a file descriptor by path.

Open a device (Command 4).

Forwards to the real bsd:u Open. Not LDN-specific; included for interface completeness.

Opens a device file. Limited to /dev/bpf on Switch. Not relevant for LDN proxy - just forward transparently.

IPC InterfaceInput: [0x5] Type-A buffer (path string) Output: [4] s32 errno [4] s32 fd

**Parameters**

- `out_errno` — Output errno
- `out_fd` — Output file descriptor
- `path` — Path buffer
- `out_errno` — BSD errno
- `out_fd` — File descriptor
- `path` — Device path

**Returns:** Result code @gdb{tag="BSD:SOCKET", msg="Open"}

### `Select`

```cpp
Result Select(sf::Out< s32 > out_errno, sf::Out< s32 > out_count, s32 nfds, const sf::InAutoSelectBuffer &readfds_in, const sf::InAutoSelectBuffer &writefds_in, const sf::InAutoSelectBuffer &errorfds_in, const sf::InAutoSelectBuffer &timeout, sf::OutAutoSelectBuffer readfds_out, sf::OutAutoSelectBuffer writefds_out, sf::OutAutoSelectBuffer errorfds_out)
```

Monitor multiple file descriptors for readiness.

Wait for socket activity - select (Command 5).

Forwards to the real bsd:u Select. Proxy sockets participate in select normally — the receive thread signals readiness when ProxyData packets arrive for them.

Waits for activity on multiple sockets.

IPC InterfaceInput: [4] s32 nfds [0x21] Type-0x21 buffer (readfds, auto-select) [0x21] Type-0x21 buffer (writefds, auto-select) [0x21] Type-0x21 buffer (errorfds, auto-select) [0x21] Type-0x21 buffer (timeout, auto-select) Output: [4] s32 errno [4] s32 count [0x22] Type-0x22 buffer (readfds, auto-select) [0x22] Type-0x22 buffer (writefds, auto-select) [0x22] Type-0x22 buffer (errorfds, auto-select)

**Parameters**

- `out_errno` — Output errno
- `out_count` — Output number of ready descriptors
- `nfds` — Number of descriptors in the sets
- `readfds_in` — Input read set
- `writefds_in` — Input write set
- `errorfds_in` — Input error set
- `timeout` — Timeout value
- `readfds_out` — Output read set
- `writefds_out` — Output write set
- `errorfds_out` — Output error set
- `out_errno` — BSD errno
- `out_count` — Number of ready sockets
- `nfds` — Highest fd + 1
- `readfds_in` — Sockets to check for reading
- `writefds_in` — Sockets to check for writing
- `errorfds_in` — Sockets to check for errors
- `timeout` — Timeout
- `readfds_out` — Ready for reading
- `writefds_out` — Ready for writing
- `errorfds_out` — Have errors

**Returns:** Result code @gdb{tag="BSD:CONFIG", msg="Select: nfds=%d", args="$x3"}

### `Poll`

```cpp
Result Poll(sf::Out< s32 > out_errno, sf::Out< s32 > out_count, const sf::InAutoSelectBuffer &fds_in, sf::OutAutoSelectBuffer fds_out, s32 nfds, s32 timeout)
```

Poll file descriptors for readiness.

Wait for socket activity - poll (Command 6).

Forwards to the real bsd:u Poll. Proxy sockets are signalled by the receive thread when matching ProxyData packets arrive.

IPC InterfaceInput: [4] s32 nfds [4] s32 timeout [0x21] Type-0x21 buffer (pollfd array, auto-select) Output: [4] s32 errno [4] s32 count [0x22] Type-0x22 buffer (pollfd array with revents, auto-select)

**Parameters**

- `out_errno` — Output errno
- `out_count` — Output number of ready descriptors
- `fds_in` — Input pollfd array
- `fds_out` — Output pollfd array
- `nfds` — Number of pollfd entries
- `timeout` — Timeout in milliseconds (-1 = infinite)
- `out_errno` — BSD errno
- `out_count` — Number of ready sockets
- `fds_in` — Array of PollFd structures
- `fds_out` — Updated PollFd array with revents
- `nfds` — Number of file descriptors
- `timeout` — Timeout in milliseconds

**Returns:** Result code @gdb{tag="BSD:CONFIG", msg="Poll: nfds=%d timeout=%d", args="$x4, $x5"}

### `Sysctl`

```cpp
Result Sysctl(sf::Out< s32 > out_errno, const sf::InBuffer &name, const sf::InBuffer &old_val_in, sf::OutBuffer old_val_out, const sf::InBuffer &new_val)
```

Query or set kernel sysctl values.

System control (Command 7).

Forwards to the real bsd:u Sysctl. Not LDN-specific; included for interface completeness.

IPC InterfaceInput: [0x5] Type-A buffer (name) [0x5] Type-A buffer (old_val) [0x5] Type-A buffer (new_val) Output: [4] s32 errno [0x6] Type-B buffer (old_val)

**Parameters**

- `out_errno` — Output errno
- `name` — MIB name buffer
- `old_val_in` — Input old value buffer
- `old_val_out` — Output old value buffer
- `new_val` — New value buffer
- `out_errno` — BSD errno
- `name` — Sysctl name
- `old_val_in` — Old value buffer
- `old_val_out` — Current value
- `new_val` — New value to set

**Returns:** Result code @gdb{tag="BSD:CONFIG", msg="Sysctl"}

### `Recv`

```cpp
Result Recv(sf::Out< s32 > out_errno, sf::Out< s32 > out_size, s32 fd, s32 flags, sf::OutAutoSelectBuffer buffer)
```

Receive data on a socket.

Receive data from connected socket (Command 8).

For proxy sockets, returns data delivered by the receive thread from ProxyData packets. For regular sockets, forwards to the real bsd:u Recv.

Receives data from a connected socket.

IPC InterfaceInput: [4] s32 fd [4] s32 flags Output: [4] s32 errno [4] s32 size [0x22] Type-0x22 buffer (data, auto-select)

LDN Proxy (Future Story 8.6)For LDN sockets: - Check ProxyData queue for incoming data - If data available: copy to buffer, return size - If non-blocking and no data: errno=EAGAIN - If blocking: wait for data

**Parameters**

- `out_errno` — Output errno
- `out_size` — Output number of bytes received
- `fd` — File descriptor
- `flags` — Recv flags (MSG_DONTWAIT, etc.)
- `buffer` — Output receive buffer
- `out_errno` — BSD errno
- `out_size` — Bytes received
- `fd` — Socket file descriptor
- `flags` — Recv flags
- `buffer` — Buffer to receive into

**Returns:** Result code @gdb{tag="BSD:DATA", msg="Recv: fd=%d flags=%d", args="$x3, $x4"}

### `RecvFrom`

```cpp
Result RecvFrom(sf::Out< s32 > out_ret, sf::Out< s32 > out_errno, sf::Out< u32 > out_addrlen, s32 fd, s32 flags, sf::OutAutoSelectBuffer buffer, sf::OutAutoSelectBuffer addr_out)
```

Receive data on a socket and capture the source address.

Receive data with source address (Command 9).

For proxy sockets, the source address is synthesized from the ProxyData header (originating peer IP/port).

Receives data and the source address (used for UDP).

IPC InterfaceInput: [4] s32 fd [4] s32 flags Output: [4] s32 errno [4] s32 size [0x22] Type-0x22 buffer (data, auto-select) [0x22] Type-0x22 buffer (sockaddr, auto-select)

**Parameters**

- `out_ret` — Output return value (bytes received or -1)
- `out_errno` — Output errno
- `out_addrlen` — Output source address length
- `fd` — File descriptor
- `flags` — Recv flags
- `buffer` — Output receive buffer
- `addr_out` — Output source address
- `out_errno` — BSD errno
- `out_size` — Bytes received
- `fd` — Socket file descriptor
- `flags` — Recv flags
- `buffer` — Data buffer
- `addr_out` — Source address

**Returns:** Result code @gdb{tag="BSD:DATA", msg="RecvFrom: fd=%d flags=%d", args="$x3, $x4"}

### `Send`

```cpp
Result Send(sf::Out< s32 > out_errno, sf::Out< s32 > out_size, s32 fd, s32 flags, const sf::InAutoSelectBuffer &buffer)
```

Send data on a socket.

Send data to connected socket (Command 10).

For proxy sockets, the payload is wrapped in a ProxyData packet and tunneled through the RyuLdn TCP connection instead of going out on the real network.

Sends data to a connected socket.

IPC InterfaceInput: [4] s32 fd [4] s32 flags [0x21] Type-0x21 buffer (data, auto-select) Output: [4] s32 errno [4] s32 size (bytes sent)

LDN Proxy (Future Story 8.6)For LDN sockets, instead of sending to real network: 1. Wrap data in ProxyData packet with addresses 2. Send via RyuLdn server connection 3. Return data size as if sent

**Parameters**

- `out_errno` — Output errno
- `out_size` — Output number of bytes sent
- `fd` — File descriptor
- `flags` — Send flags
- `buffer` — Input send buffer
- `out_errno` — BSD errno
- `out_size` — Bytes sent
- `fd` — Socket file descriptor
- `flags` — Send flags (MSG_DONTWAIT, etc.)
- `buffer` — Data to send

**Returns:** Result code @gdb{tag="BSD:DATA", msg="Send: fd=%d flags=%d", args="$x3, $x4"}

### `SendTo`

```cpp
Result SendTo(sf::Out< s32 > out_errno, sf::Out< s32 > out_size, s32 fd, s32 flags, const sf::InAutoSelectBuffer &buffer, const sf::InAutoSelectBuffer &addr)
```

Send data to a specific destination address.

Send data to specific address (Command 11).

For proxy sockets, the destination address from `addr` is encoded in the ProxyData header so the Ryujinx server can route the packet to the correct peer. Broadcast destinations are delivered to all matching proxy sockets on the receiving side (PIA mesh discovery).

Sends data to a specific address (used for UDP).

IPC InterfaceInput: [4] s32 fd [4] s32 flags [0x21] Type-0x21 buffer (data, auto-select) [0x21] Type-0x21 buffer (sockaddr, auto-select) Output: [4] s32 errno [4] s32 size

LDN Proxy (Future Story 8.6)If destination address is 10.114.x.x: - Create ProxyData packet with src/dst addresses - Send via RyuLdn server - Return data size as if sent

**Parameters**

- `out_errno` — Output errno
- `out_size` — Output number of bytes sent
- `fd` — File descriptor
- `flags` — Send flags
- `buffer` — Input send buffer
- `addr` — Destination address
- `out_errno` — BSD errno
- `out_size` — Bytes sent
- `fd` — Socket file descriptor
- `flags` — Send flags
- `buffer` — Data to send
- `addr` — Destination address

**Returns:** Result code @gdb{tag="BSD:DATA", msg="SendTo: fd=%d flags=%d", args="$x3, $x4"}

### `Accept`

```cpp
Result Accept(sf::Out< s32 > out_errno, sf::Out< s32 > out_fd, s32 fd, sf::OutAutoSelectBuffer addr_out)
```

Accept an incoming connection on a listening socket.

Accept incoming connection (Command 12).

Forwards to the real bsd:u Accept. Proxy sockets rarely use Accept (PIA traffic is UDP), but TCP proxy sockets may.

Accepts a connection on a listening socket.

IPC InterfaceInput: [4] s32 fd Output: [4] s32 errno [4] s32 new_fd [0x22] Type-0x22 buffer (sockaddr, auto-select)

**Parameters**

- `out_errno` — Output errno
- `out_fd` — Output accepted file descriptor
- `fd` — Listening socket file descriptor
- `addr_out` — Output peer address
- `out_errno` — BSD errno
- `out_fd` — New socket for accepted connection
- `fd` — Listening socket
- `addr_out` — Remote address of connector

**Returns:** Result code @gdb{tag="BSD:CONNECT", msg="Accept: fd=%d", args="$x3"}

### `Bind`

```cpp
Result Bind(sf::Out< s32 > out_errno, s32 fd, const sf::InAutoSelectBuffer &addr)
```

Bind a socket to a local address.

Bind socket to local address (Command 13).

If the bind address is in the LDN subnet (10.114.x.x), the socket is registered with ProxySocketManager and subsequent send/recv calls on this fd are tunneled through ProxyData. Otherwise the call is forwarded to the real bsd:u Bind.

Binds a socket to a local address for listening or sending.

IPC InterfaceInput: [4] s32 fd [0x21] Type-0x21 buffer (sockaddr, auto-select) Output: [4] s32 errno

LDN Detection (Future Story 8.5)If the address is in 10.114.0.0/16, this socket becomes an LDN proxy: - Mark socket as LDN in tracking table - Store local address for later use - Return success WITHOUT calling real bind (virtual binding)

**Parameters**

- `out_errno` — Output errno
- `fd` — File descriptor
- `addr` — Local address to bind to
- `out_errno` — BSD errno
- `fd` — Socket file descriptor
- `addr` — Address to bind (SockAddrIn for IPv4)

**Returns:** Result code @gdb{tag="BSD:CONNECT", msg="Bind: fd=%d", args="$x2"}

### `Connect`

```cpp
Result Connect(sf::Out< s32 > out_errno, s32 fd, const sf::InAutoSelectBuffer &addr)
```

Connect a socket to a remote address.

Connect socket to remote address (Command 14).

If the destination is in the LDN subnet (10.114.x.x), the socket is tracked as a proxy socket and the connect is satisfied locally — the actual tunneling happens via ProxyData over the RyuLdn TCP connection. Otherwise the call is forwarded to the real bsd:u Connect.

Connects a socket to a remote address for communication.

IPC InterfaceInput: [4] s32 fd [0x21] Type-0x21 buffer (sockaddr, auto-select) Output: [4] s32 errno

LDN Detection (Future Story 8.5)If the address is in 10.114.0.0/16, this socket becomes an LDN proxy: - Mark socket as LDN in tracking table - Store peer address for ProxyData packets - Return success WITHOUT calling real connect (virtual connection)

**Parameters**

- `out_errno` — Output errno
- `fd` — File descriptor
- `addr` — Destination address
- `out_errno` — BSD errno
- `fd` — Socket file descriptor
- `addr` — Remote address to connect to

**Returns:** Result code @gdb{tag="BSD:CONNECT", msg="Connect: fd=%d", args="$x2"}

### `GetPeerName`

```cpp
Result GetPeerName(sf::Out< s32 > out_errno, s32 fd, sf::OutAutoSelectBuffer addr_out)
```

Get the address of the peer connected to a socket.

Get peer address (Command 15).

For proxy sockets, returns the synthesized peer address from the ProxyData / ExternalProxy state. For regular sockets, forwards to the real bsd:u GetPeerName.

Gets the address of the connected peer.

IPC InterfaceInput: [4] s32 fd Output: [4] s32 errno [0x22] Type-0x22 buffer (sockaddr, auto-select)

**Parameters**

- `out_errno` — Output errno
- `fd` — File descriptor
- `addr_out` — Output peer address
- `out_errno` — BSD errno
- `fd` — Socket file descriptor
- `addr_out` — Peer address buffer

**Returns:** Result code @gdb{tag="BSD:CONNECT", msg="GetPeerName: fd=%d", args="$x2"}

### `GetSockName`

```cpp
Result GetSockName(sf::Out< s32 > out_errno, s32 fd, sf::OutAutoSelectBuffer addr_out)
```

Get the local address bound to a socket.

Get local address (Command 16).

For proxy sockets, returns the virtual LDN address assigned by GetIpv4Address. For regular sockets, forwards to the real bsd:u GetSockName.

Gets the local address of a socket.

IPC InterfaceSame as GetPeerName

**Parameters**

- `out_errno` — Output errno
- `fd` — File descriptor
- `addr_out` — Output local address
- `out_errno` — BSD errno
- `fd` — Socket file descriptor
- `addr_out` — Local address buffer

**Returns:** Result code @gdb{tag="BSD:CONNECT", msg="GetSockName: fd=%d", args="$x2"}

### `GetSockOpt`

```cpp
Result GetSockOpt(sf::Out< s32 > out_errno, s32 fd, s32 level, s32 optname, sf::OutAutoSelectBuffer optval)
```

Retrieve a socket option value.

Get socket option (Command 17).

Forwards to the real bsd:u GetSockOpt. Proxy sockets report the same options as regular sockets for compatibility with game code that queries SO_ERROR etc.

IPC InterfaceInput: [4] s32 fd [4] s32 level [4] s32 optname Output: [4] s32 errno [0x22] Type-0x22 buffer (optval, auto-select)

**Parameters**

- `out_errno` — Output errno
- `fd` — File descriptor
- `level` — Protocol level (SOL_SOCKET, IPPROTO_*)
- `optname` — Option name
- `optval` — Output option value buffer
- `out_errno` — BSD errno
- `fd` — Socket file descriptor
- `level` — Option level
- `optname` — Option name
- `optval` — Option value

**Returns:** Result code @gdb{tag="BSD:CONFIG", msg="GetSockOpt: fd=%d level=%d optname=%d", args="$x2, $x3, $x4"}

### `Listen`

```cpp
Result Listen(sf::Out< s32 > out_errno, s32 fd, s32 backlog)
```

Mark a socket as accepting incoming connections.

Mark socket as listening (Command 18).

Forwards to the real bsd:u Listen. Rarely used by PIA (UDP) but included for TCP proxy sockets.

IPC InterfaceInput: [4] s32 fd [4] s32 backlog Output: [4] s32 errno

**Parameters**

- `out_errno` — Output errno
- `fd` — File descriptor
- `backlog` — Maximum queue length for pending connections
- `out_errno` — BSD errno
- `fd` — Socket file descriptor
- `backlog` — Connection queue size

**Returns:** Result code @gdb{tag="BSD:CONNECT", msg="Listen: fd=%d backlog=%d", args="$x2, $x3"}

### `Ioctl`

```cpp
Result Ioctl(sf::Out< s32 > out_errno, sf::Out< s32 > out_result, s32 fd, u32 request, u32 bufcount, const sf::InAutoSelectBuffer &buf_in, sf::OutAutoSelectBuffer buf_out)
```

Perform an ioctl on a socket.

I/O control (Command 19).

Forwards to the real bsd:u Ioctl. Used by game code for interface configuration queries (SIOCGIFADDR, etc.).

IPC InterfaceInput: [4] s32 fd [4] u32 request [4] u32 bufcount [0x21] Type-0x21 buffer (auto-select) Output: [4] s32 errno [4] s32 result [0x22] Type-0x22 buffer (auto-select)

**Parameters**

- `out_errno` — Output errno
- `out_result` — Output ioctl return value
- `fd` — File descriptor
- `request` — ioctl request code
- `bufcount` — Number of buffer pairs
- `buf_in` — Input buffer
- `buf_out` — Output buffer
- `out_errno` — BSD errno
- `out_result` — Ioctl result
- `fd` — Socket file descriptor
- `request` — Ioctl request code
- `bufcount` — Number of buffers
- `buf_in` — Input buffer
- `buf_out` — Output buffer

**Returns:** Result code @gdb{tag="BSD:CONFIG", msg="Ioctl: fd=%d request=0x%x", args="$x3, $x4"}

### `Fcntl`

```cpp
Result Fcntl(sf::Out< s32 > out_errno, sf::Out< s32 > out_result, s32 fd, s32 cmd, s32 arg)
```

Perform a fcntl operation on a socket.

File control (Command 20).

Forwards to the real bsd:u Fcntl. Commonly used by game code to set O_NONBLOCK on game sockets.

IPC InterfaceInput: [4] s32 fd [4] s32 cmd [4] s32 arg Output: [4] s32 errno [4] s32 result

**Parameters**

- `out_errno` — Output errno
- `out_result` — Output fcntl return value
- `fd` — File descriptor
- `cmd` — fcntl command
- `arg` — Command argument
- `out_errno` — BSD errno
- `out_result` — Fcntl result
- `fd` — Socket file descriptor
- `cmd` — Fcntl command
- `arg` — Argument

**Returns:** Result code @gdb{tag="BSD:CONFIG", msg="Fcntl: fd=%d cmd=%d arg=%d", args="$x3, $x4, $x5"}

### `SetSockOpt`

```cpp
Result SetSockOpt(sf::Out< s32 > out_errno, s32 fd, s32 level, s32 optname, const sf::InAutoSelectBuffer &optval)
```

Set a socket option.

Set socket option (Command 21).

Forwards to the real bsd:u SetSockOpt. Some options (e.g. IP_MULTICAST_TTL, IP_ADD_MEMBERSHIP) are blocked by bsd:u with EPERM; the P2P subsystem uses bsd:s for those instead.

IPC InterfaceInput: [4] s32 fd [4] s32 level [4] s32 optname [0x21] Type-0x21 buffer (optval, auto-select) Output: [4] s32 errno

**Parameters**

- `out_errno` — Output errno
- `fd` — File descriptor
- `level` — Protocol level (SOL_SOCKET, IPPROTO_*)
- `optname` — Option name
- `optval` — Input option value buffer
- `out_errno` — BSD errno
- `fd` — Socket file descriptor
- `level` — Option level
- `optname` — Option name
- `optval` — Option value

**Returns:** Result code @gdb{tag="BSD:CONFIG", msg="SetSockOpt: fd=%d level=%d optname=%d", args="$x2, $x3, $x4"}

### `Shutdown`

```cpp
Result Shutdown(sf::Out< s32 > out_errno, s32 fd, s32 how)
```

Shut down part of a full-duplex connection.

Shutdown socket I/O (Command 22).

For proxy sockets, flushes pending ProxyData and unregisters the socket from ProxySocketManager before signalling shutdown. For regular sockets, forwards to the real bsd:u Shutdown.

IPC InterfaceInput: [4] s32 fd [4] s32 how Output: [4] s32 errno

**Parameters**

- `out_errno` — Output errno
- `fd` — File descriptor
- `how` — Direction to shut down (SHUT_RD / SHUT_WR / SHUT_RDWR)
- `out_errno` — BSD errno
- `fd` — Socket file descriptor
- `how` — Shutdown direction

**Returns:** Result code @gdb{tag="BSD:CONNECT", msg="Shutdown: fd=%d how=%d", args="$x2, $x3"}

### `ShutdownAllSockets`

```cpp
Result ShutdownAllSockets(sf::Out< s32 > out_errno, u64 pid, s32 how)
```

Shut down all sockets owned by a process.

Shutdown all sockets for a process (Command 23).

Forwards to the real bsd:u ShutdownAllSockets. Called by the game on exit; the MITM layer also cleans up any proxy sockets owned by the terminating process.

IPC InterfaceInput: [8] u64 pid [4] s32 how Output: [4] s32 errno

**Parameters**

- `out_errno` — Output errno
- `pid` — Process ID whose sockets should be closed
- `how` — Direction to shut down
- `out_errno` — BSD errno
- `pid` — Process ID
- `how` — Shutdown direction

**Returns:** Result code @gdb{tag="BSD:CONNECT", msg="ShutdownAllSockets: pid=%lu how=%d", args="$x2, $x3"}

### `Write`

```cpp
Result Write(sf::Out< s32 > out_errno, sf::Out< s32 > out_size, s32 fd, const sf::InAutoSelectBuffer &buffer)
```

Write data to a socket (BSD write path).

Write to socket (Command 24).

For proxy sockets, the payload is wrapped in a ProxyData packet and tunneled through the RyuLdn TCP connection. Equivalent to Send() with no flags.

Equivalent to Send with no flags.

IPC InterfaceInput: [4] s32 fd [0x21] Type-0x21 buffer (data, auto-select) Output: [4] s32 errno [4] s32 size

**Parameters**

- `out_errno` — Output errno
- `out_size` — Output number of bytes written
- `fd` — File descriptor
- `buffer` — Input buffer
- `out_errno` — BSD errno
- `out_size` — Bytes written
- `fd` — Socket file descriptor
- `buffer` — Data to write

**Returns:** Result code @gdb{tag="BSD:DATA", msg="Write: fd=%d", args="$x3"}

### `Read`

```cpp
Result Read(sf::Out< s32 > out_errno, sf::Out< s32 > out_size, s32 fd, sf::OutAutoSelectBuffer buffer)
```

Read data from a socket (BSD read path).

Read from socket (Command 25).

For proxy sockets, returns data delivered by the receive thread from ProxyData packets. Equivalent to Recv() with no flags.

Equivalent to Recv with no flags.

IPC InterfaceInput: [4] s32 fd Output: [4] s32 errno [4] s32 size [0x22] Type-0x22 buffer (data, auto-select)

**Parameters**

- `out_errno` — Output errno
- `out_size` — Output number of bytes read
- `fd` — File descriptor
- `buffer` — Output read buffer
- `out_errno` — BSD errno
- `out_size` — Bytes read
- `fd` — Socket file descriptor
- `buffer` — Buffer to read into

**Returns:** Result code @gdb{tag="BSD:DATA", msg="Read: fd=%d", args="$x3"}

### `Close`

```cpp
Result Close(sf::Out< s32 > out_errno, s32 fd)
```

Close a socket.

Close a socket (Command 26).

For proxy sockets, unregisters the socket from ProxySocketManager and flushes any pending ProxyData before forwarding the close to the real bsd:u Close.

Closes a socket and releases its resources.

IPC InterfaceInput: [4] s32 fd Output: [4] s32 errno

Socket Cleanup (Future Story 8.4)When socket tracking is implemented, we'll remove the socket from our tracking table before forwarding the close.

**Parameters**

- `out_errno` — Output errno
- `fd` — File descriptor
- `out_errno` — BSD errno
- `fd` — File descriptor to close

**Returns:** Result code @gdb{tag="BSD:SOCKET", msg="Close: fd=%d", args="$x2"}

### `DuplicateSocket`

```cpp
Result DuplicateSocket(sf::Out< s32 > out_errno, sf::Out< s32 > out_fd, s32 fd, u64 target_pid)
```

Duplicate a socket file descriptor to another process.

Duplicate socket for another process (Command 27).

Forwards to the real bsd:u DuplicateSocket. Used when a game transfers socket ownership between processes.

Duplicates a socket for use by another process.

IPC InterfaceInput: [4] s32 fd [8] u64 target_pid Output: [4] s32 errno [4] s32 new_fd

**Parameters**

- `out_errno` — Output errno
- `out_fd` — Output duplicated file descriptor
- `fd` — Source file descriptor
- `target_pid` — Target process ID
- `out_errno` — BSD errno
- `out_fd` — New file descriptor
- `fd` — Socket to duplicate
- `target_pid` — Target process ID

**Returns:** Result code @gdb{tag="BSD:SOCKET", msg="DuplicateSocket: fd=%d target_pid=%lu", args="$x3, $x4"}

### `GetResourceStatistics`

```cpp
Result GetResourceStatistics(sf::Out< s32 > out_errno, sf::OutBuffer out_stats, u64 pid)
```

Retrieve resource statistics for a process.

Forwards to the real bsd:u GetResourceStatistics. Not LDN-specific; included for interface completeness.

**Parameters**

- `out_errno` — Output errno
- `out_stats` — Output statistics buffer
- `pid` — Process ID to query

**Returns:** Result code

### `RecvMMsg`

```cpp
Result RecvMMsg(sf::Out< s32 > out_errno, sf::Out< s32 > out_count, s32 fd, s32 vlen, s32 flags, s32 timeout, sf::OutAutoSelectBuffer out_data)
```

Receive multiple messages in a single call (recvmmsg).

Forwards to the real bsd:u RecvMMsg. Batches multiple RecvFrom operations for throughput-sensitive code.

**Parameters**

- `out_errno` — Output errno
- `out_count` — Output number of messages received
- `fd` — File descriptor
- `vlen` — Maximum number of messages
- `flags` — Recv flags
- `timeout` — Timeout in milliseconds
- `out_data` — Output message buffer

**Returns:** Result code

### `SendMMsg`

```cpp
Result SendMMsg(sf::Out< s32 > out_errno, sf::Out< s32 > out_count, s32 fd, s32 vlen, s32 flags, const sf::InAutoSelectBuffer &in_data)
```

Send multiple messages in a single call (sendmmsg).

Forwards to the real bsd:u SendMMsg. Batches multiple SendTo operations for throughput-sensitive code.

**Parameters**

- `out_errno` — Output errno
- `out_count` — Output number of messages sent
- `fd` — File descriptor
- `vlen` — Maximum number of messages
- `flags` — Send flags
- `in_data` — Input message buffer

**Returns:** Result code

### `EventFd`

```cpp
Result EventFd(sf::Out< s32 > out_errno, sf::Out< s32 > out_fd, u64 initval, s32 flags)
```

Create an event file descriptor (eventfd).

Forwards to the real bsd:u EventFd. Used by some game networking stacks for wait/wakeup primitives.

**Parameters**

- `out_errno` — Output errno
- `out_fd` — Output file descriptor
- `initval` — Initial counter value
- `flags` — eventfd flags

**Returns:** Result code

### `RegisterResourceStatisticsName`

```cpp
Result RegisterResourceStatisticsName(sf::Out< s32 > out_errno, u64 pid, const sf::InBuffer &name)
```

Register a name with the resource statistics subsystem.

Forwards to the real bsd:u RegisterResourceStatisticsName. Not LDN-specific; included for interface completeness.

**Parameters**

- `out_errno` — Output errno
- `pid` — Process ID
- `name` — Name buffer to register

**Returns:** Result code

### `RegisterClientShared`

```cpp
Result RegisterClientShared(sf::Out< u64 > out_result, const ryu_ldn::bsd::LibraryConfigData &config, const sf::ClientProcessId &client_pid, u64 tmem_size)
```

Register a BSD client with shared configuration (no transfer memory).

Initialize BSD socket library (shared memory variant) (Command 33).

Variant of RegisterClient used by processes that share BSD configuration with another process. Behaves like RegisterClient except no transfer memory handle is supplied.

Same as RegisterClient but the work-buffer is allocated in the sysmodule's memory instead of using TransferMemory from the client. Available from 10.0.0+.

IPC Interface (from switchbrew)Same input/output as RegisterClient except this doesn't take an input handle. Output: s32 bsd_errno (0 on success)

**Parameters**

- `out_result` — Output result code from the real service
- `config` — Library-side BSD configuration
- `client_pid` — Client process ID supplied by the framework
- `tmem_size` — Size of the shared transfer memory region
- `out_errno` — BSD errno on failure (0 on success)
- `config` — LibraryConfigData with socket buffer settings
- `client_pid` — Client's process ID
- `tmem_size` — Size for work buffer

**Returns:** Result code

### `ShouldMitm`

```cpp
bool ShouldMitm(const sm::MitmProcessInfo &client_info)
```

Determine if we should MITM this process.

Determine if we should MITM a process's BSD calls.

We MITM all processes for now to ensure we catch any LDN traffic. In the future, we could filter by title ID.

Atmosphere calls this for each process that opens bsd:u. If we return true, our MITM service handles all their BSD calls.

StrategyWe intercept BSD sessions from applications that are in the LDN game whitelist (fetched from Ryujinx server at startup).

**Parameters**

- `client_info` — Process information for the client
- `client_info` — Process information (PID, program ID, etc.)

**Returns:** true Always intercept @gdb{tag="BSD:LIFECYCLE", msg="ShouldMitm: program_id=0x%lx", args="$x1"}

### `CleanupAbandonedServices`

```cpp
void CleanupAbandonedServices()
```

Clean up abandoned forward services.

Sessions that never received RegisterClient have their forward_service moved to an abandoned list to prevent system freeze. This function cleans up those services. Should be called when LDN disconnects or when the game process exits.

Sessions that never received RegisterClient have their forward_service moved to an abandoned list to prevent system freeze. This function cleans up those services by closing them safely.

Should be called when LDN disconnects or when the game process exits.
