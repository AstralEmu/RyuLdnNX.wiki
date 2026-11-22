# `sysmodule/source/network/dns_wrap.cpp`

Linker wrappers for resolver functions that crash in our sysmodule.

libnx's getaddrinfo() / gethostbyname() / getnameinfo() route to the `sfdnsres` system service. From the boot2 sysmodule context (TitleID 0x4200000000000010) those calls reliably DABRT — likely because of a resource-limit / capability mismatch around the way the service hands out a TransferMemory-backed buffer. Diagnosed in upnp_port_mapper's BSD pre-flight test where `getaddrinfo("239.255.255.250","1900",AF_INET)` never returned and never logged a result line — the syscall chain panics inside libnx before getting back to us.

This compilation unit defines `__wrap_*` versions and the Makefile adds the linker options `-Wl,--wrap=getaddrinfo`, `--wrap=freeaddrinfo`, `--wrap=getnameinfo` and `--wrap=gai_strerror`. The linker redirects every call (including those baked into `libminiupnpc.a`) to these implementations, so miniupnpc's SSDP discovery + HTTP control flow can run without ever touching sfdnsres.

**Scope of substitution**: IPv4 numeric literals are resolved via `inet_pton`. Hostname resolution is performed via direct UDP DNS queries to the configured (or fallback) DNS server, bypassing sfdnsres entirely. This allows both IP-literal and hostname-based lookups to work from the boot2 sysmodule context.

**Copyright:** Copyright (c) 2026 ryu_ldn_nx contributors @license GPL-2.0-or-later

## struct `AddrinfoStorage`

Storage struct for contiguous addrinfo + sockaddr_in allocation.

addrinfo and sockaddr_in are allocated together to keep the ai_addr pointer valid after a single malloc/free. Using a struct (not union) ensures ai_family and sa.sin_addr.s_addr occupy separate memory, preventing the overlap bug where assigning ai_family = AF_INET (2) corrupted the resolved IP address on ARM64.

### `ai`

```cpp
struct addrinfo ai
```

Result node handed to the caller; ai_addr points at sa.

### `sa`

```cpp
struct sockaddr_in sa
```

IPv4 socket address referenced by ai.ai_addr.

## Functions and declarations

### `StoragePtr`

```cpp
using StoragePtr = std::unique_ptr<AddrinfoStorage, void (*)(void*)>
```

Owner of one malloc'd AddrinfoStorage node.

### `FALLBACK_DNS_IP`

```cpp
uint32_t FALLBACK_DNS_IP
```

Fallback DNS server IP when nifm provides none (8.8.8.8, big-endian).

### `DNS_QUERY_ID_SEED`

```cpp
uint16_t DNS_QUERY_ID_SEED
```

Seed for the per-query DNS query ID counter.

### `DNS_RECEIVE_TIMEOUT_SEC`

```cpp
time_t DNS_RECEIVE_TIMEOUT_SEC
```

DNS receive timeout (seconds) for the UDP query socket.

### `DNS_PORT`

```cpp
uint16_t DNS_PORT
```

Standard DNS server port.

### `MAX_DNS_LABEL_LEN`

```cpp
size_t MAX_DNS_LABEL_LEN
```

Maximum length of a single DNS label (bytes).

### `DNS_NAME_BUFFER_SIZE`

```cpp
size_t DNS_NAME_BUFFER_SIZE
```

Buffer size for an encoded DNS name (max 255 bytes wire form).

### `DNS_HEADER_SIZE`

```cpp
size_t DNS_HEADER_SIZE
```

Fixed size of the DNS header (bytes).

### `DNS_QTYPE_QCLASS_SIZE`

```cpp
size_t DNS_QTYPE_QCLASS_SIZE
```

Size of the QTYPE+QCLASS trailer following the question name (bytes).

### `DNS_FLAG_RD`

```cpp
uint8_t DNS_FLAG_RD
```

DNS header flag: Recursion Desired (RD) bit.

### `DNS_RCODE_MASK`

```cpp
uint16_t DNS_RCODE_MASK
```

Mask for the RCODE field in the DNS flags word.

### `DNS_QR_MASK`

```cpp
uint16_t DNS_QR_MASK
```

Mask for the QR (response) bit in the DNS flags word.

### `DNS_TC_MASK`

```cpp
uint16_t DNS_TC_MASK
```

Mask for the TC (truncation) bit in the DNS flags word.

### `DNS_RCODE_NXDOMAIN`

```cpp
uint16_t DNS_RCODE_NXDOMAIN
```

DNS RCODE: NXDOMAIN (name does not exist).

### `DNS_RCODE_SERVFAIL`

```cpp
uint16_t DNS_RCODE_SERVFAIL
```

DNS RCODE: SERVFAIL (server failure).

### `DNS_RCODE_REFUSED`

```cpp
uint16_t DNS_RCODE_REFUSED
```

DNS RCODE: REFUSED (server refused the query).

