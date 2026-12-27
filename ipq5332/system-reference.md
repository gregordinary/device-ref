# IPQ5332 system reference

This document covers what boards on Qualcomm's IPQ5332 family share. It states the chip's identity,
CPU, address map, clocks and thermal sensors. It also states how the PCIe and USB PHY is shared, and
how the Wi-Fi radios attach. The reader is writing a device tree, a bootloader port or a driver for a
board on this SoC.

"The reference unit" below means one GL.iNet GL-BE3600, whose chip identifies as the IPQ5312. It
was read on 2026-12-26 with its case closed. A measurement names its kernel: 5.4.213 is GL.iNet's
stock firmware 4.8.3, 6.18.55 is a community OpenWrt build, and 6.18.68 is OpenWrt with Wi-Fi
firmware 1.6-01342. The [GL-BE3600 hardware reference](gl-be3600/hardware-reference.md) states the
board.

## Identity

The boot firmware's socinfo table gives the part [measured, 5.4.213][STOCK],
[measured, 6.18.55][OWHW]:

| Field | Value |
|---|---|
| Machine | IPQ5312 |
| `soc_id` | 594 |
| Revision | 1.1 |
| Chip family | `0x8f` |
| Raw device family | `0x2` |
| Raw device number | `0x1a` |

Software names the family after the IPQ5332, so an IPQ5312 board carries the compatible
`"qcom,ipq5332"` [source][DTS].

### Boards on AP-MI04.1-C2

AP-MI04.1-C2 is a Qualcomm reference design. Two products on it are on record:

| | GL.iNet GL-BE3600 | I-O DATA WN-7D36QR |
|---|---|---|
| Chip identifies as | IPQ5312 | IPQ5312 |
| 5 GHz radio | QCN6432 | QCN6432 |
| 2.4 GHz board ID | 27 (`0x1b`) | 66 (`0x42`) |
| 5 GHz board ID | 96 (`0x60`) | 83 (`0x53`) |
| Memory | 1 GiB | 512 MiB |
| Flash | 512 MiB SPI NAND | 128 MiB SPI NAND |
| Ethernet | Two QCA8081 | RTL8221B and RTL8366SD |
| Evidence | [measured][STOCK] | [source][C27781] |

The name of the reference design therefore does not give the Wi-Fi board IDs or the Ethernet
parts.

## CPU

| Property | Value | Evidence |
|---|---|---|
| Cores | Four Cortex-A53 | [measured, 6.18.55][OWHW] |
| `MIDR_EL1` | `0x51af8014`: implementer `0x51`, variant `0xa`, part `0x801`, revision 4 | [measured, 6.18.55][OWHW] |
| `REVIDR_EL1` | `0x180` | [measured, 6.18.55][OWHW] |
| L1 caches | Instruction and data, one pair for each core | [measured, 6.18.55][OWHW] |
| L2 cache | Unified, shared by the four cores | [measured, 6.18.55][OWHW] |
| Instruction extensions | `fp`, `asimd`, `aes`, `pmull`, `sha1`, `sha2`, `crc32` | [measured, 5.4.213][STOCK] |
| Architected timer | 24 MHz | [measured, 6.18.55][OWPROBE] |
| PSCI | Version 1.0 | [measured, 6.18.55][OWPROBE] |

The cache sizes are not characterized. The kernel starts at EL1 [measured, 6.18.55][OWPROBE].

### Operating points

The vendor device tree lists two operating points, each with a mask of the speed bins that take it
[measured, 5.4.213][STOCKDT]:

| Frequency | Voltage | `opp-supported-hw` | Speed bins |
|---|---|---|---|
| 1100 MHz | 0.850 V | `0x0f` | 0 to 3 |
| 1500 MHz | 0.950 V | `0x03` | 0 and 1 |

The speed bin is fused, in the QFPROM cell `cpu-speed-bin`. The reference unit carries bin 2, and
its cores run at 1100 MHz only [measured, 6.18.55][OWHW]. The mask excludes bin 2 from the 1500 MHz
point [inferred].

