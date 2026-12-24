# 510P-7T1XS OpenWrt status

This page states what OpenWrt drives on the 510P-7T1XS, sold as the Goodtop ZX510P-7T1XS-280 and
the MokerLink POE-10G07110GSM. The [hardware reference](hardware-reference.md) states what the
board is.

## Builds

OpenWrt carries no tree for this board at main commit `f5545b5f381c` (2026-12-24)
[source][OWMAIN]. An open pull request proposes one under the compatible
`"mokerlink,poe-10g07110gsm"`, with a driver for the RTL8239 PoE controllers [source][OWPR]. Its
author publishes images in the repository `rcawston/mokerlink-openwrt`. The reference unit runs
release v0.2.0 of those images [measured, 2026-12-24, 6.18.68][OWLOG].

OpenWrt's tree for the Horaco ZX510S-7T1XS is for another board (see
[the two 7T1XS boards](../family-boards.md#the-two-7t1xs-boards)).

## Installation

The stock web interface installs OpenWrt with the case closed. The reference unit was installed
in this order [measured, 2026-12-24, 6.18.68][OWLOG][DUMP]:

1. Save the stock firmware through [the backup request](../stock-firmware.md#web-requests). The
   next step overwrites it.
2. Confirm that `boardId` is 9300039, through
   [the system request](../family-boards.md#identifying-a-board).
3. Upload the `initramfs-kernel.bin` image under **Management > Firmware > Manual Upgrade**, and
   reboot. OpenWrt then runs from RAM.
4. Read out every flash partition and copy the files off the switch.
5. Install the `sysupgrade.bin` image with `sysupgrade -n`.
6. Install the firmware file that matches
   [the PoE controllers](hardware-reference.md#controller-variants) under
   `/lib/firmware/realtek/`.

The `factory.bix` image is made for the same web page in a single step. It is not tried on the
reference unit, and the pull request lists it as not tested [source][OWPR].

A return to KT-NOS writes the saved stock image back to the `firmware` partition. This is
reported for the Horaco ZX510S-7T1XS with `sysupgrade -F -n` [source][C26090]. It is not tried on
this board [expected].

## Subsystem status

A `[measured]` result is the reference unit's, on 2026-12-24 under Linux 6.18.68. A `[source]`
result is the pull request author's, on a MokerLink POE-10G07110GSM:

| Subsystem | Status | Evidence |
|---|---|---|
| Boot from flash | Works, and survives a power cycle | [measured][OWLOG] |
| Copper PHYs | All seven bind, three as RTL8261BE and four as RTL8264B | [measured][OWLOG] |
| Copper ports at 1G | Each of the seven links and passes traffic, in front-panel order as `lan1` to `lan7` | [measured][PROBE] |
| Copper ports at other speeds | Not measured on the reference unit. All seven link at 100M, 2.5G and 10G | [source][OWPR] |
| SFP+ cage | Not measured on the reference unit. It links at 1G and 10G, with modules swapped while running | [source][OWPR] |
| PoE controller firmware | Both RTL8239C run the 7524-byte image, and load it again after a power cycle | [measured][OWLOG] |
| PoE power delivery | Not measured with RTL8239C. With RTL8239-VB, 802.3bt class 7 and 802.3at class 4 devices take power | [source][OWPR] |
| PoE LEDs | Dark until the switch driver gains software LED control | [source][OWPR] |
| Fans | The ADT7476 runs its automatic mode: 50 % duty, rising to full between 64 °C and 66 °C | [measured][OWLOG] |
| Fan curve | Its duty and temperature points change at run time through the `adt7475` driver's sysfs files (see [fans](hardware-reference.md#fans-and-temperatures)). Each boot sets the default again | [measured][FAN], [source][OWPR] for the boot |
| Reset button | Works | [source][OWPR] |
| Flash | Every partition reads. All but `firmware` are read-only | [measured][DUMP], [source][OWPR] |

No PoE power delivery is on record for a unit with RTL8239C controllers.

## Sources

Citation keys:

- `[OWMAIN]`: OpenWrt `target/linux/realtek/`, main branch at commit `f5545b5f381c`
  (2026-12-24).
- `[OWPR]`: OpenWrt pull request 26042, at its head commit `2113be865b`, "realtek: rtl930x: add
  support for MokerLink POE-10G07110GSM", with its description as of 2026-12-24.
- `[C26090]`: OpenWrt pull request 26090, "realtek: add support for Horaco ZX510S-7T1XS".

Captures from the reference unit, kept with its evidence outside this repository:

- `[OWLOG]`: three boots of OpenWrt on 2026-12-24, one after a power cycle. They carry the PoE
  driver's kernel log, the fan controller's readings and a list of each port's PHY, driver, link
  and polarity.
- `[DUMP]`: the whole 16 MiB flash and each partition, read under OpenWrt from RAM on 2026-12-24,
  each file's SHA-256 checked on the host.
- `[PROBE]`: a hardware report taken under OpenWrt on 2026-12-24, with one cable moved through the
  seven copper ports in turn.
- `[FAN]`: fan tests under OpenWrt on 2026-12-24, with the curve's points changed through sysfs.
