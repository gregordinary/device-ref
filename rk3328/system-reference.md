# RK3328 and RK3228H system reference

This document covers what holds for every board on the Rockchip RK3328, and on the RK3228H,
which software treats as the same SoC. It covers the chip's identity, the processor, the memory
clock, the address map, the I/O voltage domains, Ethernet, USB and temperature. Other pages cover
the [boot firmware](boot-firmware.md), the [display](display-reference.md), and the
[video decoders and GPU](video-reference.md).

Measurements come from one RK3228H board, an [EAIDK-310](eaidk-310/hardware-reference.md).
Most claims come from source code or a community report, and carry that grade.

## Identity

Rockchip sells the RK3228H beside the RK3328, and mainline has no separate support for it. A
board with an RK3228H uses `rk3328.dtsi`, the RK3328 clock and pin drivers, and the RK3328
u-boot and Trusted Firmware-A platforms [source][DTSI][UBOOT][TFA].

| Surface | Name used for an RK3228H |
|---|---|
| Mainline device tree | `rockchip,rk3328` |
| Vendor kernel device tree, on the EAIDK-310 | `rk3228h-eaidk.dtsi`, over the RK3328 tree |
| rkbin file names | `rk322xh_*` |
| Chip tag in the vendor loader file | `322H` |
| `mkimage -T rksd` header tag | `RK32`, for both the RK3328 and the RK322x |

Mainline Linux runs on an RK3228H with `rk3328.dtsi` unchanged [measured, 2026-12-28, 7.4.0]
[LOG]. No published document that states the silicon differences between the two
parts was found.

The RK3228H is not the RK3228. The RK3228 and RK3229 are 32-bit Cortex-A7 parts, and use
other device trees and other rkbin files.

## Processor

The SoC has four Cortex-A53 cores in one cluster. Each core has 32 KiB of instruction cache and
32 KiB of data cache, and the cluster shares 256 KiB of L2 [source][DTSI].

An RK3228H reads `0x410fd034` as its main ID, which is a Cortex-A53 at revision `r0p4`. It has
the AES, SHA-1, SHA-2 and CRC32 instructions [measured, 2026-12-28, 7.4.0][LOG].

Mainline's operating points are [source][DTSI]:

| Frequency | Voltage |
|---|---|
| 408 MHz | 0.950 V |
| 600 MHz | 0.950 V |
| 816 MHz | 1.000 V |
| 1,008 MHz | 1.100 V |
| 1,200 MHz | 1.225 V |
| 1,296 MHz | 1.300 V |

The tree has no point above 1,296 MHz. One community image adds 1,512 MHz at 1.3375 V, and
reports that 1.325 V was unstable [reported][BOLESLAW]. That is an overclock of one unit, and
no safe voltage follows from it.

At the top point, Linux's clock tree takes the CPU clock from the NPLL, at 1,296 MHz [measured,
2026-12-28, 7.4.0][LOG]. The rate that the cores deliver is not measured.

The tree also gives each core a `CPU_SLEEP` idle state, entered through PSCI [source][DTSI].

## Memory clock and bandwidth

Mainline runs the memory at the clock that the boot firmware sets. Its memory-frequency driver
serves only the RK3399, and its bandwidth monitor has no RK3328 support [source][LINUX].

The vendor kernel does change it. Its RK3328 tree lists these points, with the voltage of the
SoC's logic rail [source][VDTSI]:

| Clock | Voltage | State in the vendor tree |
|---|---|---|
| 400 MHz | 0.950 V | Disabled |
| 600 MHz | 1.025 V | Disabled |
| 786 MHz | 1.075 V | Enabled |
| 800 MHz | 1.075 V | Enabled |
| 850 MHz | 1.075 V | Disabled |
| 933 MHz | 1.100 V | Disabled |

