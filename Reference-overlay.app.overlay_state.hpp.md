# `overlay/source/app/overlay_state.hpp`

Singleton holding the overlay's global state (init status, version, dirty flag).

Replaces the old global variables g_initState, g_version, g_dirty with a typesafe singleton. Thread safety is NOT guaranteed — the overlay runs on a single thread.

**Copyright:** Copyright (c) 2026 ryu_ldn_nx contributors @license GPL-2.0-or-later

## class `OverlayState`

### `InitStatus`

```cpp
enum InitStatus
```

- `Uninit`
- `Error`
- `Loaded`

### `Instance`

```cpp
OverlayState & Instance()
```

### `GetStatus`

```cpp
InitStatus GetStatus() const
```

### `SetStatus`

```cpp
void SetStatus(InitStatus s)
```

### `GetVersion`

```cpp
const char * GetVersion() const
```

### `SetVersion`

```cpp
void SetVersion(const char *v)
```

### `IsDirty`

```cpp
bool IsDirty() const
```

### `MarkDirty`

```cpp
void MarkDirty()
```

### `MarkSaved`

```cpp
void MarkSaved()
```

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
