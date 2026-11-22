# `overlay/source/views/passphrase/passphrase_editor_gui.hpp`

LDN passphrase editor overlay screen - compact horizontal layout.

Displays 8 hex characters on a single row with a cursor indicator. ←/→ moves the cursor between positions, ↑/↓ increments/decrements the hex value at the current cursor position (0-9 a-f, wrapping).

**Copyright:** Copyright (c) 2026 ryu_ldn_nx contributors @license GPL-2.0-or-later

## class `PassphraseEditorGui`

Overlay screen editing the 8 hex characters of the LDN passphrase.

The passphrase is "Ryujinx-" followed by the 8 edited hex characters. Runs on the Tesla overlay UI thread.

### `PassphraseEditorGui`

```cpp
PassphraseEditorGui()
```

Load the current passphrase from the sysmodule and take the update lock so live sync does not overwrite edits.

### `createUI`

```cpp
tsl::elm::Element * createUI() override
```

Build the frame with the preview, character and caret lines.

**Returns:** Newly allocated root element (owned by Tesla).

### `update`

```cpp
void update() override
```

Every 60 frames, re-read the passphrase from the sysmodule unless an editor holds the update lock.

### `handleInput`

```cpp
bool handleInput(u64 keysDown, u64 keysHeld, const HidTouchState &touchPos, HidAnalogStickState joyStickPosLeft, HidAnalogStickState joyStickPosRight) override
```

Handle navigation and edit keys.

Left/Right move the cursor (wrapping), Up/Down change the hex digit (wrapping), B or Plus apply the passphrase and go back.

**Parameters**

- `keysDown` — Buttons pressed this frame.
- `keysHeld` — Buttons currently held (unused).
- `touchPos` — Touch state (unused).
- `joyStickPosLeft` — Left stick state (unused).
- `joyStickPosRight` — Right stick state (unused).

**Returns:** true when the input was consumed, false otherwise.

### `~PassphraseEditorGui`

```cpp
~PassphraseEditorGui()
```

Release the update lock taken by the constructor.
