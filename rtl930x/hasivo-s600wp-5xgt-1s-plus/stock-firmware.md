# Hasivo S600WP-5XGT-1S+ stock firmware

This document covers the firmware the S600WP-5XGT-1S+ ships with. It covers the versions, the
vendor U-Boot, the boot sequence, the flash layout, the factory data, the software, the network
surface and the CLI. Board facts are in the [hardware reference](hardware-reference.md).

The reference unit runs firmware 7.5.5, with Linux 3.18.24. It was measured over the network
on 2026-12-06 and at its console from 2026-12-09 to 2026-12-11. A measurement of the running
firmware carries its date and its kernel: `[measured, 2026-12-06, 3.18.24]`. A measurement at
the U-Boot prompt carries its date: `[measured, 2026-12-09]`. The flash was read whole on
2026-12-10, at the U-Boot prompt and under OpenWrt booted from RAM.

## Versions

| Component | Version |
|---|---|
| Firmware | 7.5.5, built 2026-09-11, the "Layer 2 Switch" build |
| Patch | 1.0.2 |
| U-Boot | 2011.12.(3.6.8.55120), built 2024-07-11. The firmware names its file `uboot_9300_240711.bin` |
| U-Boot toolchain | Realtek MSDK-4.8.5p1 Build 2536: `mips-linux-uclibc-xgcc` 4.8.5 and GNU ld 2.24.0 |
| Kernel | Linux 3.18.24 #99, built 2026-07-09, tagged `9300 7v5` |
| Init | BusyBox v1.00, built 2026-07-09 |
| Switch SDK | 3.6.8, by U-Boot's version and the archive's `9300-sdk3.6.8`. The kernel's root file system reports "Realtek/SDK Version 3.2.0" |

Sources: [measured, 2026-12-06, 3.18.24][CLI] for the firmware, the patch and the kernel.
[measured, 2026-12-09][BOOT][UBOOT] for U-Boot, its toolchain and BusyBox. [measured,
2026-12-10][FILES] for the SDK.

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

The three keys also work sent together, in the same instant as the first tick, `2`. The
prompt then follows 15 ms after the tick. This worked on both of two boots [measured,
2026-12-11][DIAG].

> [!CAUTION]
> **The countdown prints no autoboot banner.** A tool that waits for
> `Hit any key to stop autoboot` sees none, and the board boots. Send Ctrl+C, `z` and `h` in
> the three seconds after `No ethernet found.`.

Other RTL930x switches report these behaviors, each on the board named:

| Behavior | Evidence |
|---|---|
| Ctrl+C, then `z`, then `h`, during a three-second countdown, stops autoboot | [consensus][H531][H570][H574] on the F1100WP-4SX-4XGT, a Horaco ZX-SW82TS-L2 and the F5800W-12S+ |
| U-Boot 2011.12 builds take Esc, then a fixed password, instead | [consensus][H16][H22][H163][OWS1100W] on the S1100WP-8GT-SE, an S600WP-5GT-SE and the S1100W-8XGT-SE |
| Some recent builds print only the countdown and ignore input | [reported][H530] on an F1100WP-4SX-4XGT with firmware 7.1.9 |
| Hasivo's support calls the bootloader locked "for safety reasons" | [reported][H532] |
| A watchdog resets some boards a few minutes after power-on, at the prompt too | [consensus][H570][H574] on a Horaco ZX-SW82TS-L2 and the F5800W-12S+. The F5800W-12S+ resets about 375 seconds after power-on |
| A watchdog that resets only the PoE LEDs, while the board runs on | [reported][H546][H619][H620] on an F1100WP-4SX-4XGT |

The poster of [H530] reached the prompt afterwards with the Ctrl+C, `z`, `h` sequence
[reported][H532].

### The prompt

The prompt is the 11 bytes `RTL9300# # `, with a trailing space [measured, 2026-12-09][WIRE].
Other boards report `RTL9300#` [reported][H167]. Ctrl+C at the prompt prints `<INTERRUPT>` and
the prompt again [measured, 2026-12-09][DUMP].

