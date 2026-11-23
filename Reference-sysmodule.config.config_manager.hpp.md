# `sysmodule/source/config/config_manager.hpp`

Global Configuration Manager for runtime config access.

Provides a singleton-style interface for accessing and modifying configuration at runtime. Changes can be saved to disk and applied without requiring a reboot.

Thread SafetyAll operations are thread-safe using a mutex.

Usage#include "config/config_manager.hpp" // Initialize once at startup ryu_ldn::config::ConfigManager::Instance().Initialize(); // Read config auto& cfg = ryu_ldn::config::ConfigManager::Instance().GetConfig(); printf("Server: %s\n", cfg.server.host); // Modify and save ryu_ldn::config::ConfigManager::Instance().SetServerHost("example.com"); ryu_ldn::config::ConfigManager::Instance().Save();

**Copyright:** Copyright (c) 2026 ryu_ldn_nx contributors @license GPL-2.0-or-later

## class `ryu_ldn::config::ConfigManager`

Global configuration manager.

Singleton that manages runtime configuration with thread-safe access.

### `Instance`

```cpp
ConfigManager & Instance()
```

Get the singleton instance.

**Returns:** The process-wide manager (function-local static). @gdb{tag="CONFIG:MGR", msg="Getting manager instance"}

### `Initialize`

```cpp
bool Initialize(const char *config_path=CONFIG_PATH)
```

Initialize the config manager.

Loads configuration from disk. Should be called once at startup after filesystem is available.

**Parameters**

- `config_path` — Path to config file (default: CONFIG_PATH)

**Returns:** true if config loaded successfully @gdb{tag="CONFIG:MGR", msg="Initializing configuration manager"}

### `IsInitialized`

```cpp
bool IsInitialized() const
```

Check if initialized.

**Returns:** true once Initialize() has been called.

### `GetConfig`

```cpp
const Config & GetConfig() const
```

Get current configuration (read-only).

**Returns:** Reference to the in-memory config, valid for the singleton's lifetime.

### `Save`

```cpp
ConfigResult Save()
```

Save current configuration to disk.

**Returns:** ConfigResult indicating success or failure @gdb{tag="CONFIG:MGR", msg="Saving configuration to disk"}

### `Reload`

```cpp
ConfigResult Reload()
```

Reload configuration from disk.

Discards any unsaved changes.

**Returns:** ConfigResult indicating success or failure @gdb{tag="CONFIG:MGR", msg="Reloading configuration from disk"}

### `GetServerHost`

```cpp
const char * GetServerHost() const
```

Get server host.

**Returns:** NUL-terminated host name, owned by the manager.

### `SetServerHost`

```cpp
void SetServerHost(const char *host)
```

Set server host.

**Parameters**

- `host` — New hostname (max 128 chars) @gdb{tag="CONFIG:MGR", msg="Setting server host"}

### `GetServerPort`

```cpp
uint16_t GetServerPort() const
```

Get server port.

**Returns:** TCP port of the Ryujinx LDN server.

### `SetServerPort`

```cpp
void SetServerPort(uint16_t port)
```

Set server port.

**Parameters**

- `port` — TCP port; stored as is, marks config dirty. @gdb{tag="CONFIG:MGR", msg="Setting server port"}

### `GetLdnEnabled`

```cpp
bool GetLdnEnabled() const
```

Get LDN enabled state.

**Returns:** true when LDN interception is enabled.

### `SetLdnEnabled`

```cpp
void SetLdnEnabled(bool enabled)
```

Set LDN enabled state.

**Parameters**

- `enabled` — New value; marks config dirty and notifies "ldn". @gdb{tag="CONFIG:MGR", msg="Setting LDN enabled"}

### `GetPassphrase`

```cpp
const char * GetPassphrase() const
```

Get passphrase.

**Returns:** NUL-terminated passphrase, empty when none is set; owned by the manager.

### `SetPassphrase`

```cpp
bool SetPassphrase(const char *passphrase)
```

Set passphrase.

Passphrase must match format: Ryujinx-[0-9a-f]{8} Empty or nullptr clears the passphrase (allowed).

**Parameters**

- `passphrase` — New passphrase

**Returns:** true if set successfully, false if invalid format @gdb{tag="CONFIG:MGR", msg="Setting passphrase"}

### `GetUsePassphrase`

```cpp
bool GetUsePassphrase() const
```

Get use_passphrase state.

**Returns:** true when rooms are filtered by passphrase.

### `SetUsePassphrase`

```cpp
void SetUsePassphrase(bool enabled)
```

Set use_passphrase state.

When true, LDN rooms are filtered by passphrase. When false, the sysmodule connects to public rooms regardless of passphrase.

**Parameters**

- `enabled` — 1 to enable passphrase filtering, 0 for public @gdb{tag="CONFIG:MGR", msg="Setting use_passphrase"}

### `GetDebugEnabled`

```cpp
bool GetDebugEnabled() const
```

Get debug enabled state.

**Returns:** true when debug logging is enabled.

### `SetDebugEnabled`

```cpp
void SetDebugEnabled(bool enabled)
```

Set debug enabled state.

**Parameters**

- `enabled` — New value; marks config dirty and notifies "debug". @gdb{tag="CONFIG:MGR", msg="Setting debug enabled"}

### `GetDebugLevel`

```cpp
uint32_t GetDebugLevel() const
```

Get debug log level.

**Returns:** Log level, 0 to 3.

### `SetDebugLevel`

```cpp
void SetDebugLevel(uint32_t level)
```

Set debug log level (0-3).

**Parameters**

- `level` — Requested level; values above 3 are clamped to 3. @gdb{tag="CONFIG:MGR", msg="Setting debug level"}

### `SetChangeCallback`

```cpp
void SetChangeCallback(ConfigChangeCallback callback)
```

Set callback for configuration changes.

**Parameters**

- `callback` — Function to call when config changes (nullptr to clear) @gdb{tag="CONFIG:MGR", msg="Setting change callback"}

### `HasUnsavedChanges`

```cpp
bool HasUnsavedChanges() const
```

Check if config has unsaved changes.

**Returns:** true when a setter ran since the last Save() or Reload().

### `ConfigManager`

```cpp
ConfigManager(const ConfigManager &)=delete
```

### `operator=`

```cpp
ConfigManager & operator=(const ConfigManager &)=delete
```
