# `overlay/source/main.cpp`

Entry point for the ryu_ldn_nx Tesla Overlay.

Initializes the ryu:cfg IPC service, queries the sysmodule version, and loads the MainDashboardGui as the initial screen.

**Copyright:** Copyright (c) 2026 ryu_ldn_nx contributors @license GPL-2.0-or-later

## class `RyuLdnOverlay`

Tesla overlay object: owns the ryu:cfg service session lifetime.

### `initServices`

```cpp
void initServices() override
```

Connects to ryu:cfg and caches its version in OverlayState.

Runs inside an sm session; the status ends as Error when the connection fails, Loaded otherwise (version "Unknown" if the version query fails).

### `exitServices`

```cpp
void exitServices() override
```

Closes the ryu:cfg session if initServices() loaded it.

### `onShow`

```cpp
void onShow() override
```

Overlay became visible; nothing to do.

### `onHide`

```cpp
void onHide() override
```

Overlay was hidden; nothing to do.

### `loadInitialGui`

```cpp
std::unique_ptr< tsl::Gui > loadInitialGui() override
```

**Returns:** The MainDashboardGui shown when the overlay opens.

## Functions and declarations

### `TESLA_INIT_IMPL`

```cpp
#define TESLA_INIT_IMPL
```

### `main`

```cpp
int main(int argc, char **argv)
```

Overlay entry point; runs the Tesla loop for RyuLdnOverlay.

**Parameters**

- `argc` — Argument count forwarded to Tesla.
- `argv` — Argument vector forwarded to Tesla.

**Returns:** Exit code of tsl::loop.
