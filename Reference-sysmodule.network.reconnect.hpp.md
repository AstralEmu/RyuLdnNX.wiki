# `sysmodule/source/network/reconnect.hpp`

Reconnection Manager with Exponential Backoff.

This module implements automatic reconnection logic with exponential backoff for the ryu_ldn_nx network client. It handles retry timing and provides a clean interface for managing reconnection attempts.

Backoff AlgorithmThe backoff algorithm uses exponential growth with the following formula:

delay = min(initial_delay * (multiplier ^ attempt), max_delay)

With optional jitter to prevent thundering herd:

jittered_delay = delay * (1.0 + random(-jitter, +jitter))

Default Configuration- Initial delay: 1 second - Multiplier: 2x (doubles each retry) - Maximum delay: 30 seconds (cap) - Jitter: 10% (optional randomization)

Usage ExampleReconnectManager reconnect; while (!connected) { // Wait for backoff period uint32_t delay_ms = reconnect.get_next_delay_ms(); sleep_ms(delay_ms); // Attempt connection if (try_connect()) { reconnect.reset(); // Reset on success connected = true; } else { reconnect.record_failure(); // Increment backoff } }

Thread SafetyThis class is NOT thread-safe. External synchronization is required if accessed from multiple threads.

**Copyright:** Copyright (c) 2026 ryu_ldn_nx contributors @license GPL-2.0-or-later

## struct `ryu_ldn::network::ReconnectConfig`

Configuration for the reconnection manager.

This structure holds all configurable parameters for the exponential backoff algorithm.

### `initial_delay_ms`

```cpp
uint32_t initial_delay_ms
```

Initial delay before first retry (milliseconds).

This is the delay used after the first failure. Default: 1000ms (1 second)

### `max_delay_ms`

```cpp
uint32_t max_delay_ms
```

Maximum delay cap (milliseconds).

The delay will never exceed this value, regardless of how many retries have occurred. Default: 30000ms (30 seconds)

### `multiplier_percent`

```cpp
uint16_t multiplier_percent
```

Multiplier for exponential growth.

The delay is multiplied by this factor after each failure. Common values: 2 (doubles), 1.5 (grows by 50%) Stored as fixed-point: 200 = 2.0x, 150 = 1.5x Default: 200 (2.0x multiplier)

### `jitter_percent`

```cpp
uint8_t jitter_percent
```

Jitter percentage for randomization.

Random variation added to prevent thundering herd. A value of 10 means +/- 10% variation. Set to 0 to disable jitter. Default: 10 (10% jitter)

### `max_retries`

```cpp
uint16_t max_retries
```

Maximum number of retry attempts (0 = disabled, no auto-reconnect).

If set, the manager will stop allowing retries after this many attempts. Use 0 to disable auto-reconnect entirely. Default: 0 (disabled)

### `fast_retries`

```cpp
uint8_t fast_retries
```

Number of fast retries before exponential backoff begins.

On brief network blips (WiFi reassociation, DNS timeout), the first retry often succeeds. Use a short fixed delay for these initial attempts to recover quickly from transient failures.

### `fast_delay_ms`

```cpp
uint32_t fast_delay_ms
```

Delay for fast retries (milliseconds).

Used for the first `fast_retries` attempts before switching to exponential backoff.

### `ReconnectConfig`

```cpp
ReconnectConfig()
```

Default constructor with sensible defaults.

Initializes with: - 1 second initial delay - 30 second max delay - 2x multiplier - 10% jitter - Infinite retries - 1 fast retry at 200ms

## class `ryu_ldn::network::ReconnectManager`

Reconnection manager with exponential backoff.

Manages retry timing for network reconnection attempts. Provides exponential backoff with optional jitter to spread out retry attempts and avoid overwhelming the server.

State Diagram[Initial] | | get_next_delay_ms() v [Waiting] <--+ | | | record_failure() v | [Backoff]---+ | | reset() v [Initial]

### `ReconnectManager`

```cpp
ReconnectManager()
```

Constructor with default configuration.

Creates a reconnect manager with default settings: - 1s initial delay - 30s max delay - 2x multiplier - 10% jitter @gdb{tag="NETWORK:CONNECTION", msg="ReconnectManager created"}

Initializes the manager with default settings suitable for most reconnection scenarios: - 1 second initial delay - 30 second maximum delay - 2x multiplier (doubling) - 10% jitter - Infinite retries

The retry count starts at 0 and the initial delay is pre-calculated.

### `ReconnectManager`

```cpp
ReconnectManager(const ReconnectConfig &config)
```

Constructor with custom configuration.

Allows customizing all backoff parameters for specific use cases. For example, a more aggressive retry strategy might use: - 500ms initial delay - 10s max delay - 1.5x multiplier

**Parameters**

- `config` — Custom configuration parameters
- `config` — Custom configuration parameters

### `get_next_delay_ms`

```cpp
uint32_t get_next_delay_ms() const
```

Get the delay for the next retry attempt.

Calculates the delay based on the current retry count and configuration. Does NOT increment the retry counter - call record_failure() after a failed attempt.

Returns the pre-calculated delay based on the current retry count. This method is const and does not modify state - call record_failure() after a failed connection attempt to increment the counter.

**Returns:** Delay in milliseconds before next retry @gdb{tag="NETWORK:CONNECTION", msg="Getting next backoff delay"}

### `get_next_delay_ms_with_jitter`

```cpp
uint32_t get_next_delay_ms_with_jitter(uint32_t seed) const
```

Get delay with jitter applied.

Get delay with random jitter applied.

Same as get_next_delay_ms() but applies random jitter based on the configured jitter percentage.

Adds random variation to the base delay to prevent thundering herd. The jitter is calculated using a simple hash of the provided seed to generate pseudo-random variation within the configured range.

For example, with 10% jitter and 1000ms base delay: - Minimum: 900ms (1000 * 0.9) - Maximum: 1100ms (1000 * 1.1)

**Parameters**

- `seed` — Random seed for jitter calculation (e.g., tick count)
- `seed` — Random seed (e.g., system tick count, time)

**Returns:** Delay in milliseconds with jitter applied

### `should_retry`

```cpp
RetryResult should_retry() const
```

Check if retry should be attempted.

Checks whether a retry should be attempted based on the maximum retry configuration.

Evaluates whether a retry attempt is permitted based on the maximum retry configuration. max_retries = 0 disables auto-reconnect entirely.

**Returns:** RetryResult::ShouldRetry if OK to retry

### `record_failure`

```cpp
void record_failure()
```

Record a connection failure.

Increments the retry counter, which increases the backoff delay for the next attempt. @gdb{tag="NETWORK:CONNECTION", msg="Recording connection failure"}

Increments the retry counter and recalculates the delay for the next attempt. Call this method after each failed connection attempt to increase the backoff delay.

The delay will grow exponentially until reaching max_delay_ms, after which it stays constant.

### `reset`

```cpp
void reset()
```

Reset the manager after successful connection.

Resets the retry counter to zero, so the next failure will start with the initial delay again. @gdb{tag="NETWORK:CONNECTION", msg="Resetting reconnect state"}

Resets the retry counter to zero, so the next failure will start the backoff sequence from the beginning. Call this method after a successful connection is established.

### `get_retry_count`

```cpp
uint32_t get_retry_count() const
```

Get current retry attempt count.

**Returns:** Number of retries since last reset

### `get_current_delay_ms`

```cpp
uint32_t get_current_delay_ms() const
```

Get current calculated delay (without jitter).

**Returns:** Current delay in milliseconds

### `get_config`

```cpp
const ReconnectConfig & get_config() const
```

Get the configuration.

**Returns:** Reference to current configuration @gdb{tag="NETWORK:STATE_MACHINE", msg="ReconnectManager get_config"}

### `set_config`

```cpp
void set_config(const ReconnectConfig &config)
```

Update configuration.

Update configuration at runtime.

Allows changing configuration at runtime. Does NOT reset the retry counter.

Allows changing the backoff parameters without creating a new manager instance. The retry count is preserved, but the delay is recalculated with the new parameters.

**Parameters**

- `config` — New configuration to use @gdb{tag="NETWORK:STATE_MACHINE", msg="ReconnectManager set_config"}
- `config` — New configuration to use
