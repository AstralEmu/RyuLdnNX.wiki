# `sysmodule/source/main_internal.hpp`

Test seam of the sysmodule entry point (sysmodule/source/main.cpp).

The host boot tests (tests/main_tests.cpp) drive the real boot code of main.cpp: its server managers, its 384 KB heap, its libnx socket configuration and its startup/shutdown entry points. Those symbols are defined by main.cpp and declared here, so the test links against them as an ordinary translation unit instead of pulling main.cpp in with an include.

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

## struct `ams::mitm::LdnMitmManagerOptions`

Server manager options.

### `PointerBufferSize`

```cpp
size_t PointerBufferSize
```

Size of the per-session IPC pointer buffer (bytes).

### `MaxDomains`

```cpp
size_t MaxDomains
```

Maximum number of HIPC domains.

### `MaxDomainObjects`

```cpp
size_t MaxDomainObjects
```

Maximum number of objects across all domains.

### `CanDeferInvokeRequest`

```cpp
bool CanDeferInvokeRequest
```

Deferred IPC requests are not used.

### `CanManageMitmServers`

```cpp
bool CanManageMitmServers
```

Required: this manager hosts MITM ports.

## class `ams::mitm::ServerManager`

Custom server manager for MITM (ldn:u + bsd:u).
