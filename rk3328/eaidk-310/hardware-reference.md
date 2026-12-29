# EAIDK-310 hardware reference

The EAIDK-310 is a single-board computer that OPEN AI LAB sold with ARM China, built on the
Rockchip RK3228H. Its schematic is by Beiqi (`beiqicloud.com`), titled `EAIDK310_MAINBOARD`,
version V0.1 of 2019-05-08. This document states the board's wiring, parts, limits and factory
firmware.

Rockchip sells the RK3228H beside the RK3328, and software treats the two as one SoC. The board
runs on the RK3328's device tree, drivers and boot firmware platform, so its pages are in the
`rk3328` folder. The [system reference](../system-reference.md#identity) has the evidence. The
RK3228H is not the RK3228, which is a 32-bit part.

Wiring comes from the schematic, and is checked against the factory device tree where both
state a fact. Measurements come from one reference unit. The SoC documents cover what holds for
every RK3328 and RK3228H board:

- The [system reference](../system-reference.md): the processor, memory clock, address map and
  I/O domains
- The [boot firmware](../boot-firmware.md): the boot order, the boot chains and the rkbin files
- The [display](../display-reference.md) and [video and GPU](../video-reference.md) references

[Corrections and gotchas](corrections-and-gotchas.md) lists published device-tree values that
the schematic contradicts. The [enablement status](mainline-enablement-status.md) lists what
mainline Linux drives.

## Overview

| Property | Value |
|---|---|
| SoC | Rockchip RK3228H, 4x Cortex-A53, BGA395 |
| Memory | 1 GB LPDDR3, 32-bit, one package |
| Storage | 8 GB eMMC, and a microSD slot |
| PMIC | RK805-1 |
| Ethernet | 10/100, on the SoC's internal PHY |
| Wi-Fi and Bluetooth | AP6255 module (BCM43455) |
| USB | One USB 3.0 port, three USB 2.0 ports on a hub, one micro-USB port |
| Video output | HDMI type A |
| Audio | 3.5 mm jack, and a speaker amplifier on the header |
| Expansion | 40-pin header |
| Console | `uart2`, 1500000 8N1, 3.3 V |
| Power input | 5 V, 2 A, on the micro-USB port |

Every value is [source][SCH].

## Identity

Mainline has no device tree for the board [source][LINUX]. Its sibling, the EAIDK-610, is
upstream as `openailab,eaidk-610`, so `openailab` is an accepted vendor prefix. The name that
follows that precedent is `openailab,eaidk-310` [inferred].

## Power

An RK805 at `i2c1` address `0x18` supplies the board [source][SCH]. Its bus is on gpio2 PA4 and
PA5, its interrupt is gpio2 PA6, and its sleep input is gpio2 PD2.

| RK805 output | Rail | Voltage | Loads |
|---|---|---|---|
| BUCK1 | `VDD_LOG` | Variable | SoC logic and GPU |
| BUCK2 | `VDD_ARM` | Variable | The CPU cores |
| BUCK3 | `VCC_DDR` | 1.25 V, set by resistors | LPDDR3 |
| BUCK4 | `VCC_IO` | 3.3 V | 3.3 V I/O, eMMC, the Wi-Fi module |
| LDO1 | `VCC_18` | 1.8 V | 1.8 V I/O and analog |
| LDO2 | `VCC18_EMMC` | 1.8 V | eMMC I/O |
| LDO3 | `VDD_10` | 1.0 V | SoC PHYs |

The factory device tree sets LDO3 to 1.1 V, and calls it `vdd_11` [source][VDTS]. Mainline
RK3328 boards run the same rail at 1.0 V, as the schematic does [source][LINUX].

The three LDOs take their input from `VCC_IO`. The RK805's 32 kHz output, `CLK32K`, is the
low-power clock of the Wi-Fi module. The RK805's two GPIOs go only to header pins 37 and 38.

There is no power key. The board starts when 5 V arrives.

## Memory and eMMC

| Part | Marking | Notes |
|---|---|---|
| LPDDR3 | Samsung K4E8E304EE-EGCE | 1 GB, 32-bit, rated for 1866 Mb/s |
| eMMC | Samsung KLM8G1GEAC-B031 | 8 GB, 8-bit, 1.8 V I/O |

Both are the schematic's parts [source][SCH]. The reference unit's eMMC names itself `HBD08G`,
not the Samsung part [measured, 2026-12-28][LOG]. One community unit reports the same name
[reported][LJJ13]. It runs in HS200 mode under the factory kernel [measured, 2026-12-28,
4.4.167][LOG], and under mainline: 150 MHz, 8 bits wide, 1.8 V signalling [measured,
2026-12-28, 7.4.0][LOG].

Sequential transfers of 256 MiB or more, past the page cache, ran at these rates [measured,
2026-12-28, 7.4.0][LOG]:

| Transfer | Rate | Display |
|---|---|---|
| eMMC write | 45.7 MB/s | Off |
| eMMC read | 40.0 MB/s | 3840x2160 at 60 Hz |

That display mode [slows the whole board](../display-reference.md#the-bandwidth-cost-of-4k), so
the read rate is a lower bound.

The rkbin DDR setup reports LPDDR3 at 333 MHz, 32 bits wide, one chip select, 1024 MB
[measured, 2026-12-28][LOG]. The schematic's memory part is rated for 933 MHz, and the factory
device tree enables the vendor kernel's [memory clock driver](../system-reference.md#memory-clock-and-bandwidth)
[source][SCH][VDTS]. The clock that the factory system reaches is not on record.

### Memory at 798 MHz

The reference unit also runs its memory at 798 MHz, with
[u-boot's own TPL](../boot-firmware.md#using-u-boots-own-tpl) in place of the rkbin DDR setup.
It started from eMMC after a restart, and once after its power was unplugged. Linux saw the same
amount of memory as at 333 MHz [measured, 2026-12-28, 7.4.0][LOG].

The logic rail, `VDD_LOG`, read 1.075 V under Linux with the memory at 333 MHz [measured,
2026-12-28, 7.4.0][LOG]. That is also the voltage in the vendor kernel's
[table](../system-reference.md#memory-clock-and-bandwidth) for 786 and 800 MHz. The rail was not
read at 798 MHz.

Four copies of `memtester` ran at once, and none reported an error [measured, 2026-12-28, 7.4.0]
[LOG]. The board lay in open air with no heatsink:

| Clock | Memory per copy | Fan | Duration | SoC temperature |
|---|---|---|---|---|
| 333 MHz | 16 MiB | No | 90 s, one pass | 56 °C at the end |
| 798 MHz | 16 MiB | No | 48 s, one pass | 63 °C at the end |
| 798 MHz | 170 MiB | Added during the run | 1,006 s, two passes | 66 °C before the fan, 52 °C at the end |
| 798 MHz | 170 MiB | No | 528 s, first pass not finished | 37 °C at the start, 80 °C at the end |

The last test stopped itself at its own limit of 80 °C, with the CPU still at 1,296 MHz. It was not
repeated at 333 MHz, so the share of the heat that the faster memory adds is not known. The sensor
is in the SoC, and does not show the temperature of the memory package.

These tests cover one unit, for less than half an hour at 798 MHz. They do not show that every
board is stable at this clock.

The [system reference](../system-reference.md#memory-clock-and-bandwidth) has the bandwidth at both
clocks.

### Memory map

Linux on one unit sees memory from `0x00200000` to `0x3fffffff` [reported][YJDWBJ].

## microSD

The slot is on `sdmmc`, with card detect [source][SCH].

| Signal | Pin | Behavior |
|---|---|---|
| Card power, `VCC_SD` | gpio0 PD6 | Active low, through a P-channel switch from `VCC_IO` |
| I/O voltage, `VCCIO_SD` | gpio2 PC0 | High selects 3.3 V, low selects 1.8 V |

The pin that selects the I/O voltage has a pull-up inside the SoC, so the bus starts at 3.3 V.
The same rail feeds the SoC's `vccio3` domain. The board therefore has the wiring for UHS
modes, but no unit is on record using them.

In high-speed mode, at 50 MHz and 4 bits, a card read at 21.5 MB/s with a 4K60 display on
[measured, 2026-12-28, 7.4.0][LOG]. The mode's limit is 25 MB/s.

## I/O domains

| Domain | Rail | Voltage |
|---|---|---|
| `vccio1` | `VCC_IO` | 3.3 V |
| `vccio2` | `VCC18_EMMC` | 1.8 V |
| `vccio3` | `VCCIO_SD` | 3.3 V at start, 1.8 V on request |
| `vccio4` | `VCC_18` | 1.8 V |
| `vccio5` | `VCC_IO` | 3.3 V |
| `vccio6` | `VCC_IO` | 3.3 V |
| `pmuio` | `VCC_IO` | 3.3 V |

Every row is [source][SCH]. `vccio4` serves the Wi-Fi SDIO bus and the Bluetooth UART. Gpio2
PB4 is pulled up to select 1.8 V for the eMMC at reset, and is also header pin 26.

## Ethernet

The RJ45 goes to the SoC's internal PHY, so the port is `gmac2phy` [source][SCH]. Its two LEDs
are GPIOs, active high:

| LED | Pin |
|---|---|
| Link | gpio2 PC5 |
| Data | gpio2 PC6 |

The PHY's own LED outputs are not used. Gpio2 PD0 and PD1, where mainline puts them by default,
are `i2c0` on the 40-pin header.

Under mainline the port links at 100 Mb/s full duplex, and gets an address by DHCP. A 7.8 GB copy
over SSH averaged 11.5 MB/s, which is close to the link's limit. Earlier transfers of about
550 MB, in both directions, had no interface errors and no retransmitted packets [measured,
2026-12-28, 7.4.0][LOG].

## USB

| Port | Controller | VBUS |
|---|---|---|
| Micro-USB | DWC2 OTG | The board's 5 V input, tied to `VCC_SYS` |
| Three USB 2.0 type A | EHCI and OHCI, through a GL850G hub | `VCC_HOST_5V`, always on |
| USB 3.0 type A | DWC3 | `VCC_USB30_5V`, enabled by gpio0 PA0, active high |

The hub enumerates at 480 Mb/s under mainline. Full-speed input devices work behind it and in
the USB 3.0 port [measured, 2026-12-28, 7.4.0][LOG].

The wiring is [source][SCH]. The micro-USB port can only act as a device, because its VBUS is
the board's supply. It carries maskrom and rockusb.

The switch for the USB 2.0 ports has its enable pulled up. The resistor from gpio0 PA2 to that
enable, R2509, is not fitted.

The USB 3.0 port needs software to drive gpio0 PA0 high. The pull-up on that enable, R2514,
appears not to be fitted [inferred][SCH]. The factory device tree drives the pin
[source][VDTS].

## Wi-Fi and Bluetooth

The module is an AP6255, which carries a BCM43455 [source][SCH].

| Signal | Pin |
|---|---|
| SDIO | `sdio` (SDMMC1), 4-bit, 1.8 V |
| `WL_REG_ON` | gpio1 PC2 |
| `WL_HOST_WAKE` | gpio1 PC3 |
| Bluetooth UART | `uart0`, with flow control |
| `BT_REG_ON` | gpio1 PC5 |
| `BT_WAKE_HOST` | gpio1 PD2 |
| 32 kHz clock | RK805 `CLK32K`, through R2716 |

The SoC's own 32 kHz output, on gpio1 PD4, does not reach the module. Its series resistor,
R2714, is not fitted [source][SCH].

The factory image loads `fw_bcm43455c0_ag.bin` with an AP6255 calibration file, version 1.1.6,
for a 37.4 MHz crystal [source][FW]. Mainline's `brcmfmac` asks for
`brcmfmac43455-sdio.bin`, and for a calibration file named after the board's `compatible`.

### Community results

Reports on mainline kernels disagree:

- Two images report working Wi-Fi with a vendor-derived 2017.09 u-boot [consensus][YJDWBJ]
  [BOLESLAW]. One of them runs the SDIO bus 1 bit wide, without SDR104.
- A third project could not load the firmware reliably. Reads failed at 4 bits, and Bluetooth
  never answered. Its author concludes that the module is degraded [reported][LJJ13].

A kernel without `CONFIG_COMMON_CLK_RK808` never registers the RK805's clock output, and the
module then has no 32 kHz clock that Linux controls [source][LINUX]. One of the two working
images has such a kernel, and turns the clock on with a script over I2C [reported][BOLESLAW].

### On the reference unit

The radio works under the factory kernel: SDIO runs at SDR104, and a scan finds access points
on 2.4 and 5 GHz [measured, 2026-12-28, 4.4.167][LOG].

Under Linux 7.4.0, `brcmfmac` identifies the chip as BCM4345 revision 6 over SDIO. Bluetooth
answers over its UART, as BCM4345C0. Neither had its firmware file, so neither got further
[measured, 2026-12-28, 7.4.0][LOG].

## HDMI

HDMI is wired in full, with DDC, hot-plug detect and CEC [source][SCH]. The connector's 5 V
comes from `VCC_SYS` through a diode, and has no switch.

Mainline drives a 4K monitor at 3840x2160 and 60 Hz, and reads its EDID [measured, 2026-12-28,
7.4.0][LOG]. At that mode the display
[takes most of the memory bandwidth](../display-reference.md#the-bandwidth-cost-of-4k), and the
board becomes much slower. One start took 77 s with a 4K monitor attached, and starts without one
took 40 and 41 s [measured, 2026-12-28, 7.4.0][LOG].

## Audio

The SoC's codec feeds two outputs [source][SCH]:

- A DRV632 line driver, to the 3.5 mm jack. Jack detect is gpio2 PC7.
- An AW8155 amplifier, to header pins 39 and 40.

The mute line is the SoC's `GPIO_MUTE` pin, which mainline exposes as `grf_gpio` line 0.

Mainline registers one sound card for the codec and one for HDMI. Each accepts a 48 kHz stereo
stream [measured, 2026-12-28, 7.4.0][LOG]. Nobody has listened to either.

## Buttons and LEDs

| Button | Reference | Effect |
|---|---|---|
| Reset | SW2202 | Resets the board |
| Recovery | SW2201 | Pulls `SARADC_IN0` to ground |
| Maskrom | SW2106 | Pulls the eMMC clock to ground |

The only LED besides the Ethernet pair is a red power LED, wired to the supply [source][SCH].
Software cannot control it.

## Console

The console is `uart2` on its M1 pins, at 1500000 8N1 and 3.3 V, on the 4-pin connector CON2
[source][SCH]:

| CON2 pin | Signal |
|---|---|
| 1 | 3.3 V |
| 2 | SoC receive |
| 3 | SoC transmit |
| 4 | Ground |

## 40-pin header

Power is 3.3 V on pins 1 and 17, and 5 V on pins 2 and 4. Pins 6, 9, 14, 20, 25, 30 and 34 are
ground. Pins 29, 31, 32, 33 and 35 are not connected [source][SCH].

| Pin | Signal | Pin | Signal |
|---|---|---|---|
| 3 | `i2c0` SDA, gpio2 PD1 | 5 | `i2c0` SCL, gpio2 PD0 |
| 7 | gpio2 PB7 | 8 | `uart1` TX, gpio3 PA4 |
| 10 | `uart1` RX, gpio3 PA6 | 11 | gpio0 PD3 |
| 12 | gpio2 PA2 | 13 | gpio2 PC2 |
| 15 | gpio2 PC1 | 16 | gpio3 PA5 |
| 18 | gpio2 PC3 | 19 | SPI TXD, gpio3 PA1 |
| 21 | SPI RXD, gpio3 PA2 | 22 | gpio3 PA7 |
| 23 | SPI CLK, gpio3 PA0 | 24 | SPI CS0, gpio3 PB0 |
| 26 | gpio2 PB4, the eMMC voltage strap | 27 | `i2c1` SDA |
| 28 | `i2c1` SCL | 36 | gpio2 PC4 |
| 37 | RK805 GPIO2 | 38 | RK805 GPIO1 |
| 39 | Speaker | 40 | Speaker |

The SPI pins are `spi0` in its M2 position. Pins 27 and 28 share the PMIC's bus.

## Factory firmware

The factory images are Fedora 28, in versions 1.1.4, 1.1.5 and 1.2.0, an Ubuntu image, and an
Android image. The Fedora images share one loader, trust and u-boot, byte for byte
[source][FW].

| Component | Version |
|---|---|
| DDR setup | `rk322xh_ddr_333MHz` v1.14, 2019-03-28 |
| Miniloader | Built 2019-05-13 |
| BL31 | v1.3, `a2f6d47`, 2019-04-18 |
| u-boot | `2017.09-ge9ecb6b`, 2019-06-20 |
| Linux | 4.4.167 |

The eMMC layout, in 512-byte sectors:

| Partition | Start | Size |
|---|---|---|
| `uboot` | `0x2000` | `0x2000` |
| `trust` | `0x4000` | `0x2000` |
| `boot_linux`, marked bootable | `0x6000` | `0x10000` |
| `rootfs` | `0x16000` | The rest |

The factory u-boot looks for an extlinux menu on bootable partitions. Its environment lists SD,
eMMC, USB, then the network [source][FW]. In practice it starts with the device the
miniloader names. With a bootable card in the slot, it still starts the eMMC's system
[measured, 2026-12-28][LOG].

### Starting from a card with the eMMC in place

Hold Maskrom, press and release Reset, then release Maskrom. The BootROM then starts the card's
loader, and the eMMC keeps its contents. u-boot 2026.10 and Linux 7.4.0 start this way
[measured, 2026-12-28][LOG]. Without the button, the factory loader and system start.

One community image starts from a card while the factory Fedora stays on the eMMC
[reported][BOLESLAW]. Another project's log shows a Rockchip miniloader reading the 7,456 MB
eMMC. It then starts mainline u-boot 2024.07-rc1, which boots an extlinux menu from the card
[reported][YJDWBJ].

So mainline u-boot also runs behind a Rockchip miniloader.

### A late press of Maskrom

The button has to be down when Reset is released. In one start the factory miniloader was
already running when it was pressed. The miniloader could no longer read the eMMC, and logged a
long run of `SDC ERR` and `emmc reinit` lines. It ended in its USB mode, with `UsbHook` on the
console [measured, 2026-12-28][LOG]. Press Reset again with the button held.

The miniloader also tries to repair a partition table that it cannot read. In that start it logged
`recovery gpt fail!`, and the four factory partitions were intact afterwards [measured,
2026-12-28][LOG].

### Mainline on the eMMC

An image laid out for the mainline chain can replace the factory system. It is written to the
eMMC's main area, from a system that runs from the card. Both hardware boot partitions of the
reference unit were empty, so the factory loader does not use them [measured, 2026-12-28][LOG].

The board then starts u-boot 2026.10 and Linux 7.4.0 from the eMMC, with no card and no button
[measured, 2026-12-28, 7.4.0][LOG]. Holding Maskrom through reset still starts the card.

With a bootable card in the slot, this u-boot starts the card's system, and needs no button
[measured, 2026-12-28][LOG].

Writing the image erases the factory system. The eMMC is 7,818,182,656 bytes, so read all of it
first if the factory system has to come back.

## Entering maskrom

1. Connect the micro-USB port to a computer.
2. Hold the Maskrom button.
3. Press and release Reset, then release Maskrom.

The sequence is [reported][JIUXIA], and agrees with the button's wiring. Take out any card with
a loader first: the BootROM starts that instead of USB [measured, 2026-12-28][LOG].

## Not verified

- UHS modes on the microSD slot.
- Audible sound under mainline.
- A SuperSpeed device in the USB 3.0 port under mainline.
- The memory at 798 MHz for longer than 17 minutes, or on a second unit.
- The memory bandwidth left at 798 MHz with a 4K60 display.

## Sources

Citation keys:

- `[SCH]`: the board schematic, `EAIDK310_MAINBOARD` V0.1, 2019-05-08, 22 sheets, from the
  vendor's download package.
- `[VDTS]`: `rk3228h-eaidk.dtsi` and `rk3228h-eaidk-linux.dts`, from the vendor's 4.4.167
  kernel source package.
- `[FW]`: the vendor's Fedora 28 images V1.1.4, V1.1.5 and V1.2.0, inspected: the loader, the
  partition table, u-boot's environment and the root filesystem. SHA-256 of the V1.2.0
  archive starts with `eaffc9f9`.
- `[LOG]`: serial console and shell captures of the reference unit, 2026-12-28. They hold starts
  of its factory firmware, and of u-boot 2026.10 and Linux 7.4.0 from a card and from the eMMC. The
  eMMC starts include some with the memory at 798 MHz. They are kept outside this repository.
- `[LINUX]`: Linux at tag `v7.4`: `arch/arm64/boot/dts/rockchip`,
  `Documentation/devicetree/bindings/arm/rockchip.yaml` and `drivers/clk/clk-rk808.c`.
- `[LJJ13]`: github.com/ljj13/EAIDK-310 at commit `cd68a7a`.
- `[YJDWBJ]`: github.com/yjdwbj/rockchip-eaidk-310 at commit `4e4ee3d`.
- `[BOLESLAW]`: github.com/theboleslaw/eaidk-310-deb at commit `32a5982`, and its v1.0.0
  image.
- `[JIUXIA]`: github.com/JiuXia2025/eaidk-310_firmware at commit `f9feaa7`.
