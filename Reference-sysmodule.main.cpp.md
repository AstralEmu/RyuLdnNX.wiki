# `sysmodule/source/main.cpp`

ryu_ldn_nx - Nintendo Switch LDN to Ryujinx Server Bridge

This sysmodule enables Nintendo Switch games to use the Ryujinx LDN servers for online multiplayer, replacing the need for local wireless or complex LAN play setups.

Built on Atmosphere's libstratosphere framework.

**Copyright:** Copyright (c) 2026 ryu_ldn_nx contributors @license GPL-2.0-or-later

## struct `ams::cfg::ConfigServerManagerOptions`

Server manager options for config service.

### `PointerBufferSize`

```cpp
size_t PointerBufferSize
```

Size of the per-session IPC pointer buffer (bytes).

### `MaxDomains`

```cpp
size_t MaxDomains
```

No HIPC domains are used.

### `MaxDomainObjects`

```cpp
size_t MaxDomainObjects
```

No domain objects are used.

### `CanDeferInvokeRequest`

```cpp
bool CanDeferInvokeRequest
```

Deferred IPC requests are not used.

### `CanManageMitmServers`

```cpp
bool CanManageMitmServers
```

ryu:cfg is a regular service, not a MITM.

## Functions and declarations

### `operator new`

```cpp
void * operator new(size_t size)
```

Global operator new, served by the 384 KB expanded heap.

Returns nullptr on exhaustion instead of throwing (exceptions are not used in this sysmodule).

**Parameters**

- `size` — Number of bytes requested.

**Returns:** Block address, or nullptr if the heap is exhausted.

### `operator new`

```cpp
void * operator new(size_t size, const std::nothrow_t &) noexcept
```

Nothrow operator new, served by the expanded heap.

**Parameters**

- `size` — Number of bytes requested.

**Returns:** Block address, or nullptr if the heap is exhausted.

### `operator delete`

```cpp
void operator delete(void *p) noexcept
```

Global operator delete; returns the block to the expanded heap.

**Parameters**

- `p` — Block from operator new (must not come from another allocator).

### `operator delete`

```cpp
void operator delete(void *p, size_t size) noexcept
```

Sized operator delete; the size is ignored by the heap.

**Parameters**

- `p` — Block from operator new.
- `size` — Size of the block (unused).

### `operator new[]`

```cpp
void * operator new[](size_t size)
```

Array operator new, served by the expanded heap.

**Parameters**

- `size` — Number of bytes requested.

**Returns:** Block address, or nullptr if the heap is exhausted.

### `operator new[]`

```cpp
void * operator new[](size_t size, const std::nothrow_t &) noexcept
```

Nothrow array operator new, served by the expanded heap.

**Parameters**

- `size` — Number of bytes requested.

**Returns:** Block address, or nullptr if the heap is exhausted.

### `operator delete[]`

```cpp
void operator delete[](void *p) noexcept
```

Array operator delete; returns the block to the expanded heap.

**Parameters**

- `p` — Block from operator new[].

### `operator delete[]`

```cpp
void operator delete[](void *p, size_t size) noexcept
```

Sized array operator delete; the size is ignored by the heap.

**Parameters**

- `p` — Block from operator new[].
- `size` — Size of the block (unused).

### `operator new`

```cpp
void * operator new(size_t size, std::align_val_t)
```

Aligned operator new; the requested alignment is ignored.

**Parameters**

- `size` — Number of bytes requested.

**Returns:** Block address, or nullptr if the heap is exhausted.

### `operator new`

```cpp
void * operator new(size_t size, std::align_val_t, const std::nothrow_t &) noexcept
```

Aligned nothrow operator new; the requested alignment is ignored.

**Parameters**

- `size` — Number of bytes requested.

**Returns:** Block address, or nullptr if the heap is exhausted.

### `operator delete`

```cpp
void operator delete(void *p, std::align_val_t) noexcept
```

Aligned operator delete.

**Parameters**

- `p` — Block from an aligned operator new.

### `operator delete`

```cpp
void operator delete(void *p, size_t size, std::align_val_t) noexcept
```

Aligned sized operator delete; the size is ignored.

**Parameters**

- `p` — Block from an aligned operator new.
- `size` — Size of the block (unused).

### `operator new[]`

```cpp
void * operator new[](size_t size, std::align_val_t)
```

Aligned array operator new; the requested alignment is ignored.

**Parameters**

- `size` — Number of bytes requested.

**Returns:** Block address, or nullptr if the heap is exhausted.

### `operator new[]`

```cpp
void * operator new[](size_t size, std::align_val_t, const std::nothrow_t &) noexcept
```

Aligned nothrow array operator new; alignment is ignored.

**Parameters**

- `size` — Number of bytes requested.

**Returns:** Block address, or nullptr if the heap is exhausted.

### `operator delete[]`

```cpp
void operator delete[](void *p, std::align_val_t) noexcept
```

Aligned array operator delete.

**Parameters**

- `p` — Block from an aligned operator new[].

### `operator delete[]`

```cpp
void operator delete[](void *p, size_t size, std::align_val_t) noexcept
```

Aligned sized array operator delete; the size is ignored.

**Parameters**

- `p` — Block from an aligned operator new[].
- `size` — Size of the block (unused).
