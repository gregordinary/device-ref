# Hasivo S600WP-5XGT-1S+ hardware reference

This board-level reference covers the Hasivo S600WP-5XGT-1S+, a six-port 10G managed switch
with PoE, built on a Realtek RTL930x switch SoC. It states the board's parts, ports, console
and limits. It is compiled from one reference unit, two published reviews, the community's
forum reports and OpenWrt's trees for related Hasivo boards. It is not a manufacturer
publication.

The reference unit was measured under its stock firmware 7.5.5: over the network on 2026-12-06,
and at its console on 2026-12-09. Its boards were photographed with the case open on
2026-12-09, the PoE board on and off. On 2026-12-10 it ran OpenWrt from RAM, and a result
under that kernel names it: `[measured, 2026-12-10, 6.18.36]`. On 2026-12-11 its switch was
read through the stock kernel's SDK diagnostic shell.

"The reference unit" below means that unit. Its results are `[measured]`. Every other claim is
`[source]`, `[consensus]`, `[reported]` or `[inferred]`. A claim about another Hasivo board
names that board. Related documents:

- [Stock firmware](stock-firmware.md): the vendor U-Boot, the boot sequence, the flash layout,
  the stock software, its network surface and its CLI
- [OpenWrt status](openwrt-status.md): what OpenWrt drives on the board

## Overview

| Property | Value |
|---|---|
| Product | Hasivo S600WP-5XGT-1S+, hardware version 1.0 |
| Class | Six-port 10G managed switch, four ports with PoE |
| Boards | Main board `S600WP-5XGT-1S+ V1.01`, PoE board `HS-4Port-2021 V1.01` and a power supply board |
| SoC | Realtek RTL9303 |
| System memory | 256 MiB DDR3 |
| Storage | 32 MiB SPI NOR flash, Macronix MX25L25645G |
| Ethernet | Five 10GBASE-T copper ports and one SFP+ cage |
| PoE | One 802.3bt port and three 802.3at ports, under a Hasivo HS104 controller |
| Console | RJ45, 38400 8N1 |
| Power | Internal supply, 210 W |

Sources: [measured][CLI][WEB][BOOT][PHOTO] for the boards, memory, storage, ports, PoE and
console. The sections below cite the rest.

## Identity

The reference unit's front panel reads `S600WP-5XGT-1S+` and "Full 10G L3 Managed PoE
Switch". Its underside label reads `S600WP-4XGT-1XGT-1SX-L2` [measured]. The underside name
counts four copper 10G ports, one more copper 10G port and one SFP+ port [inferred].

The firmware names the product `S600WP-5XGT-1S+`, hardware version 1.0 [measured][CLI]. It
reports itself as the "Layer 2 Switch" firmware, and the factory data marks the unit a layer 2
switch [measured][CLI]. The front panel's "L3" and the firmware's layer 2 name disagree.
The web interface reports the SNMP object ID `1.3.6.1.4.1.12284.103` [measured][WEB].

U-Boot's environment names the board model `RTL9303_5x8261BE_2XGE_ZHIHUI` [measured,
2026-12-09][UBOOT].

The reference unit's main board is silkscreened `hasivo` and `S600WP-5XGT-1S+ V1.01`. Its PoE
board is silkscreened `HS-4Port-2021 V1.01` [measured, 2026-12-09][PHOTO].

ServeTheHome found the S600W's main board silkscreened `S600WP-5XGT-1S+`. The review states
that the PoE and non-PoE versions share that board [reported][STHW][STHP]. The reviewed
S600WP-5XGT-1SX-SE has this board's six ports and the same PoE split [reported][STHP].

The non-PoE S600W-5XGT-1S+ carries an STC8G1K08 and a DM2016N, the parts at U23 and U19 here
[reported][H482]. Its U-Boot names the board model `RTL9303_5x8261BE_2XGE_ZHIHUI`, as the
reference unit's does [reported][H440].

The factory data carries a serial-number field, empty on the reference unit [measured][CLI].

## Parts

