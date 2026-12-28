# Prose profile: device-ref

A portable style guide holds the general rules. This document holds what that guide asks
each project to supply, because the portable core cannot know it. Where this document is
silent, the core governs. A profile refines the core and never relaxes it.

## What these documents are

Each document is a vendor-style hardware reference. It states what a SoC, a board family
or a board is and does. It also states what an engineer integrating an operating system
onto it has to know. It reads the way a vendor's own reference manual reads.

So a document never describes how a particular image is built. It carries none of the
following:

- An image builder's choices
- Patch numbers or patch series names
- Lock or pin state
- The contents of a particular built image
- An account of how a finding was reached

A fix is described technically: what change it makes, and in which driver or device-tree
node. Measurement provenance stays, because it is evidence.

## Reader and depth budget

| Surface | Reader | Depth |
|---|---|---|
| SoC reference (`<soc>/*.md`) | An engineer writing a device tree, a bootloader port or a driver for any board on that SoC | As deep as the mechanism goes, scoped to the SoC |
| Family reference (`<soc>/<family>/*.md`) | The same engineer, on any board of the family | What the family shares, and what differs board by board |
| Board hardware reference (`hardware-reference.md`) | The same engineer, holding that board | What the board is: wiring, addresses, parts, limits |
| Corrections and gotchas | Someone about to repeat a widely held mistake | The claim, the fact, the evidence, and the rule that follows |
| Defect record (a page for one defect) | Someone hitting that defect, or about to change the code around it | Symptom, mechanism, work-around, and the avenues measured and refuted |
| Status page | Someone deciding what works on which kernel | One row per subsystem, with the kernel and the evidence grade |
| `README.md` | Whoever arrives first | Where each kind of fact lives |

## Fixed terms

<!-- prose-lint: off -- the third column is the list of ruled-out variants, which the gate would otherwise flag in its own table. -->

| Concept | Write | Not |
|---|---|---|
| The physical board a measurement was taken on | the reference unit | our unit, the target unit, the target C201, our own unit |
| Software that assembles a bootable disk image | an image builder | boot2deb |
| A kernel or bootloader built from the projects' own trees | mainline | our kernel, our u-boot, our bootloader, the shipped kernel, the shipped image, this project's |
| Rockchip's downstream Linux tree | the vendor kernel | the BSP kernel |
| A structure containing a field | carries | has a field, holds a field, contains a field |

<!-- prose-lint: on -->

## Evidence

A claim carries its grade in a lowercase tag. The grades are fixed here and used
literally:

| Tag | Meaning |
|---|---|
| `[measured]` | Observed on the reference unit. Carries the date and the kernel where the result depends on them: `[measured, 2026-10-02, 7.2.8]`. |
| `[source]` | Read from source code, a device tree, a datasheet or a design guide. |
| `[consensus]` | Reported working by more than one independent community source. |
| `[reported]` | Reported by one community source and not reproduced. |
| `[inferred]` | A mechanism reasoned from evidence and not isolated. |
| `[expected]` | A prediction nobody has tested. |

A named source is cited with an uppercase key, `[DTS]` or `[HDG]` for example. Each
document defines its keys once, in a section titled **Sources** at its end, together with
the path or link that holds the artifact. A key and a grade can stand together:
`[measured][LOG]`.

Claims that are true only inside a boundary:

- A measurement holds for the reference unit, at the kernel it names.
- An RK3576 measurement comes from one board, the H96 MAX M9. A claim stated for the SoC
  rests on that board unless the text says otherwise.
- An RK3588 measurement comes from one board, the Turing RK1. A claim stated for the SoC
  rests on that board unless the text says otherwise.
- A Veyron measurement comes from one C201. A claim about minnie or mickey is `[source]`
  unless it names other evidence.
- An RK3328 or RK3228H measurement comes from one board, the EAIDK-310, whose chip is the
  RK3228H. A claim stated for the SoC rests on that board unless the text says otherwise.
- An AN7581, MT7996 or EFR32MG21 claim rests on one board, the Gemtek W1700K, unless the
  text says otherwise. Until a reference unit is measured, those documents carry `[source]`,
  `[consensus]` and `[reported]` claims only. A boot log or command output that a community
  poster took on their own unit is `[reported]`, or `[consensus]` when several agree.
- An IPQ5332 or QCN6432 measurement comes from one board, the GL.iNet GL-BE3600, whose chip
  identifies as the IPQ5312. It was read with its case closed. A claim stated for the SoC rests on
  that board unless the text says otherwise.
