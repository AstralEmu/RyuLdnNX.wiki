# `overlay/source/main.cpp`

Entry point for the ryu_ldn_nx Tesla Overlay.

Initializes the ryu:cfg IPC service, queries the sysmodule version, and loads the MainDashboardGui as the initial screen.

**Copyright:** Copyright (c) 2026 ryu_ldn_nx contributors @license GPL-2.0-or-later

## class `RyuLdnOverlay`

### `initServices`

```cpp
void initServices() override
```

### `exitServices`

```cpp
void exitServices() override
```

### `onShow`

```cpp
void onShow() override
```

### `onHide`

```cpp
void onHide() override
```

### `loadInitialGui`

```cpp
std::unique_ptr< tsl::Gui > loadInitialGui() override
```

## Functions and declarations

### `TESLA_INIT_IMPL`

```cpp
#define TESLA_INIT_IMPL
```

### `main`

```cpp
int main(int argc, char **argv)
```