## Address map

[measured, 6.18.55][OWHW]:

| Address | Block |
|---|---|
| `0x0007_b000` | USB high-speed PHY |
| `0x0009_0000` | MDIO |
| `0x0009_b000` | Common PLL |
| `0x000a_4000` | QFPROM |
| `0x000e_3000` | Random number generator |
| `0x004a_9000` | Thermal sensors |
| `0x004b_0000` | PCIe0 and USB SuperSpeed PHY |
| `0x0100_0000` | Pin controller (TLMM) |
| `0x0180_0000` | Global clock controller |
| `0x0194_1010` | PWM |
| `0x0788_4000` | BLSP DMA |
| `0x078a_f000` | UART0 |
| `0x078b_5000` | SPI0 |
| `0x0798_4000` | QPIC DMA |
| `0x079b_0000` | QPIC, the NAND controller |
| `0x07a0_0000` | Ethernet PCS 0 |
| `0x07a1_0000` | Ethernet PCS 1 |
| `0x08a0_0000` | USB controller (DWC3) |
| `0x0b00_0000` | GIC, with three GICv2m frames from `0x0b00_c000` |
| `0x0b01_7000` | Watchdog |
| `0x0b12_0000` | Memory-mapped timer, 24 MHz |
| `0x0c00_0000` | On-SoC Wi-Fi radio |
| `0x0d10_0000` | Q6 remote processor |
| `0x1000_0000` | PCIe port 2 |
| `0x1800_0000` | PCIe port 1 |
| `0x2000_0000` | PCIe port 0 |
| `0x39b0_0000` | Network clock controller |
| `0x3a00_0000` | Packet processing engine (PPE) |
| `0x4000_0000` | System memory |

The GIC and timer rows are from [measured, 6.18.55][OWPROBE] and [measured, 5.4.213][STOCKDT]. The
PCIe rows are from [measured, 5.4.213][STOCKDT].

## Clocks

[measured, 6.18.55][OWHW]:

| Clock | Rate |
|---|---|
| Crystal reference | 48 MHz |
| Board reference, the crystal divided by two | 24 MHz |
| Common PLL | 6000 MHz |
| CPU PLL | 1100 MHz |
| PPE | 200 MHz |
| USB SuperSpeed pipe | 250 MHz |
| PCS receive and transmit, 1G link | 125 MHz |

The bootstrap pins select a 48 MHz or a 96 MHz crystal, and the device tree's dividers have to
match it [source][DTS].

## Thermal sensors

Five sensors are in use. The vendor kernel names them by number and mainline by position. The
pairing below is by order [inferred]:

| Vendor name | Mainline zone |
|---|---|
| `tsens_tz_sensor11` | `rfa-0` |
| `tsens_tz_sensor12` | `rfa-1` |
| `tsens_tz_sensor13` | `misc` |
| `tsens_tz_sensor14` | `cpu-top` |
| `tsens_tz_sensor15` | `top-glue` |

Sources: [measured, 5.4.213][STOCK] for the vendor names, [measured, 6.18.55][OWPROBE] for the
mainline zones. The vendor kernel's highest trip is 125 °C on all five. Its next two are 120 °C and
110 °C on sensor 14, and 105 °C and 95 °C on the other four [measured, 5.4.213][STOCK].

## PCIe0 and USB 3 share one PHY

The PHY at `0x004b_0000` has one SerDes lane. It serves either the PCIe0 controller or the USB
controller's SuperSpeed port. Bit 0 of the TCSR register at `0x0194_7540` selects which
[source][DTS].

> [!CAUTION]
> With the PHY node left on its PCIe driver, the USB controller registers and no USB 3 device
> enumerates. For USB 3, bind that node to the USB SuperSpeed PHY driver. The select bit has to be
> set before the controller leaves reset [source][DTS].

## Wi-Fi