- An RTL930x measurement comes from the reference unit of its own folder. Under
  `rtl930x/hasivo-s600wp-5xgt-1s-plus/` that is one Hasivo S600WP-5XGT-1S+. Its parts are read
  from photographs of its open case. Under `rtl930x/kt-nos/` it is one 510P-7T1XS, sold by
  Goodtop as the ZX510P-7T1XS-280 and read with its case closed. Each was measured under its
  stock firmware. A measurement under OpenWrt names its kernel. A claim about another board
  names that board.

## White-label boards and revisions

One board can be sold under many brands, and one product can change its parts without a new
name. The documents keep three levels apart:

| Level | Identified by | Where it is recorded |
|---|---|---|
| Board | The vendor's own hardware identity, such as U-Boot's `boardmodel` | One board folder, named for the maker's model without a brand's prefix |
| Fitted parts | The chip itself, read at run time or from its marking | The board page: a table of units on record, and a section for the part's variants |
| Product | The brand and the model name | One row in the family page's product table |

Rules for adding to them:

- A new brand of a known board adds a product row. It gets no folder.
- Each product row states its own basis and grade. The strongest is the hardware identity, read
  on a unit. A name listed beside another in a source tree is `[source]`, and it does not show
  that a unit was compared. A match of model names alone is `[inferred]`.
- A new board folder needs a new hardware identity, or a difference that one device tree cannot
  serve.
- A part that varies is recorded with how to tell the variants apart, and with what each one
  changes. It is tied to the unit it was read on, never to a brand or a date, until several
  units agree.
- A numeric board identity names the firmware it was read from. Vendors number their boards
  independently.
- The board page's first paragraph names its products, so that a search for either finds it.

## Surfaces that repeat one claim

Where a fact is relevant to several documents, one document owns it and the others link
to it.

