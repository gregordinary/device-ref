# RK3328 and RK3228H boot firmware

This document covers how an RK3328 or RK3228H starts: the boot order, the two boot chains, the
files in rkbin and the memory-setup choice. It holds for every board on the SoC. The
[system reference](system-reference.md) explains why the two parts share it.

Measurements come from one RK3228H board, an [EAIDK-310](eaidk-310/hardware-reference.md).

## Boot order

The BootROM looks for a loader on eMMC, then SPI flash, then SD, and then waits on USB
[reported][PINE64]. A forum post gives that order and cites Rockchip's reference manual.
u-boot names the same three storage sources for this SoC [source][UBOOT].

An SD card's loader therefore runs only when the eMMC has none that the BootROM can read. To
start from SD on a board with a working eMMC loader, there are two ways:

- Hold the eMMC clock low while the SoC leaves reset. The BootROM then fails to read the eMMC,
  and starts the SD card's loader [measured, 2026-12-28][LOG].
- Erase the loader at sector 64 of the eMMC [inferred].

The BootROM reads SD on the `sdmmc` pins only. The second controller, `sdmmc_ext`, cannot boot
[source][SCH].

The USB fallback is maskrom mode, on the DWC2 OTG port.

## Boot chains

Both chains put the first loader at sector 64 (32 KiB). They differ in what follows it.

| Stage | Vendor chain | Mainline chain |
|---|---|---|
| Memory setup | rkbin DDR file | rkbin DDR file, or u-boot TPL |
| Second loader | Rockchip miniloader | u-boot SPL |
| Next image | `uboot` and `trust` partitions | `u-boot.itb` at sector 16384 (8 MiB) |
| BL31 | In `trust` | In `u-boot.itb` |

The addresses of the vendor partitions come from its partition table, and differ between
products.

The miniloader looks at an SD card first, even when it started from eMMC. It wants a `uboot`
partition and a trust image on the card. A card without them sends it back to the eMMC
[measured, 2026-12-28][LOG]. A card laid out for the mainline chain has neither, so the
miniloader passes over it.

### The first loader's format

The first 512-byte block at sector 64 is a header, encrypted with RC4 under a fixed key that
u-boot's `rkcommon.c` publishes [source][UBOOT]. Decrypted, it starts with `0x0ff0aa55`. The
code that follows starts with the tag `RK32`.

## rkbin files

The files are in `bin/rk33`. At commit `3e288fe` they are [source][RKBIN]:

| File | Use |
|---|---|
| `rk322xh_ddr_333MHz_v1.22.bin`, `rk322xh_ddr_400MHz_v1.22.bin` | Memory setup, RK3228H line |
| `rk3328_ddr_333MHz_v1.22.bin`, `rk3328_ddr_400MHz_v1.22.bin` | Memory setup, RK3328 line |
| `rk322xh_bl31_v1.49.elf` | BL31, for both parts |
| `rk322xh_bl32_v2.02.bin` | OP-TEE, optional |
| `rk322xh_miniloader_v2.50.bin` | Miniloader, vendor chain only |
| `rk322xh_usbplug_v2.54.bin` | USB download helper |

The v1.49 BL31 prints `v1.3(release):5315ffb0a`, built 2021-10-19, on the console [measured,
2026-12-28][LOG]. The file name carries the version, and the banner does not.

`RKTRUST/RK3328TRUST.ini` names the `rk322xh` BL31, so one BL31 serves both parts
[source][RKBIN].

### Choosing the memory-setup file

The two DDR lines share a version number but are different programs. The 333 MHz files differ
in size and in most of their content. Within one line, the 333 MHz and 400 MHz files differ in
only 6 bytes [source][RKBIN].

A vendor loader names its own line in its text. An RK3228H board that ships with an
`rk322xh_ddr` loader is best served by the same line at the same frequency [inferred].

u-boot's own TPL is the alternative. It carries LPDDR3, DDR3 and DDR4 timings, and picks one
set at build time through the board's device tree [source][UBOOT]. The LPDDR3 sets are for 333 and
800 MHz. The rkbin files stop at 400 MHz.

### Using u-boot's own TPL

`generic-rk3328_defconfig` builds with u-boot's TPL after two changes:

1. Include `rk3328-sdram-lpddr3-1600.dtsi` in `rk3328-generic-u-boot.dtsi`, after
   `rk3328-u-boot.dtsi`. This is the 800 MHz set.
2. Turn off `CONFIG_ROCKCHIP_EXTERNAL_TPL`, and turn on `CONFIG_TPL_DM`,
   `CONFIG_TPL_OF_CONTROL`, `CONFIG_TPL_OF_PLATDATA`, `CONFIG_TPL_RAM`, `CONFIG_TPL_SYSCON` and
   `CONFIG_TPL_TINY_MEMSET`. `rock64-rk3328_defconfig` sets the same options [source][UBOOT].

The result starts an RK3228H with 1 GB of LPDDR3 from eMMC, with the same rkbin BL31
[measured, 2026-12-28][LOG]. Only the first loader changes: it was written alone, in front of an
existing `u-boot.itb`. The [system reference](system-reference.md#memory-clock-and-bandwidth) has
the speeds.

A board whose memory cannot run at the chosen clock does not start [inferred]. Have a card with a
working loader ready before writing the eMMC.

## Mainline u-boot targets

`generic-rk3328_defconfig` takes the rkbin DDR file, and enables eMMC, SD, SPI flash and the
rockusb gadget [source][UBOOT]. It has no network and no USB host. It fits a board without a
target of its own, as long as the kernel's device tree is named separately.

That target builds at `v2026.10` with `rk322xh_bl31_v1.49.elf` and
`rk322xh_ddr_333MHz_v1.22.bin`. The first loader is about 130 KiB, and `u-boot.itb` is about
840 KiB. The combination starts an RK3228H with 1 GB of LPDDR3, from an SD card and from eMMC
[measured, 2026-12-28][LOG].

Its SPL loads `u-boot.itb` from the device it started from, then tries SD, then eMMC
[source][UBOOT]. The console shows which one it used: `Trying to boot from MMC1` is the eMMC, and
`MMC2` is the SD card [measured, 2026-12-28][LOG].

u-boot itself then looks for an operating system on SD before eMMC, whichever device it started
from [source][UBOOT]. With this u-boot on the eMMC, a bootable card starts without any button
[measured, 2026-12-28][LOG].

## Sources

Citation keys:

- `[UBOOT]`: u-boot at tag `v2026.10`: `arch/arm/mach-rockchip/rk3328/rk3328.c`
  (`boot_devices`), `arch/arm/dts/rk3328-u-boot.dtsi`, `arch/arm/dts/rk3328-generic.dts`, the
  `rk3328-sdram-*.dtsi` files, `configs/generic-rk3328_defconfig`, `configs/rock64-rk3328_defconfig`,
  `include/configs/rockchip-common.h` (`BOOT_TARGETS`) and `tools/rkcommon.c`.
- `[RKBIN]`: github.com/rockchip-linux/rkbin at commit `3e288fe`: `bin/rk33` and
  `RKTRUST/RK3328TRUST.ini`.
- `[SCH]`: the EAIDK-310 schematic's note on its SD card sheet. See the
  [board reference](eaidk-310/hardware-reference.md#sources).
- `[LOG]`: serial console captures of the reference EAIDK-310, 2026-12-28. They hold starts of its
  factory firmware, and of u-boot 2026.10 and Linux 7.4.0 from a card and from eMMC. They are kept
  outside this repository.
- `[PINE64]`: a post on the Pine64 forum about the ROCK64, an RK3328 board:
  forum.pine64.org, thread 6566.
