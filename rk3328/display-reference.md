# RK3328 and RK3228H display reference

This document covers the display path of the RK3328 and RK3228H under mainline Linux. It states
what the display controller and the HDMI output can do, and what a 4K mode costs in memory
bandwidth. It holds for every board on the SoC.

Measurements come from one RK3228H board, an [EAIDK-310](eaidk-310/hardware-reference.md).

## The display controller

The SoC has one display controller, `vop` at `0xff370000`, and one HDMI transmitter
[source][DTSI]. The controller drives one mode at a time. Mainline states its largest output as
4096x2160 [source][VOP].

It has three layers, which mainline exposes as three planes [source][VOP]:

| Plane | Type |
|---|---|
| 0 | Primary |
| 1 | Overlay |
| 2 | Cursor |

All three use the same layer description. Each can scale, and each takes RGB formats and
two-plane YUV formats, 8-bit and 10-bit. The 10-bit formats include `NV15`, which is what the
HEVC and H.264 decoder writes for 10-bit video [source][VOP]. Whether a 10-bit layer displays
correctly is not measured.

## HDMI output limits

The transmitter is a DesignWare HDMI 2.0 controller with an Innosilicon PHY. The driver
identifies it as `v2.11a with HDCP`, with the PHY `inno_dw_hdmi_phy2` [measured, 2026-12-28,
7.4.0][LOG].

Mainline accepts a pixel clock of up to 594 MHz, and the PHY driver has settings for that rate
[source][HDMI]. That is 3840x2160 at 60 Hz in 8-bit RGB.

Mainline drives 3840x2160 at 60 Hz, in RGB with a 594 MHz pixel clock, on a 4K monitor
[measured, 2026-12-28, 7.4.0][LOG]. The console takes the monitor's preferred mode, so a 4K
monitor gets a 4K60 console by default.

## The bandwidth cost of 4K

The display controller reads the whole frame from DRAM for every refresh. At 32 bits per pixel,
the reads add up to:

| Mode | Reads from DRAM |
|---|---|
| 1920x1080 at 60 Hz | 0.50 GB/s |
| 3840x2160 at 30 Hz | 1.00 GB/s |
| 3840x2160 at 60 Hz | 1.99 GB/s |

The memory's theoretical peak is 2.66 GB/s at 333 MHz, which is the clock that
[mainline leaves it at](system-reference.md#memory-clock-and-bandwidth). A 4K60 console needs
three quarters of that, and the processor gets what remains.

The effect on the processor is large. Filling a 1 MiB buffer, repeatedly, ran at these rates
[measured, 2026-12-28, 7.4.0][LOG]:

| Display | Fill rate |
|---|---|
| 3840x2160 at 60 Hz | 252 to 286 MB/s |
| Off | 2.7 GB/s |

Turning the display back on brought the rate back to 286 MB/s. Work that stays in the caches is
not affected: a 16 KiB buffer fills at 2.3 GB/s with the 4K60 mode on.

These rates are at 333 MHz. At
[798 MHz](system-reference.md#memory-clock-and-bandwidth) the theoretical peak is 6.38 GB/s, and
4K60 reads less than a third of it. The rate left to the processor there is not measured.

A 1080p mode reads a quarter as much as 4K60. Its effect on the processor is not measured. The
kernel's `video=` option selects a console mode, as in `video=HDMI-A-1:1920x1080@60`
[source][LINUX].

## Kernel configuration

| Option | Purpose |
|---|---|
| `CONFIG_DRM_ROCKCHIP`, `CONFIG_ROCKCHIP_VOP` | The display controller |
| `CONFIG_ROCKCHIP_DW_HDMI` | The HDMI transmitter |
| `CONFIG_PHY_ROCKCHIP_INNO_HDMI` | The HDMI PHY, which also makes the pixel clock |

## Sources

Citation keys:

- `[DTSI]`: Linux `arch/arm64/boot/dts/rockchip/rk3328.dtsi` at tag `v7.4`.
- `[VOP]`: Linux `drivers/gpu/drm/rockchip/rockchip_vop_reg.c` at tag `v7.4` (`rk3328_vop`,
  `rk3328_vop_win_data`, `rk3399_win1_data`).
- `[HDMI]`: Linux at tag `v7.4`: `drivers/gpu/drm/rockchip/dw_hdmi-rockchip.c`
  (`rk3328_chip_data`, `dw_hdmi_rockchip_mode_valid`) and
  `drivers/phy/rockchip/phy-rockchip-inno-hdmi.c`.
- `[LINUX]`: Linux `Documentation/fb/modedb.rst` at tag `v7.4`.
- `[LOG]`: serial console and shell captures of the reference EAIDK-310 under Linux 7.4.0,
  2026-12-28, kept outside this repository.
