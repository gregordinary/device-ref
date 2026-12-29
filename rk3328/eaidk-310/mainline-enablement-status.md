# EAIDK-310 mainline enablement status

This page states what mainline Linux drives on the EAIDK-310, one row per subsystem, and what the
factory kernel does where that is on record. The [hardware reference](hardware-reference.md)
states what the board is, and the RK3328 references state what the SoC blocks do. The board's chip
is an RK3228H, which [mainline treats as an RK3328](../system-reference.md#identity).

## Conditions

Mainline has no device tree for the board [source][LINUX]. Every mainline result here runs on a
board device tree written from the schematic, against the in-tree `rk3328.dtsi`, with no kernel
patch. The kernel is 7.4.0 and u-boot is 2026.10, with the rkbin DDR setup and BL31.

The factory kernel is Rockchip's 4.4.167. Its column comes from one start of the reference unit
without a network cable, so most cells are not recorded.

## Subsystem status

| Subsystem | Factory kernel (4.4) | Mainline | Mainline evidence | Reference |
|---|---|---|---|---|
| Start from microSD | Not recorded | Works. With the factory loader on the eMMC, it needs the Maskrom button | [measured, 2026-12-28, 7.4.0][LOG] | [Starting from a card](hardware-reference.md#starting-from-a-card-with-the-emmc-in-place) |
| Start from eMMC | Works [measured][LOG] | Works, with no card and no button | [measured, 2026-12-28, 7.4.0][LOG] | [Mainline on the eMMC](hardware-reference.md#mainline-on-the-emmc) |
| Serial console | Works [measured][LOG] | Works | [measured, 2026-12-28, 7.4.0][LOG] | [Console](hardware-reference.md#console) |
| eMMC | HS200 [measured][LOG] | HS200 | [measured, 2026-12-28, 7.4.0][LOG] | [Memory and eMMC](hardware-reference.md#memory-and-emmc) |
| microSD | Not recorded | High-speed mode, 50 MHz. UHS modes not tested | [measured, 2026-12-28, 7.4.0][LOG] | [microSD](hardware-reference.md#microsd) |
| Ethernet | Not recorded | Works, 100 Mb/s full duplex | [measured, 2026-12-28, 7.4.0][LOG] | [Ethernet](hardware-reference.md#ethernet) |
| USB 2.0 ports | Not recorded | Works, input devices through the hub | [measured, 2026-12-28, 7.4.0][LOG] | [USB](hardware-reference.md#usb) |
| USB 3.0 port | Not recorded | Works with a full-speed input device. SuperSpeed not tested | [measured, 2026-12-28, 7.4.0][LOG] | [USB](hardware-reference.md#usb) |
| HDMI video | Not recorded | Works at 3840x2160 and 60 Hz | [measured, 2026-12-28, 7.4.0][LOG] | [Display limits](../display-reference.md#hdmi-output-limits) |
| HDMI and analog audio | Not recorded | Both sound cards register and accept a stream. Nobody has listened | [measured, 2026-12-28, 7.4.0][LOG] | [Audio](hardware-reference.md#audio) |
| Wi-Fi | Works on 2.4 and 5 GHz [measured][LOG] | The chip answers. Not tested with firmware | [measured, 2026-12-28, 7.4.0][LOG] | [Wi-Fi and Bluetooth](hardware-reference.md#wi-fi-and-bluetooth) |
| Bluetooth | Not recorded | The chip answers. Not tested with its patch file | [measured, 2026-12-28, 7.4.0][LOG] | [Wi-Fi and Bluetooth](hardware-reference.md#wi-fi-and-bluetooth) |
| Video decode | Not recorded | `rkvdec` and `hantro` bind. No decode run | [measured, 2026-12-28, 7.4.0][LOG] | [Video decoders](../video-reference.md#video-decoders) |
| GPU | Not recorded | `lima` binds. No workload run | [measured, 2026-12-28, 7.4.0][LOG] | [GPU](../video-reference.md#gpu) |
| Video encode | Not recorded | Absent | [source] | [Encode](../video-reference.md#encode) |
| DRAM clock scaling | Enabled in the factory tree [source][VDTS] | Absent. The boot firmware sets a fixed clock, [333 or 798 MHz](hardware-reference.md#memory-at-798-mhz) | [source] | [Memory clock](../system-reference.md#memory-clock-and-bandwidth) |
| Power-off | Not recorded | Works | [measured, 2026-12-28, 7.4.0][LOG] | None |
| Suspend | Not recorded | Not tested | None | None |

## Kernel messages

These appeared under Linux 7.4.0 on the reference unit [measured, 2026-12-28, 7.4.0][LOG]. None
stopped the board from working.

| Message | Meaning |
|---|---|
| `WARNING: kernel/time/timer.c:1787 at __run_timers` | A pending timer had no function. It appears once, about 3 seconds into every start on record. The driver that owns the timer is not identified |
| `dwmmc_rockchip ff520000.mmc: Data timeout, state 2` or `state 3` | Appears once or twice, right before `Successfully tuned phase`. It is probably a phase that failed while the driver tuned HS200 [inferred] |
| `dw_wdt ff1a0000.watchdog: No valid TOPs array specified` | The watchdog driver uses its default timeouts |
| `Can not read property: tx_delay`, then `rx_delay` | RGMII delays, which the internal PHY's RMII link does not use |
| `brcmf_sdio_htclk: HT Avail timeout` | Follows a missing Wi-Fi firmware file |

## Sources

Citation keys:

- `[LOG]`: serial console and shell captures of the reference unit, 2026-12-28. They hold one full
  start of its factory system, and four starts of Linux 7.4.0: three from a card and one from the
  eMMC. They are kept outside this repository.
- `[LINUX]`: Linux `arch/arm64/boot/dts/rockchip` at tag `v7.4`.
- `[VDTS]`: `rk3228h-eaidk.dtsi`, from the vendor's 4.4.167 kernel source package.
