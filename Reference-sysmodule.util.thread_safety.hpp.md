# `sysmodule/source/util/thread_safety.hpp`

Clang thread-safety annotations and an annotated scoped lock.

The macros expand to nothing outside clang, so the device build (GCC) is unaffected. libstdc++'s std::scoped_lock carries no annotations, hence RYU_GUARDED_BY members can only be checked through ScopedLock below.

## Functions and declarations

### `RYU_TSA`

```cpp
#define RYU_TSA(x)
```

Clang capability attribute; expands to nothing outside clang.

### `RYU_CLASS_TSA`

```cpp
#define RYU_CLASS_TSA(x)
```

Clang class attribute; expands to nothing outside clang.

### `RYU_GUARDED_BY`

```cpp
#define RYU_GUARDED_BY(m)
```

Mutex-guard annotation; expands to nothing outside clang.

### `RYU_REQUIRES`

```cpp
#define RYU_REQUIRES(m)
```

Capability requirement; expands to nothing outside clang.
