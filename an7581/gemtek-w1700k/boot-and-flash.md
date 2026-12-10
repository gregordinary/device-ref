# Gemtek W1700K boot chain and flash layout

This document states how the W1700K boots and how its 512 MiB SPI NAND is laid out, under the
stock firmware and under OpenWrt. It also states which parts of the flash each stage owns, and
what the stock firmware exposes on the network.
The reader is porting a bootloader or an operating system to the board, or recovering one. The
[hardware reference](hardware-reference.md) states the board's parts. The
[AN7581 system reference](../system-reference.md#boot-security) states the SoC's boot ROM.

One of the three reference units was measured on 2026-12-04: a HW2.1 unit with a W25N04LV
NAND. It ran its stock firmware, then the community installer and two community builds (see
[community builds](openwrt-status.md#community-builds)). "The reference unit" below means that
unit, and its results are `[measured]`. Every other claim is `[source]`, `[consensus]` or
`[reported]`. A second HW2.1 unit, still on stock firmware, was measured on the network on
2026-12-05. Those results are `[measured]` too (see
[the stock firmware on the network](#the-stock-firmware-on-the-network)).

## The boot chain

| Stage | Image | Where it lives | Owner |
|---|---|---|---|
| Boot ROM | Mask ROM | The SoC | Airoha |
| BL2 (preloader) | Signed, with DRAM training | `tcboot.bin`, offset 0 of flash | Vendor |
| BL31 | TF-A v2.3 | `tcboot.bin` | Vendor |
| Vendor U-Boot | U-Boot 2014.04-rc1 "AXON", LZMA-packed | `tcboot.bin` | Vendor |
| Stock firmware | FIT: Linux 5.4.55 and a rootfs | `tclinux` or `tclinux_slave` | Vendor |
| Chainloader (OpenWrt) | U-Boot 2026.x, FIT | Flash `0x60_0000`, 1 MiB | OpenWrt |
| OpenWrt | FIT: Linux 6.18 and squashfs | UBI volume `fit` | OpenWrt |

`tcboot.bin` is 540,672 bytes. It holds BL2 at offset 0 with its DRAM initialization at
`+0x4420`, BL31 at `+0x2_0000`, and the LZMA-packed vendor U-Boot at `+0x2_a400`
[source][SDR]. The vendor U-Boot runs from `0x81e0_0000` [source][SDR].

BL2 prints `Secure key exist`, then trains the DRAM. It prints `AN7581DRAMC V0.7` under AXON
1.6 and `V0.8` under AXON 2.0 [consensus][T153][T323][T3498]. The reference unit's AXON 2.5
prints `V0.8` [measured, 2026-12-04][STOCKLOG]. The secure-boot key is fused, so the boot ROM
runs only a BL2 signed with it [reported][T472][T565].

Under OpenWrt the vendor U-Boot still runs first. Its boot command reads the chainloader and
boots it, and the chainloader boots OpenWrt from UBI [source][CHAINLOADER].

## The vendor U-Boot

### Versions

| Banner | Shipped in |
|---|---|
| `U-Boot 2014.04-rc1 (Dec 01 2023 - 14:34:20) AXON 1.6` | Early units |
| `(Apr 01 2024) AXON 1.8` | `WXK001-05.00.30.62` |
| `(Jun 12 2024 - 08:14:34) AXON 2.0` | `WXK001-05.00.30.64` to `05.00.31.06` |
| `(Jun 26 2024 - 16:03:23) AXON 2.0`, `(Nov 26 2024 - 11:47:20) AXON 2.0` | Factory flash only |
| `(Dec 03 2025) AXON 2.3` | `WXK002-05.03.41.02`, HW2.1 |
| `(Apr 21 2026 - 07:22:08) AXON 2.5` | `WXK001-05.00.31.10` |
| `(May 07 2026 - 04:11:46) AXON 2.5` | `WXK001-05.00.31.18`, HW2.1 |

Sources: [consensus][T143][T156][T3244][T3274][T3450], and [measured, 2026-12-04][STOCKLOG]
for the last row. The firmware images update the bootloader along with the system
[reported][T3274]. A HW2.1 unit therefore ships with `WXK001` firmware as well as `WXK002`.

The vendor U-Boot names the SoC part after its DRAM line: `AN7581GT` on the reference unit
[measured, 2026-12-04][INSTALLLOG].

### Console and commands

The vendor U-Boot prints `Hit any key to stop autoboot`, waits `bootdelay=4` seconds, and then
gives the prompt `ECNT>` [consensus][T143][TEARDOWN]. Its commands include `flash`,
`tftpboot`, `bootm`, `setenv`, `saveenv`, `printenv`, `md`, `mw`, `mdio`, `efuse`, `gpio`,
`imginfo`, `iminfo`, `loadb`, `loadx`, `loady` and `reset` [consensus][TEARDOWN][T98]. It has
no `reboot` command [reported][T2298].

A key pressed before the `Hit any key to stop autoboot` line hung the reference unit's vendor
U-Boot twice, after it printed `usxgmii_pcs_int en 1`. Only a power cycle recovered it
[measured, 2026-12-04, AXON 2.5][STOCKLOG]. Wait for the countdown before pressing a key.

The reference unit's AXON 2.5 also lists `crc32`, `cmp`, `cp`, `mm`, `nm`, `mtd`, `mtdparts`,
`fdt`, `go`, `ping`, `source` and `loads`. It adds two vendor commands, `fip_test` and
`sr_test`. It lists no `tftpput`, `sha1sum`, `hash` or `nand`
[measured, 2026-12-04, AXON 2.5][STOCKLOG]. Built with SHA-256, `hash`, `sha1sum` or the
`crc32 -v` check, U-Boot 2014.04 prints a checksum as `crc32 for <start> ... <end> ==> <crc>`.
Built with none of them, it prints `CRC32 for` [source][UBOOT2014]. The form the vendor
U-Boot prints is unrecorded, so a parser of its `crc32` output accepts both.

`flash` takes `init`, `erase`, `read`, `write`, `dumpbmt` and `imgread` [reported][T98]. Its
offsets are logical: the vendor driver passes each block through its bad-block tables, as the
stock kernel does (see [skipped blocks](#skipped-blocks)) [source][NANDDRV]. Each command
takes the flash offset first [measured, 2026-12-04, AXON 2.5][INSTALLLOG][BMTREAD]:

| Command | It prints |
|---|---|
| `flash read <offset> <length> <address>` | `read: src=<offset>, len=<length>, dst=<address>` |
| `flash write <offset> <length> <address>` | `write: src=<address>, len=<length>, dst=<offset>`, then a row of dots |
| `flash erase <offset> <length>` | `erase: addr=<offset>, len=<length>` |

`flash write` programs pages without erasing them, so a write follows a `flash erase` of the
same range [source][NANDDRV]. When a page fails to program, the driver prints
`write fail at page: <n>`, moves the block's data to a pool block, and prints
`Update BMT success` or `Update BMT fail` [source][NANDDRV]. A read can retire a block too
(see [reads that retire a block](#reads-that-retire-a-block)).

### Image verification

The vendor U-Boot offers two load paths, and only the first verifies a signature. The vendor
U-Boot carries no certificate or RSA code of its own. It reaches BL31 for that path through a
single secure-monitor call, so the check runs in BL31, not in U-Boot [source][SDR],
[measured, 2026-12-05][DUMP2].

| Path | Verified by | On failure |
|---|---|---|
| `flash imgread 2048; bootm` | BL31, against a SHA-512 root-key digest in eFuse | `verify kernel:... error`, `Verify image fail`, or `BL31: Failed to verify image id 5` |
| `flash read <off> <len> $loadaddr; bootm` | `bootm`, from the FIT's own SHA-1 hashes | `Bad hash in FIT image!` |

The stock `bootcmd` is `flash imgread 2048;bootm`, so a stock boot takes the first path
[reported][TEARDOWN]. The forum reports those failure messages [consensus][T100][T153][T3886].
The chainloader boots by the second path [source][CHAINLOADER].

The vendor U-Boot rejects a FIT hash algorithm it does not know, so a FIT for it carries SHA-1
hashes only [source][SDR]. It prints `Unexpected image` and `Verify image!!!` over a TFTP load,
which are harmless [reported][T3621].

AXON 1.6 passes its environment to the kernel as boot arguments, including
`root=/dev/mtdblock4`. AXON 2.0 passes none [consensus][T189][T201]. The reference unit's
AXON 2.5 passes them again. Its kernel command line carries the environment's
`root=/dev/mtdblock4 ro` and SerDes variables, and a `tclinux_info` list that the
environment lacks [measured, 2026-12-04, AXON 2.5][STOCKLOG].

### The firmware image container

The `tclinux.bin` image is a Firmware Image Package, the same container the bootloader uses. Its
table of contents opens with the name `0xAA64_0001`, and lists three X.509 certificates and one
firmware entry [measured, 2026-12-05][DUMP2]. The firmware entry holds a 256-byte header, then
the kernel-and-rootfs FIT [measured, 2026-12-05][DUMP][DUMP2].

```
tclinux.bin (FIP)
  ToC header             name 0xAA640001
  3 X.509 certificates   the upgrade handler ignores these
  firmware entry
    HDR2 header          256 bytes
    FIT                  kernel and rootfs
```

The 256-byte header begins with `HDR2`. Both reference units carry the same fields
[measured, 2026-12-05][DUMP][DUMP2]:

| Bytes | `HDR2` field |
|---|---|
| 0 to 3 | `HDR2` |
| 4 to 7 | Header length, `0x100`, little-endian |
| 8 to 11 | Payload length, little-endian: `0x100` plus the FIT size |
| 12 to 15 | FIT checksum, little-endian |
| 16 on | Firmware version, a NUL-terminated string |

The checksum is a standard CRC-32 of the FIT, the bytes after the header, with the algorithm's
final inversion left off:

```
checksum = crc32(fit) ^ 0xffffffff        # crc32: the standard reflected CRC-32
```

The vendor U-Boot's upgrade handler finds the firmware entry by its table-of-contents
identifier and checks the `HDR2` magic. It never reads the certificate entries, and the vendor
U-Boot has no code to parse them [measured, 2026-12-05][DUMP2]. A wrong magic prints
`read trx magic error`.

It then authenticates the image through BL31, by one secure-monitor call, the same signature
check as the stock boot path [measured, 2026-12-05][DUMP2]. On the W25N04KV unit, an unsigned
but well-formed image was refused here with `BL31: Failed to verify image id 5`
[measured, 2026-12-05][STOCKLOG2]. That came before any checksum or write.

Only a signed image reaches the checksum. A wrong checksum prints `crc check error`, and a pass
prints `CRC check success, start imageUpgrade`, after which the handler erases and writes the
slot [measured, 2026-12-05][DUMP2]. The checksum is an integrity check, not a substitute for
the [signature](#image-verification).

> [!CAUTION]
> The same handler has a one-time eFuse key-programming path, reached by an upload named
> `ecntefuse_4096_sha512_aes256.bin`. It drives BL31 through the secure-monitor call and burns
> fuses, which cannot be undone [measured, 2026-12-05][DUMP2]. Do not send a file by that name.

### Environment

The environment is 16 KiB, in the `uenv` partition [reported][TEARDOWN]. These variables bear on
a port [consensus][TEARDOWN][T334][T3941]:

| Variable | Stock value | Meaning |
|---|---|---|
| `bootcmd` | `flash imgread 2048;bootm` | Verified boot of the slot `bootflag` selects |
| `bootflag` | 0 or 1 | Firmware slot: 0 is `tclinux`, 1 is `tclinux_slave` |
| `bootdelay` | 4 | Seconds before autoboot |
| `loadaddr` | `0x8180_0000` | Default load address |
| `fdt_high` | `0xac00_0000` | Ceiling for the relocated tree |
| `bootfile` | `tclinux.bin` | TFTP file name |
| `fw_port` | 0 | The Ethernet port U-Boot uses |
| `serdes_pon`, `serdes_ethernet` | `23`, `11` | SerDes modes for the `wan` and `lan2` paths |
| `serdes_usb1`, `serdes_usb2` | `00`, `01` | SerDes modes for the USB PHYs. `01` gives USB1's lane to PCIe |
| `board`, `product_name`, `vendor_name` | `an7581_evb`, `xPON ONU`, `ECONET Technologies Corp.` | Reference-board names |

`serdes_ethernet=11` puts `lan2`'s path in USXGMII mode, and `12` in HSGMII mode
[reported][T3276].

### Networking

The vendor U-Boot's Ethernet driver is `ecnt_eth`. It reaches the network through the internal
switch's ports, which are `lan3` and `lan4` [consensus][T2736][T3365][B4]. It does not
bring up either 10G port on HW2.1 [reported][T3364].

It offers two TFTP modes:

- **Client:** `tftpboot <address> <file>` fetches from the host the environment's `serverip`
  names.
- **Server:** with no file named, it listens for a client to send `tclinux.bin` to the
  environment's `ipaddr` [consensus][T98][T174]. On the second unit it answered and
  acknowledged a `tclinux.bin` write-request within the autoboot window at power-on, with no
  console action [measured, 2026-12-05][STOCKLOG2].

The client gives up after ten timeouts, and its CPU port inherits a 5 Mb/s egress rate
limit from the switch [reported][SDR].

> [!CAUTION]
> **Start a `tftpboot` within a few seconds of interrupting autoboot.** Started later, or after
> other commands, the transfer stalls at `Loading: T T T` [consensus][T345][T699][T2298].
> Starting over from a reset clears it.

In server mode it negotiates no block-size option and re-acknowledges within about 2 ms, so a
client must answer each 512-byte block at once [measured, 2026-12-05][STOCKLOG2]. A large
transfer is unreliable in either direction, and the `ecnt_eth` driver can fault under one
[measured, 2026-12-05][STOCKLOG2].

## The vendor bad-block area

The vendor U-Boot keeps a bad-block table and a pool of replacement blocks at the end of the
flash. OpenWrt's Linux knows nothing of either [source][CHAINLOADER], [reported][T3039]. The
stock kernel runs the same table code, and prints the same pool size
[measured, 2026-12-04, 5.4.55][STOCKLOG]. The area has three parts:

- **Pool:** 250 erase blocks of 128 KiB on the W25N04KV, `0x1e0c_0000` to the end of flash.
  The vendor U-Boot prints `bmt pool size: 250` and `BMT & BBT Init Success`
  [consensus][T143][T2743][SDR]. On the reference unit's W25N04LV it prints
  `bmt pool size: 163`: 163 blocks of 256 KiB, `0x1d74_0000` to the end
  [measured, 2026-12-04, AXON 2.5][STOCKLOG][BMTREAD].
- **Tables:** the pool's first good block holds `RAWB`, the list of factory-bad blocks. Its
  last good block holds `BMT`, the list of blocks retired into the pool [source][NANDDRV],
  [reported][T3039][T3514]. Their formats are under [table formats](#table-formats).
- **Rewrite:** finding no valid `RAWB` in the pool at boot, the vendor U-Boot erases the
  pool and writes a new table [reported][T3039][T3086], [source][NANDDRV].

On a unit with no bad block, the stock partitions end at `0x1be0_0000`, and nothing stock
stores lies in the 66 MiB above it [consensus][T573][T3332][SDR]. Each bad block below that
point moves the end up one block (see [skipped blocks](#skipped-blocks)).

The vendor driver sizes the pool as it starts. It counts good blocks down from the last block
until the count reaches 8% of the flash's blocks. The pool is every block it passed
[source][NANDDRV]. A pool over an eighth of the flash stops it from starting, and it caps the
pool at 250 blocks [source][NANDDRV], [reported][T3086]. A W25N04KV's pool is therefore 250
blocks. With its top 163 blocks good, a W25N04LV's pool is 163, and one larger for each bad
block among them.

> [!CAUTION]
> **Keep every partition the vendor U-Boot does not own below `0x1be0_0000`.** Data in the
> pool is erased by the next boot that finds no valid table there [reported][T3039]. OpenWrt
> reserves all 66 MiB from `0x1be0_0000`: 528 blocks of 128 KiB, or 264 of 256 KiB
> [source][DTS].

### Table formats

Both tables start at byte 0 of page 0 of their block, in the page's data. The driver finds
`RAWB` by scanning up from the pool's first block, and `BMT` by scanning down from the last.
Each scan passes over a block whose OOB byte 0 or 1 is not `ff`. It takes the first block
whose page carries the signature and a valid checksum [source][NANDDRV].

| Bytes | `RAWB` field |
|---|---|
| 0 to 3 | `RAWB` |
| 4 to 7 | Checksum, little-endian: the 16-bit sum of bytes 8 and 9 and bytes 12 to 511 |
| 8 | Version, 1 |
| 9 | The count of factory-bad blocks, at most 250 |
| 10, 11 | Reserved, `ff` |
| 12 to 511 | 250 block numbers, 16-bit little-endian, ascending. Unused entries are 0 |

Sources: [source][NANDDRV]. The page is `ff` from byte 512. A unit with no factory-bad block
reads `01 00 00 00 01 00` from byte 4: checksum 1, version 1, count 0
[consensus][T3039][T3514].

| Bytes | `BMT` field |
|---|---|
| 0 to 2 | `BMT` |
| 3 | Version, 1 |
| 4 | A count version 1 never fills: `ff` |
| 5 | The count of entries in use |
| 6 | Checksum: the 8-bit sum of bytes 3 and 5 and every entry's bytes |
| 7 to 19 | Reserved, `ff` |
| 20 on | One 4-byte entry per pool block: the retired block, then its pool block, each a 16-bit little-endian number |

Sources: [source][NANDDRV]. The table ends after one entry per pool block, and the page is
`ff` from there. That is byte 1020 on a W25N04KV [reported][T3084], and byte 672 on the
reference unit's W25N04LV [measured, 2026-12-04][BMTREAD]. A retired block's number is
physical, after the `RAWB` shift [source][NANDDRV].

### The reference unit's table

| Block | Offset | Contents |
|---|---|---|
| 1885, the pool's first | `0x1d74_0000` | `RAWB`, then `06 00 00 00`, `01 01 ff ff` and `00 04`. Zeros to byte 511, then `ff` |
| 2047, the last | `0x1ffc_0000` | `BMT`, then `01 ff 00 01`, and `ff` to byte 19. Zeros to byte 671, then `ff` |

Sources: [measured, 2026-12-04][BMTREAD][DUMP]. `RAWB` counts one factory-bad block, and its
first entry, bytes 12 and 13, names block 1024. Its checksum, 6, is the version and the count
plus the entry's bytes `00` and `04`. `BMT` carries 163 entries, one per pool block, and none
is in use. Every other block in the area OpenWrt reserves was erased, apart from block 1784
(see below) [measured, 2026-12-04][DUMP].

### Skipped blocks

The vendor driver skips each block `RAWB` lists, and remaps none of them. Block 0 is never
listed. Each listed block moves every later logical block up one physical block, and the
layers above see no bad block [source][NANDDRV], [measured, 2026-12-04][DUMP]. On the
reference unit:

- The stock kernel's UBI reports `bad PEBs: 0` on `system`, and `nanddump` reports no bad
  block in any stock partition [measured, 2026-12-04, 5.4.55][STOCKLOG][DUMP].
- The stock kernel also logs `BMT v1.bad count:0` and `total 0 mapping`
  [measured, 2026-12-04, 5.4.55][STOCKLOG]. Both come from `BMT`: the first is its own pool
  count, which version 1 never fills, and the second its entries in use. Neither counts the
  blocks `RAWB` lists [source][NANDDRV].
- OpenWrt reads the NAND without the table. There, `ubiformat` reports eraseblock 996 of
  `ubi` bad: physical block 1024, at `0x1000_0000`, the block `RAWB` lists
  [measured, 2026-12-04, 6.18.55][INSTALLLOG].
- OpenWrt's raw read of block 1784, `0x1be0_0000`, matches the last block of the stock
  kernel's `system` dump byte for byte [measured, 2026-12-04][DUMP]. The stock `system`
  partition thus ends one block above its nominal end. Its data from `0x1000_0000` on,
  `0x7a0_0000` into the partition, sits one block higher than its offset [source][NANDDRV].

The bad block's position marks no boundary inside the part. The W25N04LV has one die and no
plane address bits [source][LVDS]. Block 1024 is the first whose page address needs bit 16.
The vendor driver and OpenWrt address past that bit alike: OpenWrt's read of block 1784
matches the stock kernel's [measured, 2026-12-04][DUMP]. Whether the position recurs needs a
second unit.

OpenWrt's tree marks `reserved_bmt` read-only and binds no bad-block driver to the NAND
[source][DTS][DTSI]. Linux therefore neither reads nor writes the vendor table.

> [!CAUTION]
> **Read `RAWB` before installing OpenWrt.** A factory-bad block below `0x70_0000` moves every
> vendor offset above it up one block [source][NANDDRV]. The 1 MiB the vendor U-Boot writes
> at `0x60_0000` then ends inside OpenWrt's `ubi`, which the installer formats [inferred].
> Only the write's padding moves there: the chainloader's image fills about its first 300 KiB
> [measured, 2026-12-04][INSTALLLOG], [inferred]. The vendor U-Boot's read of the same 1 MiB
> at every boot still reaches `ubi`'s first block (see
> [reads that retire a block](#reads-that-retire-a-block)) [inferred]. The published layout
> assumes no such block [inferred].

### The logical end

The vendor's logical flash is the blocks below the pool, less one for each block `RAWB`
lists. On the reference unit that is 1884 blocks, ending at `0x1d70_0000` [source][NANDDRV].
An offset at or past that end skips no block, so it reaches the physical block of the same
number [source][NANDDRV]. The reference unit's `flash read 0x1d740000` returned `RAWB` from
physical block 1885 [measured, 2026-12-04, AXON 2.5][BMTREAD]. On a unit with a factory-bad
block, the last logical block and the first block past the end reach the same physical block
[source][NANDDRV].

> [!CAUTION]
> **Keep the vendor U-Boot's `flash erase` and `flash write` below the logical end.** Past it
> they reach the pool, and with it `RAWB` and `BMT` [source][NANDDRV].

### Reads that retire a block

The vendor driver checks every page's ECC status as it reads. At the chip's threshold it
prints `ECC exceeded threshold` and `read fail at page: <n>` [source][NANDDRV]. It then maps
the block to an empty pool block and enters it in `BMT`. It erases the original block and
writes a bad mark into its first page's spare area. It copies nothing [source][NANDDRV].

The page that crossed the threshold comes back intact. The driver maps each page as it reads
it. Every later page of that logical block then comes from the empty pool block, even within
the same read. The block's other data is gone from the flash [source][NANDDRV].

The driver sets the threshold, and prints `Set ECC threshold`, only for a part whose table
entry turns the check on. The retire path needs the same entry and the same build
[source][NANDDRV]. The reference unit's vendor U-Boot and stock kernel both print
`Set ECC threshold = 0x60`, so both apply the check to its W25N04LV
[measured, 2026-12-04][STOCKLOG], [source][NANDDRV]. The stock kernel carries the retire
path's messages [measured, 2026-12-04][DUMP]. The driver source lists the W25N04KV and not
the W25N04LV. Its W25N04KV entry sets the same threshold value, `0x60` [source][NANDDRV].

Under OpenWrt the vendor U-Boot still reads the chainloader through this driver at every
boot. Its boot command is `flash read 0x600000 0x100000 $loadaddr; bootm`
[measured, 2026-12-04, AXON 2.5][INSTALLLOG]. A read at the threshold in the image's blocks
erases one of them [source][NANDDRV]. Where the image runs past the page that crossed the
threshold, the chainloader fails its hash check at that boot and at every later one. Recovery
then needs the console, to rewrite the chainloader (see [recovery paths](#recovery-paths))
[inferred].

> [!CAUTION]
> **Stop a stock read at the first `exceeded threshold`, `read fail at page` or `Update BMT`
> line.** The driver has already erased the block holding that page. The read's output keeps
> that page and the block's pages before it, and nothing else of the block survives. Each
> further read at the threshold erases another block [source][NANDDRV].

## Stock flash layout

The stock kernel's partition string is
`2m[bootloader],2m[uenv],2m[dsd],64m[tclinux],64m[tclinux_slave],312m[system]`
[source][SDR], [reported][TEARDOWN]:

| Partition | Start | End | Size | Contents |
|---|---|---|---|---|
| `bootloader` | `0x0` | `0x20_0000` | 2 MiB | `tcboot.bin`: BL2, BL31, vendor U-Boot |
| `uenv` | `0x20_0000` | `0x40_0000` | 2 MiB | The vendor U-Boot's environment |
| `dsd` | `0x40_0000` | `0x60_0000` | 2 MiB | Factory data: see below |
| `tclinux` | `0x60_0000` | `0x460_0000` | 64 MiB | Firmware slot 0, a FIT |
| `tclinux_slave` | `0x460_0000` | `0x860_0000` | 64 MiB | Firmware slot 1, a FIT |
| `system` | `0x860_0000` | `0x1be0_0000` | 312 MiB | UBI: configuration, logs, overlay |
| (none) | `0x1be0_0000` | `0x2000_0000` | 66 MiB | The vendor bad-block area |

Each firmware slot holds a FIT of an LZMA kernel loaded at `0x8008_8000`, its tree and a
rootfs, each hashed with SHA-1 [consensus][TEARDOWN][T159]. The HW2.1 board uses the same
partitions [consensus][T3332][T3334][GH10].

The reference unit's stock kernel adds detail [measured, 2026-12-04, 5.4.55][STOCKLOG][DUMP]:

- **Slots:** each slot starts with a 0x2100-byte vendor header, then the FIT. The first value
  of `tclinux_info`, `0x2a2_5397`, is the FIT's size, so the image spans `0x2a2_7497` bytes.
  Both slots held the same image over that span.
- **MTD numbers:** the kernel registers ten partitions. Besides the six above, it adds a
  `kernel` and a `rootfs` view inside each slot, sized from the `tclinux_info` list on its
  command line. The numbering runs mtd0 `bootloader`, mtd1 `uenv`, mtd2 `dsd`, mtd3 `kernel`,
  mtd4 `rootfs`, mtd5 `tclinux`, mtd6 `kernel_slave`, mtd7 `rootfs_slave`, mtd8
  `tclinux_slave` and mtd9 `system`. The views are read-only, because their bounds miss the
  erase blocks.
- **Slot 1's views:** they spanned 0x2100 and 0x1_0000 bytes, though slot 1 held a whole
  image.
- **Bad blocks:** each partition's offsets are logical. On a unit with a bad block, a
  partition's data past that block sits one block higher (see
  [skipped blocks](#skipped-blocks)).

### Reading the stock flash

The stock firmware offers OpenWrt's failsafe mode on the console. About 37 s into the boot it
prints `Press the [f] key and hit [enter] to enter failsafe mode`, and `f` gives a root shell
[measured, 2026-12-04, 5.4.55][DUMPLOG]. The shell carries `nanddump`, which reads each stock
partition through the vendor table (see [skipped blocks](#skipped-blocks)). Each read can
retire a block (see [reads that retire a block](#reads-that-retire-a-block)). Two traps follow
[measured, 2026-12-04, 5.4.55][DUMPLOG]:

- **Address:** failsafe puts its address on `eth0`, and a host on a 1G port gets no ARP reply.
  Moved to `eth0.1`, the address answers.
- **TFTP:** BusyBox v1.33.1's `tftp` takes no `-b` option, so it sends 512-byte blocks.
  Without block-number rollover, 512-byte blocks carry at most 32 MiB [inferred]. Split a
  larger dump before sending it.

### Factory data

`dsd` holds the unit's identity and calibration [source][INSTALLER][SDR]:

| Offset | Length | Contents |
|---|---|---|
| `0x40_0000` | `0x1000` | Key-value strings: `wan_mac`, `lan_mac`, `fan_id`, `serial_number`, and the stock credentials `admin_username` and `admin_password` (see [the stock firmware on the network](#the-stock-firmware-on-the-network)) |
| `0x40_1000` | | Certificates (DER) |
| `0x40_5000` | `0x1e00` | The MT7996 calibration EEPROM. It starts with the chip ID, `90 79` |

The installer searches for the EEPROM one erase block at a time, up to four blocks from
`0x40_5000`, by its first two bytes [source][INSTALLER][INSTALLER2]. On the reference unit it
found the EEPROM at `0x40_5000` [measured, 2026-12-04][INSTALLLOG].

> [!CAUTION]
> **Keep a copy of the first 6 MiB of every unit.** `dsd` is unique to the unit: its MACs,
> serial and Wi-Fi calibration exist nowhere else. OpenWrt maps it read-only as `vendor`,
> so a dump from OpenWrt is a complete copy [source][DTS]. On the reference unit, OpenWrt's
> read of `vendor` matched the stock kernel's dumps of `bootloader` and `dsd` byte for byte
> [measured, 2026-12-04][DUMP].

## The stock firmware on the network

The stock firmware is an ISP gateway that activates against its provider. Before activation it
hunts for an upstream rather than serving a LAN. The facts here come from a second HW2.1 unit
on stock firmware, scanned on 2026-12-05 [measured, 2026-12-05, 5.4.55][NETSCAN].

### Default configuration

The stock `/etc/config/network` places the switch VLANs and the WAN MAC (`eth0.1`, `eth0.2`,
`eth0.8` and `ae_wan`) in one bridge. The bridge is a DHCP client, with STP on and no static
address [source][STOCKCFG]. So an unactivated unit on any 1G port sends DHCP and PPPoE
discovery and answers nothing. It holds no address and runs no DHCP server, so a host on the
port gets no lease and no ARP reply [measured, 2026-12-05, 5.4.55][NETSCAN]. Failsafe shows the
same `eth0`-versus-`eth0.N` split (see [reading the stock flash](#reading-the-stock-flash)):
the switch ports reach the bridge, not bare `eth0`.

### Reaching it

A host on a 1G port that runs a DHCP server leases the unit an address, and it then answers
there. On that address it carries these services [measured, 2026-12-05, 5.4.55][NETSCAN]:

| Port | Service |
|---|---|
| 53/tcp, 53/udp | DNS resolver |
| 80/tcp | HTTP, a redirect to 443 |
| 443/tcp | HTTPS admin, `lighttpd` |
| 5000/tcp, 1900/udp | UPnP IGDv2 (`MiniUPnP`), with SSDP |
| 5351/udp | NAT-PMP |

It runs no SSH and no Telnet, and nothing listens on 7547 [measured, 2026-12-05, 5.4.55][NETSCAN].
The TR-069 client dials out. It does not accept connections [inferred].

### The admin interface

`lighttpd` redirects every path to a login page. On an unactivated unit that page returns 404
[measured, 2026-12-05, 5.4.55][NETSCAN]. Its files install during onboarding [inferred]. The
certificate is DigiCert-issued, for the provider's Quantum Fiber and CenturyLink management
names, valid through 2025-10-14 [measured, 2026-12-05, 5.4.55][NETSCAN].

The login takes `dsd`'s `admin_username`, which reads `admin`, and a per-unit `admin_password`.
There is no shared default (see [factory data](#factory-data)) [measured, 2026-12-04][DUMP].
The UPnP device description names the maker Axon Networks and the model `W1700K`
[measured, 2026-12-05, 5.4.55][NETSCAN]. The vendor bootloader's `AXON` name is the same maker
[inferred].

On reaching an upstream the unit resolves the provider's NTP hosts and an Axon Networks
onboarding service [measured, 2026-12-05, 5.4.55][NETSCAN].

> [!CAUTION]
> **Keep a stock unit off the internet while porting.** On reaching an upstream it syncs time,
> contacts the onboarding service, provisions itself, and can update its firmware. An update
> can replace the vendor bootloader a port relies on (see [versions](#versions)). Lease it an
> address on an isolated segment with no route onward.

## OpenWrt flash layout

OpenWrt's layout keeps the vendor area and the bad-block area, and holds everything of its
own in one UBI device [source][DTS]:

| Partition | Start | End | Size | Linux access |
|---|---|---|---|---|
| `vendor` | `0x0` | `0x60_0000` | 6 MiB | Read-only |
| `chainloader` | `0x60_0000` | `0x70_0000` | 1 MiB | Read-only |
| `ubi` | `0x70_0000` | `0x1be0_0000` | 439 MiB: 3512 blocks of 128 KiB, or 1756 of 256 KiB | UBI |
| `reserved_bmt` | `0x1be0_0000` | `0x2000_0000` | 66 MiB: 528 blocks of 128 KiB, or 264 of 256 KiB | Read-only |

The chainloader overwrites the first 1 MiB of stock slot 0. UBI covers the rest of both stock
slots and the stock `system` partition. OpenWrt's offsets are physical, so UBI meets each bad
block itself. On the reference unit it reports 1755 good blocks, 1 bad, and 39 held back for
bad-block handling [measured, 2026-12-04, 6.18.64][INSTALLLOG].

The installer creates these UBI volumes [source][INSTALLER], [consensus][T4037][T3311]:

| Index | Volume | Contents |
|---|---|---|
| 0 | `ubootenv` | The chainloader's environment, one LEB of 126,976 bytes |
| 1 | `ubootenv2` | Its redundant copy |
| 2 | `factory` | Static, 64 KiB: the calibration and identity, rebuilt from `dsd` |
| 3 | `recovery` | An OpenWrt initramfs FIT |
| 4 | `fit` | The OpenWrt FIT: kernel, tree and squashfs |
| 5 | `rootfs_data` | The overlay, created on first boot: about 380 MiB |

Sysupgrade adds one volume. OpenWrt main's `sysupgrade` creates `provisioning` by default, and
gives it the highest volume ID so the kernel and root volumes keep theirs. `-P` asks for it,
and `--no-provisioning` skips it [source][SYSUPGRADE]. On the reference unit, the first
sysupgrade created `provisioning` as volume 127, one LEB. `rootfs_data` then spanned
1604 LEBs, 388.4 MiB [measured, 2026-12-04, 6.18.55][INSTALLLOG][PROBE].

The `factory` volume's layout [source][INSTALLER][DTS]:

| Offset | Contents |
|---|---|
| `0x0` | The MT7996 EEPROM, `0x1e00` bytes |
| `0x5000` | `wan_mac`, 6 bytes |
| `0x6000` | `lan_mac`, 6 bytes, the base for the other addresses |
| `0x7000` | `fan_id`, ASCII |
| `0x8000` | `serial_number`, ASCII |

Linux mounts the root from the `fit` volume: `ubi.block=0,fit root=/dev/fit0`, with the console
on ttyS0 [source][DTS]. Sysupgrade writes the new FIT into `fit` [source][BASEFILES].

On the W1700K, sysupgrade never writes `factory`, so only the installer builds that volume. The
XR1710G's sysupgrade, by contrast, rebuilds a missing or invalid `factory` from the vendor
partition before it writes the firmware [source][BASEFILES].

### Layout versions

OpenWrt's image carries `DEVICE_COMPAT_VERSION := 2.0` for this layout [source][IMAGE]. An
earlier layout, 1.0, ran UBI to `0x1fe0_0000` and reserved only the last 2 MiB
[consensus][T3014][T3696][B77]. Under it the vendor U-Boot's table rewrite landed inside UBI,
and about 3% of sysupgrades left a corrupt FIT [reported][T2754][T3039]. The two layouts
interact as follows:

- **Moving between layouts:** sysupgrade refuses an image whose compat version differs. Its
  message begins "Partition table has been changed to cooperate with the vendor bootloader"
  [source][IMAGE], [reported][T3907]. A unit moves by rewriting the chainloader and running the installer.
- **Telling them apart:** the chainloader's tree carries its `reserved_bmt` node.
  `strings /dev/mtd1 | grep reserved_bmt` prints `reserved_bmt@1be00000` on 2.0 and
  `reserved_bmt@1fe00000` on 1.0 [consensus][T3846][T3696].
- **Configuration backups:** a 1.0 backup restored on 2.0 needs
  `uci set system.@system[0].compat_version="2.0"` [consensus][T3145][T3147][T3381].

## The chainloader

The chainloader is mainline U-Boot with an `an7581_w1700k` board, built by OpenWrt as
`openwrt-airoha-an7581-gemtek_w1700k-ubi-chainload-uboot.itb` [source][CHAINLOADER][IMAGE].
It is a FIT whose configuration `conf-uboot` holds an LZMA U-Boot loaded at `0x8020_0000`
[consensus][T3498][T2743]. The vendor U-Boot runs it from this boot command:

```
bootcmd=flash read 0x600000 0x100000 $loadaddr; bootm
```

The vendor U-Boot prints `read: src=0x600000, len=0x100000, dst=0x81800000` and boots the
FIT [consensus][T3498][T2743]. Earlier in every boot, just after its bad-block table loads,
it prints `FDT_MAGIC or IH_MAGIC check fail.` and `Parse main image fail.`, and the boot goes
on [measured, 2026-12-04, AXON 2.5][INSTALLLOG]. The vendor U-Boot parses slot 0 at start-up
whatever `bootcmd` says, and slot 0 now starts with the chainloader instead of a vendor
header [inferred].

| Property | Value |
|---|---|
| Versions seen | 2026.01-OpenWrt (r33314 to r34770), 2026.07-OpenWrt (r35591, r37392) |
| Environment | Redundant, in UBI volumes `ubootenv` and `ubootenv2` |
| Network | GDM1 only: the switch ports `lan3` and `lan4`, with a random MAC |
| Load addresses | `loadaddr=0x8180_0000`, `initaddr=0x8900_0000` |

Sources: [source][CHAINLOADER], [consensus][T3014][T3498][B372][B373].

Its `bootcmd` attaches `ubi`, then boots `fit` with the red LED lit. If that fails it boots
`recovery` with the blue LED lit [source][CHAINLOADER]. Its boot menu offers the same two,
plus a TFTP boot of a recovery image, a TFTP boot of the installer, and a reset. The
2026.04.25 build adds a reset-button trigger for recovery [reported][T2910].

The chainloader has no `tftpput` [consensus][T3014][T3039]. Its `saveenv` fails until the
installer has created the environment volumes [reported][T3515].

Its tree declares 8 GiB of memory with a usable range of 2 GiB from `0x8020_0000`, and keeps
`0x8000_0000` to `0x8020_0000` for BL31 [source][CHAINLOADER]. It prints `DRAM: 8 GiB (total
2 GiB)` [reported][T3498], [measured, 2026-12-04, u-boot 2026.07][INSTALLLOG].

A chainloader has to know the NAND part. OpenWrt main's chainloader knows only the
W25N04KV (see [OpenWrt status](openwrt-status.md#builds)). The `ubi2-installer-beta`
release's chainloader, `2026.07-OpenWrt-r37392`, reads the reference unit's W25N04LV. It
prints `Winbond SPI NAND was found.` and
`512 MiB, block size: 256 KiB, page size: 4096, OOB size: 256`
[measured, 2026-12-04, u-boot 2026.07][INSTALLLOG].

### KASLR

OpenWrt's AN7581 kernel is relocatable and randomizes its base address (KASLR) from
2026-11-04 [source][KCONFIG][KASLRPR]. It takes the random offset from `/chosen/kaslr-seed`
in the tree it boots with. A chainloader built from 2026-11-04 on reads a seed from the SoC's
[TRNG](../system-reference.md#trng) and writes it there [source][CHAINLOADER][KASLRPR].

A kernel that finds no seed runs without KASLR. The reference unit's chainloader, built on
2026-10-18, passes none. Its kernel logged `KASLR disabled due to lack of seed`
[measured, 2026-12-04, 6.18.64][INSTALLLOG][PROBE].

Sysupgrade writes only the `fit` volume [source][BASEFILES]. A unit therefore keeps the
chainloader it was installed with, and gains KASLR only once `chainloader` is rewritten.
Linux maps that partition read-only [source][DTS]. One poster rewrote it from a running
system through the `mtd-rw` module, and the next boot ran with KASLR [reported][T4131][T4133]:

```
apk add kmod-mtd-rw
insmod mtd-rw.ko i_want_a_brick=1
mtd -r write ./openwrt-airoha-an7581-gemtek_w1700k-ubi-chainload-uboot.itb /dev/mtd1
```

> [!CAUTION]
> **Write only a chainloader that reads the unit's NAND.** OpenWrt main's chainloader does not
> read the W25N04LV (see [the chainloader](#the-chainloader)). A chainloader that cannot read
> the NAND, or a write cut short, leaves only the console's [recovery paths](#recovery-paths)
> [inferred]. A factory-bad block below `0x60_0000` also puts the vendor U-Boot's read one
> block above Linux's `mtd1` (see [skipped blocks](#skipped-blocks)) [inferred].

## The installer

The community installer is an OpenWrt initramfs that builds the OpenWrt layout from a stock or
OpenWrt unit [source][INSTALLER]. The chainloader's menu boots it over TFTP. It runs:

1. Reads the EEPROM and the `dsd` strings from raw flash. It checks them before it formats
   anything. hurrian's releases identify the model by the serial number's prefix
   [source][INSTALLER]. `ubi2-installer-beta` checks only that the EEPROM starts `90 79`,
   that `wan_mac`, `lan_mac`, `fan_id` and `serial_number` exist, and that both MACs parse
   [source][INSTALLER2].
2. If a UBI device already attaches, asks `Existing UBI layout detected. Proceed and
   overwrite? (yes/no)`. Only `yes` proceeds. It asked on the reference unit, fresh from
   stock [measured, 2026-12-04][INSTALLLOG]. The stock `system` UBI lies inside OpenWrt's
   `ubi` partition [inferred].
3. Builds the 64 KiB `factory` blob.
4. Runs `ubiformat` on the `ubi` partition, and creates the volumes in the table above.
5. Writes its bundled recovery image to `recovery`, and its bundled sysupgrade image to `fit`
   through `nand_upgrade_fit`. Then it reboots.

| Release | Flash parts | Layout |
|---|---|---|
| hurrian/w1700k-ubi-installer `2026.04.07` and older | W25N04KV | 1.0 |
| hurrian/w1700k-ubi-installer `2026.04.25` | W25N04KV | 2.0 |
| w1700k/ubi2-installer `ubi2-installer-beta` (2026-10-18) | W25N04KV, W25N04LV | 2.0 |

Sources: [consensus][T3153][T3305][B512]. `ubi2-installer-beta` bundles a `ubi2` build of
2026-10-17 [source][INSTALLER2]. On the reference unit's W25N04LV, its chainloader, installer
and bundled build all ran, on Linux 6.18.55 [measured, 2026-12-04][INSTALLLOG].

The installer fails intermittently with `ubidetach: error!: cannot detach "/dev/mtd2" error 16`
or `Volume fit not found!`. A second run passes [consensus][T2447][T2451][T2399].

## Recovery paths

Every path below starts at the console. Each works while `vendor` is intact, and nothing in
OpenWrt writes it.

| Damage | Path |
|---|---|
| `fit` | The chainloader falls back to `recovery`, or its menu boots `recovery`. Sysupgrade from there |
| `ubi` | The chainloader's menu boots the installer over TFTP |
| `chainloader` | Interrupt the vendor U-Boot and rewrite `0x60_0000` |
| `vendor` | The boot ROM's XMODEM loader. It accepts a BL2 signed with the fused key only |

Holding GPIO0, the reset button, low at power-on starts the boot ROM's XMODEM loader
[reported][T511][T565]. The AN7581's [boot security](../system-reference.md#boot-security)
states what the loader accepts. The proprietary BL2 then offers to write the upload over the
first 512 KiB of flash [reported][T565].

A unit with no console output at all was brought to the chainloader menu in RAM through that
loader. It did not survive a power cycle [reported][T3681][T3687][T3703].

A unit returns to stock by rewriting a vendor image from `0x60_0000` and restoring
`bootcmd=flash imgread 2048; bootm` [consensus][T163][T1673][T3326]. The vendor U-Boot's
`tftpboot` loads at most about 10 MiB in one transfer, so the image goes over in 10 MiB parts
[reported][T163][T596].

Write a stock image back through the vendor U-Boot's `flash write`, whose offsets pass
through the bad-block table. Written raw from Linux, a partition's data past a bad block lands
one block below where the vendor layer reads it (see [skipped blocks](#skipped-blocks))
[source][NANDDRV].

## Sources

Citation keys:

- `[DTS]`: OpenWrt `target/linux/airoha/dts/an7581-w1700k-ubi.dts` and
  `an7581-gemtek-common.dtsi`, main branch at commit `fb742de8e512` (2026-11-25).
- `[DTSI]`: the same tree's `an7581.dtsi`.
- `[IMAGE]`: the same tree's `target/linux/airoha/image/an7581.mk`, the `gemtek_w1700k-ubi`
  device.
- `[BASEFILES]`: the same tree's `target/linux/airoha/an7581/base-files/lib/upgrade/platform.sh`.
- `[KCONFIG]`: the same tree's `target/linux/airoha/an7581/config-6.18`.
- `[CHAINLOADER]`: the same tree's
  `package/boot/uboot-airoha/patches/999-airoha-add-gemtek-w1700k.patch`, with its commit
  message, `112-rng-airoha-add-support-for-the-Airoha-TRNG.patch` and
  `package/boot/uboot-airoha/Makefile`.
- `[INSTALLER]`: hurrian/w1700k-ubi-installer at commit `46df1f5`,
  `files/installer/install.sh`.
- `[INSTALLER2]`: w1700k/ubi2-installer at commit `39519d8` (2026-10-18),
  `files/installer/install.sh`, and commit `f704165`, which adds the bundled `ubi2` build of
  2026-10-17.
- `[SYSUPGRADE]`: OpenWrt main's `package/base-files/files/sbin/sysupgrade` and
  `lib/upgrade/nand.sh`, read 2026-12-04, with commit `3f26ab3d4d97`, "base-files: keep
  kernel and rootfs UBI volume IDs with provisioning" (2026-10-01).
- `[KASLRPR]`: OpenWrt pull request 25290, "airoha: enable KASLR on AN7581 and AN7583",
  merged 2026-11-04 as commit `01402f4edd51`. It enables the kernel's `RANDOMIZE_BASE` and
  `RELOCATABLE`, and the chainloader's TRNG driver, which supplies `/chosen/kaslr-seed`.
- `[SDR]`: h0m3us3r/w1700k-sdr at commit `0b0413e`, `include/hw/an7581/w1700k_board.h`. It
  documents the stock partition map compiled into the vendor U-Boot, `tcboot.bin`'s layout,
  the image checks and the NAND geometry.
- `[NANDDRV]`: Ansuel/atf-airoha at commit `705478c3d84f`, `plat/ecnt/common/drivers/flash/`:
  `bmt.c`, `bmt.h` and `spi_nand_flash.c`. They are EcoNet's SPI-NAND driver and bad-block
  code, in the tree OpenWrt's `arm-trusted-firmware-airoha` package builds from.
- `[LVDS]`: Winbond, W25N04LV datasheet, Revision A, 2026-03-24, published on winbond.com as
  `W25N04LVxxxx_RevA_2026-03-24.pdf`: the array's organization and its parameter page.
- `[UBOOT2014]`: U-Boot at tag `v2014.04`, `common/hash.c`: the `crc32` command's output.
  The file is the same at `v2014.04-rc1`, the version the vendor U-Boot reports.
- `[TEARDOWN]`: hungvu.tech, "Quantum Fiber W1700K teardown, board view, and UART pins",
  2024-10-01. It carries the vendor U-Boot's command list and full environment. It also carries
  a stock boot log from firmware `WXK001-05.00.30.64`.
- `[GH10]`: GitHub discussion 10 in w1700k/builds, "W1700K2 Support?", 2026-05-12 to
  2026-06-06. It carries a HW2.1 unit's stock layout and the RTL8261CE driver work on it.
- `[T<n>]`: post n of the OpenWrt forum thread "Quantum Fiber W1700k support", topic 222776.
  It was read through post 4049 on 2026-11-07, through post 4084 on 2026-11-25 and through
  post 4135 on 2026-12-09.
- `[B<n>]`: post n of the OpenWrt forum thread "Gemtek W1700K Community Builds", topic 249319,
  read 2026-11-07 through post 530 and 2026-11-25 through post 531.

Captures from the reference unit, a HW2.1 unit with a W25N04LV, kept with its evidence
outside this repository. All were taken on 2026-12-04:

- `[STOCKLOG]`: the console from power-on through the stock firmware's boot, four times. At
  the vendor U-Boot's prompt it includes `version`, `printenv`, `help` and `md.l 0x1fb0005c 1`.
- `[DUMPLOG]`: the console of the stock firmware's failsafe shell, with `nanddump` of the
  stock partitions and their SHA-256 sums.
- `[BMTREAD]`: `flash read` and `md.b` of the pool's first block and the flash's last block,
  at the vendor U-Boot's prompt.
- `[DUMP]`: the images those reads produced. Also OpenWrt's raw reads of `vendor` and
  `reserved_bmt`, compared with them byte by byte.
- `[INSTALLLOG]`: the console from the chainloader's write through the installer's run and
  the bundled `ubi2` build's first boot. It goes on through a sysupgrade to the community
  `SNAPSHOT` build of 2026-11-25, and that build's first boot.
- `[PROBE]`: sysfs, `/proc`, `ubinfo`, `uci` and `ethtool` output from the running
  `SNAPSHOT` build, Linux 6.18.64.
- `[STOCKCFG]`: the stock firmware's `/etc/config/network` and preinit scripts, read from
  the reference unit's `tclinux` (mtd5) squashfs.

Captures from a second HW2.1 unit, a W25N04KV unit on AXON 2.3, still on its stock firmware,
kept with its evidence outside this repository:

- `[STOCKLOG2]`: the second unit's console from power-on through the stock firmware's boot, with
  `version`, `printenv` and `help` at the vendor U-Boot's prompt. It also holds a `tclinux.bin`
  upload driven into the vendor U-Boot's TFTP server, and the server answering at power-on.
  2026-12-05, Linux 5.4.55.
- `[DUMP2]`: the second unit's stock partition images (`bootloader`, `uenv`, `dsd`, and both
  firmware slots), SHA-256 verified. The vendor U-Boot was extracted from its `bootloader`
  Firmware Image Package and disassembled. 2026-12-05.
- `[NETSCAN]`: an active network scan of the stock firmware on 2026-12-05. It holds the DHCP
  and PPPoE discovery the unit sends, and the services it exposes once a host leases it an
  address. It also holds its TLS certificate, its UPnP device description, and the names it
  resolves on reaching an upstream. Linux 5.4.55.
