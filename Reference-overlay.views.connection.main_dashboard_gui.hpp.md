# `overlay/source/views/connection/main_dashboard_gui.hpp`

Main dashboard overlay screen (connection + passphrase + nav).

Displays: - Connection section: status, LDN state, session info - Passphrase section: display + edit button - Navigation: advanced settings button

**Copyright:** Copyright (c) 2026 ryu_ldn_nx contributors @license GPL-2.0-or-later

## class `MainDashboardGui`

Tesla screen showing connection state, LDN toggle and passphrase.

All values come from the sysmodule over the ryu:cfg IPC service; the widgets are owned by Tesla once added to the frame.

### `MainDashboardGui`

```cpp
MainDashboardGui()
```

Creates the screen; the widgets are built later by createUI().

### `createUI`

```cpp
tsl::elm::Element * createUI() override
```

Builds the frame; shows a status line if the IPC is not Loaded.

**Returns:** Root element of the screen (owned by Tesla).

### `update`

```cpp
void update() override
```

Per-frame tick; refreshes the values once every 60 frames.

Also drives the auto-save controller and rebuilds the frame subtitle (connection dot, save indicator, session info) and the passphrase toggle lock state on every call.

### `handleInput`

```cpp
bool handleInput(u64 keysDown, u64 keysHeld, const HidTouchState &touchPos, HidAnalogStickState joyStickPosLeft, HidAnalogStickState joyStickPosRight) override
```

Handles input: R refreshes, X randomizes and Y clears the key.

**Parameters**

- `keysDown` — Buttons pressed this frame.
- `keysHeld` — Buttons held (unused).
- `touchPos` — Touch state (unused).
- `joyStickPosLeft` — Left stick (unused).
- `joyStickPosRight` — Right stick (unused).

**Returns:** true if the input was consumed.
