# RK3328 and RK3228H system reference

This document covers what holds for every board on the Rockchip RK3328, and on the RK3228H,
which software treats as the same SoC. It covers the chip's identity, the processor, the
address map, the I/O voltage domains, the internal Ethernet PHY and the media blocks. The
[boot firmware](boot-firmware.md) has its own page.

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

The SoC has four Cortex-A53 cores in one cluster [source][DTSI]. A boot log from an RK3228H
reports revision `r0p4`, with the crypto extensions present [reported][YJDWBJ].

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

The tree also gives each core a `CPU_SLEEP` idle state, entered through PSCI [source][DTSI].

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
alias in the board's tree, Linux chooses a random address at each boot.

## USB

The SoC has a DWC2 OTG port, an EHCI and OHCI host port, and a DWC3 port with USB 3.0
[source][DTSI]. One `u2phy` node serves the two USB 2.0 ports. The mainline tree gives the
DWC3 port no PHY node, so a board only enables `usbdrd3` and supplies VBUS.

## Media and graphics

| Block | Mainline driver | What it serves |
|---|---|---|
| Mali-450 GPU | `lima` | OpenGL ES 2.0. The hardware has no Vulkan |
| `vdec` | `rkvdec` | HEVC, H.264 and VP9 decode |
| `vpu` | `hantro` | MPEG-2, VP8 and H.264 decode |
| `h265e` | None | The HEVC encoder has only its IOMMU in the tree |
| `vop`, `hdmi` | `rockchipdrm` | One display controller and HDMI |

Both decoders are enabled in the SoC tree itself [source][DTSI]. Both bind on an RK3228H, and
so does `lima` [measured, 2026-12-28, 7.4.0][LOG]. The `hantro` variant for this
SoC declares no encoder, so mainline has no hardware video encoder here [source][LINUX].

## Sources

Citation keys:

- `[DTSI]`: Linux `arch/arm64/boot/dts/rockchip/rk3328.dtsi` at tag `v7.4`.
- `[LINUX]`: Linux at tag `v7.4`: `drivers/media/platform/verisilicon/rockchip_vpu_hw.c`
  (`rk3328_vpu_variant`) and `drivers/media/platform/rockchip/rkvdec/rkvdec.c`
  (`rk3328_rkvdec_variant`).
- `[IODOMAIN]`: Linux `drivers/soc/rockchip/io-domain.c` at tag `v7.4`
  (`soc_data_rk3328`, `rk3328_iodomain_init`).
- `[UBOOT]`: u-boot at tag `v2026.10`: `arch/arm/mach-rockchip/board.c`
  (`rockchip_setup_macaddr`), `boot/fdt_support.c` (`fdt_fixup_ethernet`) and
  `tools/rkcommon.c`.
- `[TFA]`: Trusted Firmware-A at tag `v2.16.0`, `plat/rockchip/rk3328`.
- `[LOG]`: a serial console capture of the reference EAIDK-310 under Linux 7.4.0, 2026-12-28,
  kept outside this repository.
- `[YJDWBJ]`: github.com/yjdwbj/rockchip-eaidk-310 at commit `4e4ee3d`, with a serial log and
  `lscpu` output from an EAIDK-310.
- `[BOLESLAW]`: github.com/theboleslaw/eaidk-310-deb at commit `32a5982`.
