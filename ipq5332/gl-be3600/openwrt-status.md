# GL-BE3600 OpenWrt status

This page states what OpenWrt drives on the GL.iNet GL-BE3600 (Slate 7). The
[hardware reference](hardware-reference.md) states what the board is.

## Builds

OpenWrt carries no tree for this board at main commit `1e7005674ee9` (2026-12-26). Its `qualcommbe`
target has one subtarget, `ipq95xx` [source][OWMAIN]. An open pull request proposes the `ipq53xx`
subtarget that this SoC needs [source][C23161].

Three public repositories publish images:

| Repository | Release | Relation |
|---|---|---|
| [`fivefold3/openwrt-gl-be3600`](https://github.com/fivefold3/openwrt-gl-be3600) | `v1.0` (2026-09-25) | The first port |
| [`SkeLLLa/openwrt-gl-be3600`](https://github.com/SkeLLLa/openwrt-gl-be3600) | `be3600-20261223.2` (2026-12-24) | The same port on a newer base |
| [`gregordinary/gl-be3600-firmware`](https://github.com/gregordinary/gl-be3600-firmware) | `v2026.12.28` (2026-12-28) | Patches on main commit `00b7606518cb` (2026-12-28), with Wi-Fi firmware 1.6-01342 [source][FW] |

The reference unit has run the plain image of the second, with Linux 6.18.55
[measured, 2026-12-26][OWPROBE]. That image drives the 5 GHz radio with an `ath12k` change of its
own [source][PORT].

Another port is open as pull request 10 of `JiaY-shi/openwrt`. It runs release 1.6-01270 of the
Wi-Fi firmware, where the first two in the table run release 1.4. Its author reports both radios and
the WAN port working on a GL-BE3600 [reported][J10].

### Mainline support for the 5 GHz radio

Mainline's `ath12k` carries its own QCN6432 support since 2026-11-09, after Linux 7.4 [source][LNX].
On this board it lacks these parts:

- A secure remoteproc driver that starts the Q6. Mainline carries none for this SoC [source][LNX].
- The radio nodes in the SoC's device tree [source][LNX].
- The user domain for this board's register address (see
  [the PCIe link](../system-reference.md#the-qcn6432s-pcie-link)).

With those parts added, mainline's QCN6432 code runs the 5 GHz radio on the reference unit under
OpenWrt. The Wi-Fi firmware is Qualcomm's release 1.6-01342 [measured, 6.18.68][OWLOG16]. That
release needs a fourth firmware image (see
[the load addresses](../system-reference.md#firmware-load-addresses)). The unit's factory TrustZone
accepts it [measured, 6.18.68][OWLOG16].

## Installation

The bootloader's [web recovery page](boot-and-flash.md#web-recovery) installs the factory image with
the case closed [measured, 2026-12-26][RECOVERY]. Copy every flash partition off the board first
(see [factory data](boot-and-flash.md#factory-data)).

From a running OpenWrt, the web interface's upgrade page takes a `sysupgrade` image
[measured, 2026-12-26][UPGRADE].

> [!CAUTION]
> Do not give that page a factory image. On the reference unit, one attempt from OpenWrt with Linux
> 6.18.55 left the old system in place [measured, 2026-12-26][UPGRADE]. The cause is not known.

These two paths are not tried on the reference unit [source][PORT]:

- The stock web interface's local upgrade takes the same factory image.
- From OpenWrt, `sysupgrade -n` with a stock image returns the board to GL.iNet's firmware.

## Subsystem status

A `[measured]` result is the reference unit's, on 2026-12-26. It is under Linux 6.18.55 unless it
names another kernel. The results under 6.18.68 use Wi-Fi firmware 1.6-01342. A `[source]` result is
the port authors', on their own units:

| Subsystem | Status | Evidence |
|---|---|---|
| Boot from flash | Works | [measured][OWPROBE] |
| CPU frequency | One operating point, 1100 MHz | [measured][OWHW] |
| LAN port | Links at 1G and passes traffic | [measured][OWPROBE] |
| WAN port | Links at 1G and passes traffic | [measured, 6.18.68][AP16] |
| 2.5G links | Not measured on the reference unit. Both ports link, at ~2.35 Gbit/s each way | [source][PORT] |
| 2.4 GHz radio | Scans, and receives networks | [measured][SCAN] |
| 5 GHz radio | Scans, and receives networks from 5180 to 5785 MHz | [measured][SCAN] |
| 2.4 GHz access point | Works on channel 1 at 20 MHz. A client joins with WPA3 and Wi-Fi 7 rates | [measured, 6.18.68][AP16] |
| 5 GHz access point | Works on channel 36 at 80 MHz | [measured, 6.18.68][AP16] |
| 160 MHz operation | Not measured on the reference unit. Works, with 1.4-1.6 Gbit/s of TCP | [source][PORT] |
| Client mode | Not measured on the reference unit. Works | [source][PORT] |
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

With the 1.6-01270 firmware, the author of pull request 10 reports a start-up race [reported][J10].
An access point started about 0.3 s after the 5 GHz firmware is ready sends no beacons, and
`hostapd` still reports it enabled. Starts after 5.3 s and 80 s work. On the reference unit with
release 1.6-01342, the 5 GHz access point is visible after each restart and a power cycle
[measured, 6.18.68][AP16].

The port's device tree reserves the wrong range for the trusted applications (see
[the memory map](hardware-reference.md#memory-map)).

## Sources

Citation keys:

- `[OWMAIN]`: OpenWrt `target/linux/qualcommbe/`, main branch at commit `1e7005674ee9`
  (2026-12-26).
- `[C23161]`: OpenWrt pull request 23161, "qualcommbe: add IPQ53xx subtarget", as of 2026-12-26.
- `[PORT]`: `README.md` in the public repository `SkeLLLa/openwrt-gl-be3600` on GitHub, as of
  2026-12-26.
- `[DTS]`: `ipq5332-gl-be3600.dts` in the same repository, at commit `07ea85a4d1c4` (2026-12-24).
- `[J10]`: pull request 10 of the public repository `JiaY-shi/openwrt` on GitHub, "qualcommbe: add
  GL.iNet GL-BE3600 (Slate 7) support", at commit `69f1aa75c7b2`, as of 2026-12-26.
- `[FW]`: `source.conf` and `README.md` in the public repository `gregordinary/gl-be3600-firmware` on
  GitHub, at tag `v2026.12.28`.
- `[LNX]`: Linux mainline at commit `a79543c10b20` (2026-12-24). The QCN6432 support is complete at
  commit `ffa3eaf61775`.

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
- `[OWLOG16]`: the kernel logs of two starts under OpenWrt with Linux 6.18.68 and Wi-Fi firmware
  `WLAN.WBE.1.6-01342`, taken on 2026-12-26.
- `[AP16]`: a hands-on test of both access points and the WAN port with one phone, under OpenWrt
  with the same kernel and Wi-Fi firmware. It includes a report of the radios' state.
- `[UPGRADE]`: upgrades through OpenWrt's web interface, with the version read after each, on
  2026-12-26.
