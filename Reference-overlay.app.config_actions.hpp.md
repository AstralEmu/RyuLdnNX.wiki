# `overlay/source/app/config_actions.hpp`

Standalone config save/reload helper functions.

Extracted from auto_save_controller.hpp to avoid dependency on the AutoSaveController class. Used by AdvancedSettingsGui.

**Copyright:** Copyright (c) 2026 ryu_ldn_nx contributors @license GPL-2.0-or-later

## Functions and declarations

### `DoSaveConfig`

```cpp
bool DoSaveConfig()
```

Persist the sysmodule config to the SD card through IPC.

Does nothing unless the overlay state is Loaded. On success the overlay dirty flag is cleared with OverlayState::MarkSaved().

**Returns:** true if the sysmodule reported ConfigResult Success.

### `DoReloadConfig`

```cpp
bool DoReloadConfig()
```

Reload the sysmodule config from the SD card through IPC.

Does nothing unless the overlay state is Loaded. In-memory sysmodule changes are discarded; the overlay dirty flag is not touched here.

**Returns:** true if the sysmodule reported ConfigResult Success.
