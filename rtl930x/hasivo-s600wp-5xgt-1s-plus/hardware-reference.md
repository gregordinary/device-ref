# Hasivo S600WP-5XGT-1S+ hardware reference

This board-level reference covers the Hasivo S600WP-5XGT-1S+, a six-port 10G managed switch
with PoE, built on a Realtek RTL930x switch SoC. It states the board's parts, ports, console
and limits. It is compiled from one reference unit, two published reviews, the community's
forum reports and OpenWrt's trees for related Hasivo boards. It is not a manufacturer
publication.

The reference unit was measured on 2026-12-06 under its stock firmware 7.5.5, with the case
closed. "The reference unit" below means that unit. Its results are `[measured]`. Every other
claim is `[source]`, `[consensus]`, `[reported]` or `[inferred]`. A claim about another
Hasivo board names that board. Related documents:

- [Stock firmware](stock-firmware.md): the vendor U-Boot, the flash layout, the stock
  software, its network surface and its CLI

## Overview

| Property | Value |
|---|---|
| Product | Hasivo S600WP-5XGT-1S+, hardware version 1.0 |
| Class | Six-port 10G managed switch, four ports with PoE |
| SoC | Realtek RTL930x family. A review names the RTL9303 |
| System memory | 256 MiB |
| Storage | 32 MiB flash |
| Ethernet | Five 10GBASE-T copper ports and one SFP+ cage |
| PoE | One 802.3bt port and three 802.3at ports |
| Console | RJ45, 38400 8N1 |
| Power | Internal supply, 210 W |

Sources: [measured][CLI][WEB] for the memory, storage, ports, PoE classes and console rate.
The sections below cite the rest.

## Identity

The reference unit's front panel reads `S600WP-5XGT-1S+` and "Full 10G L3 Managed PoE
Switch". Its underside label reads `S600WP-4XGT-1XGT-1SX-L2` [measured]. The underside name
counts four copper 10G ports, one more copper 10G port and one SFP+ port [inferred].

The firmware names the product `S600WP-5XGT-1S+`, hardware version 1.0 [measured][CLI]. It
reports itself as the "Layer 2 Switch" firmware, and the factory data marks the unit a layer 2
switch [measured][CLI]. The front panel's "L3" and the firmware's layer 2 name disagree.
The web interface reports the SNMP object ID `1.3.6.1.4.1.12284.103` [measured][WEB].

ServeTheHome found the S600W's main board silkscreened `S600WP-5XGT-1S+`. The review states
that the PoE and non-PoE versions share that board [reported][STHW][STHP]. The reviewed
S600WP-5XGT-1SX-SE has this board's six ports and the same PoE split [reported][STHP].

The factory data carries a serial-number field, empty on the reference unit [measured][CLI].

## Parts

| Part | What is known |
|---|---|
| SoC | RTL930x family: the U-Boot file name and the kernel's build tag carry `9300` [measured][CLI]. ServeTheHome names the RTL9303 [reported][STHP][STHW] |
| 10GBASE-T PHYs | Five, under heatsinks. No part number is published [reported][STHW] |
| PoE | A daughterboard above the main board carries the four PoE ports [reported][STHP]. The controller is not identified |
| Power supply | Internal, 210 W, with 180 W for PoE by Hasivo's figure [reported][STHP] |
| Memory | 256 MiB [inferred]. The kernel reports 255416 KiB [measured][CLI] |
| Flash | 32 MiB [measured][CLI]. The part is not identified |

The PoE version leaves the main board's DC input unpopulated [reported][STHP].

## Ports

| CLI name | Port | PoE |
|---|---|---|
| `ge1/1` | 10GBASE-T | 802.3bt. The CLI's type is `Super`, class `BT` |
| `ge1/2` | 10GBASE-T | 802.3at. The CLI's type is `Normal`, class `AT` |
| `ge1/3` | 10GBASE-T | 802.3at, as `ge1/2` |
| `ge1/4` | 10GBASE-T | 802.3at, as `ge1/2` |
| `ge1/5` | 10GBASE-T, set apart on the front panel | None |
| `xe1/6` | SFP+ | None |

Sources: [measured][CLI] for the names, types and classes. Hasivo rates the 802.3bt port at
90 W and the others at 30 W [reported][STHP].

The CLI names each copper port `ge`, although each runs at 10G [measured][CLI]. Every port and
the VLAN interface report one base MAC address, which the factory data carries
[measured][CLI].

The factory configuration caps PoE at 150 W (`poe max-power 150`), and the factory data
carries the same figure as `set_power` [measured][CLI]. The cap is below the 180 W Hasivo
quotes for the supply [reported][STHP]. The configuration command `perpetual poe` exists
[measured][CLI]. By its name it keeps PoE up across a reboot [inferred].

## Console

The console is an RJ45 jack on the front panel. The stock firmware's serial settings read
38400 baud, 8 data bits, no parity, 1 stop bit and no flow control [measured][WEB]. OpenWrt's
trees for related Hasivo boards set the same rate [source][OWDTS].

Hasivo's RJ45 console ports carry RS-232 levels through a 3232-type transceiver, wired with
the Cisco pinout [consensus][H179][H180][H609][H616]. The reference unit's port was not
measured. The same design is [inferred].

