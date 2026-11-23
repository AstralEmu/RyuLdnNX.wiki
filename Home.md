# ryu_ldn_nx

**ryu_ldn_nx** is an Atmosphere sysmodule for the Nintendo Switch that bridges Nintendo's LDN (Local Data Network) multiplayer to Ryujinx LDN servers over TCP. It replaces the `ldn_mitm` + `lanplay` + `pcap` stack with a single zero-config sysmodule, so "local wireless" games can be played with friends anywhere.

This wiki is the project's durable documentation. Players start with the **User** pages; contributors start with the **Technique** pages; anyone resuming work starts with **Handoff — Current state**. The sections below are generated from the page list.

<!-- gen:toc start -->
### Handoff — live state & impact map

Compact real-time state, the changes log, and the per-module impact map. Read this first when resuming work.

- [Changes log](Handoff-Changes)
- [Handoff — Current state](Handoff-Current-State)
- [Handoff — Decisions](Handoff-Decisions)
- [Handoff — Delegation](Handoff-Delegation)
- [Handoff — Dev flow](Handoff-Dev-Flow)
- [Handoff — Development](Handoff-Development)
- [Gate placement proposal](Handoff-Gate-Placement)
- [Handoff — Known issues](Handoff-Known-Issues)
- [Handoff — Project overview](Handoff-Project-Overview)
- [Handoff — Research progress](Handoff-Research-Progress)

### Technical docs

How the system is built, for a contributor: the architecture, the file map, configuration and integrations, plus the technical changelog.

- [Architecture](Handoff-Architecture)
- [Configuration](Handoff-Configuration)
- [Features](Handoff-Features)
- [File map](Handoff-File-Map)
- [Integrations](Handoff-Integrations)
- [Technical build guide](Technique-Building)
- [Technical changelog](Technique-Changelog)
- [Technical contributing guide](Technique-Contributing)
- [Technical debugging guide](Technique-Debugging)
- [Technical get-started](Technique-Get-Started)
- [Technical overview](Technique-Overview)
- [Repository overview](Technique-Repository-Overview)

### User docs

User-facing prose and the user changelog, in plain language.

- [User changelog](User-Changelog)
- [User configuration](User-Configuration)
- [User get-started](User-Get-Started)
- [User overlay guide](User-Overlay)
- [User overview](User-Overview)
- [User troubleshooting](User-Troubleshooting)

### Direction — design, vision & roadmap

The project's direction: design notes on non-obvious mechanisms, the standing decisions, and the planned path.

- [Index](Design) — single entry point
- [Roadmap](Roadmap-Critical-Path)

### Code reference

Generated from docstrings — do not edit by hand.

- [Source code reference](Reference)
- [IPC Commands](Reference-IPC-Commands)
- [RyuLdn Protocol](Reference-Protocol)
<!-- gen:toc end -->