### `DNS_RR_FIXED_SIZE`

```cpp
size_t DNS_RR_FIXED_SIZE
```

Fixed-size prefix of a resource record (TYPE+CLASS+TTL+RDLENGTH, bytes).

### `DNS_TYPE_A`

```cpp
uint16_t DNS_TYPE_A
```

DNS resource record TYPE: A (IPv4 address).

### `DNS_CLASS_IN`

```cpp
uint16_t DNS_CLASS_IN
```

DNS resource record CLASS: IN (Internet).

### `DNS_RDLENGTH_IPV4`

```cpp
uint16_t DNS_RDLENGTH_IPV4
```

Expected RDLENGTH for an A record (IPv4 = 4 bytes).

### `DNS_COMPRESSION_PTR_MASK`

```cpp
uint8_t DNS_COMPRESSION_PTR_MASK
```

Compression-pointer mask (top 2 bits of a label length byte).

### `DNS_MESSAGE_BUFFER_SIZE`

```cpp
size_t DNS_MESSAGE_BUFFER_SIZE
```

Buffer size for a DNS query/response packet (bytes).

### `HEX_DUMP_MAX_BYTES`

```cpp
size_t HEX_DUMP_MAX_BYTES
```

Maximum bytes dumped in the hex-dump diagnostic.

### `HEX_DUMP_BYTES_PER_LINE`

```cpp
size_t HEX_DUMP_BYTES_PER_LINE
```

Bytes per line in the hex-dump diagnostic.

### `MAX_RESOLVED_IPS`

```cpp
int MAX_RESOLVED_IPS
```

Maximum number of A records returned by a single getaddrinfo call.

### `__wrap_freeaddrinfo`

```cpp
void __wrap_freeaddrinfo(struct addrinfo *res)
```

Forward declaration for EAI_MEMORY cleanup in __wrap_getaddrinfo.

Frees a list built by __wrap_getaddrinfo.

Each node is one malloc block (addrinfo + sockaddr_in), so a single std::free per node releases ai_addr too.

**Parameters**

- `res` — Head of the list; null is accepted (no-op).

### `AllocStorage`

```cpp
StoragePtr AllocStorage()
```

Allocates one addrinfo node, owned until handed to the caller.

The block is malloc'd (not new'd) because the list is released by __wrap_freeaddrinfo with a single std::free per node, as the C getaddrinfo contract requires.

**Returns:** Owning pointer; null when the heap is exhausted.

### `__wrap_getaddrinfo`

```cpp
int __wrap_getaddrinfo(const char *node, const char *service, const struct addrinfo *hints, struct addrinfo **res)
```

IPv4-only replacement for getaddrinfo (linker `--wrap` target).

Accepts an IPv4 literal, resolves a hostname through the built-in DNS client (ResolveHostnameDns), or, when `node` is null, yields the loopback (or wildcard with AI_PASSIVE) address. The result is a heap list released with __wrap_freeaddrinfo. Only AF_INET and AF_UNSPEC are supported; `service` is parsed as a numeric port (atoi), never as a service name.

**Parameters**

- `node` — Hostname or dotted IPv4 literal; may be null if `service` is not.
- `service` — Numeric port string; may be null if `node` is not.
- `hints` — Optional filter; only ai_family, ai_socktype, ai_protocol and the AI_PASSIVE flag are honored. May be null.
- `res` — Receives the head of the addrinfo list, or null on failure.

**Returns:** 0 on success, otherwise an EAI_* code (EAI_SYSTEM if `res` is null, EAI_NONAME, EAI_FAMILY, EAI_AGAIN, EAI_FAIL, EAI_MEMORY).

### `__wrap_getnameinfo`

```cpp
int __wrap_getnameinfo(const struct sockaddr *sa, socklen_t salen, char *host, socklen_t hostlen, char *serv, socklen_t servlen, int flags)
```

Numeric-only getnameinfo replacement (no reverse DNS).

Formats the IPv4 address with inet_ntop and the port in decimal. Flags are ignored.

**Parameters**

- `sa` — Socket address; must be AF_INET.
- `salen` — Size of `sa` in bytes; must cover a sockaddr_in.
- `host` — Receives the dotted address; skipped if null or `hostlen` is 0.
- `hostlen` — Capacity of `host` in bytes.
- `serv` — Receives the port number; skipped if null or `servlen` is 0.
- `servlen` — Capacity of `serv` in bytes.
- `flags` — Ignored.

**Returns:** 0 on success, EAI_FAMILY for a bad address, EAI_OVERFLOW if `host` is too small.

### `__wrap_gai_strerror`

```cpp
const char * __wrap_gai_strerror(int)
```

gai_strerror replacement returning one fixed message.

The EAI_* code argument is ignored.

**Parameters**

- `ecode` — EAI_* code (unnamed in the definition, ignored).

**Returns:** Static string "dns error"; never null, must not be freed.
