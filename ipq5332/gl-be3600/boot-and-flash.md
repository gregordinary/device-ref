# GL-BE3600 boot chain and flash layout

This document states how the GL.iNet GL-BE3600 (Slate 7) boots and how its 512 MiB SPI NAND is laid
out. It also states what a firmware image carries, and how the bootloader recovers the board. The
reader is porting an operating system to the board, or recovering one. The
[hardware reference](hardware-reference.md) states the board's parts.

"The reference unit" below means one GL-BE3600, read on 2026-12-26. Its boot firmware is the set
that the stock firmware 4.8.3 ran on. Other units can carry other versions.

## The boot chain

| Stage | Version on the reference unit | Partition |
|---|---|---|
| Secondary bootloader (SBL) | `BOOT.XF.0.3.1.1-00111-IPQ90xxLZB-1` | `0:SBL1` |
| Security firmware (TME) | `TMEL.WNS.1.1-00090-IPQ53xxAAAAANAZT-1` | `0:TME` |
| TrustZone (QSEE) | `TZ.WNS.5.6-00071` | `0:QSEE` |
| U-Boot | `2016.01 (25.01.09 - 01:25:59 +0000)` | `0:APPSBL` |
| Operating system | FIT kernel and SquashFS, in UBI | `rootfs` |

Evidence: [measured, 2026-12-26][DUMP].

U-Boot starts a kernel that carries no signature. The stock and the OpenWrt kernel images both carry
CRC32 and SHA-1 hashes only [source][STOCKIMG][OWIMG]. Both start on the reference unit
[measured, 5.4.213][STOCK], [measured, 6.18.55][OWPROBE]. The stock kernel's `authenticate`
attribute for the fuses reads 0 [measured, 5.4.213][STOCK]. Whether the boot ROM checks the SBL is
not characterized.

## U-Boot

U-Boot runs `bootipq` after a two-second delay. Its console is UART0 at 115200 8N1. The environment
carries two more commands, each of which loads a file over TFTP to `0x5000_0000`
[measured, 2026-12-26][DUMP]:

| Variable | Loads | Then |
|---|---|---|
| `lf` | `openwrt-gl-be3600.bin` | Runs the image's own `script` section, then boots |
| `lu` | `uboot-gl-be3600.bin` | Erases and rewrites `0:APPSBL` at `0x88_0000`, then resets |

### Kernel configuration names

`bootipq` picks a configuration from the kernel's FIT by name. This U-Boot carries names for
several reference designs. A FIT for this board uses one of these:

| Configuration | Used by | Evidence |
|---|---|---|
| `config-1` | Stock firmware 4.7.1, 4.9.2 and 4.10.3 | [source][STOCKIMG] |
| `config@mi04.1-c2` | The community OpenWrt images | [source][OWIMG] |

U-Boot carries both names [measured, 2026-12-26][DUMP].

## Flash layout

Mainline reads the partition table from SMEM, where the boot firmware leaves it. The stock kernel
takes the same table from its device tree. The stock names are in uppercase and mainline's in
lowercase [measured, 5.4.213][STOCK], [measured, 6.18.55][OWPROBE]:

| MTD | Name | Offset | Size |
|---|---|---|---|
| 0 | `0:SBL1` | `0x000_0000` | 1536 KiB |
| 1 | `0:MIBIB` | `0x018_0000` | 1024 KiB |
| 2 | `0:BOOTCONFIG` | `0x028_0000` | 512 KiB |
| 3 | `0:QSEE` | `0x030_0000` | 3584 KiB |
| 4 | `0:DEVCFG` | `0x068_0000` | 512 KiB |
| 5 | `0:TME` | `0x070_0000` | 512 KiB |
| 6 | `0:CDT` | `0x078_0000` | 512 KiB |
| 7 | `0:APPSBLENV` | `0x080_0000` | 512 KiB |
| 8 | `0:APPSBL` | `0x088_0000` | 1536 KiB |
| 9 | `0:ETHPHYFW` | `0x0a0_0000` | 1024 KiB |
| 10 | `0:TRAINING` | `0x0b0_0000` | 512 KiB |
| 11 | `0:ART` | `0x0b8_0000` | 2048 KiB |
| 12 | `0:LICENSE` | `0x0d8_0000` | 512 KiB |
| 13 | `CFG` | `0x0e0_0000` | 2048 KiB |
| 14 | `log` | `0x100_0000` | 2048 KiB |
| 15 | `rootfs` | `0x120_0000` | 492 MiB |

`0:ETHPHYFW`, `0:LICENSE`, `CFG` and `log` are blank on the reference unit
[measured, 2026-12-26][DUMP]. The last 2 MiB of the flash, from `0x1fe0_0000`, is in no partition.

> [!CAUTION]
> Partition numbers differ between GL.iNet models. A region-change command that circulates for the
> GL-MT3000 writes to `/dev/mtdblock3`. On the GL-BE3600 that partition is `0:QSEE`, and the write
> stops the board from booting [source][PORT]. Identify a partition by its name.

### The `rootfs` UBI volumes

The `rootfs` partition is one UBI device of 3936 blocks. The two systems use different volumes, so
an installation rewrites the whole partition:

