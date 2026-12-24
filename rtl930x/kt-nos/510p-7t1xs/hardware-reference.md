# 510P-7T1XS hardware reference

This board-level reference covers the 510P-7T1XS, an eight-port 10G managed switch with PoE on
a Realtek RTL9303. Goodtop sells it as the ZX510P-7T1XS-280, and MokerLink as the
POE-10G07110GSM. Its hardware profile is `RTL9303_8264B_3X8261BE_XGE_POE`, number 9300039. Other
names, and the similar boards it is not, are in [the KT-NOS boards](../family-boards.md).

"The reference unit" below means one ZX510P-7T1XS-280 sold by Goodtop. It was read on 2026-12-24
through its stock web interface and then under OpenWrt, with its case closed. A result under
OpenWrt names its kernel. No part marking was read on it. Markings and the board's headers come
from the author of OpenWrt's MokerLink tree, who opened a POE-10G07110GSM. This document is not a
manufacturer publication. Related documents:

- [KT-NOS stock firmware](../stock-firmware.md): the image format, the upgrade check, the flash
  layout, U-Boot and the PoE firmware images
- [OpenWrt status](openwrt-status.md): what OpenWrt drives on the board

## Overview

| Property | Value | Evidence |
|---|---|---|
| SoC | Realtek RTL9303 revision B, one MIPS 34Kc core with two hardware threads, at 800 MHz | [measured, 6.18.68][PROBE], [source][OWPR] for the clock |
| System memory | 128 MiB | [measured, 6.18.68][PROBE] |
| Storage | 16 MiB SPI NOR, Winbond W25Q128, JEDEC ID `EF 40 18` | [measured, 6.18.68][DUMP][PROBE] |
| Copper ports | Seven 10GBASE-T: three RTL8261BE and one RTL8264B with four ports | [measured, 6.18.68][OWLOG] |
| SFP+ | One cage, 10G | [measured][WEB][FILES] |
| PoE | Seven 802.3bt ports, on two RTL8239 controllers | [measured][WEB][FILES][OWLOG] |
| PoE budget | 260 W, and up to 90 W for one port, by MokerLink's datasheet | [source][MKHW] |
| Fan controller | ADT7476 with two fans | [measured, 6.18.68][OWLOG] |
| Console | Internal header, 3.3 V logic, 115200 8N1 | [source][MKHW] |

What the `-280` in Goodtop's model name denotes is not identified.

## Units on record

