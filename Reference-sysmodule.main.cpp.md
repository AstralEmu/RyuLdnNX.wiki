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

### `MaxDomains`

```cpp
size_t MaxDomains
```

### `MaxDomainObjects`

```cpp
size_t MaxDomainObjects
```

### `CanDeferInvokeRequest`

```cpp
bool CanDeferInvokeRequest
```

### `CanManageMitmServers`

```cpp
bool CanManageMitmServers
```

## Functions and declarations

### `operator new`

```cpp
void * operator new(size_t size)
```

### `operator new`

```cpp
void * operator new(size_t size, const std::nothrow_t &) noexcept
```

### `operator delete`

```cpp
void operator delete(void *p) noexcept
```

### `operator delete`

```cpp
void operator delete(void *p, size_t size) noexcept
```

### `operator new[]`

```cpp
void * operator new[](size_t size)
```

### `operator new[]`

```cpp
void * operator new[](size_t size, const std::nothrow_t &) noexcept
```

### `operator delete[]`

```cpp
void operator delete[](void *p) noexcept
```

### `operator delete[]`

```cpp
void operator delete[](void *p, size_t size) noexcept
```

### `operator new`

```cpp
void * operator new(size_t size, std::align_val_t)
```

### `operator new`

```cpp
void * operator new(size_t size, std::align_val_t, const std::nothrow_t &) noexcept
```

### `operator delete`

```cpp
void operator delete(void *p, std::align_val_t) noexcept
```

### `operator delete`

```cpp
void operator delete(void *p, size_t size, std::align_val_t) noexcept
```

### `operator new[]`

```cpp
void * operator new[](size_t size, std::align_val_t)
```

### `operator new[]`

```cpp
void * operator new[](size_t size, std::align_val_t, const std::nothrow_t &) noexcept
```

### `operator delete[]`

```cpp
void operator delete[](void *p, std::align_val_t) noexcept
```

### `operator delete[]`

```cpp
void operator delete[](void *p, size_t size, std::align_val_t) noexcept
```