| Stock 4.8.3 | OpenWrt | Contents |
|---|---|---|
| `wifi_fw` | None | Wi-Fi firmware |
| `kernel` | `kernel` | FIT kernel and device tree |
| `ubi_rootfs` | `rootfs` | SquashFS root |
| `rootfs_data` | `rootfs_data` | Settings and installed packages |

Evidence: [measured, 5.4.213][STOCK], [measured, 6.18.55][OWPROBE]. Installing OpenWrt leaves
partitions 0 to 14 unchanged [measured, 2026-12-26][DUMP].

## Factory data

`0:ART` carries the data that belongs to one unit. The stock device tree names the first six
fields [measured, 5.4.213][STOCKDT]:

| Offset | Contents |
|---|---|
| `0x6` | Base MAC address, 6 bytes |
| `0x10` | Dynamic DNS name |
| `0x20` | Serial number, second copy |
| `0x30` | Serial number |
| `0x88` | Country code |
| `0x5_0000` | Device certificate |
| `0x1000` | 2.4 GHz calibration |
| `0x1_2800` | 5 GHz calibration |

The two calibration offsets are from [source][CALDATA].

The interfaces count up from the base address [measured, 5.4.213][STOCK]:

| Interface | MAC address |
|---|---|
| WAN | Base |
| LAN | Base + 1 |
| 2.4 GHz radio | Base + 2 |
| 5 GHz radio | Base + 3 |

> [!CAUTION]
> No firmware image carries `0:ART`. A unit that loses it loses its radio calibration and its
> addresses. Copy every partition off the board before the first write to flash, and keep the copy
> private, because it identifies the unit.

## The firmware image

A GL.iNet image is a FIT with two sections and metadata at its end [source][STOCKIMG]:

| Section | Contents |
|---|---|
| `script` | A U-Boot script that writes the `ubi` section to `rootfs` |
| `ubi` | The UBI image for `rootfs` |

The images for 4.7.1, 4.9.2 and 4.10.3 carry no boot firmware, so installing one of them leaves
U-Boot and TrustZone as they were [source][STOCKIMG]. The kernel in 4.7.1 is 32-bit Arm. In 4.9.2
and 4.10.3 it is 64-bit [source][STOCKIMG].

The community OpenWrt factory image has the
same two sections, and U-Boot accepts it [source][OWIMG], [measured, 2026-12-26][RECOVERY].

## Web recovery

U-Boot serves a firmware page over Ethernet. It needs no serial console and works with the case
closed. The reference unit took an OpenWrt factory image through it
[measured, 2026-12-26][RECOVERY]. To use it:

1. Connect a computer to the LAN port.
2. Give the computer the static address in GL.iNet's recovery guide [source][GLREC].
3. Disconnect the router's power.
4. Hold the Reset button and connect the power.
5. Keep holding for about 5 seconds, until the touchscreen shows a countdown [source][GLREC].
6. Hold through the 5-second countdown, and release at the next prompt [source][GLREC].
7. Open the router's address from the guide in a browser. The page title is `FIRMWARE UPDATE`.
8. Select a factory image for the GL-BE3600 and start the update.

A stock image installed the same way returns the board to GL.iNet's firmware
[measured, 2026-12-28][RECOVERY].

> [!CAUTION]
> The same server carries `/uboot.html` and `/art.html`, which overwrite the bootloader and the
> factory data [measured, 2026-12-26][DUMP]. Both pages accept any file. Use only the firmware
> page.

## Sources

Citation keys:

- `[PORT]`: `README.md` in the public repository `SkeLLLa/openwrt-gl-be3600` on GitHub, as of
  2026-12-26, and that repository's issue 1.
- `[OWIMG]`: the factory image of that repository's release `be3600-20261223.2`.
- `[CALDATA]`:
  `target/linux/qualcommbe/ipq53xx/base-files/etc/hotplug.d/firmware/12-ath12k-caldata` in that
  repository, at commit `07ea85a4d1c4` (2026-12-24).
- `[STOCKIMG]`: GL.iNet's firmware images 4.7.1, 4.9.2 and 4.10.3 for the BE3600, published on
  GL.iNet's download site.
- `[GLREC]`: GL.iNet's recovery guide, <https://docs.gl-inet.com/router/en/4/faq/debrick/>.

Captures from the reference unit, kept with its evidence outside this repository:

- `[STOCK]`: a hardware report taken under the stock firmware 4.8.3 on 2026-12-26. It carries the
  kernel log, the partition table, the UBI volumes and the interface addresses.
- `[STOCKDT]`: the live device tree of the same firmware.
- `[DUMP]`: the 16 flash partitions, read under the stock firmware on 2026-12-26, each file's
  SHA-256 checked against the router. Partitions 0 to 14 were compared again under OpenWrt.
- `[OWPROBE]`: a hardware report taken under OpenWrt on 2026-12-26. It carries the kernel log, the
  partition table and the UBI volumes.
- `[RECOVERY]`: the U-Boot firmware page and installations through it: OpenWrt on 2026-12-26, then
  GL.iNet's 4.10.3 and OpenWrt again on 2026-12-28.
