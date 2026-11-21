# `sysmodule/source/network/socket.hpp`

TCP Socket Wrapper for ryu_ldn_nx.

Provides a platform-agnostic TCP socket interface. - On Switch: Uses libnx BSD sockets - On host: Uses POSIX sockets (for testing)

Reference: Epic 2, Story 2.2

## class `ryu_ldn::network::Socket`

TCP Socket wrapper.

Provides connect/send/recv operations with timeout support. Non-copyable, move-only.

Usage: Socket sock; if (sock.connect("192.168.1.1", 30456, 5000) == SocketResult::Success) { uint8_t data[] = {0x01, 0x02, 0x03}; size_t sent; sock.send(data, sizeof(data), sent); uint8_t buf[256]; size_t received; sock.recv(buf, sizeof(buf), received, 1000); sock.close(); }

### `Socket`

```cpp
Socket()
```

Default constructor - creates invalid socket.

Default constructor - creates an uninitialized socket.

@gdb{tag="NETWORK:STATE_MACHINE", msg="Socket created"}

After construction, the socket is in an invalid state (m_fd == -1). Call connect() to establish a connection, which will create the underlying socket automatically.

### `~Socket`

```cpp
~Socket()
```

Destructor - closes socket if open.

Destructor - ensures socket is properly closed.

@gdb{tag="NETWORK:STATE_MACHINE", msg="Socket destroyed"}

Automatically closes the socket if still open. This ensures no resource leaks even if close() wasn't explicitly called.

### `Socket`

```cpp
Socket(const Socket &)=delete
```

### `operator=`

```cpp
Socket & operator=(const Socket &)=delete
```

### `Socket`

```cpp
Socket(Socket &&other) noexcept
```

Move constructor.

Transfers ownership of the socket from another instance. The source socket becomes invalid after the move.

**Parameters**

- `other` — Socket to move from

### `operator=`

```cpp
Socket & operator=(Socket &&other) noexcept
```

Move assignment operator.

Closes any existing socket, then transfers ownership from the source. The source socket becomes invalid after the move.

**Parameters**

- `other` — Socket to move from

**Returns:** Reference to this socket

### `connect`

```cpp
SocketResult connect(const char *host, uint16_t port, uint32_t timeout_ms=0)
```

Connect to a remote host.

Establishes a TCP connection to the specified host and port. Creates the underlying socket if not already created.

Connection Process1. Resolve hostname to IP address 2. Create socket if needed 3. Set non-blocking mode (if timeout specified) 4. Initiate connection 5. Wait for connection with poll() (if timeout specified) 6. Verify connection succeeded 7. Restore blocking mode

**Note:** If connection fails, the socket is automatically closed **Note:** Recommended timeout: 5000ms (5 seconds) for typical use

**Parameters**

- `host` — Hostname or IP address
- `port` — Port number
- `timeout_ms` — Connection timeout in milliseconds (0 = blocking)
- `host` — IP address (e.g., "ryuldnnx.ddns.net")
- `port` — TCP port number (e.g., 30456)
- `timeout_ms` — Connection timeout in milliseconds (0 = blocking/no timeout)

**Returns:** SocketResult::Success or error @gdb{tag="NETWORK:STATE_MACHINE", msg="Socket connect"}

### `send`

```cpp
SocketResult send(const uint8_t *data, size_t size, size_t &sent)
```

Send data (blocking).

Send data over the socket.

Attempts to send data. May not send all data in one call - check the 'sent' parameter to see how much was actually sent.

**Note:** Use send_all() if you need to send all data reliably **Note:** Uses MSG_NOSIGNAL to prevent SIGPIPE on broken connections

**Parameters**

- `data` — Data to send
- `size` — Size of data
- `sent` — Number of bytes actually sent
- `data` — Pointer to data buffer to send
- `size` — Number of bytes to send
- `sent` — Number of bytes actually sent (may be less than size)

**Returns:** SocketResult::Success or error

### `send_all`

```cpp
SocketResult send_all(const uint8_t *data, size_t size)
```

Send all data (loops until complete or error).

Send all data reliably.

