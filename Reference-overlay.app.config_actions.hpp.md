# `overlay/source/app/config_actions.hpp`

Standalone config save/reload helper functions.

Extracted from auto_save_controller.hpp to avoid dependency on the AutoSaveController class. Used by AdvancedSettingsGui.

**Copyright:** Copyright (c) 2026 ryu_ldn_nx contributors @license GPL-2.0-or-later

## Functions and declarations

### `DoSaveConfig`

```cpp
bool DoSaveConfig()
```

Save config via IPC. Returns true on success.

### `DoReloadConfig`

```cpp
bool DoReloadConfig()
```

Reload config from disk via IPC. Returns true on success.