| Part | What is known |
|---|---|
| SoC | RTL9303. The SoC reports chip ID 9303 and family 9300 to the SDK [measured, 2026-12-11, 3.18.24][DIAG]. U-Boot's board model names it [measured][UBOOT], and so does ServeTheHome [reported][STHP][STHW]. U-Boot's banner names the family, `Board: RTL9300` [measured][BOOT]. The SoC sits under a heatsink held by two push pins, and its marking is not read [measured][PHOTO] |
| Clocks | CPU 800 MHz, LX bus 175 MHz and DDR 600 MHz, as U-Boot reports them [measured][BOOT] |
| Memory | 256 MiB of DDR3 in one chip. U-Boot reports `256 MB` [measured][BOOT]. The chip's visible marking, `B2G16` and `46F BCK0`, matches Samsung's K4B2G1646F-BCK0, a 2 Gbit ×16 DDR3 part [inferred][PHOTO] |
| Flash | U10, a Macronix MX25L25645GM2I-08G: a 256 Mbit SPI NOR in a 200-mil SOP-8 [measured][PHOTO]. It answers JEDEC ID `C2 20 19` [measured][BOOT] |
| 10GBASE-T PHYs | Five, each under its own heatsink beside its own oscillator, `OSC1` to `OSC5` [measured][PHOTO]. Five RTL8261BE [inferred], from U-Boot's board model [measured][UBOOT]. OpenWrt's driver binds all five as RTL8261BE, and each reports its temperature [measured, 2026-12-10, 6.18.36][OWBOOT] |
| 10G transformers | Hasivo `HS2406XT` at T4, T6, T8 and T10, and `HS2409XT` at T2 [measured][PHOTO]. Which port each serves is not traced |
| PoE board | `HS-4Port-2021 V1.01`, above the main board. It carries the PoE controller, four DPAK MOSFETs and 0.25 Ω sense resistors [measured][PHOTO] |
| PoE controller | Hasivo HS104PTI, a TSSOP-28 on the PoE board [measured][PHOTO] |
| LED microcontroller | U23, an STC8G1K08 in SOP-16 [measured][PHOTO] |
| Software-protection chip | U19, an SDMC DM2016N in SOP-8 [measured][PHOTO]. The DM2016 holds a 128-bit secret key and 1024 bits of EEPROM, behind an I2C interface [source][DM2016] |
| Console transceiver | U8, a 3PEAK `3232E` RS-232 transceiver in SOP-16, beside the console jack [measured][PHOTO] |
| Power supply | A separate board, for AC 100-245 V at 50/60 Hz, behind a T3.15 A fuse. Its transformer is labeled `HS52180 V1` [measured][PHOTO]. Hasivo quotes 210 W, with 180 W for PoE [reported][STHP]. The supply's output voltage is not measured |
| Cooling | Two two-wire fans at the rear, on the main board's fan headers [measured][PHOTO] |

The PoE version leaves the main board's DC input unpopulated [reported][STHP].

