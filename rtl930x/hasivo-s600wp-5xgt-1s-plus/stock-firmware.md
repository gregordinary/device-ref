# Hasivo S600WP-5XGT-1S+ stock firmware

This document covers the firmware the S600WP-5XGT-1S+ ships with. It covers the versions, the
vendor U-Boot, the boot sequence, the flash layout, the factory data, the software, the network
surface and the CLI. Board facts are in the [hardware reference](hardware-reference.md).

The reference unit runs firmware 7.5.5, with Linux 3.18.24. It was measured over the network
on 2026-12-06 and at its console on 2026-12-09. A measurement of the running firmware carries
its date and its kernel: `[measured, 2026-12-06, 3.18.24]`. A measurement at the U-Boot prompt
carries its date: `[measured, 2026-12-09]`.

## Versions

| Component | Version |
|---|---|
| Firmware | 7.5.5, built 2026-09-11, the "Layer 2 Switch" build |
| Patch | 1.0.2 |
| U-Boot | 2011.12.(3.6.8.55120), built 2024-07-11. The firmware names its file `uboot_9300_240711.bin` |
| U-Boot toolchain | Realtek MSDK-4.8.5p1 Build 2536: `mips-linux-uclibc-xgcc` 4.8.5 and GNU ld 2.24.0 |
| Kernel | Linux 3.18.24 #99, built 2026-07-09, tagged `9300 7v5` |
| Init | BusyBox v1.00, built 2026-07-09 |

Sources: [measured, 2026-12-06, 3.18.24][CLI] for the firmware, the patch and the kernel.
[measured, 2026-12-09][BOOT][UBOOT] for U-Boot, its toolchain and BusyBox.

## The vendor U-Boot

The reference unit runs Realtek's U-Boot 2011.12. It loads a 64 KiB environment from flash
offset `0xe0000`, skips network initialization and counts down three seconds. It then boots
the first of two image slots with `boota` [measured, 2026-12-09][BOOT][UBOOT].

### Stopping autoboot

Ctrl+C, then `z`, then `h`, typed during the countdown, stops autoboot and gives the prompt
[measured, 2026-12-09][WIRE]. Ctrl+C alone gives no prompt [measured, 2026-12-09][WIRE].

The countdown prints no banner. One second after `No ethernet found.` it prints `2`, then `1`
and `0` a second apart, each after three backspaces [measured, 2026-12-09][WIRE]. The board
boots as it prints `0`, three seconds after `No ethernet found.` [measured, 2026-12-09][WIRE].

After Ctrl+C the countdown prints nothing more. When `h` completes the sequence, the board
prints `0` and the prompt at once [measured, 2026-12-09][WIRE].

> [!CAUTION]
> **The countdown prints no autoboot banner.** A tool that waits for
> `Hit any key to stop autoboot` sees none, and the board boots. Send Ctrl+C, `z` and `h` in
> the three seconds after `No ethernet found.`.

Other RTL930x switches report these behaviors, each on the board named:

| Behavior | Evidence |
|---|---|
| Ctrl+C, then `z`, then `h`, during a three-second countdown, stops autoboot | [consensus][H531][H570][H575][H609] on the F1100WP-4SX-4XGT, a Horaco ZX-SW82TS-L2 and the F5800W-12S+ |
| U-Boot 2011.12 builds take Esc, then a fixed password, instead | [reported][H163][H454] on the S1100WP-8GT-SE and S1100W-8XGT-SE |
| Some recent builds print only the countdown and ignore input | [reported][H530] on an F1100WP-4SX-4XGT with firmware 7.1.9 |
| Hasivo's support calls the bootloader locked "for safety reasons" | [reported][H532] |
| A watchdog resets some boards a few minutes after power-on, at the prompt too | [reported][H570][H574] |

The poster of [H530] reached the prompt afterwards with the Ctrl+C, `z`, `h` sequence
[reported][H532].

### The prompt

The prompt is the 11 bytes `RTL9300# # `, with a trailing space [measured, 2026-12-09][WIRE].
Other boards report `RTL9300#` [reported][H167]. Ctrl+C at the prompt prints `<INTERRUPT>` and
the prompt again [measured, 2026-12-09][DUMP].

The reference unit stayed at its prompt for nearly eight minutes without a reset, while `md`
read its flash [measured, 2026-12-09][WIRE][DUMP]. A longer stay is not measured.

