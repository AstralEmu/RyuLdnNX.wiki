# `overlay/source/views/passphrase/passphrase_editor_gui.hpp`

LDN passphrase editor overlay screen - compact horizontal layout.

Displays 8 hex characters on a single row with a cursor indicator. ←/→ moves the cursor between positions, ↑/↓ increments/decrements the hex value at the current cursor position (0-9 a-f, wrapping).

**Copyright:** Copyright (c) 2026 ryu_ldn_nx contributors @license GPL-2.0-or-later

## class `PassphraseEditorGui`

### `PassphraseEditorGui`

```cpp
PassphraseEditorGui()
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

### `~PassphraseEditorGui`

```cpp
~PassphraseEditorGui()
```
