# GL-BE3600 OpenWrt status

This page states what OpenWrt drives on the GL.iNet GL-BE3600 (Slate 7). The
[hardware reference](hardware-reference.md) states what the board is.

## Builds

OpenWrt carries no tree for this board at main commit `1e7005674ee9` (2026-12-26). Its `qualcommbe`
target has one subtarget, `ipq95xx` [source][OWMAIN]. An open pull request proposes the `ipq53xx`
subtarget that this SoC needs [source][C23161].

Two public repositories publish images:

| Repository | Release | Relation |
|---|---|---|
| `fivefold3/openwrt-gl-be3600` | `v1.0` (2026-09-25) | The first port |
| `SkeLLLa/openwrt-gl-be3600` | `be3600-20261223.2` (2026-12-24) | The same port on a newer base |

The reference unit runs the plain image of the second, with Linux 6.18.55
[measured, 2026-12-26][OWPROBE]. The 5 GHz radio depends on an `ath12k` change that is not in
mainline [source][PORT].

## Installation

The bootloader's [web recovery page](boot-and-flash.md#web-recovery) installs the factory image with
the case closed [measured, 2026-12-26][RECOVERY]. Copy every flash partition off the board first
(see [factory data](boot-and-flash.md#factory-data)).

These two paths are not tried on the reference unit [source][PORT]:

- The stock web interface's local upgrade takes the same factory image.
- From OpenWrt, `sysupgrade -n` with a stock image returns the board to GL.iNet's firmware.

## Subsystem status

A `[measured]` result is the reference unit's, on 2026-12-26 under Linux 6.18.55. A `[source]`
result is the port authors', on their own units:

| Subsystem | Status | Evidence |
|---|---|---|
| Boot from flash | Works | [measured][OWPROBE] |
| CPU frequency | One operating point, 1100 MHz | [measured][OWHW] |
| LAN port | Links at 1G and passes traffic | [measured][OWPROBE] |
| WAN port | Not measured on the reference unit. Works | [source][PORT] |
| 2.5G links | Not measured on the reference unit. Both ports link, at ~2.35 Gbit/s each way | [source][PORT] |
| 2.4 GHz radio | Scans, and receives networks | [measured][SCAN] |
| 5 GHz radio | Scans, and receives networks from 5180 to 5785 MHz | [measured][SCAN] |
| Access point and client modes | Not measured on the reference unit. Both work, at 160 MHz with 1.4-1.6 Gbit/s of TCP | [source][PORT] |
| Multi-link operation across the two bands | Not supported. Each radio is its own `wiphy` | [source][PORT] |
| USB | A USB 3 drive enumerates at 5 Gbit/s | [measured][HANDS] |
| USB storage | Not measured on the reference unit. Works, with UAS | [source][PORT] |
| Screen | Works as `/dev/fb0`, 284×76. The backlight starts off | [measured][HANDS] |
| Touch | Works as an input device, in screen coordinates | [measured][HANDS] |
| Touch gestures | Left and right swipes give key events. Up and down swipes gave none | [measured][HANDS] |
| Slide switch | Reports both positions | [measured][HANDS] |
| Reset button | Not measured on the reference unit. Works | [source][PORT] |
| Fan | Speed control and tachometer work | [measured][FAN] |
| Fan control by temperature | Starts at 50 °C, with steps at 75 °C and 100 °C | [source][DTS] |
| Random number generator | Bound, as `qcom_hwrng` | [measured][OWHW] |
| Watchdog | Runs, with a 30 s timeout | [measured][OWHW] |

### Limitations

The port's authors report these on their own units [source][PORT]:

- USB adapters with the RTL8811AU do not associate with the 5 GHz radio.
- Both radios need the same country setting. With different ones, a client is dropped after about
  60 s.
- Units whose stock firmware loads a suffixed board-data file are untested (see
  [Wi-Fi](hardware-reference.md#wi-fi)).

## Sources

Citation keys:

- `[OWMAIN]`: OpenWrt `target/linux/qualcommbe/`, main branch at commit `1e7005674ee9`
  (2026-12-26).
- `[C23161]`: OpenWrt pull request 23161, "qualcommbe: add IPQ53xx subtarget", as of 2026-12-26.
- `[PORT]`: `README.md` in the public repository `SkeLLLa/openwrt-gl-be3600` on GitHub, as of
  2026-12-26.
- `[DTS]`: `ipq5332-gl-be3600.dts` in the same repository, at commit `07ea85a4d1c4` (2026-12-24).

Captures from the reference unit, kept with its evidence outside this repository:

- `[OWPROBE]`: a hardware report taken under OpenWrt on 2026-12-26. It carries the kernel log, the
  Ethernet links and counters.
- `[OWHW]`: a second report under the same OpenWrt build. It carries the CPU operating points, the
  random number generator and the watchdog.
- `[HANDS]`: a hands-on test of the screen, the touch controller, the slide switch and the USB
  port, under the same OpenWrt build.
- `[FAN]`: fan speeds at four duties, under the same OpenWrt build.
- `[SCAN]`: one scan from each radio, under the same OpenWrt build.
- `[RECOVERY]`: the U-Boot firmware page and an installation through it, on 2026-12-26.
