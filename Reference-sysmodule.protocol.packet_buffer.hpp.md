# `sysmodule/source/protocol/packet_buffer.hpp`

TCP Stream Buffer for RyuLdn Protocol.

Handles accumulation of TCP data and extraction of complete packets. Uses a linear buffer with shift-on-extract strategy for embedded use. No dynamic allocation - buffer size is fixed at compile time.

Reference: Handles TCP fragmentation for RyuLdn protocol

**Copyright:** Ported from ryu_ldn (MIT License) @license MIT

## class `ryu_ldn::protocol::PacketBuffer`

TCP stream buffer for accumulating and extracting packets.

Usage: PacketBuffer<> buffer; // Receive data from TCP socket buffer.append(recv_data, recv_size); // Process all complete packets while (buffer.has_complete_packet()) { size_t packet_size; const uint8_t* packet = buffer.peek_packet(packet_size); // Process packet... handle_packet(packet, packet_size); // Remove processed packet buffer.consume(packet_size); }

### `PacketBuffer`

```cpp
PacketBuffer()=default
```

Default constructor - initializes empty buffer.

Note: For production use, BufferSize should be >= sizeof(LdnHeader) + MAX_PACKET_SIZE to handle maximum-sized packets. Smaller buffers can be used for testing or when only small packets are expected.

### `reset`

```cpp
void reset()
```

Reset buffer to empty state.

### `size`

```cpp
size_t size() const
```

Get current data size in buffer.

**Returns:** Number of bytes in buffer

### `empty`

```cpp
bool empty() const
```

Check if buffer is empty.

**Returns:** true if no data in buffer

### `available`

```cpp
size_t available() const
```

Get available space in buffer.

**Returns:** Number of bytes that can be appended

### `data`

```cpp
const uint8_t * data() const
```

Get pointer to raw buffer data.

**Returns:** Pointer to buffer start

### `append`

```cpp
BufferResult append(const uint8_t *data, size_t size)
```

Append data to buffer.

**Parameters**

- `data` — Data to append
- `size` — Size of data

**Returns:** BufferResult::Success or error

### `has_complete_packet`

```cpp
bool has_complete_packet() const
```

Check if buffer contains a complete packet.

**Returns:** true if at least one complete packet is available

### `peek_packet_info`

```cpp
BufferResult peek_packet_info(size_t &packet_size) const
```

Get information about next packet without consuming it.

**Parameters**

- `packet_size` — Size of complete packet (if available)

**Returns:** BufferResult indicating status

### `peek_packet`

```cpp
const uint8_t * peek_packet(size_t &packet_size) const
```

Peek at the next complete packet without consuming it.

**Parameters**

- `packet_size` — Size of the packet

**Returns:** Pointer to packet data, or nullptr if no complete packet

### `peek_packet_type`

```cpp
PacketId peek_packet_type() const
```

Get packet type of next packet (if available).

**Returns:** PacketId of next packet, or Initialize (0) if no packet

### `consume`

```cpp
void consume(size_t size)
```

Consume (remove) bytes from the front of the buffer.

Typically called after processing a packet to remove it from buffer. Uses memmove to shift remaining data to front.

**Parameters**

- `size` — Number of bytes to consume

### `extract_packet`

```cpp
BufferResult extract_packet(uint8_t *out_buffer, size_t out_buffer_size, size_t &packet_size)
```

Extract next complete packet into output buffer.

Copies the packet to output buffer and consumes it from internal buffer.

**Parameters**

- `out_buffer` — Output buffer for packet
- `out_buffer_size` — Size of output buffer
- `packet_size` — Actual packet size written

**Returns:** BufferResult::Success or error

### `discard_until_valid`

```cpp
size_t discard_until_valid()
```

Discard invalid data until valid header found or buffer empty.

Use this to recover from protocol errors or corrupted data. Scans for PROTOCOL_MAGIC and discards data before it.

**Returns:** Number of bytes discarded

### `write_ptr`

```cpp
uint8_t * write_ptr()
```

Get writable pointer for direct recv() into buffer.

Use with available() to recv() directly into buffer: ssize_t n = recv(sock, buffer.write_ptr(), buffer.available(), 0); if (n > 0) buffer.advance_write(n);

**Returns:** Pointer to write position

### `advance_write`

```cpp
void advance_write(size_t size)
```

Advance write position after direct write.

**Parameters**

- `size` — Number of bytes written

### `capacity`

```cpp
size_t capacity()
```

Get buffer capacity.

**Returns:** Total buffer size
