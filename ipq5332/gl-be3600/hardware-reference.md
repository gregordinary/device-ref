# GL.iNet GL-BE3600 hardware reference

This board-level reference covers the GL.iNet GL-BE3600, sold as the Slate 7. It is a dual-band
Wi-Fi 7 travel router on Qualcomm's IPQ5332 platform, with two 2.5G Ethernet ports, one USB 3 port
and a touchscreen. The board follows Qualcomm's AP-MI04.1-C2 reference design.

"The reference unit" below means one GL-BE3600, read on 2026-12-26 with its case closed. A
measurement names its kernel: 5.4.213 is the stock firmware 4.8.3, and 6.18.55 is a community
OpenWrt build. No part marking was read on it. Parts are identified by what they report to
software. This document is not a manufacturer publication. Related documents:

- [IPQ5332 system reference](../system-reference.md): the SoC's identity, CPU, address map and
  radio attachment
- [Boot chain and flash layout](boot-and-flash.md): the boot firmware, the partitions, the factory
  data and the recovery page
- [OpenWrt status](openwrt-status.md): what OpenWrt drives on the board

## Overview

| Property | Value | Evidence |
|---|---|---|
| SoC | IPQ5312, revision 1.1, four Cortex-A53 at 1100 MHz | [measured, 6.18.55][OWHW] |
| System memory | 1 GiB | [measured, 5.4.213][STOCKDT] |
| Memory type | DDR4 | [source][PORT] |
| Storage | 512 MiB SPI NAND, Winbond W25N04KW, 1.8 V | [measured, 5.4.213][STOCK] |
| 2.4 GHz radio | On the SoC, two streams, up to 40 MHz | [measured, 6.18.55][OWPROBE] |
| 5 GHz radio | QCN6432, two streams, up to 160 MHz | [measured, 6.18.55][OWPROBE] |
| Ethernet | Two 2.5GBASE-T ports, one QCA8081 each | [measured, 5.4.213][STOCK] |
| USB | One USB 3 Type-A host port, 5 Gbit/s | [measured, 6.18.55][HANDS] |
| Screen | 76×284 pixel ST7789P3 on SPI | [measured, 6.18.55][OWHW] |
| Touch | CST816S on I2C | [source][DTS] |
| Controls | Reset button and a two-position slide switch | [measured, 6.18.55][HANDS] |
| Fan | One, PWM-driven, with a tachometer | [measured, 6.18.55][FAN] |
| Status LEDs | None. The stock device tree sets `noled` | [measured, 5.4.213][STOCKDT] |
| Power | The stock device tree asks for 9 V at 3 A (`usb-power-require`) | [measured, 5.4.213][STOCKDT] |
| Console | UART0, 115200 8N1. Its location on the board is not characterized | [measured, 5.4.213][STOCK] |

The stock firmware reports the model `GL.iNet BE3600, Inc. IPQ5332/AP-MI04.1-C2` and the compatible
`qcom,ipq5332-ap-mi04.1-c2` [measured, 5.4.213][STOCK].

## Memory map

System memory runs from `0x4000_0000` to `0x7fff_ffff` [measured, 5.4.213][STOCKDT].

> [!NOTE]
> The device tree inside the stock image gives 512 MiB [source][STOCKIMG]. The running kernel sees
> 1 GiB [measured, 5.4.213][STOCKDT]. U-Boot fills in the installed size [inferred].

The boot firmware, the trusted firmware and the radios own these ranges. The stock kernel leaves
them unmapped [measured, 5.4.213][STOCKDT], [measured, 5.4.213][STOCK]:

| Address | Size | Owner |
|---|---|---|
| `0x49b0_0000` | 6 MiB | Trusted applications |
| `0x4a10_0000` | 4 MiB | U-Boot |
| `0x4a50_0000` | 1 MiB | Secondary bootloader |
| `0x4a60_0000` | 2 MiB | TrustZone |
| `0x4a80_0000` | 1 MiB | SMEM |
| `0x4a90_0000` | 41 MiB | Q6 firmware of both radios |
| `0x4d20_0000` | 1 MiB | On-SoC radio, M3 dump |
| `0x4d30_0000` | 1 MiB | On-SoC radio, trace buffer |
| `0x4d40_0000` | 5 MiB | On-SoC radio, calibration database |
| `0x4d90_0000` | 21 MiB | QCN6432 data |
| `0x4ee0_0000` | 1 MiB | QCN6432, M3 dump |
| `0x4ef0_0000` | 1 MiB | QCN6432, trace buffer |
| `0x4f00_0000` | 5 MiB | QCN6432, calibration database |
| `0x4fa0_0000` | 18 MiB | Multi-link shared memory |

