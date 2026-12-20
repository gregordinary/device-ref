# Gemtek W1700K OpenWrt status

This page states what OpenWrt drives on the W1700K, one row per subsystem. Each result
carries its evidence grade and the date of the latest report it rests on. The
[hardware reference](hardware-reference.md) states what the board is. The
[AN7581 network reference](../network-reference.md) and the
[MT7996 reference](../../mt7996/wifi-reference.md) describe the mechanisms behind the rows.

## Builds

OpenWrt supports the board in its main branch, as `gemtek_w1700k-ubi`, from 2026-03-10
[source][HISTORY]. The 25.12 release branch carries no W1700K device tree [source][TREE].
Snapshot images are therefore the only official builds.

OpenWrt main supports only the W25N04KV NAND. As of 2026-12-20, a pull request that adds the
W25N04LV to OpenWrt's U-Boot and Linux was open [source][LVPR]. The official chainloader and
kernel therefore do not read a W25N04LV unit's flash [inferred]. Such a unit runs a
community build (see [community builds](#community-builds) and
[the reference unit](#the-reference-unit)).

| Property | Value |
|---|---|
| Kernel | Linux 6.18 since 2026-06-04. The snapshot of 2026-11-24 runs 6.18.64 |
| Package manager | `apk` |
| Device packages | `airoha-en7581-mt7996-npu-firmware`, `fitblk`, `kmod-hwmon-nct7802`, `kmod-mt7996-firmware`, `wpad-basic-mbedtls`, `rtl826x-firmware`, `rtl8261c-firmware` |
| Layout | Compat version 2.0 (see [layout versions](boot-and-flash.md#layout-versions)) |

Sources: [source][IMAGE][HISTORY][SNAPSHOT].

Community builds carry patches that main does not. Their results do not transfer to the
official snapshot, and the reverse. A row below states which a result holds for.

## Evidence grades

`[consensus]` means more than one poster in the forum threads under [Sources](#sources)
reports the result, and `[reported]` means one does. A row's date is the date of the newest
post or commit it rests on. Results from the reference unit are `[measured]`. They come from
community builds, not the official snapshot, so they sit in their own section,
[the reference unit](#the-reference-unit).

## Subsystem status

| Subsystem | Status on the official snapshot | Evidence | Reference |
|---|---|---|---|
| Boot, console, sysupgrade | Works | [consensus][T4046][T4037], 2026-11 | [Boot chain](boot-and-flash.md) |
| KASLR | On from 2026-11-04 with a chainloader of that date or later. Sysupgrade keeps the old chainloader, and the kernel then runs without KASLR | [source][KASLRPR], [reported][T4125][T4131], 2026-12 | [KASLR](boot-and-flash.md#kaslr) |
| NAND and UBI | Works on the W25N04KV. The W25N04LV is not supported (see [builds](#builds)). Linux leaves the vendor bad-block area alone | [source][DTS][LVPR] | [Bad-block area](boot-and-flash.md#the-vendor-bad-block-area) |
| `wan`, 10G, HW1.x | Works | [consensus][T3453][T4046], 2026-11 | [Ethernet](hardware-reference.md#ethernet) |
| `lan2`, 10G, HW1.x | Fails to link at some boots on some units | [reported][T3879][T3883], 2026-08 | [PLL band search](../network-reference.md#erratum-1-the-10g-link-does-not-come-up) |
| `wan` and `lan2`, 10G, HW2.1 | Works from about 2026-09-24. One unit linked on neither port, at any speed, and linked on both under a community build | [consensus][T3961][B477], 2026-09. [reported][T4055][T4063], 2026-11 | [The 10G PHYs](hardware-reference.md#the-10g-phys), [PCS](../network-reference.md#pcs-and-serdes) |
| `wan` with a 2.5G link partner | Unreliable on some units: no link at some boots, or a link that stops passing frames | [reported][T4052][T4084], 2026-11 | [PCS](../network-reference.md#pcs-and-serdes) |
| `lan3`, `lan4`, 1G | Works | [consensus][T3453][B166] | [Ethernet](hardware-reference.md#ethernet) |
| VLAN-aware bridge across `lan2` and the switch ports, with Wi-Fi | Works from commit `5808e5db4be0`, 2026-10-05 | [reported][B500][B501] | [Bridging across GDMs](../network-reference.md#bridging-across-the-switch-and-a-gdm) |
| PPPoE on a tagged WAN | Works | [reported][T3854], 2026-08 | |
| Hardware flow offload (PPE) | Unreliable: a kernel panic on 6.18.41, and IPv6 dropped with a tagged WAN | [reported][T3861][B302], 2026-08 | [PPE](../network-reference.md#ppe) |
| Hardware GRO | Corrupts IPv4 TCP streams without timestamps | [reported][T3997], 2026-09 | [Erratum 2](../network-reference.md#erratum-2-hardware-gro-corrupts-tcp-without-timestamps) |
| NPU Wi-Fi offload | Works from the firmware package of 2026-08-12 | [consensus][T3863][T3877][B392] | [NPU](../network-reference.md#npu) |
| Wi-Fi 2.4 and 5 GHz | Works | [consensus][T3630][T3649][T3868] | [MT7996](../../mt7996/wifi-reference.md) |
| Wi-Fi 6 GHz, 320 MHz | Works. The access point does not start with country `US` | [consensus][T3813][B216] for 320 MHz, [consensus][T2684][B426][B527] for `US`, 2026-10 | [Regulatory](../../mt7996/wifi-reference.md#regulatory-and-transmit-power) |
| Wi-Fi 7 multi-link (MLO) | Unstable: firmware timeouts and crashes after hours | [consensus][T3873][T3913][B424], 2026-09 | |
| Wi-Fi transmit power control | Ignored as of 2026-06: the radios transmitted at the table maximum. The driver applies the power table from 2026-10-08, and no W1700K result with it is reported. The wireless scripts apply each band's power to all three bands | [consensus][T3597][T3620][T3622], 2026-06. [source][MT76PWR][WSCRIPTS], 2026-12 | [Regulatory](../../mt7996/wifi-reference.md#regulatory-and-transmit-power) |
| Two bands carrying traffic in the same direction | Throughput falls to a fraction of one band's | [reported][B463], 2026-09 | |
| A power-saving client that drops off | All bands stall for about a minute | [reported][B198], 2026-06 | |
| CPU frequency scaling | Not supported: the driver fails to register, and the CPU runs at 1200 MHz. A pull request open on 2026-12-20 adds a fallback that scales it | [consensus][T3453][T4046][B166], 2026-11. [source][CPUFREQPR], 2026-12 | [Operating points](../system-reference.md#operating-points) |
| EIP93 crypto engine | Works. Slower than the CPU below 512-byte requests and for hashes | [consensus][T3863][B374] | [Crypto](../system-reference.md#crypto) |
| Inline IPsec engine | Not supported. An RFC driver is posted | [reported][T3571][T3668] | [Crypto](../system-reference.md#crypto) |
| Fan and hardware monitor | Works, on the vendor fan curve. LuCI's dashboard showed the unfitted `temp2` as a sensor at 127.9 °C until 2026-11-30, when it began skipping faulted channels | [consensus][T3489][B15], [source][BASEFILES]. [consensus][T4088][T4089], [source][LUCIPR], 2026-11 | [Cooling](hardware-reference.md#cooling-and-monitoring) |
| LEDs and reset button | Works. The 10G port LEDs from 2026-09-24 | [source][DTS][HISTORY] | [GPIO assignments](hardware-reference.md#board-gpio-assignments) |
| GNSS on ttyS2 | Works at 921600, set as 460800 without the baud fix | [reported][T3759][T3804], 2026-07 | [AG3352Q](hardware-reference.md#ag3352q-gnss) |
| EFR32 on ttyS1 | Works at 115200, set as 230400 without the baud fix. Zigbee NCP, OpenThread RCP and multiprotocol RCP firmware run after a BGAPI DFU flash. OpenThread is stable at 230400 with a 256-byte receive buffer in the radio's firmware. At 460800 it failed with the SDK's 32-byte default and with buffers up to 2048 bytes | [consensus][T3718][T3803][T3805][T3962], 2026-09. [consensus][T4057][T4074], [reported][T4086], 2026-11 | [EFR32MG21](hardware-reference.md#efr32mg21) |

The HW2.1 unit that linked on neither 10G port ran an official snapshot of unstated date.
Its 1G ports worked, and its kernel logged each cable insertion [reported][T4054][T4055]. A
w1700k/builds image, unnamed, brought up both 10G ports and the 6 GHz radio [reported][T4063].
As of 2026-12-20, both trees those images build from run the PCS's manual receive calibration
on E2 silicon, which OpenWrt main skips (see
[PCS and SerDes](../network-reference.md#pcs-and-serdes)) [source][FANBOY][PCSDRV]. The
calibration is not established as the fix.

Two reports concern `wan` at 2.5G:

- On two units, `wan` sometimes fails to link to a 2.5G partner, depending on the build.
  `lan2` links to the same partner [reported][T4052].
- On one HW1.x unit, a 2.5G link to a cable modem stopped passing frames three times in 11
  days. The link stayed up, and the modem's neighbor entry on `wan` read `INCOMPLETE`. A
  reboot restored traffic. The unit had been stable on the modem's 1G port [reported][T4084].

Routed throughput through the two 10G ports, measured on the XR1710G, is in
[PPE](../network-reference.md#ppe).

`5808e5db4be0` fixes a Wi-Fi to LAN regression for layouts with 802.1Q subinterfaces in
separate bridges [reported][B501]. Earlier VLAN-filtering setups dropped DHCP from Wi-Fi
clients on some community builds [reported][B179][B182].

## Community builds

These builds were most discussed as of 2026-11-25 [consensus][B527][B530][T4061]. The
w1700k/builds project publishes them daily, from OpenWRT-fanboy's trees, and keeps only each
build's newest release [source][WBUILDS]. The table describes the releases of 2026-12-20.
All four carry the W25N04LV pull request [source][WBUILDS][LVPR]:

| Build | Base | Differences from the snapshot |
|---|---|---|
| `SNAPSHOT` | The official snapshot, Linux 6.18.68 | Manual PCS receive calibration on E2 silicon. PHY resets released before the MDIO scan. A regulatory database that allows 6 GHz and UNII-4 in the US. The NAND's SPI clock at 33 MHz. W25N04LV support. The official kernel ABI, so the snapshot's kernel module packages install |
| `ubi2` | Main, rebuilt daily, Linux 6.18.68 | Bridge flowtable offload, `lan2` link fixes, the regulatory patch, per-interface transmit power, more packages. CPU frequency scaling on the vendor BL31, under the `performance` governor, with boost points above 1200 MHz |
| `kernel73`, `kernel74` | Main on Linux 7.3.10 or 7.4-rc7 | The `ubi2` changes, with the upstream AN7581 fixes of those kernels [reported][T4067][T4076]. No official kernel ABI, so the snapshot's kernel module packages do not match [inferred] |

Sources for the table: [source][WBUILDS][FANBOY], except where a cell cites a post or a
grade. Multi-link settings in the community builds' LuCI do not survive a reboot
[reported][T4063][B531].

The `ubi2` and kernel builds carry the CPU frequency fallback of an open pull request
[source][FANBOY][CPUFREQPR] (see
[operating points](../system-reference.md#operating-points)). Their table runs from 700 to
1200 MHz in 50 MHz steps. Four boost points follow, from 1250 to 1400 MHz [source][FANBOY].
The boost points stay off until `cpufreq.settings.boost` is set to 1, which sets the cpufreq
`boost` switch at boot [source][FANBOY]. The fallback leaves the CPU voltage alone
[source][CPUFREQPR]. A boost point therefore runs at the voltage the boot chain set for
1200 MHz [inferred], the condition that panics some units.

The separate `-oc` builds are no longer published [source][WBUILDS]. Their table was shifted
200 MHz up at unchanged voltages.

## The reference unit

The reference unit is a HW2.1 unit with a W25N04LV NAND and the stock bootloader AXON 2.5.
It ran two community builds. The first was the `ubi2` build that `ubi2-installer-beta`
bundles, on Linux 6.18.55. The second was the `SNAPSHOT` build of 2026-11-25, on Linux
6.18.64. Sources: [measured, 2026-12-04][INSTALLLOG][PROBE].

| Subsystem | `SNAPSHOT`, 6.18.64 | `ubi2`, 6.18.55 |
|---|---|---|
| Chainloader, installer, sysupgrade | Works. Sysupgrade added a `provisioning` volume (see [the OpenWrt flash layout](boot-and-flash.md#openwrt-flash-layout)) | Works |
| NAND and UBI | Works. UBI marks the unit's one bad block (see [skipped blocks](boot-and-flash.md#skipped-blocks)) | Works |
| KASLR | Off: the kernel logs `KASLR disabled due to lack of seed` (see [KASLR](boot-and-flash.md#kaslr)) | The kernel logs no KASLR line |
| `wan` and `lan2`, 1G | Link at 1G full duplex, and traffic | Not tried |
| `wan` and `lan2`, 10G | Not tried: no 10G link partner | Not tried |
| `lan3`, 1G | Link and traffic | Link and traffic |
| `lan4` | Not tried | Not tried |
| Wi-Fi | The three bands register as `radio0` to `radio2`. No client tried | The firmware loads |
| NPU | Firmware 0.1111 loads | Firmware 0.1111 loads |
| CPU frequency | No frequency driver: `cpufreq-dt` fails with `-19`. The cores keep the boot chain's 1200 MHz [inferred] (see [CPU](../system-reference.md#operating-points)) | No frequency driver. The CPU runs at 1200 MHz |
| Fan and hardware monitor | Works, on the vendor fan curve | Not tried |

## Sources

Citation keys:

- `[TREE]`: OpenWrt's `openwrt-25.12` branch, `target/linux/airoha/dts/`, read 2026-11-25.
- `[HISTORY]`: the commit history of OpenWrt main's
  `target/linux/airoha/dts/an7581-w1700k-ubi.dts`, read 2026-11-25. It runs from
  `99307582de` "airoha: add support for Gemtek W1700K" (2026-03-10) to `fefe6d88c328`
  "airoha: an7581: move the Gemtek W1700K DTS into a common dtsi" (2026-11-24). That commit
  leaves the devicetree unchanged apart from node names.
- `[DTS]`, `[IMAGE]`, `[BASEFILES]`: OpenWrt main at commit `fb742de8e512` (2026-11-25):
  `an7581-w1700k-ubi.dts` with `an7581-gemtek-common.dtsi`, `image/an7581.mk`, and
  `base-files/etc/init.d/airoha_fan`.
- `[PCSDRV]`: the same tree's
  `patches-6.18/310-09-net-pcs-airoha-add-PCS-driver-for-Airoha-AN7581-SoC.patch`.
- `[SNAPSHOT]`: downloads.openwrt.org/snapshots/targets/airoha/an7581/, build
  `r38550-ce51f2ff0f` of 2026-11-24: `profiles.json`.
- `[WBUILDS]`: github.com/w1700k/builds, its `user/*/settings.ini` and the release notes of
  its 2026-11-25 and 2026-12-20 releases. Its release list, read 2026-12-20, holds one
  release for each build.
- `[FANBOY]`: OpenWRT-fanboy/OpenW1700k, branch `snapshot` at commit `a224501855`
  "Reliability and compatibility patches" (2026-11-25), its patches `745` and `746`. The
  `ubi2` branch carries the same two patches, read 2026-11-25. Read again at the commits the
  releases of 2026-12-20 name: `snapshot` at `bd74991b15`, `ubi2` at `e273ff1d61`,
  `kernel73` at `f1f8490152` and `kernel74` at `438a561146`. Read there: each branch's
  kernel version files and `an7581.dtsi`'s CPU table. On `ubi2`, also the `cpufreq`
  configuration and init script that `e273ff1d61` adds.
- `[LVPR]`: OpenWrt pull request 25532, "airoha: add W25N04LV support", open as of
  2026-12-20 and last changed 2026-11-28. It carries a U-Boot patch and a Linux patch, each
  adding the part's ID and geometry.
- `[CPUFREQPR]`: OpenWrt pull request 27661, "airoha: an7581: add cpufreq fallback for old
  ATF", opened 2026-12-19 and open as of 2026-12-20. Read: its description.
- `[KASLRPR]`: OpenWrt pull request 25290, "airoha: enable KASLR on AN7581 and AN7583",
  merged 2026-11-04 as commit `01402f4edd51`. It enables KASLR in the kernel, and the TRNG
  driver in the chainloader, which then supplies the kernel's seed.
- `[LUCIPR]`: LuCI pull request 9337, "luci-mod-dashboard: skip faulted temperature
  channels", merged 2026-11-30 as commit `50e4585f1064`. The dashboard's temperature card
  drops a channel whose `temp*_fault` reads 1.
- `[MT76PWR]`: openwrt/mt76 commit `5a9b590919a6`, "wifi: mt76: mt7996: enable the SKU power
  limit table" (2026-10-06), with its commit message. The same repository's commit
  `9b06eef07184`, "wifi: mt76: mt7996: limit the SKU TX power to the current channel"
  (2026-11-19), with its message. OpenWrt main's `package/kernel/mt76` carries the first
  from commit `98b1185d0393` (2026-10-08) and the second from `a09ffc456da7` (2026-12-08).
- `[WSCRIPTS]`: OpenWrt main at commit `b58559f12c67` (2026-12-10):
  `package/network/config/wifi-scripts/files-ucode/lib/netifd/wireless/mac80211.sh`, its
  `setup_phy`.
- `[T<n>]`: post n of the OpenWrt forum thread "Quantum Fiber W1700k support", topic 222776.
  It was read through post 4049 on 2026-11-07, through post 4084 on 2026-11-25 and through
  post 4135 on 2026-12-09.
- `[B<n>]`: post n of the OpenWrt forum thread "Gemtek W1700K Community Builds", topic 249319,
  read 2026-11-07 through post 530 and 2026-11-25 through post 531.

Captures from the reference unit, a HW2.1 unit with a W25N04LV, kept with its evidence
outside this repository. Both were taken on 2026-12-04:

- `[INSTALLLOG]`: the console of the community installer's run and the bundled `ubi2`
  build's first boot. It goes on through a sysupgrade to the community `SNAPSHOT` build, and
  that build's first boot.
- `[PROBE]`: sysfs, `/proc`, `ubinfo`, `uci` and `ethtool` output from the running
  `SNAPSHOT` build, Linux 6.18.64.
