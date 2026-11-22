# `overlay/source/app/overlay_state.hpp`

Singleton holding the overlay's global state (init status, version, dirty flag).

Replaces the old global variables g_initState, g_version, g_dirty with a typesafe singleton. Thread safety is NOT guaranteed — the overlay runs on a single thread.

**Copyright:** Copyright (c) 2026 ryu_ldn_nx contributors @license GPL-2.0-or-later

## class `OverlayState`

Process-wide singleton holding the overlay's init status, the sysmodule version string and the unsaved-changes flag.

Not thread-safe: only the overlay UI thread is expected to touch it.

### `InitStatus`

```cpp
enum InitStatus
```

Result of the overlay's initial connection to the sysmodule.

- `Uninit`
- `Error`
- `Loaded`

### `Instance`

```cpp
OverlayState & Instance()
```

Access the singleton (function-local static, lazily built).

**Returns:** Reference to the single OverlayState instance.

### `GetStatus`

```cpp
InitStatus GetStatus() const
```

Current init status.

**Returns:** InitStatus::Uninit until SetStatus() is called.

### `SetStatus`

```cpp
void SetStatus(InitStatus s)
```

Record the init status.

**Parameters**

- `s` — New status.

### `GetVersion`

```cpp
const char * GetVersion() const
```

Sysmodule version string shown in the overlay.

**Returns:** NUL-terminated string owned by this object ("Unknown" until SetVersion() is called).

### `SetVersion`

```cpp
void SetVersion(const char *v)
```

Store the version string (truncated to the 32-byte buffer).

**Parameters**

- `v` — NUL-terminated version; nullptr stores "Unknown".

### `IsDirty`

```cpp
bool IsDirty() const
```

Whether settings were modified and not yet saved.

**Returns:** true between MarkDirty() and MarkSaved().

### `MarkDirty`

```cpp
void MarkDirty()
```

Flag the settings as modified but not yet saved.

### `MarkSaved`

```cpp
void MarkSaved()
```

Clear the unsaved-changes flag after a successful save.

### `AcquireUpdateLock`

```cpp
void AcquireUpdateLock()
```

Acquire an update lock. Call when entering an editor that modifies values locally.

### `ReleaseUpdateLock`

```cpp
void ReleaseUpdateLock()
```

Release an update lock. Call when leaving the editor (apply, back, cancel).

### `IsUpdateLocked`

```cpp
bool IsUpdateLocked() const
```

Whether update locks are active.

**Returns:** true while at least one lock is held, in which case update() functions must skip IPC sync.