| Claim | Owner |
|---|---|
| The RK3576 HDMI bring-up contract and the VOP handover | `rk3576/display-reference.md` |
| IO domains, pin-mux voltage domains, boot straps, the combo PHY 1 coupling | `rk3576/hardware-design-guide.md` |
| The rockusb gadget, mode detection and the 32 MiB read wall | `rk3576/rockusb-reference.md` |
| The RK3576 boot firmware: BL31, OP-TEE, the download key, reboot modes | `rk3576/boot-firmware.md` |
| RK3576 decode, RGA, GPU and the 10-bit ceiling | `rk3576/video-reference.md` |
| The RK3576 NPU | `rk3576/npu-reference.md` |
| The H96 AIC8800D80 Wi-Fi and Bluetooth | `rk3576/h96-max-m9/wifi-bluetooth.md` |
| The RK3588 boot chain, the BootROM's USB download mode, BL31's PSCI, SCMI and SiP services, and u-boot's handoff | `rk3588/boot-firmware.md` |
| The partitions mainline u-boot scans for a boot configuration | `rk3588/boot-firmware.md` |
| The RK3588 cores, ID registers, caches, coherency, errata, CPU operating points, delivered frequency and the DSU clock | `rk3588/cpu-reference.md` |
| The RK3588 address map, GIC, timers, UARTs, TRNG, IOMMUs, DMA controllers, DRAM bandwidth and thermal sensors | `rk3588/system-reference.md` |
| The RK3588 PMU wake sources, PMU timer and system suspend | `rk3588/system-sleep.md` |
| RK3588 decode, encode, RGA, GPU and the HDMI receiver | `rk3588/video-reference.md` |
| The RK3588 NPU | `rk3588/npu-reference.md` |
| The Turing RK1 memory map, console and management-controller paths | `rk3588/turing-rk1/hardware-reference.md` |
| The Veyron per-board deltas, the in-tree board list, the eMMC device node | `rk3288/veyron/family-boards.md` |
| The Veyron boot chain, the payload budget, the factory eMMC layout | `rk3288/veyron/boot-chain.md` |
| The Veyron initramfs driver chains and the panic timeout | `rk3288/veyron/white-screen.md` |
| The RK3288 VOP and HDMI ceilings | `rk3288/display-reference.md` |
| The RK3328 and RK3228H identity, CPU, memory clock and bandwidth, address map, I/O domains, Ethernet, USB and temperature | `rk3328/system-reference.md` |
| The RK3328 display controller, HDMI limits and the bandwidth cost of 4K | `rk3328/display-reference.md` |
| RK3328 decode and GPU | `rk3328/video-reference.md` |
| The RK3328 boot order, boot chains and rkbin files | `rk3328/boot-firmware.md` |
| The EAIDK-310 parts, power, ports, pins, header, console and factory firmware | `rk3328/eaidk-310/hardware-reference.md` |
| What mainline drives on the EAIDK-310, and its kernel messages | `rk3328/eaidk-310/mainline-enablement-status.md` |
| The AN7581 CPU, operating points, boot security, address map, UARTs, pin mux, PCIe, thermal and crypto | `an7581/system-reference.md` |
| The AN7581 GDMs, QDMA, switch, PCS blocks, PPE, NPU and network errata | `an7581/network-reference.md` |
| The W1700K revisions, parts, ports, radios, console, power and GPIO assignments | `an7581/gemtek-w1700k/hardware-reference.md` |
| The W1700K vendor U-Boot, vendor bad-block area, flash layouts, chainloader, installer and the stock firmware's network surface | `an7581/gemtek-w1700k/boot-and-flash.md` |
| What OpenWrt drives on the W1700K | `an7581/gemtek-w1700k/openwrt-status.md` |
| The IPQ5332 identity, reference design, CPU, operating points, address map, clocks, thermal sensors, shared PCIe and USB PHY, and Wi-Fi attachment | `ipq5332/system-reference.md` |
| The GL-BE3600 parts, memory map, ports, radios, GPIOs, screen, switch, fan and temperatures | `ipq5332/gl-be3600/hardware-reference.md` |
| The GL-BE3600 boot firmware versions, U-Boot, flash layout, factory data, firmware image and web recovery | `ipq5332/gl-be3600/boot-and-flash.md` |
| What OpenWrt drives on the GL-BE3600 | `ipq5332/gl-be3600/openwrt-status.md` |
| The MT7996 identity, host interface, processors, firmware, eFuse hazard, EEPROM and A-dies | `mt7996/wifi-reference.md` |
| The EFR32MG21 identity, memory, radio, security, Gecko bootloader, host protocols and coexistence | `efr32mg21/radio-reference.md` |
| The W1700K's EFR32MG21 wiring, factory firmware and radio environment | `an7581/gemtek-w1700k/hardware-reference.md` |
| The S600WP-5XGT-1S+ identity, parts, headers and switches, buses and GPIOs, ports, PoE, console, memory, the flash's address window and OpenWrt's related Hasivo trees | `rtl930x/hasivo-s600wp-5xgt-1s-plus/hardware-reference.md` |
| The S600WP-5XGT-1S+ stock firmware, its vendor U-Boot and environment, the boot sequence, a shell in place of the application, the SDK diagnostic shell, the flash layout, the factory data, the authentication check, the network surface and the CLI | `rtl930x/hasivo-s600wp-5xgt-1s-plus/stock-firmware.md` |
| What OpenWrt drives on the S600WP-5XGT-1S+ | `rtl930x/hasivo-s600wp-5xgt-1s-plus/openwrt-status.md` |
| Which products share a KT-NOS board, how to identify a board, its hardware profiles, and how the two 7T1XS boards differ | `rtl930x/kt-nos/family-boards.md` |
| The KT-NOS image, upgrade check, web requests, flash layout, U-Boot environment and PoE firmware images | `rtl930x/kt-nos/stock-firmware.md` |
| The 510P-7T1XS ports, lane polarity, GPIOs, PoE controllers and their variants, fans, LEDs and console | `rtl930x/kt-nos/510p-7t1xs/hardware-reference.md` |
| What OpenWrt drives on the 510P-7T1XS, and its installation | `rtl930x/kt-nos/510p-7t1xs/openwrt-status.md` |

## Publishing constraints

No document carries a hostname, an IP address, a credential, or a login name on a
machine. A public forum handle can cite a community source, and a public repository URL
can cite a public project. A **Sources** entry describes an artifact by what it is and
where it was published, never by a path into private storage.

## Domain vocabulary

**A script reads this section.** The words sit in one italicized comma-separated run.

<!-- prose-lint: off -- a vocabulary list, where completeness is the point. -->