The reference unit stayed at its prompt for nearly eight minutes without a reset, while `md`
read its flash [measured, 2026-12-09][WIRE][DUMP]. On 2026-12-10 it stayed there for more than
50 minutes without a reset, through flash reads and network transfers [measured,
2026-12-10][IMAGE][OWBOOT].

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
[measured, 2026-12-09][DUMP]. At 115200 baud it moves at 2.08 KiB a second [measured,
2026-12-10][IMAGE]. The whole 32 MiB takes about 13 hours at 38400 baud and about 4.4 hours at
115200 [inferred].

`setenv baudrate 115200` moves the console to that rate for the session. U-Boot prints
`## Switch baudrate to 115200 bps andpress ENTER ...`, then gives its prompt at the new rate
after a carriage return [measured, 2026-12-10][IMAGE]. `setenv baudrate 38400` returns it the
same way. The environment in the flash keeps 38400 unless `saveenv` runs [inferred].

### Networking

U-Boot leaves the network off at boot. It prints `Net Initialization Skipped`, then
`No ethernet found.` [measured, 2026-12-09][BOOT]. Its help text gives `rtk network on` as the
command that enables networking [measured, 2026-12-09][UBOOT]. Reports from other boards agree
[consensus][H167][H574][OWS1100W].

On the reference unit, `rtk network on` probes the hardware profile
`RTL9303_5x8261BE_2XGE_ZHIHUI` and chip 9303. It initializes the MAC, the SerDes and the PHYs,
and ends with `Please wait for PHY init-time ...` [measured, 2026-12-10][OWBOOT]. A host on
front port 5 then links at 1G. `tftpboot` loads files into RAM through the device `rtl9300#0`,
and U-Boot's `crc32` of each load matches the file [measured, 2026-12-10][OWBOOT]. Loads of
1 MiB and of 5186968 bytes reached about 11 MiB a second at the host's server [measured,
2026-12-10][OWBOOT]. `bootm` then boots an LZMA legacy uImage from `0x84f00000`, at its own
load address [measured, 2026-12-10][OWBOOT].

`rtk network on` depends on the board model in the environment [consensus][H536][H570]. The
help text also lists `rtk show hw_profile_list`, `rtk boardid` and `rtk boardmodel` [measured,
2026-12-09][UBOOT]. On an S600W-5XGT-1S+, `rtk show hw_profile_list` lists 28 built-in
profiles, and the board model `RTL9303_5x8261BE_2XGE_ZHIHUI` is profile 9300023
[reported][H440].