The SoC carries a 2.4 GHz radio of its own. A QCN6432 adds the 5 GHz radio. One Q6 processor on
the SoC runs the firmware of both [source][DTS]:

| Protection domain on the Q6 | Runs |
|---|---|
| Root | The base firmware, `q6_fw0` |
| User domain 1 | The on-SoC radio, `q6_fw1` |
| User domain 2 | The QCN6432, `q6_fw2` |

The QCN6432 is not a PCIe device to the host. Linux reaches it through a register window that the
firmware reports over QMI, and takes its interrupts as GICv2m message-signaled interrupts
[source][DTS]. A PCI listing therefore does not show it.

### The QCN6432's PCIe link

The chip sits on a PCIe port that the Q6 runs, and the host's driver for that port stays off
[inferred]. The stock device tree disables all three host controllers, and passes one port's number
and reset GPIO to the Q6 instead [measured, 5.4.213][STOCKDT]:

| Port | Address window | Lanes | Reset GPIO in the stock device tree |
|---|---|---|---|
| 0 | `0x2000_0000` | 1 | 38 |
| 1 | `0x1800_0000` | 2 | 47 |
| 2 | `0x1000_0000` | 1 | 44 |

On the reference unit the QCN6432 is on port 1. Its registers are 2 MiB at `0x19e0_0000`, inside
that port's window [measured, 5.4.213][STOCK], [measured, 6.18.55][OWMAP].

> [!CAUTION]
> Mainline's `ath12k` picks the user domain from the register address. It maps `0x21e0_0000` to user
> domain 2 and `0x19e0_0000` to user domain 3 [source][LNX]. The reference unit has the second
> address in user domain 2. On such a board, that table selects the wrong domain [inferred]. The
> driver needs the domain from another source, such as a device-tree property. With user domain 2
> set that way, the radio starts at `0x19e0_0000` [measured, 6.18.68][OWLOG16].

### The boot arguments in SMEM

The host describes the radios to the Q6's root domain in SMEM item 507, before the Q6 starts
[measured, 5.4.213][STOCKDT], [source][SMEM]. The item is 4 KiB. It starts with a 16-bit version, 2,
and a 16-bit data length. Records follow, each with a type byte and a length byte [source][SMEM].
All values are little-endian.

| Type | Length | Contents | Evidence |
|---|---|---|---|
| 1 | 5 | One PCIe port, one byte for each field | [measured, 5.4.213][STOCKDT] |
| 2 | 9 | One user domain: process ID (8 bits), entry address (32 bits), file-backed size (32 bits) | [source][SMEM] |

User domain 1 has process ID 2, and user domain 2 has process ID 3 [source][SMEM].

The stock device tree carries the PCIe record as `boot-args`, with the values 1, 5, 3, 1, 47, 2 and
0 [measured, 5.4.213][STOCKDT]. The field names below come from the device tree inside Qualcomm's
1.6 firmware, which carries the same five properties [inferred], [source][FW16]:

| Byte | Field | Reference unit |
|---|---|---|
| 0 | Address space ID | 3 |
| 1 | PCIe port | 1 |
| 2 | Reset GPIO | 47 |
| 3 | Security policy | 2 |
| 4 | Link recovery enable | 0 |

### Firmware load addresses

The firmware images load at fixed addresses, and the reserved memory has to cover them. Release 1.6
moves every image but `q6_fw0`, and adds `q6_fw4`, which the user domains share [source][FW14],
[source][FW16], [source][LNX]:

| Image | WLAN.WBE.1.4-01734 | WLAN.WBE.1.6-01342 |
|---|---|---|
| `q6_fw0` | `0x4a90_0000`-`0x4ac0_0fff` | `0x4a90_0000`-`0x4aa9_4fff` |
| `q6_fw1` | `0x4aef_d000`-`0x4b47_9fff` | `0x4acf_d000`-`0x4b1f_8fff` |
| `q6_fw4` | None | `0x4b2f_d000`-`0x4b67_3fff` |
| `q6_fw2` | `0x4b4f_d000`-`0x4baf_9fff` | `0x4b68_1000`-`0x4b89_8fff` |
| `iu_fw`, on-SoC radio | `0x4bd4_0000`-`0x4bd8_aff7` | `0x4c24_0000`-`0x4c28_aff7` |
| `iu_fw`, QCN6432 | `0x4bd9_4000`-`0x4bde_6ff7` | `0x4c29_4000`-`0x4c2e_7ff7` |