The RTL8261BE shares its PHY ID with the RTL8261N [reported].
[PHY IDs do not tell the RTL8261N from the RTL8261BE](../../an7581/gemtek-w1700k/corrections-and-gotchas.md#phy-ids-do-not-tell-the-rtl8261n-from-the-rtl8261be)
gives the register that tells them apart. The reference unit's PHYs read the value that note
gives the RTL8261N, while OpenWrt's driver names that value the RTL8261BE (see
[the PHYs](openwrt-status.md#the-phys)).

The stock firmware's application archive carries kernel modules for further parts [measured,
2026-12-09][BOOT]. Their code shows what each drives [measured, 2026-12-10][FILES]:

| Module | What it drives |
|---|---|
| `i2c-poe.ko` | The PoE controller, on I2C. It also switches the PoE LEDs through the switch's LED software control |
| `i2c-rtc.ko` | A PCF8563 real-time clock, on I2C. None is identified on the reference unit, and its clock does not survive a boot (see below) |
| `i2c-ddm.ko` | SFP module diagnostics, on I2C |
| `i2c-encyt.ko` | The DM2016 software-protection chip, U19, on I2C, with DES and MD5 routines |
| `gpio-atsha.ko` | An ATSHA204 authentication chip, over I2C driven by bit-banging GPIO lines. None is identified in the photographs [measured][PHOTO] |
| `system_gpio.ko` | A character device through which the application reads and sets GPIOs |
| `reset.ko` | A character device that resets the chip through a register write. It reads no button |

The modules serve several Hasivo models. Their per-port tables cover 24 ports behind RTL8231
GPIO expanders [measured, 2026-12-10][FILES]. The photographs show no RTL8231 on this board
[measured][PHOTO].

A module does not show that its part is fitted. The non-PoE S600W-5XGT-1S+ loads `i2c_rtc`,
yet its clock resets to 2022-06-01 at every boot, and it carries no backup battery
[reported][H508]. The reference unit's clock also reads 2022-06-01 after a boot [measured][CLI].
On a Horaco ZX-SW82TS-L2P, a PCF8563 RTC does sit on the PoE I2C bus [reported][H459][H464].

## Headers and switches

| Designator | What it is |
|---|---|
| `PJ1` | The RJ45 console jack, at the corner of the board |
| `SW2` | The reset button, behind a pinhole in the front panel between the console jack and the first Ethernet port |
| `SW1` | An unpopulated switch footprint beside the console jack |
| `J1`, `J9` | Unpopulated 4-pin headers beside the SoC and U19 |
| `J8` | An unpopulated 4-pin header at the board's edge, beside U23. Top-layer traces run from it toward U23 |
| `J6` and a 2×5 socket | The sockets the PoE board plugs into. `J6` is 2×8 |
| `J7` | The post the PoE board's corner screws onto |
| `FAN2` | One of the fan headers |

Sources: [measured, 2026-12-09][PHOTO]. The signals on `J1`, `J8` and `J9` are not measured.
An STC8 loads its firmware over a UART, so `J8` is likely U23's programming port [inferred].
The stock firmware's reboot log records one reboot as a `Key reboot` [measured,
2026-12-10][FILES]. So under the stock firmware the reset button reboots the switch
[inferred].

## Buses and GPIOs

Most of the reference unit's buses and GPIOs are not measured. Work on the non-PoE
S600W-5XGT-1S+ found the following [reported]:

| Function | On the S600W-5XGT-1S+ |
|---|---|
| SFP+ I2C | GPIO 7 for SCL and GPIO 6 for SDA. With a 10GBASE-T SFP+ module fitted, it answers at `0x50`, `0x51` and `0x56` [H493][H494][H497] |
| SFP+ module presence | GPIO 9 [H516] |
| SFP+ loss of signal and transmit disable | Not found on the SoC's GPIOs [H520] |
| Reset button | Not found on the SoC's GPIOs [H520] |
| PoE and encryption I2C | The stock firmware names GPIO 3 for SCL and GPIO 4 for SDA [H484][H485]. No device answers there, nor on GPIO 22 and 23 [H486][H488][H493][H506] |
| Port LEDs | Three 74HC595 shift registers on the underside of the board [H496] |

