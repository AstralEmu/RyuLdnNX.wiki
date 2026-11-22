# `sysmodule/source/debug/log.hpp`

Debug Logging System for ryu_ldn_nx.

Provides configurable logging functionality for debugging and troubleshooting. Supports multiple log levels, console output, and optional file logging.

Design Principles1. **Zero Overhead When Disabled**: Logging calls compile to no-ops when debug is disabled, ensuring no performance impact in production. 2. **No Dynamic Allocation**: Uses fixed-size buffers suitable for embedded/sysmodule use on Nintendo Switch. 3. **Thread-Safe**: All logging operations are thread-safe. 4. **Configurable at Runtime**: Log level and file output can be changed via config.ini without recompilation.

Log Levels- **Error (0)**: Critical issues that prevent normal operation - **Warning (1)**: Potential problems that don't prevent operation - **Info (2)**: Normal operational messages - **Verbose (3)**: Detailed debugging information

Usage Example#include "debug/log.hpp" // Initialize logger (typically done once at startup) ryu_ldn::debug::g_logger.init(config.debug); // Use logging macros LOG_ERROR("Connection failed: %s", error_msg); LOG_WARN("Retrying connection, attempt %d", attempt); LOG_INFO("Connected to server %s:%d", host, port); LOG_VERBOSE("Packet received: %zu bytes", size);

File LoggingWhen enabled, logs are written to: `/config/ryu_ldn_nx/ryu_ldn_nx.log`

**See:** config/config.hpp for DebugConfig structure

## class `ryu_ldn::debug::LogBuffer`

Circular buffer for storing recent log messages.

Stores the most recent log messages in memory for display in the Tesla overlay or other debugging tools.

### `init`

```cpp
void init(size_t capacity=MAX_LOG_BUFFER_ENTRIES)
```

Initialize the log buffer.

**Parameters**

- `capacity` — Maximum number of messages to store (up to MAX_LOG_BUFFER_ENTRIES) @gdb{tag="DEBUG:LOG", msg="LogBuffer init"}

### `add`

```cpp
void add(const char *message)
```

Add a message to the buffer.

If buffer is full, oldest message is overwritten.

**Parameters**

- `message` — Null-terminated message string @gdb{tag="DEBUG:LOG", msg="LogBuffer add"}

### `get`

```cpp
const char * get(size_t index) const
```

Get message at index.

**Parameters**

- `index` — Index from oldest (0) to newest (count-1)

**Returns:** Message string or nullptr if index invalid

### `get_all`

```cpp
void get_all(char *buffer, size_t buffer_size) const
```

Get all messages as a single string.

**Parameters**

- `buffer` — Output buffer
- `buffer_size` — Size of output buffer @gdb{tag="DEBUG:LOG", msg="LogBuffer get_all"}

### `count`

```cpp
size_t count() const
```

Get number of messages in buffer.

**Returns:** Count of messages currently stored

### `clear`

```cpp
void clear()
```

Clear all messages.

@gdb{tag="DEBUG:LOG", msg="LogBuffer clear"}

## class `ryu_ldn::debug::Logger`

Main logger class.

Handles log message formatting, filtering by level, and output to console and/or file. Thread-safe for concurrent logging.

### `Logger`

```cpp
Logger()=default
```

### `~Logger`

```cpp
~Logger()
```

### `Logger`

```cpp
Logger(const Logger &)=delete
```

### `operator=`

```cpp
Logger & operator=(const Logger &)=delete
```

### `init`

```cpp
void init(const config::DebugConfig &config, const char *log_path=DEFAULT_LOG_PATH)
```

Initialize logger with configuration.

**Parameters**

- `config` — Debug configuration from config.ini
- `log_path` — Optional custom log file path (default: DEFAULT_LOG_PATH) @gdb{tag="DEBUG:LOGGER", msg="Logger initialized"}

### `is_enabled`

```cpp
bool is_enabled() const
```

Check if logging is enabled.

**Returns:** true when logging is enabled

### `get_level`

```cpp
LogLevel get_level() const
```

Get current log level.

**Returns:** Active log level

### `SetEnabled`

```cpp
void SetEnabled(bool enabled)
```

Enable or disable logging at runtime.

