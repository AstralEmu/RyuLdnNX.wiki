# `overlay/source/app/auto_save_controller.hpp`

Auto-save logic extracted from the main dashboard.

Manages two counters: - m_autoSaveCounter: counts frames while dirty, triggers save after AutoSaveDelayFrames (60 frames ~ 1 s at 60 fps). - m_saveConfirmCounter: counts frames after successful save to show "Saved!" indicator for ConfirmDurationFrames (120 frames ~ 2 s).

**Copyright:** Copyright (c) 2026 ryu_ldn_nx contributors @license GPL-2.0-or-later

## class `AutoSaveController`

Frame-driven auto-save of the sysmodule configuration.

Driven from the UI thread through Update(); holds only two frame counters and no other state.

### `Update`

```cpp
void Update(bool isDirty)
```

Call once per frame. Marks OverlayState as saved if auto-save fires.

While dirty and no LDN session is active, counts frames and saves after AutoSaveDelayFrames. An active LDN session or a clean state resets the counter. Also counts the "Saved!" indicator down.

**Parameters**

- `isDirty` — true when the overlay has unsaved config changes.

### `ForceSave`

```cpp
void ForceSave()
```

Force an immediate save attempt.

### `ResetConfirm`

```cpp
void ResetConfirm()
```

Reset confirm counter (e.g. after reload).

### `IsConfirmVisible`

```cpp
bool IsConfirmVisible() const
```

Whether the "Saved!" flash indicator should be visible.

**Returns:** true while the confirm counter has frames left.

### `GetIndicatorText`

```cpp
std::string GetIndicatorText() const
```

Get the text for the config dirty indicator.

**Returns:** "Saved!" during the confirm flash, else "Saved" or an "Unsaved changes" warning from the overlay dirty flag.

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