The 1.6 firmware's own device tree gives `q6_fw4` process ID 5 [source][FW16]. On the reference
unit, the kernel passes the Q6 three user-domain records for release 1.6: process IDs 2, 3 and 5.
The third is `q6_fw4`, at `0x4b2f_d000`. The Q6 and both radios then start
[measured, 6.18.68][OWLOG16].

The QCN6432 reports its firmware version about 0.65 s after the on-SoC radio does
[measured, 6.18.68][OWLOG16]. Software that configures both radios has to wait for the second.

### Radio identities

Both radios report these identities [measured, 5.4.213][STOCK]:

| | On-SoC radio | QCN6432 |
|---|---|---|
| Wi-Fi `soc_id` | `0x201a_0101` | `0x4023_2110` |
| Chip family | `0xb` | `0xb` |
| Firmware | WLAN.WBE.1.4, `0x1402_06c6` | WLAN.WBE.1.4, `0x1402_06c6` |

Release 1.6-01342 reports `0x1608_053e` on both radios, with the same `soc_id` and chip family
[measured, 6.18.68][OWLOG16].

The radio firmware does not know its board ID. It reports `0xffff_ffff` for the on-SoC radio and
`0xff` for the QCN6432 [measured, 5.4.213][STOCK]. The device tree supplies both IDs
[source][DTS].

## Sources

Citation keys:

- `[DTS]`: `ipq5332-gl-be3600.dts`, with its comments, in the public repository
  `SkeLLLa/openwrt-gl-be3600` on GitHub, at commit `07ea85a4d1c4` (2026-12-24).
- `[FW14]`: the program headers of the files in `files/lib/firmware/ath12k/`, in the same repository
  and commit as `[DTS]`.
- `[SMEM]`: the secure WCSS remoteproc driver under `target/linux/qualcommbe/patches-6.18/`, in the
  same repository and commit as `[DTS]`.
- `[FW16]`: the program headers of Qualcomm's `WLAN.WBE.1.6-01342` files for the IPQ5332 and the
  QCN6432, and the device trees inside `qdsp6sw_dtb.mbn`. Published at
  <https://git.codelinaro.org/clo/ath-firmware/ath12k-firmware>.
- `[LNX]`: Linux mainline, `drivers/net/wireless/ath/ath12k/`, at commit `a79543c10b20`
  (2026-12-24).
- `[C27781]`: OpenWrt pull request 27781, "qualcommbe: ipq53xx: add support for I-O DATA
  WN-7D36QR", its description as of 2026-12-26.

Captures from the reference unit, kept with its evidence outside this repository:

- `[STOCK]`: a hardware report taken under the stock firmware 4.8.3 on 2026-12-26. It carries the
  kernel log, the socinfo values, the CPU features, the temperatures and the pin assignments.
- `[STOCKDT]`: the live device tree of the same firmware.
- `[OWPROBE]`: a hardware report taken under OpenWrt on 2026-12-26. It carries the kernel log and
  the thermal zones.
- `[OWHW]`: a second report under the same OpenWrt build. It carries the CPU ID registers, the
  address map, the clock tree and the QFPROM cells.
- `[OWMAP]`: the kernel's mapping of the QCN6432 registers, from `/proc/vmallocinfo` under the same
  OpenWrt build.
- `[OWLOG16]`: the kernel logs of two starts under OpenWrt with Linux 6.18.68 and Wi-Fi firmware
  `WLAN.WBE.1.6-01342`, taken on 2026-12-26.
