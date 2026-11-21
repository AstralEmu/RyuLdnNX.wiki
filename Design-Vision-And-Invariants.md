# Vision and invariants

The goal: Nintendo LDN multiplayer on a modded Switch, with zero configuration, over a Ryujinx LDN server, replacing the `ldn_mitm` + `lanplay` + `pcap` stack with one sysmodule that survives without human intervention.

Invariants that must hold across every change:

- **Byte order.** LDN IPs are in Ryujinx format (big-endian read as `uint32`); `sockaddr_in.sin_addr` is network order. One conversion per boundary, never two.
- **Node identity.** `FindLocalNodeId()` returns `0xFF` for "not found"; node `0` is a valid host.
- **Response signalling.** Only response-type packets wake `WaitForResponse`.
- **Shared state.** `m_network_info` is read and written only under `m_shared_mutex`.
- **Memory.** No growth of the heap or thread stacks without a measured need.
- **Reconnect semantics.** `max_reconnect_attempts = 0` means no retry at all.
- **Wire layout.** Padding mirrors C#'s default `StructLayout`; changing it needs evidence from the Ryujinx source.
