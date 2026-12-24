# KT-NOS stock firmware

This document describes KT-NOS, the stock firmware of [the KT-NOS boards](family-boards.md). It
covers the image format, the check a web upgrade makes, the flash layout, U-Boot's environment
and the PoE firmware images the stock software carries. It rests on version 1.1.1.34 from one
reference unit, a [510P-7T1XS](510p-7t1xs/hardware-reference.md) sold by Goodtop. A claim about
another board names it.

## The image

The firmware is one legacy uImage. The reference unit's is as follows [measured,
2026-12-24][IMAGE]:

| Field | Value |
|---|---|
| Magic | `0x83800000`, in place of the standard `0x27051956` |
| Name | `1.1.1.34`, the firmware version |
| Load address and entry point | `0x80000000` and `0x803345b0` |
| Architecture and type | MIPS, kernel |
| Compression | LZMA |
| Build time | 2025-02-20 06:12:02 UTC |
| Size | 8395671 bytes, with the header |

The kernel is Linux 3.18.24, with its root file system built in. That file system holds two
squashfs images: `sqfs.img`, the software, and `modsqfs.img`, the kernel modules [measured,
2026-12-24][FILES]. One image serves every board in
[the board table](family-boards.md#the-boards-of-kt-nos-11134). Four modules carry what depends
on the board or on its parts [measured, 2026-12-24][FILES]:

| Module | What it carries |
|---|---|
| `rtcore.ko` | The switch SDK's hardware profiles: ports, SerDes modes, polarity and PHY addresses |
| `board_conf.ko` | One entry per board: ports, SFP signals, LEDs, PoE, buttons, fans and temperature sensors |
| `ski.ko` | The drivers for the fan controller and the PoE controllers, with the PoE firmware images |
| `defdb.ko` | The default settings, and the name KT-NOS |

## The upgrade check

The web upgrade checks three things: the magic, the header's CRC-32 and the data's CRC-32. The
check is `sal_sys_fwImageCrc32_check` in `libsal.so`. It verifies no signature and compares no
board name. `sal_sys_fwImage_write` then writes the whole uploaded file to `RUNTIME` [measured,
2026-12-24][FILES].

So the stock web interface accepts an OpenWrt image that carries the vendor magic:

- An OpenWrt initramfs image, uploaded through the web interface on the reference unit, boots
  [measured, 2026-12-24, 6.18.68][OWLOG].
- OpenWrt's `factory.bix` image installs this way on the GoodTop GT-SWTXG8FM, the Lianguo
  LG-SWTGW3C8F and the Horaco ZX510S-7T1XS [source][C25391][C25715][C26090].

> [!CAUTION]
> **The check does not stop an image for another board.** The flash has one firmware slot, so
> each upgrade replaces the only firmware. Save the stock image first, and match the
> [hardware profile](family-boards.md#identifying-a-board) before an upload.

## Web requests

These requests work after a login to the web interface on the reference unit [measured,
2026-12-24][WEB]:

| Request | What it returns |
|---|---|
| `/cgi/get.cgi?cmd=home_systemSet` | JSON with `sysmac`, `syssn`, `sysid` (the model name), `boardId` (the hardware profile's number) and `swid` |
| `/cgi/set.cgi?cmd=file_backup&fileType=img&method=http` | Prepares a copy of the running firmware |
| `/tmp/system-firmware.bin` | The prepared copy. Its header and data checksums are valid [measured, 2026-12-24][IMAGE] |

The web interface shows no button for the firmware backup on the Horaco ZX510S-7T1XS
[source][C26090].

`system_set.html` is a factory page. It writes the MAC address, the serial number and the board
number [measured, 2026-12-24][FILES].

> [!CAUTION]
> **Do not submit `system_set.html`.** It changes the identity that U-Boot and the firmware use
> to pick the hardware profile [inferred].

A configuration backup carries the administrator's password hash [measured, 2026-12-24][WEB].
A read of the whole flash carries the TLS keys, the MAC address and the serial number too
[measured, 2026-12-24][DUMP]. Treat both files as credentials.

The reference unit's management page offers HTTP and SNMP only. It has no Telnet setting, and
the Telnet port refuses connections [measured, 2026-12-24][WEB]. The vendor's manual mentions
Telnet [source][MANUAL].

## Flash layout

The flash is a 16 MiB SPI NOR with one firmware slot. OpenWrt's trees for the family use these
boundaries [source][OWPR][C25391], and a whole read of the reference unit's flash fits them
[measured, 2026-12-24, 6.18.68][DUMP]:

| Offset | Size | Stock name | Contents |
|---|---|---|---|
| `0x000000` | 896 KiB | `LOADER` | U-Boot |
| `0x0e0000` | 64 KiB | `BDINFO` | U-Boot's environment |
| `0x0f0000` | 64 KiB | `SYSINFO` | Erased on the reference unit |
| `0x100000` | 1 MiB | `JFFS2 CFG` | The configuration and the web interface's TLS keys, a JFFS2 file system |
| `0x200000` | 1 MiB | `JFFS2 LOG` | The log, a JFFS2 file system |
| `0x300000` | 12 MiB | `RUNTIME` | The firmware |
| `0xf00000` | 1 MiB | `OEMINFO` | A JFFS2 file system |

An OpenWrt install changes `RUNTIME` alone, and the proposed 510P-7T1XS tree marks every other
partition read-only [source][OWPR].

> [!CAUTION]
> **An OpenWrt image uploaded through the web interface overwrites the stock firmware.** A flash
> read taken afterwards holds OpenWrt in `RUNTIME`, not KT-NOS. The backup request above is the
> way to save KT-NOS.

## U-Boot

U-Boot is Realtek's `2011.12.(1.0.0.2)`. Its text gives Esc as the key that stops autoboot
[measured, 2026-12-24][ENV]. Its environment on the reference unit carries these variables,
besides the network addresses [measured, 2026-12-24][ENV]:

| Variable | Value | Meaning |
|---|---|---|
| `boardmodel` | `RTL9303_8264B_3X8261BE_XGE_POE` | The hardware profile |
| `modelname` | `ZX510P-7T1XS-280` | The product name that the web interface shows |
| `ethaddr`, `serialnumber` | The unit's own | The base MAC address and the serial number |
| `bootcmd` | `boota` | Boots the image in `RUNTIME` |
| `bootdelay` | `1` | One second to press Esc |
| `baudrate` | `115200` | The console rate |
| `ledModeInitSkip` | `0` | U-Boot sets up the port LEDs |

## PoE firmware images

The RTL8239 PoE controllers run firmware that the host loads after each power-on. `ski.ko`
carries five images. Each names its target and mode in its text [measured, 2026-12-24][FILES]:

| Image name | Bytes | Chips |
|---|---|---|
| `RTL8239_Bt_Dumb_mode_V0_B` | 25460 | RTL8239-VB, 802.3bt |
| `RTL8239C_BT_Dumb_mode_for_V1_C_20240711_dafe` | 7524 | RTL8239C, 802.3bt |
| `RTL8239_2pair_45W_mode` | 25508 | RTL8239, two-pair 45 W |
| `RTL8239_8238B_8234B_8232_VB_at_mode` | 21164 | RTL8239, RTL8238B, RTL8234B and RTL8232, 802.3at |
| `RTL8238C_8234C_8232C_AT_Dumb_mode_V2_1_20240726_d10f_168596_` | 8028 | RTL8238C, RTL8234C and RTL8232C, 802.3at |

An image carries its own boundaries, so it can be found in any KT-NOS firmware [measured,
2026-12-24][FILES]:

- The bytes `39 82` at offset 2 mark the start, `0x8239` in little-endian order.
- The size is `0x14` plus the four little-endian 16-bit values at offsets 6, 8, 10 and 12.
- The image's little-endian 32-bit words sum to zero.

The SHA-256 of the two 802.3bt images, as extracted from version 1.1.1.34 [measured,
2026-12-24][FILES]:

| Chip | SHA-256 |
|---|---|
| RTL8239-VB | `58719f29b3d9c80b609189d7b26618b1463b24c5175db4e5ab891aeec6e1c2c1` |
| RTL8239C | `83ca7a56c28ddf79ebe9432ecaa70bf471afcea7e85517f5a9ba808fca13651b` |

How the firmware picks between them is in
[the 510P-7T1XS PoE controllers](510p-7t1xs/hardware-reference.md#poe-controllers).

## Sources

Citation keys:

- `[OWPR]`: OpenWrt pull request 26042, at its head commit `2113be865b`, "realtek: rtl930x: add
  support for MokerLink POE-10G07110GSM".
- `[C25391]`, `[C25715]`, `[C26090]`: OpenWrt pull requests of those numbers on GitHub, with
  their commit messages. They add the GoodTop GT-SWTXG8FM, the Lianguo LG-SWTGW3C8F and the
  Horaco ZX510S-7T1XS.
- `[MANUAL]`: the vendor's "Smart-Web Switch" web manual, version 1.0, 2025-02-20.

Captures from the reference unit, kept with its evidence outside this repository:

- `[WEB]`: the stock web interface's pages, the requests above and a configuration backup, on
  2026-12-24.
- `[IMAGE]`: the stock firmware image, saved through the web interface on 2026-12-24.
- `[FILES]`: the files extracted from `[IMAGE]`, with its modules and `libsal.so` disassembled.
- `[ENV]`: U-Boot and its environment, from `[DUMP]`.
- `[DUMP]`: the whole 16 MiB flash and each partition, read under OpenWrt on 2026-12-24. Its
  `RUNTIME` holds OpenWrt.
- `[OWLOG]`: kernel logs under OpenWrt on 2026-12-24.