On an S1100WP-8GT-SE, the PoE I2C bus takes its pull-ups from the PoE board [reported][H494].
The S600W-5XGT-1S+ has no PoE board, which would leave that bus silent [inferred]. The
reference unit has its PoE board (see [parts](#parts)), so the bus is expected to answer here
[expected]. OpenWrt's S600WP-5GT-2S+ tree drives its HS104 and STC8 over GPIO 23 for SCL and
GPIO 22 for SDA [source][OWDTS].

Four of the reference unit's stock modules share one bus: those for the PoE controller, the
DM2016, the real-time clock and the ATSHA chip. Each sets SCL to GPIO 3 and SDA to GPIO 4
[measured, 2026-12-10][FILES]. The PoE
module carries no I2C address for the controller. The application supplies it with each
transfer [measured, 2026-12-10][FILES].

On the reference unit, GPIO 5 reads low throughout a press of the reset button and does not
follow it [measured, 2026-12-10, 6.18.36][OWBOOT]. A proposed OpenWrt tree for the
S600W-5XGT-1S+ gives the button that GPIO [source][OWPR] (see
[reset button](openwrt-status.md#reset-button)). No stock kernel module reads the button, so
the application reads it through `system_gpio.ko` [inferred]. Which GPIO it reads is not
measured.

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

The CLI names each copper port `ge`, although each runs at 10G [measured][CLI]. Front ports 4
and 5 link with each other at 10G, through one cable between them, with auto-negotiation
complete [measured, 2026-12-11, 3.18.24][DIAG]. Every port and the VLAN interface report one
base MAC address, which the factory data carries [measured][CLI].

The factory configuration caps PoE at 150 W (`poe max-power 150`), and the factory data
carries the same figure as `set_power` [measured][CLI]. The cap is below the 180 W Hasivo
quotes for the supply [reported][STHP]. The configuration command `perpetual poe` exists
[measured][CLI]. By its name it keeps PoE up across a reboot [inferred].

### Switch ports

The reference unit's own `rtcore.ko` carries 52 hardware profiles. Profile 9300023,
`RTL9303_5x8261BE_2XGE_ZHIHUI`, is the board model U-Boot names [measured, 2026-12-09][UBOOT].
It places the ports on the switch as follows [measured, 2026-12-10][FILES][HWPTOOL]. A dump of
the same profile on the non-PoE S600W-5XGT-1S+ agrees [reported][H443][H445].

| Switch port | Medium | SerDes | SerDes mode | SMI bus | PHY address |
|---|---|---|---|---|---|
| 0 | Copper, 10G | 2 | USXGMII | 0 | 0 |
| 8 | Copper, 10G | 3 | USXGMII | 0 | 16 |
| 16 | Copper, 10G | 4 | USXGMII | 1 | 0 |
| 20 | Copper, 10G | 5 | USXGMII | 1 | 16 |
| 24 | Copper, 10G | 6 | USXGMII | 2 | 0 |
| 25, 26 and 27 | SerDes, 10G | 7, 8 and 9 | 10GBASE-R | None | None |
| 28 | The CPU port | None | None | None | None |

Every SerDes lane runs at normal polarity, on receive and on transmit. No copper port swaps its
MDI pins or pairs [measured, 2026-12-10][FILES]. The profile gives the five PHYs one type, one
port each [measured, 2026-12-10][FILES]. The SDK names the copper ports' PHY `RTL8261B/8261N`
[reported][H443]. The profile describes three SerDes ports, and the board wires one SFP+ cage
[reported][H446][H495].

The profile drives the port LEDs through the serial LED interface, active high, with three LEDs
per port [measured, 2026-12-10][FILES]. Read with OpenWrt's names for the bits
[source][OWPR], the definitions are these:

| LED | Definition | Lights for |
|---|---|---|
| 0 | `0x201` | A link at 10G |
| 1 | `0xbff` | A link or activity at any speed. Bits 2, 4 and 6 are also set, and OpenWrt names none of them |
| 2 | `0x20a` | A link at 2.5G or 5G |

A proposed OpenWrt tree places `lan1` to `lan5` on switch ports 0, 8, 16, 20 and 24, by the
PHYs above [source][OWPR]. Under it, front ports 1 to 5 link as `lan1` to `lan5` in order
[measured, 2026-12-10, 6.18.36][OWBOOT]. Under the stock kernel's SDK, a cable between front
ports 4 and 5 links switch ports 20 and 24 [measured, 2026-12-11, 3.18.24][DIAG]. So the copper
switch ports run in front-panel order [inferred].

The stock CLI names front port 4 `ge1/4` and front port 5 `ge1/5` [measured, 2026-12-11,
3.18.24][CONSOLE]. The CLI names of front ports 1 to 3, and which SerDes port reaches the cage,
are not measured.

## Console

The console is an RJ45 jack on the front panel. It carries U-Boot and the stock kernel at
38400 baud, 8 data bits, no parity and 1 stop bit [measured, 2026-12-09][BOOT]. The stock
firmware's serial settings read the same, with no flow control [measured][WEB]. OpenWrt's
trees for related Hasivo boards set the same rate [source][OWDTS].

The stock kernel drives the console as `ttyS0`, a 16550A with a `base_baud` of 10764700
[measured, 2026-12-09][BOOT]. The 8250 driver's `base_baud` is the UART clock over 16, so the
clock is 172235200 Hz [inferred].

Hasivo's RJ45 console ports carry RS-232 levels through a 3232-type transceiver, wired with
the Cisco pinout [consensus][H15][H136][H179][H180][H616]. On the reference unit, an RS-232
console cable with the Cisco pinout works in both directions [measured, 2026-12-09][BOOT]. Its
transceiver is U8, a 3PEAK `3232E`, beside the console jack `PJ1` [measured, 2026-12-09][PHOTO].

> [!CAUTION]
> **Use an RS-232 console cable with the Cisco pinout, never a 3.3 V TTL adapter.** RS-232
> levels exceed what a TTL adapter's input accepts [consensus][H181][H616].

Closing and reopening the console port on the host leaves the board at its U-Boot prompt
[measured, 2026-12-09][DUMP]. The CLI lists a console session, `vty[0] connected from Console`,
with no cable attached [measured][CLI].

## Memory and storage

U-Boot reports 256 MiB of DRAM [measured, 2026-12-09][BOOT]. The kernel reports 255416 KiB
[measured][CLI], which is that less the kernel's reservations [inferred]. OpenWrt's
S600WP-5GT-2S+ tree declares 256 MiB, at `0x0` [source][OWDTS]. Its S1100W-8XGT-SE trees
declare 512 MiB, as 256 MiB at `0x0` and 256 MiB of high memory at `0x20000000`
[source][OWDTS]. Its F1100W-4SX-4XGT trees come in a `-512mb` variant [source][OWDTS]. Memory
size follows the board revision within one model: an F1100WP-4SX-4XGT at revision v1.03 has
256 MiB, and units at v1.02 have 512 MiB [reported][H546][H626].

The flash is a 32 MiB SPI NOR [measured, 2026-12-09][BOOT]. The stock kernel maps it at
`0xb4000000`, and U-Boot's partition table addresses it from `0xb4000000` to `0xb5ffffff`
[measured, 2026-12-09][BOOT][UBOOT]. U-Boot's `md` reads the flash at those addresses
[measured, 2026-12-09][DUMP]. `0xb4000000` is a MIPS KSEG1 address, so the window starts at
physical address `0x14000000` [inferred]. The partitions are in
[the stock firmware's flash layout](stock-firmware.md#flash-layout).

## OpenWrt

OpenWrt carries no tree for this board at main commit `e4f75793b06b` (2026-12-07)
[source][OWDTS]. A pull request proposes one for the non-PoE S600W-5XGT-1S+ [source][OWPR], and
the reference unit runs it from RAM. What it drives is in the
[OpenWrt status](openwrt-status.md). OpenWrt carries trees for these related Hasivo boards
[source][OWDTS]:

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

This board's flash and console rate match the tree [measured, 2026-12-09][BOOT]. It carries
the tree's two Hasivo parts: the HS104 on its PoE board, and an STC8G1K08 as U23 [measured,
2026-12-09][PHOTO]. Its buses and GPIOs are not compared with the tree's.

The S600WP-5GT-2S+ tree lays out a 32 MiB SPI NOR, the size of this board's flash
[source][OWDTS]. Its boundaries are those of this board's U-Boot partitions [measured,
2026-12-09][UBOOT]:

| Partition | Offset | Size | This board's U-Boot partition |
|---|---|---|---|
| `u-boot` | `0x0` | `0xe0000` | `LOADER` |
| `u-boot-env` | `0xe0000` | `0x10000` | `BDINFO` |
| `u-boot-env2` | `0xf0000` | `0x10000` | `SYSINFO` |
| `jffs` | `0x100000` | `0x100000` | `JFFS2_CFG` |
| `jffs2` | `0x200000` | `0x100000` | `JFFS2_LOG` |
| `firmware` | `0x300000` | `0x1d00000` | `RUNTIME1` and `RUNTIME2` |

The tree names the region at `0xf0000` `u-boot-env2`. On this board that region holds no U-Boot
environment [measured, 2026-12-09][DUMP] (see
[what the partitions hold](stock-firmware.md#what-the-partitions-hold)).

The S1100W-8XGT-SE trees share the first five partitions. Their flash is 16 MiB, with a
12 MiB `firmware` and a 1 MiB `oeminfo` at `0xf00000` [source][OWDTS].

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
  2026-12-06 to its last page. It was read again on 2026-12-09, from a saved copy of posts 1
  to 646, the last dated 2026-12-07.
- `[DM2016]`: SDMC, DM2016 datasheet, version 2.2, September 2008, read from a copy
  published on Scribd.
- `[OWPR]`: OpenWrt pull request 22106, at its head commit `f86d152d71`, "realtek: add
  hasivo,s600w-5xgt-1s+ switch". Its tree is
  `target/linux/realtek/dts/rtl9303_hasivo_s600w-5xgt-1sp.dts`. Its LED bit names are in
  `target/linux/realtek/dts/macros.dtsi`.
- `[HWPTOOL]`: `parse_hwp.py` in the public repository `mensi/rtl930x_tools` on GitHub, for the
  layout of the SDK's hardware-profile structures.

Captures from the reference unit, kept with its evidence outside this repository. Those of
2026-12-06 and 2026-12-09 were taken under stock firmware 7.5.5. These were taken over the
network on 2026-12-06:

- `[CLI]`: SSH and Telnet sessions with the stock CLI. They carry a full `show tech-support`,
  `show version`, `show mqtt`, `show sntp` and `show privilege`. They also carry the command
  lists of the user, privileged and configuration modes, and of `debug`, `set`, `system`,
  `download`, `upload` and `copy`.
- `[WEB]`: the web interface's frameset, its System menu, and its System Information and
  Serial Information pages.

These were taken at the console on 2026-12-09:

- `[BOOT]`: three boots, each from power-on to the login prompt. They also carry the console
  CLI's login, `enable`, `show version` and refused shell commands.
- `[UBOOT]`: a session at the U-Boot prompt. It carries `help`, `help rtk`, `printenv`,
  `version`, `flinfo`, `flshow` and `printsys`, and the commands U-Boot refused.
- `[DUMP]`: flash read at the U-Boot prompt with `md.b`, each 64 KiB checked against U-Boot's
  own `crc32`. It carries `BDINFO` and `SYSINFO` whole and the first 128 KiB of `LOADER`, with
  the console output of the reads.
- `[PHOTO]`: ten photographs of the open case. They show the three boards and close-ups of
  the chip markings and headers. They also show the main board with the PoE board removed,
  and the reset button.

These come from 2026-12-10 and 2026-12-11:

- `[OWBOOT]`: two boots of OpenWrt from RAM. They carry the U-Boot session that loaded each,
  both kernels' logs, console sessions under OpenWrt and the host's link counters.
- `[FILES]`: the stock firmware's files, extracted from the flash image read that day. They
  carry both stock JFFS2 file systems, the application archive and its kernel modules. They
  also carry the slot 0 kernel with its built-in root file system, and the hardware profiles
  read from that root file system's `rtcore.ko`.
- `[CONSOLE]`: console sessions under the stock firmware on 2026-12-10 and 2026-12-11, with
  the stock CLI's interface commands and their output.
- `[DIAG]`: a session on 2026-12-11 with the stock kernel's SDK diagnostic shell, with a cable
  between front ports 4 and 5. It carries port dumps, SerDes status and raw register reads.
