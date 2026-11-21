# `sysmodule/source/ldn/ldn_proxy_buffer.hpp`

Ring buffer for LDN proxy data packets.

Provides a thread-safe ring buffer for queuing proxy data packets between the network receive thread and the game's data consumption.

Design Goals- Zero-copy where possible - Fixed memory footprint (no dynamic allocation) - Thread-safe for single producer / single consumer - Low latency (< 1ms overhead)

UsageLdnProxyBuffer buffer; // Producer (network thread) ProxyDataHeader header{...}; buffer.Write(header, data, size); // Consumer (game thread) ProxyDataHeader header; uint8_t data[1024]; size_t size; if (buffer.Read(header, data, size, sizeof(data))) { // Process packet }

**Copyright:** Copyright (c) 2026 ryu_ldn_nx contributors @license GPL-2.0-or-later

## class `ams::mitm::ldn::LdnProxyBuffer`

Ring buffer for proxy data packets.

Implements a lock-free single-producer single-consumer queue for proxy data. Uses a fixed-size ring buffer to avoid memory allocation during gameplay.

Memory LayoutThe buffer stores packets as: [PacketSize:4][Header:8][Data:N] This allows reading packet boundaries without parsing headers.

Thread Safety- Write(): Called from network receive thread - Read(): Called from game thread - Uses os::SdkMutex for simplicity (games don't call at high frequency)

### `MaxPacketDataSize`

```cpp
size_t MaxPacketDataSize
```

Maximum size of a single proxy data packet (data only, not header).

### `BufferSize`

```cpp
size_t BufferSize
```

Total buffer size (fits ~4 max-size packets).

### `MaxQueuedPackets`

```cpp
size_t MaxQueuedPackets
```

Maximum number of packets that can be queued.

### `LdnProxyBuffer`

```cpp
LdnProxyBuffer()
```

Constructor - initializes empty buffer.

All indices start at 0, buffer is empty.

### `Write`

```cpp
bool Write(const ryu_ldn::protocol::ProxyDataHeader &header, const u8 *data, size_t size)
```

Write a packet to the buffer.

Adds a proxy data packet to the queue. If the buffer is full, the oldest packet is dropped to make room.

Copies the header and data into the ring buffer.

Algorithm1. Check if packet queue is full 2. Check if data buffer has enough free space (never overwriting unread packets, also after the write position wrapped) 3. Copy data to ring buffer (handle wrap-around) 4. Store packet metadata 5. Update write indices

**Parameters**

- `header` — Proxy data header (destination/source node IDs)
- `data` — Packet payload (can be nullptr if size is 0)
- `size` — Size of payload in bytes
- `header` — Proxy data header (8 bytes)
- `data` — Packet payload
- `size` — Payload size (must be <= MaxPacketDataSize)

**Returns:** true if packet was written, false if buffer overflow

### `Read`

```cpp
bool Read(ryu_ldn::protocol::ProxyDataHeader &header, u8 *data, size_t &size, size_t max_size)
```

Read a packet from the buffer.

Removes and returns the oldest packet from the queue.

Copies the oldest packet's header and data to the output buffers.

Algorithm1. Check if queue is empty 2. Get packet metadata from read position 3. Copy header to output 4. Copy data to output (respecting max_size) 5. Update read indices

**Parameters**

- `header` — Output: packet header
- `data` — Output: packet payload buffer
- `size` — Output: actual payload size
- `max_size` — Maximum bytes to write to data buffer
- `header` — Output: packet header
- `data` — Output: payload buffer
- `size` — Output: actual payload size copied
- `max_size` — Maximum bytes to copy to data buffer

**Returns:** true if packet was read, false if buffer empty

### `Peek`

```cpp
bool Peek(ryu_ldn::protocol::ProxyDataHeader &header, size_t &size) const
```

Peek at next packet without removing it.

Allows inspection of the next packet's metadata without consuming it from the queue.

**Parameters**

- `header` — Output: packet header
- `size` — Output: payload size
- `header` — Output: packet header
- `size` — Output: payload size

**Returns:** true if packet available

### `GetPendingCount`

```cpp
size_t GetPendingCount() const
```

Get number of packets in queue.

**Returns:** Number of pending packets

### `IsEmpty`

```cpp
bool IsEmpty() const
```

Check if buffer is empty.

**Returns:** true if no packets queued

### `Reset`

```cpp
void Reset()
```

Clear all queued packets.

Discards all pending packets and resets buffer to empty state. Called when: - Connection is lost - Game requests clear - Session ends

### `GetUsedBytes`

```cpp
size_t GetUsedBytes() const
```

Get total bytes used in buffer.

For debugging/monitoring buffer usage.

Returns approximate bytes used in the data buffer. Useful for monitoring buffer fill level.

**Returns:** Bytes used

## struct `ams::mitm::ldn::LdnProxyBuffer::PacketEntry`

Internal packet entry in queue.

### `header`

```cpp
ryu_ldn::protocol::ProxyDataHeader header
```

Packet header.

### `data_size`

```cpp
size_t data_size
```

Payload size.

### `data_offset`

```cpp
size_t data_offset
```

Offset in m_data_buffer.