A Horaco ZX-SW82TS-L2 names a model that is not among its profiles, and `rtk network on`
brings up no networking [reported][H570]. An F1100WP-4SX-4XGT with firmware 7.1.9 shipped with
a board model under which `tftpboot` failed. It worked after `setenv boardmodel` named
`RTL9303_5x8261BE_2XGE_ZHIHUI` [reported][H536]. The reference unit's environment already
names that model (see [environment](#environment)).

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

U-Boot's built-in defaults differ from the saved environment. They set `bootdelay=1` and
`boardmodel=RTL8393M_DEMO` [measured, 2026-12-10][FILES]. `kerneldebug` starts a debug mode in
the stock firmware (see [debug mode](#debug-mode)).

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
6. BusyBox init runs `/etc/rc` from the kernel's built-in root file system. It then starts
   `/bin/sh /mnt/do` on `ttyS0`, and starts it again whenever it ends.
7. The firmware decompresses `/mnt/switch.tar.gz`, loads its kernel modules, starts the
   spanning-tree and link-aggregation daemons, and loads the configuration.
8. The switch application prints the product and its firmware version, and opens its
   `Username:` login on the console.

The kernel's built-in root file system and the scripts on `/mnt` carry out steps 6 to 8
[measured, 2026-12-10][FILES]:

- `/etc/rc` mounts `mtdblock6` as JFFS2 at `/mnt`, and nothing else from the flash. It loads
  the switch SDK's modules, `rtcore`, `rtk`, `rtnic` and `rtdrv`. It then runs `/mnt/envtest`.
- `/mnt/do` unpacks `/mnt/switch.tar.gz` into `/tmp`, or `/mnt/switch.tar.gz.bak` when the
  first is missing. It then runs `/tmp/switch/other/do_next`.
- `do_next` loads the board's modules (see [parts](hardware-reference.md#parts)), with no
  parameters, and makes a device node for each. It starts `nsm`, `mstpd` and `lacpd`.
- Without `/mnt/l2`, `do_next` also starts the routing daemons. The reference unit carries
  `/mnt/l2`, which makes it the layer 2 build.
- `do_next` ends by running `imi` with `/mnt/switch.cfg`. `imi` holds the console from there on.

The shell on the console is that script, so the switch application holds the console once it
starts [inferred].

### Debug mode

`/mnt/envtest` reads U-Boot's environment from `BDINFO`. When `kerneldebug` reads `1`, it
creates `/mnt/debug` [measured, 2026-12-10][FILES]. The saved value is `0` (see
[environment](#environment)). With `/mnt/debug` present, `/etc/rc` gives `eth0` a fixed address.
`/mnt/do` then starts a shell on the console in place of the switch application [measured,
2026-12-10][FILES].

> [!CAUTION]
> **Setting `kerneldebug` writes the flash.** The variable reaches the next boot only through
> `saveenv`, which rewrites `BDINFO` [inferred]. Read the flash out first.

A shell on the console is also reached without a write to the flash (see
[a shell in place of the application](#a-shell-in-place-of-the-application)).

The console marks step 7 with `Start to run IFKSDK ...`. Then come `Start to load` lines for the
PoE, encyt, GPIO, reset, RTC and atsha modules, `Start to run MSTP ...` and
`Start to run LACP ...` [measured, 2026-12-09][BOOT]. A forum post reports these lines on a
Horaco switch. It reads them as one OEM's firmware, sold under the Hasivo, Horaco, GoodTop and
POEPLUS brands [reported][H465].

### A shell in place of the application

U-Boot passes `bootargs` to the kernel. The kernel's built-in command line,
`console=ttyS0,115200 mem=128M`, does not take effect: the console runs at the 38400 baud
that `bootargs` names [measured][FILES][BOOT]. The built-in root file system's `/init` is
BusyBox `init` [measured, 2026-12-10][FILES].

`rdinit=/bin/sh`, added to `bootargs` with `setenv` at the U-Boot prompt, therefore starts a
shell on the console in place of `init` [measured, 2026-12-11, 3.18.24][DIAG]. `boota`, with
no index, boots slot 0 with those arguments. The shell is BusyBox `msh`, running as process 1.
Nothing is mounted and `/etc/rc` does not run, so neither `/mnt` nor the switch application
is touched. Without `saveenv`, the change lives only in U-Boot's copy of the environment in
RAM, and the next power-on boots as before [inferred].

In that shell the SDK's modules load in `/etc/rc`'s order, from `/lib/modules/3.18.24/kernel`:
`rtcore`, `rtk`, `rtnic` and `rtdrv`. Each returns 0 [measured, 2026-12-11, 3.18.24][DIAG].
`rtcore.ko` names `BDINFO`, which suggests it reads the board model from U-Boot's environment
itself [inferred][FILES]. With the modules loaded and no application, every switch port is
administratively disabled. The CPU port is switch port 28 [measured, 2026-12-11,
3.18.24][DIAG].

### The SDK diagnostic shell

The built-in root file system carries Realtek's SDK diagnostic shell, `/bin/diag`
[measured, 2026-12-10][FILES]. `/etc/rc` ends with a disabled block that would start it.
With the SDK's modules loaded, it runs on the console and prompts `RTK.0> ` [measured,
2026-12-11, 3.18.24][DIAG]. The binary names 2239 command handlers [measured][FILES].
`terminal set pager length 0` turns its pager off, and a `?` lists what can follow.

These commands read the switch [measured, 2026-12-11, 3.18.24][DIAG]:

| Command | What it reports |
|---|---|
| `debug get chip` | The chip ID and the family ID: 9303 and 9300 on the reference unit |
| `port dump port <ports>` | Each port's admin state, MAC state, link, speed and auto-negotiation |
| `mib dump counter port <ports>` | A port's interface, Etherlike, RMON and private counters |
| `debug dump mib counter debug all` | The 85 drop counters, each with its reason |
| `debug get memory <address> <words>` | Raw 32-bit reads of the switch's registers |
| `debug dump hsb`, `debug dump hsa` | The parsed header of the last frame, before and after the forwarding lookup |
| `serdes get <lane> link-status`, `serdes get <lane> rx-sym-err` | A SerDes lane's link and its symbol error counters |
| `debug get flowctrl used-page-cnt system` | The packet buffer's page use |

These change the switch's state in RAM [measured, 2026-12-11, 3.18.24][DIAG]:

| Command | What it does |
|---|---|
| `port set port <ports> state enable` | Enables ports |
| `port set isolation src-port <port> dst-port <ports>` | Limits the ports a port forwards to |
| `nic set tag auto port <port>` | Aims the CPU's next frames at one port |
| `nic set tx-data 0x<hex> <length>` | Sets those frames' bytes, padded with zeros to the length |
| `nic send packet num <count>` | Sends them |
| `nic set tx trace start raw-data` | Prints each frame the CPU sends |

The handler list also carries register and table writes, and a flash test,
`debug flashtest mtd <index>` [measured][FILES]. What the flash test writes is not measured.

> [!CAUTION]
> **`diag` changes the switch as readily as it reads it.** Its writes take effect at once,
> with no confirmation. Read the flash out before trying a command whose effect is unknown.

## Flash layout

The flash is a 32 MiB SPI NOR, mapped at `0xb4000000` (see
[memory and storage](hardware-reference.md#memory-and-storage)). It was read whole on
2026-12-10, partition by partition under OpenWrt [measured, 2026-12-10][IMAGE]. Its first
3 MiB were also read through U-Boot's `md`, and the two reads agree byte for byte [measured,
2026-12-10][IMAGE]. U-Boot and the stock kernel each carry a partition table, and the two
tables agree up to `0x300000`:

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
image, and is erased past it [measured, 2026-12-10][IMAGE]. The kernel's `RUNTIME2` is the
JFFS2 file system mounted at `/mnt` [measured, 2026-12-06, 3.18.24][CLI]. It spans the last
7.5 MiB of slot 0 and the whole of slot 1. Slot 1 starts with JFFS2 nodes, and holds no image
[measured, 2026-12-10][IMAGE].

`boota` takes the slot from the variable `bootpartition`, or from an index given on its command
line. When a slot fails to boot, it tries the other [measured, 2026-12-10][FILES]. The
reference unit's environment carries no `bootpartition`, and `boota` boots slot 0 [measured,
2026-12-09][UBOOT][BOOT]. A failed slot 0 therefore leads to a slot with no image in it
[inferred]. U-Boot refuses to erase `LOADER` [measured, 2026-12-10][FILES].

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
| `JFFS2_CFG` | A big-endian JFFS2 file system. Its live entries are `inos_ifksdk.ko`, `myrundir`, `ssh`, `switch.cfg` and `test.txt`. Only `inos_ifksdk.ko` still carries data [measured, 2026-12-10][IMAGE][FILES] |
| `JFFS2_LOG` | A big-endian JFFS2 file system with no directory entries [measured, 2026-12-10][IMAGE] |
| `RUNTIME1` | Slot 0, which `boota` boots [measured, 2026-12-09][BOOT]. It starts with the kernel's image header (see [the slot header](#the-slot-header)) [measured, 2026-12-10][IMAGE] |
| `RUNTIME2` | Slot 1, which is the last 14.5 MiB of the stock JFFS2 file system [measured, 2026-12-09][UBOOT][BOOT] |

The stock firmware mounts neither `JFFS2_CFG` nor `JFFS2_LOG`. Its `/etc/rc` mounts only
`mtdblock6`, and carries a disabled line that would mount `mtdblock3` [measured,
2026-12-10][FILES].

`SYSINFO` is the same in both reads. A fifth of its bytes are zero and a quarter have the top
bit set, with text-like fragments among them [measured, 2026-12-10][IMAGE]. What it holds is
not determined.

### The slot header

Slot 0 starts with a 64-byte legacy uImage header whose magic is `0x93000000`, in place of
the standard `0x27051956` [measured, 2026-12-10][IMAGE]. The rest of the header is a standard
one. It names `RTK_SDK`, created 2026-07-09 12:46:35 UTC, with 6378712 bytes of LZMA data, load
address `0x80000000` and entry `0x80316930` [measured, 2026-12-10][IMAGE]. These are the values
`boota` prints as it boots the slot [measured, 2026-12-09][BOOT].

A tool that looks for the standard magic finds no image in the slot. OpenWrt's uImage
splitter reports `no uImage found` in the partition [measured, 2026-12-10, 6.18.36][OWBOOT].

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

The reference unit's stock JFFS2 file system, the kernel's `RUNTIME2`, carries `mac.txt`
[measured, 2026-12-10][IMAGE]. The file holds the base MAC address that the factory data
reports, as three dot-separated groups of four hex digits, stored uncompressed [measured,
2026-12-10][IMAGE]. The address appears nowhere else in the flash, in binary or as text
[measured, 2026-12-10][IMAGE].

At the time of the read the file's node lay at flash offset `0xe42590`, inside U-Boot's slot 0
[measured, 2026-12-10][IMAGE]. JFFS2 moves nodes when it collects garbage, so the offset is not
fixed [inferred].

The rest of the factory data is `/mnt/switch_info/swinfo.txt`, stored compressed [measured,
2026-12-10][IMAGE][FILES]. It carries one `name:value` line for each of `host`, `ip`, `user`,
`password`, `weblanguage`, `device_type`, `port_type`, `usb_flag`, `poe_bt_num`, `set_power`
and `logo` [measured, 2026-12-10][FILES]. These are the fields `factory show` prints, less the
layer 2 flag, the MAC address and the serial number. The layer 2 flag matches `/mnt/l2` (see
[boot sequence](#boot-sequence)) [inferred].

`/mnt` also carries `uboot-version`, which names `uboot_9300_240711.bin`, and
`reboot_file.txt`. The second logs each reboot with its cause and the uptime before it, such as
`Console reboot` and `Key reboot` [measured, 2026-12-10][FILES].

Other Hasivo boards keep the base MAC address in a file, `mac.txt`, on the stock JFFS2 file
system in `RUNTIME2`. The file writes the address as three dot-separated groups of four hex
digits, under the prefix `00:82:44` [consensus][H478][H512][H558] on a Horaco ZX-SW82TS-L2P and
an F1100WP-4SX-4XGT. The owner of an F1100W-4SX-4XGT and an F1100WP-4SX-4XGT finds it in an
`oeminfo` partition instead, without saying on which unit [reported][H559].

OpenWrt's installer for the F1100W reads the address from `/mnt/mac.txt`, and checks the model
in `/mnt/switch_info/swinfo.txt` [source][OWPATCH]. OpenWrt's base files state that the F1100W
ships the placeholder `ethaddr`, with its real address in the stock JFFS2 partitions
[source][OWENV].

The reference unit's `ethaddr` is that placeholder (see [environment](#environment)), and its
address is in `mac.txt` [measured, 2026-12-10][IMAGE]. An install that writes the flash from
`0xa00000` on loses the address, unless it is copied out first [inferred].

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

The archive ends with a 44-byte trailer after its gzip stream [measured, 2026-12-10][FILES]:

| Bytes | Contents |
|---|---|
| 0 to 15 | A 16-byte value. It is not the MD5 of the gzip stream or of the kernel image |
| 16 to 19 | `0x90abcdef` |
| 20 to 27 | `93007v5`, padded with a zero |
| 28 to 39 | Three lengths: the gzip stream plus 16, slot 0's kernel image with its header, and `switch.tar.gz.bak` |
| 40 to 43 | 4 bytes, not identified |

`do_next` loads the archive's board modules in turn, and makes each a character device
[measured, 2026-12-10][FILES]. The devices are `/dev/i2c-ddm`, `/dev/poe`, `/dev/i2c-encyt`,
`/dev/dev-gpio`, `/dev/reset-chip`, `/dev/rtc` and `/dev/gpio-atsha`, on majors 254 down to 248.

On an S600W-5XGT-1S+, `lsmod` under the stock firmware lists the board's modules alongside the
SDK's `rtcore`, `rtk`, `rtdrv`, `rtnic` and `inos_ifksdk` [reported][H508]. `rtcore.ko` holds
the SDK's hardware profiles. Each profile maps the switch ports to their SerDes, PHYs and LEDs,
and sets each SerDes lane's polarity. A published script rebuilds the profiles from the module
[reported][H468][H470][H596][HWPTOOL].

On the reference unit, `rtcore`, `rtk`, `rtnic` and `rtdrv` sit in the kernel's built-in root
file system, not in the archive. `inos_ifksdk` is in the archive [measured, 2026-12-10][FILES].
The reference unit's `rtcore.ko` carries 52 profiles, and its own profile is in
[the switch ports](hardware-reference.md#switch-ports) [measured, 2026-12-10][FILES].

### Authentication check

The switch application, `imi`, checks the board's authentication chips as it starts
[measured, 2026-12-10][FILES]. It reads the ATSHA204 through `/dev/gpio-atsha`, and the DM2016
through `/dev/i2c-encyt` (see [parts](hardware-reference.md#parts)). It keeps its state in
`/mnt`, as the files `warm_start`, `authentication_reset` and `lcsha204a` [measured][FILES].

On a failed check the application resets the chip through `/dev/reset-chip`, a limited number
of times. It then prints `The authentication code is not correct.` and holds the console
before the login prompt [inferred][FILES].

Every boot of the reference unit captured from 2026-12-09 to 2026-12-11 reached `Username:`,
with no such message [measured][BOOT][CONSOLE]. The flash image of 2026-12-10 carries none of
the three state files [measured][IMAGE]. The check therefore passes [inferred]. U-Boot does not
run it, and neither does a shell started in place of `init`.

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
fetched with `download patch` runs as root [reported][H523]. Started from such a patch, the
SDK's `diag` shell takes input and prints on the console [reported][H468]. On the reference
unit it runs from the console with no patch (see
[the SDK diagnostic shell](#the-sdk-diagnostic-shell)). On an S600W-5XGT-1S+, its
`switch get probe-information` and `sys dump hwp all` print the ports, their PHYs and the
hardware profile [reported][H443][H445] (see
[the switch ports](hardware-reference.md#switch-ports)).

Under a patch on an S1300WP-8GT-2S+, which Horaco sells as the ZX-SW82TS-L2P, the stock
`/dev/mtd` nodes do not match the MTD numbers. There `/dev/mtd10` opens `SYSINFO`
[reported][H523]. The reference unit's built-in root file system names each node by its raw
minor number [measured, 2026-12-10][FILES]. Linux gives MTD partition N the minors 2N and
2N+1, so a stock `/dev/mtdN` opens partition N/2 [inferred]. On the reference unit `/dev/mtd2`
therefore opens `BDINFO`, which is how `envtest` reads U-Boot's environment [inferred].
OpenWrt's installer for the F1100W creates its own nodes with `mknod`, by major and minor
number, before it writes the flash [source][OWPATCH].

> [!CAUTION]
> **`set` and `download` change what the unit is.** The `set` commands rewrite the unit's
> identity, and `download kernel`, `switch` and `uboot` replace firmware in the flash
> [inferred]. Read the flash out before running any of them.

On older firmware of the S1100W-8XGT-SE and of an ONTi-branded relative, Ctrl+T at the CLI
opens a diagnostics menu behind a fixed password. Its shell entry gives a Linux shell
[consensus][H174][OWS1100W]. On 7.5.5, Ctrl+T opens nothing over SSH or Telnet [measured,
2026-12-06, 3.18.24][CLI], and Ctrl+T at the console is not measured. Neither 7.5.5's
privileged mode nor its configuration mode lists a command that opens a shell [measured][CLI].

The console carries the same CLI behind the same login. At `Switch#` it refuses a shell
command such as `cat` [measured, 2026-12-09][BOOT].

The privileged mode reports a port's state with these commands [measured, 2026-12-11,
3.18.24][CONSOLE]:

| Command | What it reports |
|---|---|
| `show interface brief` | Each port's state, link, speed and VLAN, and the VLAN interface's address |
| `show interface statistics <port>` | A port's frame counters in and out, by type and by size, with CRC errors and runts |
| `show mac address-table` | The learned addresses, each with its VLAN and port |
| `show cpu-protect` | The frames the CPU received and discarded, by class, with each class's rate limit |
| `show cable-diag interface <port>` | Each pair's state, with a length for each |

`show cable-diag` takes the keyword `interface` before the port, and refuses a bare port name.
In user mode, `show interface <port>` prints the port's state with no counters [measured,
2026-12-10, 3.18.24][CONSOLE].

## Sources

Citation keys:

- `[H<n>]`: post n of the OpenWrt forum thread "Hasivo switches", topic 151758, read
  2026-12-06 to its last page. It was read again on 2026-12-09, from a saved copy of posts 1
  to 646, the last dated 2026-12-07. Each claim above names the board its post is about.
- `[OWS1100W]`: the message of OpenWrt commit `ed7d62caf27d`, "realtek: add support for
  Hasivo S1100W-8XGT-SE switch", merged through pull request 17137 on 2025-07-27. Its
  installation steps report the S1100W-8XGT-SE's U-Boot and CLI.
- `[OWPATCH]`: OpenWrt `target/linux/realtek/image/hasivo-stock-patch.py`, main branch at
  commit `b58559f12c67` (2026-12-10). It builds the F1100W's installer for the stock CLI's
  `download patch`.
- `[OWENV]`: OpenWrt `target/linux/realtek/base-files/etc/uci-defaults/99_fwenv-store-ethaddr`,
  main branch at commit `b58559f12c67` (2026-12-10).
- `[HWPTOOL]`: `parse_hwp.py` in the public repository `mensi/rtl930x_tools` on GitHub.

Captures from the reference unit, kept with its evidence outside this repository. Those of
2026-12-06 and 2026-12-09 were taken under stock firmware 7.5.5. These were taken over the
network on 2026-12-06:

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

These were taken on 2026-12-10, at the U-Boot prompt and with the reference unit running
OpenWrt from RAM, and on 2026-12-11:

- `[IMAGE]`: the whole 32 MiB flash, read partition by partition under OpenWrt, each
  partition's SHA-256 taken on the board and on the host. It also carries `LOADER`, `JFFS2_CFG`
  and `JFFS2_LOG` read at the U-Boot prompt with `md.b` at 115200 baud, with the console output
  of the reads. U-Boot's `crc32` checked each 64 KiB.
- `[OWBOOT]`: two boots of OpenWrt from RAM. They carry the U-Boot session that loaded each:
  `rtk network on`, `tftpboot`, `crc32` and `bootm`. They also carry both kernels' logs,
  console sessions under OpenWrt and the host's link counters.
- `[FILES]`: the stock firmware's files, extracted from `[IMAGE]`. They carry both stock JFFS2
  file systems, and the application archive with its modules and scripts. They also carry the
  slot 0 kernel with its built-in root file system, and the strings of `LOADER`'s U-Boot.
- `[CONSOLE]`: console sessions on 2026-12-10 and 2026-12-11, under U-Boot and the stock
  firmware. They carry the console logs, and the stock CLI's interface, MAC address table,
  `cpu-protect` and cable-diagnostic commands with their output.
- `[DIAG]`: a session on 2026-12-11. It carries the wire logs of two U-Boot interrupts and the
  console transcript of a boot to a shell with the SDK's `diag` shell.