It asks for 786 MHz in normal use, and 933 MHz for 10-bit 4K video. The boot firmware from rkbin
starts the memory at 333 or 400 MHz, depending on
[the file](boot-firmware.md#choosing-the-memory-setup-file). So a board can have less than half
the memory bandwidth under mainline that it has under the vendor kernel [inferred].

With a 32-bit bus, the theoretical peaks are 2.66 GB/s at 333 MHz and 6.40 GB/s at 800 MHz. On a
board with LPDDR3 at 333 MHz, Linux's clock tree reports the memory PLL at 664 MHz, twice the
memory clock. The processor fills memory at 2.7 GB/s with the display off, close to the peak
[measured, 2026-12-28, 7.4.0][LOG].

The display takes its share first. [A 4K60 mode](display-reference.md#the-bandwidth-cost-of-4k)
leaves the processor about a tenth of that rate at 333 MHz.

A faster clock from the start needs a different memory setup. u-boot's own TPL has LPDDR3
settings for 800 MHz, which two RK3328 boards use [source][UBOOT]. The memory then runs at
798 MHz, because the TPL rounds the PLL to a multiple of 12 MHz [source][UBOOT]. Linux reports the
PLL at 1,596 MHz [measured, 2026-12-28, 7.4.0][LOG].

One board with LPDDR3 ran at both clocks, with the display off [measured, 2026-12-28, 7.4.0]
[LOG]:

| Test, one thread | 333 MHz, rkbin | 798 MHz, u-boot TPL |
|---|---|---|
| Fill | 2.40 GB/s | 5.68 GB/s |
| Copy | 0.65 GB/s | 1.17 to 1.40 GB/s |
| Read | 1.43 GB/s | 2.79 GB/s |
| Random read latency | 272 ns | 173 ns |

The bandwidth tests use 64 MiB buffers and keep the best of eight passes. The 2.7 GB/s above comes
from another test, so do not compare the two. Copy varied from run to run at 798 MHz. The other
figures stayed within 2%.

Whether a given board is stable at 798 MHz depends on its memory and its logic voltage. The
[EAIDK-310 page](eaidk-310/hardware-reference.md#memory-at-798-mhz) has the stability tests of
that board.

## Address map

The addresses are from the mainline tree [source][DTSI]:

| Block | Base |
|---|---|
| `i2s0`, `i2s1`, `i2s2` | `0xff000000`, `0xff010000`, `0xff020000` |
| `spdif`, `pdm` | `0xff030000`, `0xff040000` |
| `crypto` | `0xff060000` |
| `grf` | `0xff100000` |
| `uart0`, `uart1`, `uart2` | `0xff110000`, `0xff120000`, `0xff130000` |
| `i2c0`, `i2c1`, `i2c2`, `i2c3` | `0xff150000`, `0xff160000`, `0xff170000`, `0xff180000` |
| `spi0` | `0xff190000` |
| `wdt`, `pwm0` | `0xff1a0000`, `0xff1b0000` |
| `gpio0`, `gpio1`, `gpio2`, `gpio3` | `0xff210000`, `0xff220000`, `0xff230000`, `0xff240000` |
| `tsadc`, `efuse`, `saradc` | `0xff250000`, `0xff260000`, `0xff280000` |
| `gpu` | `0xff300000` |
| `vpu`, `vdec`, `vop` | `0xff350000`, `0xff360000`, `0xff370000` |
| `hdmi`, `codec`, `hdmiphy` | `0xff3c0000`, `0xff410000`, `0xff430000` |
| `cru`, `usb2phy_grf` | `0xff440000`, `0xff450000` |
| `sdmmc`, `sdio`, `emmc`, `sdmmc_ext` | `0xff500000`, `0xff510000`, `0xff520000`, `0xff5f0000` |
| `gmac2io`, `gmac2phy` | `0xff540000`, `0xff550000` |
| `usb20_otg`, `usb_host0_ehci`, `usb_host0_ohci` | `0xff580000`, `0xff5c0000`, `0xff5d0000` |
| `usbdrd3` | `0xff600000` |
| `gic` | `0xff811000` |

DRAM starts at address 0. BL31 occupies the first 2 MiB, so Linux sees memory from
`0x00200000` [reported][YJDWBJ].

## I/O voltage domains

The SoC has seven I/O domains, `vccio1` to `vccio6` and `pmuio`. One GRF register, `0x410`,
tells the pads of each domain whether its rail is 1.8 V or 3.3 V [source][IODOMAIN].

The `rockchip-io-voltage-domain` driver sets that register from the regulators the device tree
names, and follows a regulator that changes voltage. A supply named wrongly sets the pads for
a voltage the rail does not have. Pads set for 1.8 V on a 3.3 V rail are overstressed
[inferred].

`vccio2` supplies the eMMC pads. At reset a strap pin, `FLASH_VOL_SEL` on gpio2 PB4, chooses
its voltage. When the tree names a `vccio2` supply, the driver moves the domain to register
control [source][IODOMAIN].

## Ethernet

The SoC has two GMACs [source][DTSI]:

- `gmac2io` goes to pins, for an external RGMII or RMII PHY.
- `gmac2phy` goes to a 10/100 PHY inside the SoC, which needs no external part but the
  magnetics.

The internal PHY's node muxes two LED outputs by default: receive on gpio2 PD1 and link on
gpio2 PD0 [source][DTSI]. Those pins are also the only pins of `i2c0`. A board that uses
`i2c0` has to remove the `pinctrl` properties from the PHY node.

u-boot derives a MAC address from the chip's eFuse ID, and writes it to the kernel's device
tree [source][UBOOT]. It writes to the node that the `ethernet0` alias names. Without that
alias in the board's tree, Linux chooses a random address at each boot. With the alias, two
separate installations on one board had the same address [measured, 2026-12-28, 7.4.0][LOG]. It is
a locally administered address, not one from a vendor's range.

## USB

The SoC has a DWC2 OTG port, an EHCI and OHCI host port, and a DWC3 port with USB 3.0
[source][DTSI]. One `u2phy` node serves the two USB 2.0 ports. The mainline tree gives the
DWC3 port no PHY node, so a board only enables `usbdrd3` and supplies VBUS.

## Thermal

The SoC has one temperature zone, read from `tsadc` channel 0. Mainline's trip points are
[source][DTSI]:

| Trip | Temperature | Effect |
|---|---|---|
| `trip-point0` | 70 °C | Passive control starts |
| `trip-point1` | 85 °C | The target. The CPU and GPU are slowed to hold it |
| `soc-crit` | 95 °C | Linux shuts down |

The block's own hardware limit is set to 100 °C. The reference board read 55 °C at light load
and 62 °C after about five minutes of compression on three threads [measured, 2026-12-28,
7.4.0][LOG].

## Sources

Citation keys:

- `[DTSI]`: Linux `arch/arm64/boot/dts/rockchip/rk3328.dtsi` at tag `v7.4`.
- `[LINUX]`: Linux at tag `v7.4`: `drivers/devfreq/rk3399_dmc.c` and
  `drivers/devfreq/event/rockchip-dfi.c`.
- `[VDTSI]`: `rk3328.dtsi` from the EAIDK-310 vendor's 4.4.167 kernel source package
  (`dmc`, `dmc_opp_table`).
- `[IODOMAIN]`: Linux `drivers/soc/rockchip/io-domain.c` at tag `v7.4`
  (`soc_data_rk3328`, `rk3328_iodomain_init`).
- `[UBOOT]`: u-boot at tag `v2026.10`: `arch/arm/mach-rockchip/board.c`
  (`rockchip_setup_macaddr`), `boot/fdt_support.c` (`fdt_fixup_ethernet`), `tools/rkcommon.c`,
  `arch/arm/dts/rk3328-sdram-lpddr3-1600.dtsi`, with the files that include it, and
  `drivers/ram/rockchip/sdram_rk3328.c` (`rkclk_set_dpll`).
- `[TFA]`: Trusted Firmware-A at tag `v2.16.0`, `plat/rockchip/rk3328`.
- `[LOG]`: serial console and shell captures of the reference EAIDK-310 under Linux 7.4.0,
  2026-12-28, kept outside this repository.
- `[YJDWBJ]`: github.com/yjdwbj/rockchip-eaidk-310 at commit `4e4ee3d`, with a serial log and
  `lscpu` output from an EAIDK-310.
- `[BOLESLAW]`: github.com/theboleslaw/eaidk-310-deb at commit `32a5982`.