### Commands

The command list includes these commands [measured, 2026-12-09][UBOOT]:

| Group | Commands |
|---|---|
| Read memory and flash | `md`, `cmp`, `crc32`, `loop`, `iminfo`, `flshow`, `flinfo` |
| Load over the console | `loadb` (Kermit), `loads` (S-Record), `loady` (YMODEM) |
| Network | `tftpboot`, `bootp`, `ping` |
| Boot | `boota`, `bootm`, `go` |
| Write flash | `erase`, `flerase`, `sf`, `protect`, `upgrade` |
| Write the environment and the system information | `setenv`, `saveenv`, `setsys`, `savesys` |
| Write memory | `mw`, `mm`, `nm`, `cp`, `mtest` |
| Realtek board functions | `rtk`: the board model, GPIOs, I2C, PHY and SerDes registers, port media, and LED and PHY test modes |
| Reset | `reset`, `reset_all` |

`flshow` prints the flash partitions, and `flinfo` prints nothing. `printsys` prints `Invalid
system information` [measured, 2026-12-09][UBOOT].

The list carries no `tftpput`, so U-Boot sends no file over the network. Its `loadb`, `loads`
and `loady` receive files and send none [measured, 2026-12-09][UBOOT]. Read through `md.b` at
38400 baud, with a `crc32` for each 64 KiB, the flash moves at 708 bytes a second
[measured, 2026-12-09][DUMP]. The whole 32 MiB takes about 13 hours at that rate [inferred].

### Networking

U-Boot leaves the network off at boot. It prints `Net Initialization Skipped`, then
`No ethernet found.` [measured, 2026-12-09][BOOT]. Its help text gives `rtk network on` as the
command that enables networking [measured, 2026-12-09][UBOOT]. Reports from other boards agree
[reported][H167][H454]. Networking under U-Boot on the reference unit is not measured.

### Environment

`BDINFO`, at flash offset `0xe0000`, holds the environment. It is one copy of 64 KiB: a
big-endian CRC-32, then 65532 bytes of variables, padded with zeros [measured,
2026-12-09][DUMP]. The variables fill 292 of those bytes [measured, 2026-12-09][UBOOT]:

| Variable | Value |
|---|---|
| `baudrate` | `38400` |
| `boardmodel` | `RTL9303_5x8261BE_2XGE_ZHIHUI` |
| `bootargs` | `console=ttyS0,38400n8` |
| `bootcmd` | `boota` |
| `bootdelay` | `3` |
| `bootmsg` | `1` |
| `ethaddr` | `00:E0:4C:00:00:00`. The unit's base MAC address differs |
| `ipaddr`, `serverip` | A factory address and a TFTP server address, in one /24 |
| `kerneldebug` | `0` |
| `ledModeInitSkip` | `1` |
| `stdin`, `stdout`, `stderr` | `serial` |

U-Boot's `ipaddr` is in a different /24 from the firmware's factory management address
[measured, 2026-12-09][UBOOT][CLI].

## Boot sequence

From power-on, the reference unit boots in this order [measured, 2026-12-09][BOOT]:

1. Realtek's preloader runs from the start of `LOADER` [measured, 2026-12-09][DUMP]. It prints
   nothing on the console.
2. U-Boot prints its banner, the clocks, DRAM and flash, loads its environment and counts down.
3. `boota` boots image slot 0. It loads a legacy uImage named `RTK_SDK`, LZMA-compressed and
   6378712 bytes long, at `0x81000000`, and checks it.
4. U-Boot decompresses the kernel to `0x80000000` and enters it at `0x80316930`.
5. Linux 3.18.24 starts with its console on `ttyS0` at 38400. It partitions the flash from a
   table built into the kernel (`MTD partitions obtained from built-in array`).
6. BusyBox init runs `/etc/rc`, then starts `/bin/sh` on `/dev/ttyS0`.
7. The firmware decompresses `/mnt/switch.tar.gz`, loads its kernel modules, starts the
   spanning-tree and link-aggregation daemons, and loads the configuration.
8. The switch application prints the product and its firmware version, and opens its
   `Username:` login on the console.

The shell on the console starts before the switch application opens its login there
[measured, 2026-12-09][BOOT]. Input to that shell is not tested.