Two units of this board are documented. Their differences are the known
[fitted-part variants](#poe-controllers) of the board:

| | The reference unit | The MokerLink unit |
|---|---|---|
| Product | Goodtop ZX510P-7T1XS-280 | MokerLink POE-10G07110GSM |
| Hardware profile | 9300039 | 9300039 |
| KT-NOS | 1.1.1.34 | 1.1.1.34 |
| U-Boot | 2011.12.(1.0.0.2), built 2025-02-20 | 2011.12 (1.0.0.2), built in December 2024 |
| PoE controllers | Two RTL8239C | Two RTL8239-VB |
| Evidence | [measured, 2026-12-24][ENV][WEB][OWLOG] | [source][MKHW] |

## Ports

The front ports run in switch-port order. The stock profile, OpenWrt's proposed tree and the
PHYs that bind on the reference unit agree [measured, 2026-12-24][FILES], [source][OWPR],
[measured, 2026-12-24, 6.18.68][OWLOG]:

| Front port | Switch port | SerDes | PHY | SMI bus | PHY address |
|---|---|---|---|---|---|
| 1 | 0 | 2 | RTL8261BE | 1 | 0 |
| 2 | 8 | 3 | RTL8261BE | 2 | 0 |
| 3 | 16 | 4 | RTL8261BE | 3 | 0 |
| 4 | 20 | 5 | RTL8264B | 0 | 0 |
| 5 | 24 | 6 | RTL8264B | 0 | 1 |
| 6 | 25 | 7 | RTL8264B | 0 | 2 |
| 7 | 26 | 8 | RTL8264B | 0 | 3 |
| 8, SFP+ | 27 | 9 | None | None | None |

The copper ports run USXGMII to their PHYs, and the cage runs 10GBASE-R [measured,
2026-12-24][FILES]. A cable moved along the front panel from port 1 to port 7 links as `lan1` to
`lan7` in order [measured, 2026-12-24, 6.18.68][PROBE].

### PHY identity

The PHYs read as follows over MDIO [measured, 2026-12-24, 6.18.68][PROBE]:

| PHYs | PHY ID, from MMD 1 | MMD 30 register `0x104` |
|---|---|---|
| The three RTL8261BE | `0x001c_caf3` | `0x1141` |
| The RTL8264B | `0x001c_c813` | `0x1001`, read at address 0 |

The RTL8261N shares the first PHY ID. The hardware profile names these three the RTL8261BE. A
report for the W1700K reads bits 15:11 of register `0x104` as the model, with `0x2` for the
RTL8261N (see
[the note on these PHYs](../../../an7581/gemtek-w1700k/corrections-and-gotchas.md#phy-ids-do-not-tell-the-rtl8261n-from-the-rtl8261be)).
All four chips here carry `0x2` in those bits, the RTL8264B among them. So those bits do not
separate the models on this board [inferred].

### Lane polarity

The RTL8261BE lanes and the SFP+ lane run at normal polarity. Each RTL8264B lane is inverted
once at each end, on alternating directions, and the two inversions cancel [source][OWPR]:

| Front port | Switch side, from the stock profile | PHY side |
|---|---|---|
| 4 | Receive inverted | Transmit inverted |
| 5 | Transmit inverted | Receive inverted |
| 6 | Receive inverted | Transmit inverted |
| 7 | Transmit inverted | Receive inverted |

Sources: [measured, 2026-12-24][FILES] for the switch side. [measured, 2026-12-24,
6.18.68][OWLOG] for the PHY side, as OpenWrt sets it.

A device tree has to set both ends. With one end missing, a port links and passes no frames
[source][OWPR].

## Buses and GPIOs

The stock firmware's board table and OpenWrt's proposed tree give the same map [measured,
2026-12-24][FILES], [source][OWPR]:

| GPIO | Function |
|---|---|
| 5 | Reset button, active low |
| 8 | I2C clock, shared by the three buses below |
| 9 | I2C data: the ADT7476 at `0x2e` |
| 10 | I2C data: the PoE controllers at `0x20` to `0x23`, and at the broadcast address `0x60` |
| 11 | I2C data: the SFP+ module's EEPROM |
| 12 | SFP+ loss of signal, active high |
| 13 | SFP+ module present, active low |
| 14 | SFP+ transmit disable, active high |

These are the pins of the RTL9303's I2C master 1. That master moves at most 16 bytes in one
transfer, and the PoE controllers take their firmware only as a single write. So the PoE bus has
to be driven by bit-banging [source][OWPR].

An RTL8231 GPIO expander answers on the MokerLink unit, and the stock firmware uses none of its
pins [source][MKHW].

## PoE controllers

Two RTL8239 controllers feed the seven copper ports. The CPU drives them directly, with no PoE
microcontroller. Each controller answers on two addresses, one for each group of four channels.
Each port takes two channels, for four-pair power [source][OWPR]:

| Controller | Addresses | Front ports |
|---|---|---|
| First | `0x20` and `0x21` | 4, 5, 6 and 7 |
| Second | `0x22` and `0x23` | 1, 2 and 3. Two channels are not wired |

### Controller variants

Two controller types are on record for this board. The hardware profile is the same for both, so
the type is read from the chip. Register `0xe8` gives it [measured, 2026-12-24][FILES]:

| Register `0xe8` | Chip | Firmware image | File name in OpenWrt's proposed driver |
|---|---|---|---|
| `1` | RTL8239-VB | 25460 bytes | `realtek/rtl8239-bt.bin` |
| `2` | RTL8239C | 7524 bytes | `realtek/rtl8239c-bt.bin` |

The reference unit carries two RTL8239C. OpenWrt's proposed driver reports each as
`rev 1, type 2` [measured, 2026-12-24, 6.18.68][OWLOG].

To tell which type a unit carries:

- **Under OpenWrt**, the driver's lines in the kernel log give the type, and name the firmware
  file it looks for [measured, 2026-12-24, 6.18.68][OWLOG]. An OpenWrt image running from RAM is
  enough.
- **Under the stock firmware**, the kernel log carries `find RTL8239C` or `find RTL8239-VB` once
  per chip [source][MKHW], [measured, 2026-12-24][FILES]. The console shows it. The web
  interface's PoE page does not [measured, 2026-12-24][WEB].

The brand, the model name and the board number do not give the type. The stock driver also names
the RTL8239, RTL8238B and RTL8238C [measured, 2026-12-24][FILES]. None of those three is on
record for this board.

### Controller firmware

The host loads the firmware after each power-on, in one write to register `0xf4` [measured,
2026-12-24][FILES]. Without it the controllers neither detect nor power a device
[source][MKHW]. The firmware survives a reboot and is lost when power is removed [measured,
2026-12-24, 6.18.68][OWLOG].

> [!NOTE]
> **PoE that works after a reboot does not show that the firmware is installed.** The
> controllers can still run the copy that the stock firmware loaded. Check again after a power
> cycle.

The stock firmware carries both images (see
[PoE firmware images](../stock-firmware.md#poe-firmware-images)).

## Fans and temperatures

The ADT7476 reads two fans and three temperatures, one of its own and two remote. It runs the
fans at full speed from power-on until software programs it [source][MKHW]. The reference unit
at idle reads as follows, with both at 50 % duty [measured, 2026-12-24][WEB], [measured,
2026-12-24, 6.18.68][OWLOG]:

| Reading | Under KT-NOS | Under OpenWrt |
|---|---|---|
| Fan 1 | 4584 rpm | 4627 rpm |
| Fan 2 | 4386 rpm | 4455 rpm |
| CPU, sensor 1 | 32.0 °C | 36.5 °C |
| Chassis and PHY, sensors 2 and 3 | 23.5 °C each | 27.25 °C and 27.75 °C |

The pairing of the KT-NOS names with the controller's sensors 1 to 3 is by order [inferred].
Each PHY also reports its own die temperature, over MDIO [source][MKHW]. The ADT7476's three
sensors do not read those, so a fan curve on the ADT7476 does not follow them [inferred].

### Chip temperatures at idle

The SoC and the PHYs report their own temperatures to Linux. At idle, with both fans at a duty of
95 and front port 1 linked at 1G, they read as follows [measured, 2026-12-24,
6.18.68][TEMP][PROBE]:

| Sensor | Part | First reading | Second reading |
|---|---|---|---|
| `cpu_thermal` | The SoC | 51 °C | 52 °C |
| `realtek_mdio_1:00` | The PHY of front port 1, the linked port | 47 °C | 46 °C |
| `realtek_mdio_2:00` | The PHY of front port 2 | 35 °C | 34 °C |
| `realtek_mdio_3:00` | The PHY of front port 3 | 35 °C | 34 °C |
| `realtek_mdio_0:00` | The RTL8264B, front port 4 | 33 °C | 34 °C |
| `realtek_mdio_0:01` | The RTL8264B, front port 5 | 34 °C | 34 °C |
| `realtek_mdio_0:02` | The RTL8264B, front port 6 | 33 °C | 33 °C |
| `realtek_mdio_0:03` | The RTL8264B, front port 7 | 33 °C | 33 °C |
| `adt7476`, sensor 1 | The fan controller's CPU sensor | 39 °C | 40 °C |

Each PHY's port follows from its bus and address (see [ports](#ports)). The PHY of a linked port
runs warmer than that of an idle port [inferred]. Sensor 1 reads 12 °C below the SoC's own
sensor, so it is not on the SoC's die [inferred]. No temperature is measured under load, or with a
10G link.

### Fan outputs

Each fan has its own PWM output, so the two can run at different speeds [measured, 2026-12-24,
6.18.68][FAN]:

| Output | Drives |
|---|---|
| PWM 1 | Fan 1 |
| PWM 2 | Fan 2 |
| PWM 3 | Neither fan |

All three outputs run at 35 Hz [measured, 2026-12-24, 6.18.68][FAN].

### Speed against duty

Each row is ten readings, two seconds apart, with the same duty on every output [measured,
2026-12-24, 6.18.68][FAN]:

| Duty, of 255 | Fan 1 | Fan 2 |
|---|---|---|
| 80 (31 %) | 3262 to 3490 rpm | 3128 to 3602 rpm |
| 95 (37 %) | 3670 to 3821 rpm | 3683 to 3813 rpm |
| 110 (43 %) | 3941 to 4251 rpm | 3997 to 4199 rpm |
| 128 (50 %) | 4534 to 4774 rpm | 4448 to 4587 rpm |

At a duty of 80, fan 2 wanders by about 500 rpm while the duty stays constant, and the change is
audible. A second run of 15 readings gave 3096 to 3600 rpm [measured, 2026-12-24, 6.18.68][FAN].
From 95 up, neither fan varied by more than 310 rpm. Duties below 80 are not measured.

At idle, sensor 1 read 36.5 °C at a duty of 128 and 37.75 °C at 95. The room temperature was not
recorded [measured, 2026-12-24, 6.18.68][OWLOG][FAN].

### The stock fan curve

KT-NOS holds 50 % duty, and goes to full speed when the hottest sensor passes 65 °C [measured,
2026-12-24][FILES], [source][MKHW]. Its fan table has five entries, each a temperature and a duty
[measured, 2026-12-24][FILES]:

| Above | Duty |
|---|---|
| 100 °C | 100 % |
| 85 °C | 100 % |
| 65 °C | 100 % |
| 30 °C | 50 % |
| End marker, `0xff` | 10 %, never applied |

The firmware sets the 30 °C entry's duty at start-up. After that it applies the first entry that
the temperature exceeds. When none matches, it leaves the duty as it is [measured,
2026-12-24][FILES].

The last entry is not a low-speed step. OpenWrt's fan setup for the Horaco ZX510S-7T1XS describes
a stock duty of 26, which is 10 %, below 30 °C [source][OWFAN]. In KT-NOS 1.1.1.34 that board uses
this same table [measured, 2026-12-24][FILES].

## Port LEDs

Each copper port has an orange and green link LED and a green PoE LED. The switch's LED
controller drives them in bi-color scan mode, with three LED functions per port [source][OWPR]:

| LED | Copper ports | SFP+ port |
|---|---|---|
| 0, orange | Link and activity from 100M to 5G | Link and activity from 100M to 2.5G |
| 1, green | Link and activity at 10G | Link and activity at 10G |
| 2, green | PoE, set by software | None |

## Console

The console is header J4 inside the case. Its pins are GND, TXD, RXD and 3V3, at 3.3 V logic
levels and 115200 8N1 [source][MKHW]. U-Boot's environment on the reference unit sets the same
rate [measured, 2026-12-24][ENV]. An installation through the web interface does not need it (see
[installation](openwrt-status.md#installation)).

## Sources

Citation keys:

- `[OWPR]`: OpenWrt pull request 26042, at its head commit `2113be865b`, "realtek: rtl930x: add
  support for MokerLink POE-10G07110GSM". Its tree is
  `target/linux/realtek/dts/rtl9303_mokerlink_poe-10g07110gsm.dts`.
- `[OWFAN]`: OpenWrt `target/linux/realtek/base-files/etc/init.d/hwmon_fancontrol`, main branch
  at commit `f5545b5f381c` (2026-12-24).
- `[MKHW]`: `docs/01-hardware.md` in the public repository `rcawston/mokerlink-openwrt` on
  GitHub, at commit `55af60e` (2026-12-22), by the author of `[OWPR]`.

Captures from the reference unit, kept with its evidence outside this repository:

- `[WEB]`: the stock web interface's system and PoE pages, and the answer to its
  `home_systemSet` request, on 2026-12-24.
- `[ENV]`: U-Boot and its environment, from `[DUMP]`.
- `[DUMP]`: the whole 16 MiB flash, read under OpenWrt on 2026-12-24.
- `[FILES]`: the files of the stock KT-NOS 1.1.1.34 image, extracted on 2026-12-24. The hardware
  profile is read from `rtcore.ko` and the board table from `board_conf.ko`. The PoE controllers'
  detection and firmware load, and the fan control, are read from the disassembly of `ski.ko`.
- `[OWLOG]`: three boots of OpenWrt on 2026-12-24, one after a power cycle. They carry the PoE
  driver's kernel log, the fan controller's readings and a list of each port's PHY, driver, link
  and polarity.
- `[FAN]`: fan tests under OpenWrt on 2026-12-24. They carry the PWM frequencies, the fan speeds
  with one output raised at a time, and the fan speeds at four duties.
- `[TEMP]`: the first temperature of every hwmon device, read under OpenWrt on 2026-12-24, in
  whole degrees. It is the first reading of the temperature table.
- `[PROBE]`: a hardware report taken under OpenWrt on 2026-12-24. It carries the kernel log, the
  SoC, memory and flash identities, each PHY's registers, each port's links and counters, the
  temperatures and the GPIO states.
