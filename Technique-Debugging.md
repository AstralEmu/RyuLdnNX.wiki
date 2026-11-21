# Technical debugging guide

How to debug the sysmodule and the overlay with GDB through Atmosphere's built-in GDB stub. The supported entry point is `make debug IP=<SWITCH_IP> [PID=<pid>]` (the `debugger` compose service, `scripts/debugger/debug.sh`); the manual procedure below explains what it automates.

## Prerequisites

- Atmosphere >= 1.2.4
- `aarch64-none-elf-gdb` (shipped in the dev container; devkitPro on a bare host)
- libncurses5 (Linux hosts only, outside the container)

## Atmosphere configuration

### 1. Enable the GDB stub

Create or edit `sd:/atmosphere/config/system_settings.ini`:

```ini
[atmosphere]
; Disable HTC (Host Target Communication) to avoid conflicts
enable_htc = u8!0x0
; Enable the standalone GDB stub
enable_standalone_gdbstub = u8!0x1
```

### 2. Disable dmnt

Atmosphere's debug monitor (dmnt) conflicts with GDB. If you use EdiZon or cheats, disable them temporarily by renaming the content folder on the SD card:

```bash
mv sd:/atmosphere/contents/010000000000000D sd:/atmosphere/contents/010000000000000D.bak
```

## Connecting

1. Get the console IP: `System Settings > Internet > Connection Status`.
2. Start GDB (`make debug IP=<SWITCH_IP>`, or `aarch64-none-elf-gdb` by hand).
3. Connect: `(gdb) target extended-remote <SWITCH_IP>:22225`
4. List processes: `(gdb) monitor get info` (ryu_ldn_nx's PID is listed there).
5. Attach: `(gdb) attach <PID>`

## ASLR and symbols

The Switch randomises module base addresses at every boot, so symbols must be loaded with an offset.

### Automatic (recommended)

The provided `.gdbinit` reads the PC register and aligns it on a 1 MB boundary to find the module base:

```gdb
(gdb) autoload-sysmodule   # load the sysmodule symbols
(gdb) autoload-overlay     # or the overlay's
(gdb) autobase             # only print the base address
```

### Manual, from the mappings

```gdb
(gdb) monitor get mappings
# Address              Size               Permissions  Name
# 0x0000007100000000   0x0000000000010000 r-x          .text
# The base address is the first region (0x7100000000 here)
(gdb) symbol-file sysmodule/ryu_ldn_nx.elf -o 0x7100000000
```

The offset is `runtime_address - address_in_elf`. Check the ELF's load address with `readelf -l sysmodule/ryu_ldn_nx.elf | grep LOAD` (usually `0x0`).

## Tracepoints

Tracepoints are generated from `@gdb{}` annotations in the sources:

```bash
python3 scripts/gdb_codegen.py generate
python3 scripts/gdb_codegen.py verify
```

## Useful GDB commands

```gdb
(gdb) break ryu_ldn::config::ConfigManager::Initialize
(gdb) continue
(gdb) step
(gdb) next
(gdb) backtrace
(gdb) print variable_name
(gdb) x/10x 0xADDRESS
(gdb) detach
(gdb) quit
```

## Debugging the overlay

The Tesla overlay works the same way:

```gdb
(gdb) target extended-remote <IP>:22225
(gdb) monitor get info          # find the overlay's PID
(gdb) attach <PID>
(gdb) symbol-file overlay/ryu_ldn_nx_overlay.elf -o 0xOFFSET
```

## Debug build

Reduced optimisation for easier debugging:

```bash
cd sysmodule && ATMOSPHERE_BUILD_FOR_DEBUGGING=1 make
cd overlay && make DEBUG=1
```

## Troubleshooting

- **"Connection refused"**: check that `enable_standalone_gdbstub = u8!0x1` is in `system_settings.ini` and that the console is on the same network.
- **"Cannot attach to process"**: disable dmnt (see above); only one debugger can be attached at a time.
- **Symbols not found**: use the right `.elf`, check the offset with `monitor get info`, rebuild with debug symbols (`-g`, on by default).
- **Crash at boot**: the kernel panic `DABRT 0x101` comes from SD card access, not from debugging; use the `ams::fs` API.

## References

- [GDB for Switch Modding Cheatsheet](https://gist.github.com/jam1garner/c9ba6c0cff150f1a2480d0c18ff05e33)
- [Debugging sysmodules on the Switch](https://periwinkle.sh/blog/nxgdb/)
- [sys-gdbstub](https://github.com/mossvr/sys-gdbstub)
