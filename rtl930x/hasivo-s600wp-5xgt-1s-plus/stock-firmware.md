# Hasivo S600WP-5XGT-1S+ stock firmware

This document covers the firmware the S600WP-5XGT-1S+ ships with. It covers the versions, the
vendor U-Boot, the flash layout, the factory data, the software, the network surface and the
CLI. Board facts are in the [hardware reference](hardware-reference.md).

The reference unit was measured on 2026-12-06 under firmware 7.5.5, which runs Linux 3.18.24.
A firmware measurement carries that kernel: `[measured, 2026-12-06, 3.18.24]`. Nobody has
reached the reference unit's U-Boot. Its section rests on other RTL930x switches, Hasivo's
and one Horaco, and names each one.

## Versions

| Component | Version |
|---|---|
| Firmware | 7.5.5, built 2026-09-11, the "Layer 2 Switch" build |
| Patch | 1.0.2 |
| U-Boot | The file `uboot_9300_240711.bin` |
| Kernel | Linux 3.18.24 #99, built 2026-07-09, tagged `9300 7v5` |

Sources: [measured, 2026-12-06, 3.18.24][CLI]. The U-Boot file name carries the date
2024-07-11 [inferred].

## The vendor U-Boot

These facts come from other RTL930x switches. The reference unit's U-Boot is not measured.

| Fact | Evidence |
|---|---|
| Ctrl+C, then `z`, then `h`, during a three-second countdown, stops autoboot | [consensus][H531][H570][H575][H609] on the F1100WP-4SX-4XGT, a Horaco ZX-SW82TS-L2 and the F5800W-12S+ |
| U-Boot 2011.12 builds take Esc, then a fixed password, instead | [reported][H163][H454] on the S1100WP-8GT-SE and S1100W-8XGT-SE |
| Some recent builds print only the countdown and ignore input | [reported][H530] on an F1100WP-4SX-4XGT with firmware 7.1.9 |
| Hasivo's support calls the bootloader locked "for safety reasons" | [reported][H532] |
| The prompt is `RTL9300#` | [reported][H167] |
| The network stays off until `rtk network on` | [reported][H167][H454] |
| The environment is 64 KiB at flash offset `0xe0000` | [reported][H168] on the S1100WP-8GT, and [source][OWDTS] |
| A watchdog resets some boards a few minutes after power-on, at the prompt too | [reported][H570][H574] |

The poster of [H530] reached the prompt afterwards with the Ctrl+C, `z`, `h` sequence
[reported][H532].

## Flash layout

The stock firmware reports 32 MiB of flash in three regions [measured, 2026-12-06,
3.18.24][CLI]:

| Region | Size |
|---|---|
| U-Boot | 1 MiB |
| Kernel | 9 MiB |
| File system | 22 MiB |

The firmware prints the sizes in "MB", which here means MiB [inferred].

The file system is `/dev/mtdblock6`, JFFS2, mounted at `/mnt`. It is 22528 KiB, and 19192 KiB
of it is used [measured, 2026-12-06, 3.18.24][CLI]. The kernel's `jffs2_gcd_mtd6` thread
confirms JFFS2 on mtd6 [measured][CLI]. The firmware does not print the partition offsets.

On an S600WP-5GT-2S+_SE the stock CLI lists seven partitions, `mtd0` `LOADER` to `mtd6`
`OEMINFO` [reported][H172]. On this board `mtd6` is the file system. Partition numbers do not
carry from one Hasivo board to another.