*device-ref, prose-lint, u-boot, coreboot, depthcharge, libreboot, vboot, kpart, cgpt,
futility, mkimage, mkdepthcharge, depthchargectl, depthcharge-tools, crossystem, binman,
rkbin, idbloader, extlinux, initramfs, initramfs-tools, mkinitramfs, mkinitcpio, dracut,
initrd, rootfs, systemd, udev, logind, kconfig, defconfig, dtsi, dts, dtb, dtbo, devicetree,
mainline, vendor, maskrom, rockusb, rkdeveloptool, pyrographer, usbplug, fastboot, emmc,
mmcblk0, sdio, sdmmc, spi, gpio0, gpio1, gpio2, gpio3, gpio4, i2c, uart, uart0, uart2,
uart4, drd0, drd1, dwc2, dwc3, xhci, ehci, ohci, usbdp, combphy, hdptx, vop, vop2, vopb,
vopl, panfrost, panthor, panvk, llvmpipe, mesa, libmali, rkvdec, hantro, verisilicon,
rockchipdrm, analogix_dp, rocket, rknpu, librga, rga2, rga3, ffmpeg, gstreamer, fluster,
v4l2request, v4l2-ctl, brcmfmac, hci_bcm, btsdio, btbcm, bluez, hciattach, btattach,
mwifiex, aic8800, rc-core, ir-keytable, cec-ctl, cec-follower, alsa, amixer, alsactl,
pipewire, cpufreq, cpuidle, s2idle, psci, regulator, pmdomain, genpd, armhf, arm64,
aarch64, armmp, speedy, minnie, mickey, jerry, jaq, mighty, brain, pinky, fievel, tiger,
veyron, forky, trixie, sid, x86_64, iommu, dma-buf, dma_heap, nv12, nv15, p010, framemd5,
zimage, vmlinuz, zstd, xz, lz4, ext4, gpt, postmarketOS, velvet-os, linux-firmware,
linux-libre, airoha, an7581, en7581, en7523, an7581gt, econet, ecnt, axon, openwrt, luci,
apk, opkg, sysupgrade, fitblk, ubi, ubifs, ubinfo, ubiformat, ubidetach, ubiattach, ubimkvol,
ubootenv, ubootenv2, nanddump, mtd0, mtd1, mtd2, tclinux, tclinux_slave, uenv, dsd, bmt, bbt,
rawb, chainloader, tcboot, tftpboot, iminfo, imgread, xmodem, fip, bl2, bl31, gdm, gdm1,
gdm2, gdm4, qdma, qdma0, qdma1, ppe, foe, npu, wed, xsi, pcs, serdes, usxgmii, hsgmii, snfi,
eip93, trng, mt7530, mt7996, mt7996e, mt7976, mt7977, mt76, wfdma, wfsys, cbtop, iwinfo, iw,
hostapd, wpad, devmem, ethtool, mdio, rtl8261n, rtl8261ce, rtl8261be, nct7802, efr32,
efr32mg21, ag3352q, ttys0, ttys1, ttys2, uart1, uart5, hsuart, hsuart3, pcie0, pcie1, pcie2,
i2c0, i2c1, w1700k, w1700k2, w1701k, xr1710g, gemtek, wan, lan2, lan3, lan4, bgapi, ezsp,
ash, spinel, cpc, cpcd, otbr-agent, ot-ctl, gbl, swd, swo, pti, rtsl, hfxo, ctune, nvm3,
ser2net, btattach, zigbee2mqtt, j10, mgm210p, rtl930x, rtl9300, rtl9302, rtl9303, hasivo,
horaco, onti, s600wp, s600w, s1100w, s1100wp, f1100w, f1100wp, f5800w, hs104, stc8, jffs,
jffs2, mtd6, mtdblock6, oeminfo, zebos, imi, nsm, mstpd, lacpd, snmpd, sshd, lighttpd, sntp,
snmp, ztp, mqtt, tftp, telnet, gbk, ge1, xe1, sfp, mstp, kt-nos, goodtop, lianguo, hrui, sodola,
mokerlink, boardmodel, modelname, boardid, sysid, rtl8239, rtl8239c, rtl8261, rtl8264b, rtl8231,
adt7476, uimage, squashfs, usxgmii, lan1, lan8, qualcomm, ipq5332, ipq5312, ipq53xx, ipq95xx,
qualcommbe, qcn6432, qca8081, ath12k, wiphy, bootipq, qsee, sbl, tme, smem, socinfo, qfprom, tlmm,
tcsr, blsp, qpic, q6, qmi, gicv2m, slate, be3600, st7789p3, cst816s, noled, rfa-0, rfa-1, rk3328,
rk3228h, rk3228, rk322x, rk322xh, rk805, eaidk-310, eaidk-610, openailab, miniloader, lima, gmac2phy,
gmac2io, usbdrd3, vccio1, vccio2, vccio3, vccio4, vccio5, vccio6, pmuio, saradc.*

<!-- prose-lint: on -->

The list is extended by use rather than by decision, and it is never exhaustive.