> [!CAUTION]
> The community OpenWrt device tree places the trusted applications at `0x4960_0000` instead
> [source][DTS]. That leaves 5 MiB of their range, `0x49c0_0000` to `0x4a0f_ffff`, in use as system
> memory [measured, 6.18.55][OWHW]. The device trees in the stock images 4.9.2 and 4.10.3 also give
> `0x49b0_0000` [source][STOCKIMG]. Reserve that range.

## Flash

| Property | Value | Evidence |
|---|---|---|
| ID bytes | `0xef`, `0xba` | [measured, 5.4.213][STOCK] |
| Capacity | 512 MiB | [measured, 6.18.55][OWPROBE] |
| Block | 128 KiB | [measured, 6.18.55][OWPROBE] |
| Page | 2048 bytes, with 128 spare bytes | [measured, 6.18.55][OWPROBE] |
| ECC | 8 bits for each 512 bytes, by the SoC's controller | [measured, 6.18.55][OWHW], [source][DTS] for the engine |
| Read speed | 100 MiB in 21.1 s, about 4.7 MiB/s | [measured, 6.18.55][OWHW] |

The partitions are in [the flash layout](boot-and-flash.md#flash-layout).

## Ethernet

Each port has its own QCA8081 PHY, with PHY ID `0x004d_d101`. Both PHYs are on one MDIO bus
[measured, 5.4.213][STOCK], [source][DTS]:

| Port | MDIO address | PPE port | PCS | Reset GPIO | Stock interface |
|---|---|---|---|---|---|
| WAN | `0x18` | 2 | 1 | 51 | `eth0` |
| LAN | `0x1c` | 1 | 0 | 49 | `eth1` |

Both PHYs advertise 10M, 100M, 1G and 2.5G [measured, 5.4.213][STOCK]. The PCS runs SGMII with
in-band status up to 1G, and 2500BASE-X without it at 2.5G [source][DTS].

## Wi-Fi

| | 2.4 GHz | 5 GHz |
|---|---|---|
| Radio | On the SoC | QCN6432 |
| Antennas | Two transmit, two receive | Two transmit, two receive |
| Channel width | 20 and 40 MHz | 20, 40, 80 and 160 MHz |
| Board ID | 27 (`0x1b`) | 96 (`0x60`) |
| Stock board data | `IPQ5332/bdwlan.b1b` | `qcn6432/bdwlan.b0060` |
| Calibration, in `0:ART` | Offset `0x1000` | Offset `0x1_2800` |
| Registers | `0x0c00_0000` | `0x19e0_0000`, on PCIe port 1 |

Sources: [measured, 6.18.55][OWPROBE] for the antennas and widths, [measured, 5.4.213][STOCK] for
the board IDs and files, [source][CALDATA] for the calibration offsets. The register addresses are
from [measured, 5.4.213][STOCK].

The stock firmware also ships board data with suffixed names, such as `bdwlanKCT` and
`bdwlan_2G_HP` [measured, 5.4.213][STOCK]. The reference unit loads the plain files. Whether other
units need a suffixed file is not characterized.

How the radios attach to the SoC is in
[the system reference](../system-reference.md#wi-fi).

## GPIOs

The stock kernel's pin assignments and the community OpenWrt device tree give the same map
[measured, 5.4.213][STOCK], [source][DTS]:

| GPIO | Function |
|---|---|
| 8-11 | NAND data |
| 12 | NAND chip select |
| 13 | NAND clock |
| 14 | Screen SPI clock |
| 15 | Screen SPI data |
| 16 | Screen data/command select |
| 17 | Screen SPI chip select |
| 18, 19 | UART0, the console |
| 24 | Screen reset, active low |
| 25 | Screen backlight, PWM channel 3 |
| 27 | MDIO clock |
| 28 | MDIO data |
| 29 | Fan supply enable, active high |
| 30 | Fan speed, PWM channel 2 |
| 31 | Fan tachometer |
| 32 | USB port power enable, active high |
| 33 | Touch I2C clock |
| 34 | Touch I2C data |
| 35 | Slide switch |
| 36 | Reset button, active low |
| 37 | Touch reset, active low |
| 39 | Touch interrupt, falling edge |
| 43 | Screen tearing-effect signal |
| 47 | QCN6432 PCIe reset, active low |
| 49 | LAN PHY reset, active low |
| 51 | WAN PHY reset, active low |

GPIO 47 is the reset of PCIe port 1 in the stock device tree [measured, 5.4.213][STOCKDT]. No Linux
driver claims it, and it is driven high [measured, 6.18.55][OWHW]. The Q6 firmware releases it when
it starts the link [inferred].

GPIO 48 is driven low with no driver claiming it [measured, 6.18.55][OWHW]. Its function is not
characterized.

GPIO 33 and 34 have no hardware I2C function, so the touch bus is bit-banged [source][DTS].

## Screen and touch

The panel is a 76×284 strip mounted in landscape. The ST7789P3 takes RGB565 pixels over SPI at
50 MHz [source][DTS]. Rotated by 90 degrees, the framebuffer is 284×76 and reads the right way up
[measured, 6.18.55][HANDS].

The backlight is a PWM output with 12 levels, 0 to 11. Its period is 40 µs
[measured, 5.4.213][STOCKDT].

The CST816S answers at I2C address `0x15`. Its horizontal axis is mirrored against the panel, so
the device tree inverts X [source][DTS]. With X inverted, touches land on the matching framebuffer
coordinates, from 2 to 281 across and from 1 to 70 down [measured, 6.18.55][HANDS].

## Slide switch

| Position | GPIO 35 | Evidence |
|---|---|---|
| Toward the back | High | [source][DTS] |
| Toward the front | Low | [source][DTS] |

Moving the switch on the reference unit changes the level both ways [measured,
6.18.55][HANDS].

> [!CAUTION]
> The stock device tree describes this pin twice. A node from the reference design calls it a
> `wps` button, active low, and GL.iNet's own node calls it `switch`, active high
> [measured, 5.4.213][STOCKDT]. A port that copies the first node gets a button that is held down
> in one switch position.

## USB

The port connects to the SoC's DWC3 controller. A USB 3 drive enumerates on it at 5 Gbit/s
[measured, 6.18.55][HANDS]. GPIO 32 switches its 5 V supply, which is off at reset [source][DTS].
USB 3 needs the PHY setup in
[the system reference](../system-reference.md#pcie0-and-usb-3-share-one-phy).

## Fan and temperatures

The fan runs from PWM channel 2 with a 40 µs period. GPIO 29 enables its supply. With that pin low
the fan stays still at any duty [source][DTS].

The tachometer gives these speeds, at two pulses for each revolution [measured,
6.18.55][FAN]:

| Duty, of 255 | Speed |
|---|---|
| 0 | Stopped |
| 64 | 1992 rpm |
| 128 | 3490 rpm |
| 255 | 5423 rpm |

The stock firmware limits the duty to 155, through `fan_pwm_max` in its device tree [measured,
5.4.213][STOCKDT].

With the fan stopped, the sensors read as follows [measured, 6.18.55][OWHW]:

| Condition | CPU sensor | Other four sensors |
|---|---|---|
| Idle | 46.6 °C | 46.9-47.9 °C |
| All four cores loaded for 40 s | 49.6 °C | 48.3-48.9 °C |
| 5 s after the load ends | 46.9 °C | 47.3-48.9 °C |

The room temperature was not recorded. Temperatures under a sustained load, or with the radios
transmitting, are not characterized.

## Sources

Citation keys:

- `[DTS]`: `ipq5332-gl-be3600.dts`, with its comments, in the public repository
  `SkeLLLa/openwrt-gl-be3600` on GitHub, at commit `07ea85a4d1c4` (2026-12-24).
- `[PORT]`: `README.md` in the same repository, as of 2026-12-26.
- `[CALDATA]`:
  `target/linux/qualcommbe/ipq53xx/base-files/etc/hotplug.d/firmware/12-ath12k-caldata` in the
  same repository and commit as `[DTS]`.
- `[STOCKIMG]`: the device trees inside GL.iNet's firmware images 4.9.2 and 4.10.3 for the BE3600,
  published on GL.iNet's download site. The memory size is from 4.10.3.

Captures from the reference unit, kept with its evidence outside this repository:

- `[STOCK]`: a hardware report taken under the stock firmware 4.8.3 on 2026-12-26. It carries the
  kernel log, the address map, the pin assignments, each PHY's identity and link modes, and the
  Wi-Fi firmware's start-up messages.
- `[STOCKDT]`: the live device tree of the same firmware.
- `[OWPROBE]`: a hardware report taken under OpenWrt on 2026-12-26. It carries the kernel log and
  the capabilities of both radios.
- `[OWHW]`: a second report under the same OpenWrt build. It carries the pin states, the NAND
  parameters, a timed flash read and the temperatures under load.
- `[FAN]`: fan speeds at four duties, under the same OpenWrt build.
- `[HANDS]`: a hands-on test under the same OpenWrt build. It carries a pattern drawn on the
  screen, touches in each corner, the switch moved both ways and a USB 3 drive attached.