`/mnt` holds the application archive `switch.tar.gz` (13250173 bytes) and a
`switch.tar.gz.bak` (4364411 bytes) [measured][CLI]. The file dates there are meaningless,
because the clock starts at 2022-06-01 (see
[default configuration](#default-configuration)).

The daemons run from `/tmp/switch/app/` [measured][CLI]. On an F1100W-4SX-4XGT the boot log
shows the firmware decompressing `/mnt/switch.tar.gz` at boot [reported][H540]. The archive
is unpacked into `/tmp/switch` [inferred].

## Factory data

`show tech-support` prints the factory data under the heading `factory show` [measured,
2026-12-06, 3.18.24][CLI]:

| Field | Reference unit |
|---|---|
| `Layer 2 switch` | `Yes` |
| `MAC address` | The base MAC address |
| `Serial number` | Empty |
| `host` | `S600WP-5XGT-1S+` |
| `ip` | The factory management address, as a /24 |
| `user`, `password` | The factory account, `admin`, and its password |
| `weblanguage` | `only-english` |
| `device_type` | `1` |
| `port_type` | `37` |
| `usb_flag` | `0` |
| `poe_bt_num` | `1` |
| `set_power` | `150` |
| `logo` | `hasivo` |

`poe_bt_num` matches the one 802.3bt port and `set_power` the 150 W PoE cap [inferred].

## The software

The stock firmware runs these processes [measured, 2026-12-06, 3.18.24][CLI]:

| Process | Role |
|---|---|
| `imi -f /mnt/switch.cfg` | The configuration manager, given the startup configuration |
| `nsm` | Network services |
| `mstpd` | Spanning tree |
| `lacpd` | Link aggregation |
| `snmpd -c /mnt/snmpd.conf` | The SNMP agent |
| `sshd` from `/tmp/openssh/sbin/` | SSH |
| `lighttpd -f /mnt/lighttpd.conf` from `/home/lighttpd/` | The web interface |

The roles of `imi` and `nsm` are [inferred]. The names match IP Infusion's ZebOS
[inferred].

## On the network

### Default configuration

The factory configuration does the following [measured, 2026-12-06, 3.18.24][CLI]:

- It gives the VLAN 1 interface a fixed factory address in a /24.
- It makes all six ports untagged members of VLAN 1, in access mode.
- It leaves spanning tree disabled, although an MSTP configuration exists.
- It enables a read-only SNMP v2c community.
- It leaves SNTP off, with the time zone at GMT+8.
- It disables the MQTT client. The client is set for TLS on port 8883 with the topics
  `poe_switch_publish` and `poe_switch_subscribe`, with no server. Its client ID is not the
  base MAC address.

The configuration command `ztp enable` exists, and the factory configuration does not use it
[measured][CLI].

A unit that has never saved a configuration has no startup file. `show startup-config` reports
that it cannot open `/mnt/switch.cfg` [measured, 2026-12-06, 3.18.24][CLI]. A change is lost
at the next boot until it is saved.

The clock reads 2022-06-01 after a boot, with SNTP off [measured, 2026-12-06,
3.18.24][CLI][WEB].

### Services

The reference unit answers on these TCP ports [measured, 2026-12-06, 3.18.24][NETSCAN]:

| Port | Service |
|---|---|
| 22/tcp | SSH, `OpenSSH_9.8`. It offers curve25519 and sntrup761 key exchange and an Ed25519 host key |
| 23/tcp | Telnet, to the CLI |
| 80/tcp | HTTP, to the web interface, with Basic authentication in the realm `Switch` |

Ports 179, 443, 1883, 2324 and 8883 answer closed, and every other TCP port is filtered
[measured, 2026-12-06, 3.18.24][NETSCAN]. `snmpd` runs [measured][CLI]. UDP was not scanned.

After a boot, Telnet answers first, then SSH, then HTTP [measured, 2026-12-06,
3.18.24][NETSCAN].

### The web interface

The web interface is a frameset in the GBK character set behind Basic authentication
[measured, 2026-12-06, 3.18.24][WEB]. Its System menu lists these pages [measured][WEB]:

- System Information
- IP Address
- User Management
- Serial Information
- SNTP Configuration
- SNMP Community, SNMP TRAP and SNMP User
- Log

System Information shows the product, the SNMP object ID, and the hardware and firmware
versions. It also shows the base MAC address, the serial number, utilization, uptime and the
clock [measured][WEB].
The interface's other menus are not recorded.

## The CLI

The CLI has a user mode (`Switch>`), a privileged mode (`Switch#`) and a configuration mode
(`Switch(config)#`). In the factory configuration `enable` asks for no password, and gives
privilege level 15. `terminal length 0` turns paging off. Sources: [measured, 2026-12-06,
3.18.24][CLI].

`show tech-support` prints every status section in one run. It takes `page` and no other
argument [measured, 2026-12-06, 3.18.24][CLI]. The `board` and `mtd` arguments that older
firmware accepts [reported][H172] are refused.

| Command | Its help text |
|---|---|
| `download configure`, `kernel`, `patch`, `switch`, `uboot` | "Download configure file from the tftp server", and so on for each |
| `upload configure`, `log` | "Upload configure file to the tftp server", and so on |
| `copy running-config` | "Copy from current system configuration" |
| `set mac-address`, `product-oid`, `snmp-oid` | "Set mac address", "Set product oid", "Set snmp oid" |
| `set date-time`, `set reboot` | "System date and time", "Set reboot" |
| `write` | "Write" |
| `reboot`, `reset` | "Reboot the system", "Reset the system" |

Sources: [measured, 2026-12-06, 3.18.24][CLI]. A `download` writes the flash, and `write`
saves the configuration [inferred]. A forum post reports that a patch archive
fetched with `download patch` runs as root [reported][H523].

> [!CAUTION]
> **`set` and `download` change what the unit is.** The `set` commands rewrite the unit's
> identity, and `download kernel`, `switch` and `uboot` replace firmware in the flash
> [inferred]. Read the flash out before running any of them.

On older firmware of the S1100W-8XGT-SE and of an ONTi-branded relative, Ctrl+T at the CLI
opens a diagnostics menu behind a fixed password. Its shell entry gives a Linux shell
[reported][H174][H454]. On 7.5.5, Ctrl+T opens
nothing over SSH or Telnet [measured, 2026-12-06, 3.18.24][CLI]. The console was not measured.
Neither 7.5.5's privileged mode nor its configuration mode lists a command that opens a shell
[measured][CLI].

## Sources

Citation keys:

- `[OWDTS]`: OpenWrt `target/linux/realtek/dts/`, main branch at commit `e4f75793b06b`
  (2026-12-07). The `u-boot-env` partition of `rtl9303_hasivo_s600wp-5gt-2s-plus.dts` and
  `rtl9303_hasivo_s1100w-8xgt-se-common.dtsi`.
- `[H<n>]`: post n of the OpenWrt forum thread "Hasivo switches", topic 151758, read
  2026-12-06 to its last page. Each claim above names the board its post is about.

Captures from the reference unit, kept with its evidence outside this repository. All were
taken on 2026-12-06, under stock firmware 7.5.5:

- `[CLI]`: SSH and Telnet sessions with the stock CLI. They carry a full `show tech-support`,
  `show version`, `show mqtt`, `show sntp` and `show privilege`. They also carry the command
  lists of the user, privileged and configuration modes, and of `debug`, `set`, `system`,
  `download`, `upload` and `copy`.
- `[WEB]`: the web interface's frameset, its System menu, and its System Information and
  Serial Information pages.
- `[NETSCAN]`: a TCP scan of every port, the SSH server's identification string and
  algorithm list, and the HTTP server's first answers.