## Flash layout

The flash is a 32 MiB SPI NOR, mapped at `0xb4000000` (see
[memory and storage](hardware-reference.md#memory-and-storage)). U-Boot and the stock kernel
each carry a partition table, and the two tables agree up to `0x300000`:

| Offset | Size | U-Boot (`flshow`) | Stock kernel |
|---|---|---|---|
| `0x0` | `0xe0000` | `LOADER` | `mtd0` `LOADER` |
| `0xe0000` | `0x10000` | `BDINFO` | `mtd1` `BDINFO` |
| `0xf0000` | `0x10000` | `SYSINFO` | `mtd2` `SYSINFO` |
| `0x100000` | `0x100000` | `JFFS2_CFG` | `mtd3` `JFFS2 CFG` |
| `0x200000` | `0x100000` | `JFFS2_LOG` | `mtd4` `JFFS2 LOG` |
| `0x300000` | `0x700000` | `RUNTIME1`, its first 7 MiB | `mtd5` `RUNTIME` |
| `0xa00000` | `0x780000` | `RUNTIME1`, its last 7.5 MiB | `mtd6` `RUNTIME2`, its first 7.5 MiB |
| `0x1180000` | `0xe80000` | `RUNTIME2` | `mtd6` `RUNTIME2`, its last 14.5 MiB |

Sources: [measured, 2026-12-09][UBOOT] for U-Boot's partitions, and [measured,
2026-12-09][BOOT] for the kernel's. The kernel prints its partitions in `mtd` order
[inferred].

Past `0x300000`, U-Boot divides the flash into two image slots of 14.5 MiB, `RUNTIME1` and
`RUNTIME2`, for `boota` [measured, 2026-12-09][UBOOT]. The stock kernel divides it into a
7 MiB `RUNTIME` and a 22 MiB `RUNTIME2`. `RUNTIME` starts with slot 0 and holds the kernel
image [inferred]. The kernel's `RUNTIME2` is the JFFS2 file system mounted at `/mnt`
[measured, 2026-12-06, 3.18.24][CLI]. It spans the last 7.5 MiB of slot 0 and the whole of
slot 1. `boota`'s choice of slot is not measured.

> [!CAUTION]
> **U-Boot's `RUNTIME2` slot holds the stock file system.** A write to that slot destroys the
> stock JFFS2 file system, with the switch application and any saved configuration
> [inferred].

The CLI reports the flash as three regions [measured, 2026-12-06, 3.18.24][CLI]. Each is a sum
of the kernel's partitions [inferred]:

| Region | Size | Kernel partitions |
|---|---|---|
| U-Boot | 1 MiB | `mtd0` to `mtd2` |
| Kernel | 9 MiB | `mtd3` to `mtd5` |
| File system | 22 MiB | `mtd6` |

The firmware prints the sizes in "MB", which here means MiB [inferred].

The file system is `/dev/mtdblock6`, JFFS2, mounted at `/mnt`. It is 22528 KiB, and 19192 KiB
of it is used [measured, 2026-12-06, 3.18.24][CLI]. The kernel's `jffs2_gcd_mtd6` thread
confirms JFFS2 on mtd6 [measured][CLI].

On an S600WP-5GT-2S+_SE the stock CLI lists seven partitions, `mtd0` `LOADER` to `mtd6`
`OEMINFO` [reported][H172]. On this board `mtd6` is `RUNTIME2`, the file system. Partition
numbers do not carry from one Hasivo board to another.

### What the partitions hold

| Partition | Contents |
|---|---|
| `LOADER` | Realtek's preloader, which initializes DRAM, at its start [measured, 2026-12-09][DUMP]. U-Boot follows it [inferred] |
| `BDINFO` | U-Boot's environment (see [environment](#environment)) [measured, 2026-12-09][DUMP] |
| `SYSINFO` | Data across all 64 KiB, with no `name=value` text and no valid CRC-32 at its start [measured, 2026-12-09][DUMP]. `printsys` reports it invalid [measured, 2026-12-09][UBOOT] |
| `RUNTIME1` | Slot 0 [inferred], which `boota` boots [measured, 2026-12-09][BOOT] |
| `RUNTIME2` | Slot 1, which is the last 14.5 MiB of the stock JFFS2 file system [measured, 2026-12-09][UBOOT][BOOT] |

The contents of `JFFS2_CFG` and `JFFS2_LOG` are not measured.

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

The base MAC address is not in `BDINFO`, `SYSINFO` or the first 128 KiB of `LOADER`, in binary
or as text [measured, 2026-12-09][DUMP]. The factory data's place in the flash is not
measured.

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

### The application archive

`/mnt/switch.tar.gz` is the application archive, 13250173 bytes. `/mnt` also holds a
`switch.tar.gz.bak` of 4364411 bytes [measured, 2026-12-06, 3.18.24][CLI]. The file dates
there are meaningless, because the clock starts at 2022-06-01 (see
[default configuration](#default-configuration)).

The firmware decompresses the archive at every boot [measured, 2026-12-09][BOOT], and its
daemons run from `/tmp/switch/app/` [measured, 2026-12-06, 3.18.24][CLI]. The archive holds
these directories [measured, 2026-12-09][BOOT]:

| Directory | Contents |
|---|---|
| `switch/kernel` | `kernel_rtl9300_7v5`, `9300-sdk3.6.8` and `kernel_9301_version.txt` |
| `switch/module` | The kernel modules for the board's parts (see [parts](hardware-reference.md#parts)) |
| `switch/app` | The daemons, `webfiles.bin`, `lighttpd.tar` and `openssh.tar.gz` |
| `switch/other` | OpenSSL 1.1's libraries, a client certificate and its private key, and `AmazonRootCA1.pem` |

The boot log then lists an `openssh` tree with `sshd`, its configuration and its host keys
[measured, 2026-12-09][BOOT]. The firmware unpacks it from `openssh.tar.gz` [inferred].

`switch/app` also holds the routing daemons `bgpd`, `ospfd`, `ospf6d`, `ripd`, `ripngd` and
`pimd` [measured, 2026-12-09][BOOT]. The layer 2 build runs none of them [measured,
2026-12-06, 3.18.24][CLI].

U-Boot's version and the archive's `9300-sdk3.6.8` both carry 3.6.8, the release of Realtek's
switch SDK [inferred].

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

The configuration command `ztp enable` exists, but the factory configuration does not use it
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
[reported][H174][H454]. On 7.5.5, Ctrl+T opens nothing over SSH or Telnet [measured,
2026-12-06, 3.18.24][CLI], and Ctrl+T at the console is not measured. Neither 7.5.5's
privileged mode nor its configuration mode lists a command that opens a shell [measured][CLI].

The console carries the same CLI behind the same login. At `Switch#` it refuses a shell
command such as `cat` [measured, 2026-12-09][BOOT].

## Sources

Citation keys:

- `[H<n>]`: post n of the OpenWrt forum thread "Hasivo switches", topic 151758, read
  2026-12-06 to its last page. Each claim above names the board its post is about.

Captures from the reference unit, kept with its evidence outside this repository. All were
taken under stock firmware 7.5.5. These were taken over the network on 2026-12-06:

- `[CLI]`: SSH and Telnet sessions with the stock CLI. They carry a full `show tech-support`,
  `show version`, `show mqtt`, `show sntp` and `show privilege`. They also carry the command
  lists of the user, privileged and configuration modes, and of `debug`, `set`, `system`,
  `download`, `upload` and `copy`.
- `[WEB]`: the web interface's frameset, its System menu, and its System Information and
  Serial Information pages.
- `[NETSCAN]`: a TCP scan of every port, the SSH server's identification string and
  algorithm list, and the HTTP server's first answers.

These were taken at the console on 2026-12-09:

- `[BOOT]`: three boots, each from power-on to the login prompt. They also carry the console
  CLI's login, `enable`, `show version` and refused shell commands.
- `[UBOOT]`: a session at the U-Boot prompt. It carries `help`, `help rtk`, `printenv`,
  `version`, `flinfo`, `flshow` and `printsys`, and the commands U-Boot refused.
- `[WIRE]`: the console's bytes in both directions, with host timestamps. One log is a boot
  with no interrupt, and one is an interrupt followed by a session at the prompt.
- `[DUMP]`: flash read at the U-Boot prompt with `md.b`, each 64 KiB checked against U-Boot's
  own `crc32`. It carries `BDINFO` and `SYSINFO` whole and the first 128 KiB of `LOADER`, with
  the console output of the reads.
