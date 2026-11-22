# `overlay/source/views/settings/advanced_settings_gui.hpp`

Advanced settings overlay screen (server, LDN, debug).

Shows settings removed from the main dashboard: - Server address display (config file only) - LDN enabled toggle - Debug enabled toggle + debug level bar

**Copyright:** Copyright (c) 2026 ryu_ldn_nx contributors @license GPL-2.0-or-later

## class `AdvancedSettingsGui`

Tesla screen exposing server address, P2P, and debug settings.

### `AdvancedSettingsGui`

```cpp
AdvancedSettingsGui()
```

### `createUI`

```cpp
tsl::elm::Element * createUI() override
```

Builds the frame; shows a status line if not Loaded.

**Returns:** Root element of the screen (owned by Tesla).

### `update`

```cpp
void update() override
```

Per-frame tick; refreshes the server address each second.

### `handleInput`

```cpp
bool handleInput(u64 keysDown, u64 keysHeld, const HidTouchState &touchPos, HidAnalogStickState joyStickPosLeft, HidAnalogStickState joyStickPosRight) override
```

Handles input; the R button refreshes the server address at once.

**Parameters**

- `keysDown` — Buttons pressed this frame.
- `keysHeld` — Buttons held (unused).
- `touchPos` — Touch state (unused).
- `joyStickPosLeft` — Left stick (unused).
- `joyStickPosRight` — Right stick (unused).

**Returns:** true if the input was consumed.

### `~AdvancedSettingsGui`

```cpp
~AdvancedSettingsGui()
```
