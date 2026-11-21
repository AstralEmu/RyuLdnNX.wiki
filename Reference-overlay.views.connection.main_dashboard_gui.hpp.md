# `overlay/source/views/connection/main_dashboard_gui.hpp`

Main dashboard overlay screen (connection + passphrase + nav).

Displays: - Connection section: status, LDN state, session info - Passphrase section: display + edit button - Navigation: advanced settings button

**Copyright:** Copyright (c) 2026 ryu_ldn_nx contributors @license GPL-2.0-or-later

## class `MainDashboardGui`

### `MainDashboardGui`

```cpp
MainDashboardGui()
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
