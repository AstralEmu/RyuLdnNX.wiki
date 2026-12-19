# `sysmodule/source/ldn/ldn_icommunication.cpp`

LDN Communication Service implementation.

**Copyright:** Copyright (c) 2026 ryu_ldn_nx contributors @license GPL-2.0-or-later

## struct `ams::mitm::ldn::RyuLdnClientConfig`

Configuration for RyuLdnClient.

### `host`

```cpp
char host[config::MAX_HOST_LENGTH+1]
```

Server hostname or IP address.

### `port`

```cpp
uint16_t port
```

Server port number.

### `connect_timeout_ms`

```cpp
uint32_t connect_timeout_ms
```

Connection timeout in milliseconds.

### `recv_timeout_ms`

```cpp
uint32_t recv_timeout_ms
```

Receive timeout in milliseconds.

### `ping_interval_ms`

```cpp
uint32_t ping_interval_ms
```

Ping interval in milliseconds (0 to disable).

### `reconnect`

```cpp
ReconnectConfig reconnect
```

Reconnection configuration.

### `auto_reconnect`

```cpp
bool auto_reconnect
```

Whether to automatically reconnect on disconnect.

### `passphrase`

```cpp
char passphrase[config::MAX_PASSPHRASE_LENGTH+1]
```

Room passphrase for filtering (empty = public rooms).

Format: "Ryujinx-[0-9a-f]{8}" or empty string

### `RyuLdnClientConfig`

```cpp
RyuLdnClientConfig()
```

Default constructor with sensible defaults.

Initializes configuration with: - Host: "127.0.0.1" (localhost) - Port: 30456 (default ryu_ldn port) - Connect timeout: 5000ms - Recv timeout: 20ms (short poll for quick burst draining) - Ping interval: 0ms (disabled — server-initiated pings only) - Auto reconnect: enabled

### `RyuLdnClientConfig`

```cpp
RyuLdnClientConfig(const config::Config &cfg)
```

Constructor from Config structure.

Constructor from application Config.

Translates application-level configuration to client configuration. The source is the application Config parsed from the INI file (`cfg` is documented on the declaration).

**Parameters**

- `cfg` — Application configuration
