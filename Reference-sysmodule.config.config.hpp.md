# `sysmodule/source/config/config.hpp`

Configuration Manager for ryu_ldn_nx.

This module handles loading and parsing of INI configuration files. It provides all runtime settings for the sysmodule including server connection details, LDN settings, and debug options.

Design Principles1. **No Dynamic Allocation**: All strings use fixed-size buffers suitable for embedded/sysmodule use on Nintendo Switch. 2. **Safe Defaults**: If config file is missing or malformed, sensible defaults are used so the sysmodule can still function. 3. **Simple INI Format**: Standard INI syntax with [sections] and key=value pairs. Comments start with ; or #.

Configuration File LocationOn Nintendo Switch: `/config/ryu_ldn_nx/config.ini`

INI File Format; Comment line [section] key = value another_key = another value

Supported Sections- `[server]`: Server hostname and port - `[ldn]`: LDN enable/disable, passphrase - `[debug]`: Logging configuration

Usage Example#include "config/config.hpp" using namespace ryu_ldn::config; // Get defaults first Config config = get_default_config(); // Try to load from file (keeps defaults if file missing) ConfigResult result = load_config("/config/ryu_ldn_nx/config.ini", config); if (result == ConfigResult::Success) { printf("Loaded config, server: %s:%d\n", config.server.host, config.server.port); } else if (result == ConfigResult::FileNotFound) { printf("Using default config\n"); }

**See:** config/ryu_ldn_nx/config.ini.example for full configuration reference **See:** Epic 2, Story 2.1 for requirements

## struct `ryu_ldn::config::Config`

Complete configuration.

Aggregates all configuration sections into a single structure. Use get_default_config() to initialize with defaults, then load_config() to override with file settings.

### `server`

```cpp
ServerConfig server
```

Server connection settings.

### `ldn`

```cpp
LdnConfig ldn
```

LDN emulation settings.

### `debug`

```cpp
DebugConfig debug
```

Debug/logging settings.

## struct `ryu_ldn::config::DebugConfig`

Debug and logging settings.

Configuration for debugging and logging behavior. Corresponds to the [debug] section in config.ini.

INI Keys- `enabled`: Enable debug logging (0/1) - `level`: Log verbosity (0=errors, 1=warnings, 2=info, 3=verbose)

When debug logging is enabled, logs are written to both console and the log file on the SD card. No separate log_to_file flag is needed — enabling debug implies file logging.

Log Levels- 0: Errors only (critical issues) - 1: Warnings (potential problems) - 2: Info (normal operation events) - 3: Verbose (detailed debugging)

### `enabled`

```cpp
bool enabled
```

Enable debug logging (also enables file logging).

### `level`

```cpp
uint32_t level
```

Log level (0-3).

## struct `ryu_ldn::config::LdnConfig`

LDN emulation settings.

Configuration for LDN (Local Wireless) emulation behavior. Corresponds to the [ldn] section in config.ini.

INI Keys- `enabled`: Enable/disable LDN emulation (0/1) - `passphrase`: Passphrase for private rooms (max 64 chars) - `use_passphrase`: Enable passphrase filtering (0/1) - false = public rooms - `disable_p2p`: Disable P2P proxy (0/1) - like Ryujinx MultiplayerDisableP2p

### `enabled`

```cpp
bool enabled
```

Enable LDN emulation.

### `passphrase`

```cpp
char passphrase[MAX_PASSPHRASE_LENGTH+1]
```

Room passphrase (null-terminated).

### `use_passphrase`

```cpp
bool use_passphrase
```

Enable passphrase filtering (false = public rooms).

### `disable_p2p`

```cpp
bool disable_p2p
```

Disable P2P proxy (like Ryujinx).

## struct `ryu_ldn::config::ServerConfig`

Server connection settings.

Configuration for connecting to the ryu_ldn server. Corresponds to the [server] section in config.ini.

INI Keys- `host`: Server hostname or IP address - `port`: Server port number

### `host`

```cpp
char host[MAX_HOST_LENGTH+1]
```

Server hostname/IP (null-terminated).

### `port`

```cpp
uint16_t port
```

Server port number.
