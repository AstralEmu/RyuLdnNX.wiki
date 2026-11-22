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

### `GetIndicatorText`

```cpp
std::string GetIndicatorText() const
```

Get the text for the config dirty indicator.

## Functions and declarations

### `DoSaveConfig`

```cpp
bool DoSaveConfig()
```

Persist config via IPC. Returns true on success.

### `DoReloadConfig`

```cpp
bool DoReloadConfig()
```

Reload config from disk via IPC. Returns true on success.
