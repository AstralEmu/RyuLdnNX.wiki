# `overlay/source/views/settings/advanced_settings_gui.hpp`

Advanced settings overlay screen (server, LDN, debug).

Shows settings removed from the main dashboard: - Server address display (config file only) - LDN enabled toggle - Debug enabled toggle + debug level bar

**Copyright:** Copyright (c) 2026 ryu_ldn_nx contributors @license GPL-2.0-or-later

## class `AdvancedSettingsGui`

### `AdvancedSettingsGui`

```cpp
AdvancedSettingsGui()
```

### `createUI`

```cpp
tsl::elm::Element * createUI() override
```

### `update`

```cpp
void update() override
```

### `handleInput`

```cpp
bool handleInput(u64 keysDown, u64 keysHeld, const HidTouchState &touchPos, HidAnalogStickState joyStickPosLeft, HidAnalogStickState joyStickPosRight) override
```

### `~AdvancedSettingsGui`

```cpp
~AdvancedSettingsGui()
```