Loops until all data is sent or an error occurs. Handles partial sends and WouldBlock conditions automatically.

**Note:** This function may block for extended periods **Note:** Uses 5 second timeout per send chunk

**Parameters**

- `data` — Data to send
- `size` — Size of data
- `data` — Pointer to data buffer to send
- `size` — Number of bytes to send

**Returns:** SocketResult::Success or error

### `recv`

```cpp
SocketResult recv(uint8_t *buffer, size_t buffer_size, size_t &received, int32_t timeout_ms=0)
```

Receive data (non-blocking or with timeout).

Receive data from the socket.

Attempts to receive data from the socket. Behavior depends on timeout: - timeout_ms > 0: Wait up to timeout_ms for data - timeout_ms == 0: Non-blocking, return immediately - timeout_ms < 0: Blocking, wait indefinitely

**Note:** received may be less than buffer_size (TCP is a stream, not messages)

**Parameters**

- `buffer` — Buffer to receive into
- `buffer_size` — Size of buffer
- `received` — Number of bytes received
- `timeout_ms` — Receive timeout (0 = non-blocking, -1 = blocking)
- `buffer` — Buffer to receive data into
- `buffer_size` — Maximum bytes to receive (size of buffer)
- `received` — Number of bytes actually received
- `timeout_ms` — Receive timeout in milliseconds

**Returns:** SocketResult::Success, WouldBlock, or error

### `close`

```cpp
void close()
```

Close the socket.

@gdb{tag="NETWORK:STATE_MACHINE", msg="Socket closed"}

Closes the underlying socket file descriptor and resets state. Safe to call multiple times (subsequent calls are no-ops). Also called automatically by the destructor.

### `is_connected`

```cpp
bool is_connected() const
```

Check if socket is connected.

**Note:** This only tracks local state. The remote end may have closed the connection; this will be detected on the next send/recv.

**Returns:** true if connected @gdb{tag="NETWORK:STATE_MACHINE", msg="Socket is_connected"}

### `is_valid`

```cpp
bool is_valid() const
```

Check if socket is valid (has file descriptor).

Check if socket is valid.

**Returns:** true if valid

### `get_fd`

```cpp
int get_fd() const
```

Get the native socket file descriptor.

**Returns:** File descriptor or -1 if invalid

### `set_non_blocking`

```cpp
SocketResult set_non_blocking(bool non_blocking) const
```

Set socket to non-blocking mode.

Set socket blocking mode.

**Note:** Generally you don't need to call this directly - the timeout parameters on connect/recv handle non-blocking behavior.

**Parameters**

- `non_blocking` — true for non-blocking, false for blocking
- `non_blocking` — true to set non-blocking, false for blocking

**Returns:** SocketResult::Success or error

### `set_nodelay`

```cpp
SocketResult set_nodelay(bool nodelay) const
```

Set TCP_NODELAY option (disable Nagle's algorithm).

Set TCP_NODELAY option.

Disables Nagle's algorithm, which buffers small packets to reduce overhead. For latency-sensitive protocols like gaming, disabling this can reduce latency at the cost of more network packets.

**Note:** Recommended: true for gaming/realtime applications

**Parameters**

- `nodelay` — true to disable Nagle
- `nodelay` — true to disable Nagle (lower latency), false to enable

**Returns:** SocketResult::Success or error

### `set_recv_buffer_size`

```cpp
SocketResult set_recv_buffer_size(int size) const
```

Set socket receive buffer size.

Adjusts the kernel receive buffer size. Larger buffers can help with high-bandwidth transfers but consume more memory.

**Note:** The kernel may not honor the exact size requested

**Parameters**

- `size` — Buffer size in bytes
- `size` — Buffer size in bytes

**Returns:** SocketResult::Success or error

### `set_send_buffer_size`

```cpp
SocketResult set_send_buffer_size(int size) const
```

Set socket send buffer size.

Adjusts the kernel send buffer size. Larger buffers can help with high-bandwidth transfers but consume more memory.

**Note:** The kernel may not honor the exact size requested

**Parameters**

- `size` — Buffer size in bytes
- `size` — Buffer size in bytes

**Returns:** SocketResult::Success or error