When disabled, all logging calls become no-ops. When enabled, file output is also activated.

**Parameters**

- `enabled` — True to enable logging, false to disable @gdb{tag="DEBUG:LOGGER", msg="SetEnabled"}

### `SetLevel`

```cpp
void SetLevel(uint32_t level)
```

Set the log level at runtime.

Only messages at or below this level will be logged.

**Parameters**

- `level` — New log level (0=Error, 1=Warning, 2=Info, 3=Verbose) @gdb{tag="DEBUG:LOGGER", msg="SetLevel"}

### `should_log`

```cpp
bool should_log(LogLevel level) const
```

Check if a message at given level should be logged.

**Parameters**

- `level` — Log level to check

**Returns:** true if message should be logged @gdb{tag="DEBUG:LOG", msg="should_log"}

### `log`

```cpp
void log(LogLevel level, const char *format,...)
```

Log a message.

**Parameters**

- `level` — Log level
- `format` — printf-style format string
- `...` — Format arguments @gdb{tag="DEBUG:LOG", msg="log"}

### `log_v`

```cpp
void log_v(LogLevel level, const char *format, va_list args)
```

Log a message with va_list.

**Parameters**

- `level` — Log level
- `format` — printf-style format string
- `args` — Format arguments @gdb{tag="DEBUG:LOG", msg="log_v"}

### `flush`

```cpp
void flush()
```

Flush any buffered output to file.

@gdb{tag="DEBUG:LOG", msg="flush"}

### `get_buffer`

```cpp
const LogBuffer & get_buffer() const
```

Get access to the log buffer for overlay display.

**Returns:** Reference to internal log buffer

### `get_buffer`

```cpp
LogBuffer & get_buffer()
```

Get mutable access to log buffer.

**Returns:** Reference to internal log buffer

### `check_idle_timeout`

```cpp
void check_idle_timeout()
```

Check and close file if idle timeout expired.

Should be called periodically. Closes the file if no writes occurred within the timeout period (5 seconds).

## Functions and declarations

### `LOG_ERROR`

```cpp
#define LOG_ERROR(fmt, ...) do {                                                                \
    if (::ryu_ldn::debug::g_logger.should_log(                      \
            ::ryu_ldn::debug::LogLevel::Error)) {                   \
        ::ryu_ldn::debug::g_logger.log(                             \
            ::ryu_ldn::debug::LogLevel::Error, fmt, ##__VA_ARGS__); \
    }                                                               \
} while (0)
```

Log an error message.

Always logged when debug is enabled (level >= 0).

**Note:** Uses the GNU comma-swallowing paste extension on the variadic arguments to handle zero of them. This is well-supported by GCC, Clang, and devkitPro toolchains.

### `LOG_WARN`

```cpp
#define LOG_WARN(fmt, ...) do {                                                                  \
    if (::ryu_ldn::debug::g_logger.should_log(                        \
            ::ryu_ldn::debug::LogLevel::Warning)) {                   \
        ::ryu_ldn::debug::g_logger.log(                               \
            ::ryu_ldn::debug::LogLevel::Warning, fmt, ##__VA_ARGS__); \
    }                                                                 \
} while (0)
```

Log a warning message.

Logged when debug level >= 1.

### `LOG_INFO`

```cpp
#define LOG_INFO(fmt, ...) do {                                                               \
    if (::ryu_ldn::debug::g_logger.should_log(                     \
            ::ryu_ldn::debug::LogLevel::Info)) {                   \
        ::ryu_ldn::debug::g_logger.log(                            \
            ::ryu_ldn::debug::LogLevel::Info, fmt, ##__VA_ARGS__); \
    }                                                              \
} while (0)
```

Log an info message.

Logged when debug level >= 2.

### `LOG_VERBOSE`

```cpp
#define LOG_VERBOSE(fmt, ...) do {                                                                  \
    if (::ryu_ldn::debug::g_logger.should_log(                        \
            ::ryu_ldn::debug::LogLevel::Verbose)) {                   \
        ::ryu_ldn::debug::g_logger.log(                               \
            ::ryu_ldn::debug::LogLevel::Verbose, fmt, ##__VA_ARGS__); \
    }                                                                 \
} while (0)
```

Log a verbose debug message.

Logged when debug level >= 3.