> [!CAUTION]
> **Use an RS-232 console cable with the Cisco pinout, never a 3.3 V TTL adapter.** RS-232
> levels exceed what a TTL adapter's input accepts [consensus][H181][H616].

The CLI lists a console session, `vty[0] connected from Console`, with no cable attached
[measured][CLI].

## Memory and storage

The kernel reports 255416 KiB of memory [measured][CLI], which is 256 MiB of DRAM less the
kernel's reservations [inferred]. OpenWrt's S600WP-5GT-2S+ tree declares 256 MiB, at `0x0`
[source][OWDTS]. Its S1100W-8XGT-SE trees declare 512 MiB, as 256 MiB at `0x0` and 256 MiB of
high memory at `0x20000000` [source][OWDTS]. Its F1100W-4SX-4XGT trees come in a `-512mb`
variant [source][OWDTS], so memory size can differ within one model [inferred].

The stock firmware reports 32 MiB of flash [measured][CLI]. Its partitions are in
[the stock firmware's flash layout](stock-firmware.md#flash-layout).

## OpenWrt

OpenWrt carries no tree for this board at main commit `e4f75793b06b` (2026-12-07)
[source][OWDTS]. It carries trees for these related Hasivo boards [source][OWDTS]:

| Tree | Board |
|---|---|
| `rtl9303_hasivo_s600wp-5gt-2s-plus.dts` | S600WP-5GT-2S+: five 2.5G copper ports and two SFP+ cages |
| `rtl9303_hasivo_s600wp-5gt-2sx-se.dts` | S600WP-5GT-2SX-SE |
| `rtl9303_hasivo_s1100wp-8xgt-se.dts` | S1100WP-8XGT-SE: eight 10G copper ports with PoE |
| `rtl9303_hasivo_s1100w-8xgt-se.dts` | S1100W-8XGT-SE, without PoE |
| `rtl9303_hasivo_s1100wp-8gt-se.dts` | S1100WP-8GT-SE |
| `rtl9303_hasivo_f1100w-4sx-4xgt.dts` and `rtl9303_hasivo_f1100wp-4sx-4xgt.dts` | F1100W(P)-4SX-4XGT, each with a 512 MiB variant |
| `rtl9302_hasivo_s1100wp-8gt-2s-plus.dts` | S1100WP-8GT-2S+, on the RTL9302 |

The S600WP-5GT-2S+ tree is this board's nearest relative. Its compatible is
`"hasivo,s600wp-5gt-2s-plus", "realtek,rtl9303-soc"` [source][OWDTS]. It describes the
following [source][OWDTS]:

- A Hasivo HS104 PoE controller on a GPIO-driven I2C bus
- An STC8 microcontroller, `hasivo,stc8-mfd`, driving port LEDs
- A JEDEC SPI NOR flash
- The console at 38400 baud

Whether this board carries the same parts is not measured.

The S600WP-5GT-2S+ tree lays out a 32 MiB SPI NOR, the size this board reports
[source][OWDTS]:

| Partition | Offset | Size |
|---|---|---|
| `u-boot` | `0x0` | `0xe0000` |
| `u-boot-env` | `0xe0000` | `0x10000` |
| `u-boot-env2` | `0xf0000` | `0x10000` |
| `jffs` | `0x100000` | `0x100000` |
| `jffs2` | `0x200000` | `0x100000` |
| `firmware` | `0x300000` | `0x1d00000` |

The S1100W-8XGT-SE trees share the first five partitions. Their flash is 16 MiB, with a
12 MiB `firmware` and a 1 MiB `oeminfo` at `0xf00000` [source][OWDTS]. The 1 MiB this board's
stock firmware calls U-Boot spans the first three partitions above [inferred].

Forum reports through August 2026 describe PoE control under OpenWrt as partial, and as
varying by board [reported][H578][H602][H619].

## Sources

Citation keys:

- `[OWDTS]`: OpenWrt `target/linux/realtek/dts/`, main branch at commit `e4f75793b06b`
  (2026-12-07). The directory listing, `rtl9303_hasivo_s600wp-5gt-2s-plus.dts`,
  `rtl9303_hasivo_s1100wp-8xgt-se.dts` and `rtl9303_hasivo_s1100w-8xgt-se-common.dtsi`.
- `[STHP]`: ServeTheHome, "The Hasivo S600WP-5XGT-1SX-SE Might Be The Best 6-port 10GbE
  Switch with PoE", 2024-12-18, all three pages.
- `[STHW]`: ServeTheHome, "Hasivo S600W-5XGT-1SX-SE A Six Port 10G Switch", 2025-01-03, all
  three pages.
- `[H<n>]`: post n of the OpenWrt forum thread "Hasivo switches", topic 151758, read
  2026-12-06 to its last page.

Captures from the reference unit, kept with its evidence outside this repository. All were
taken on 2026-12-06, under stock firmware 7.5.5:

- `[CLI]`: SSH and Telnet sessions with the stock CLI. They carry a full `show tech-support`,
  `show version`, `show mqtt`, `show sntp` and `show privilege`. They also carry the command
  lists of the user, privileged and configuration modes, and of `debug`, `set`, `system`,
  `download`, `upload` and `copy`.
- `[WEB]`: the web interface's frameset, its System menu, and its System Information and
  Serial Information pages.
