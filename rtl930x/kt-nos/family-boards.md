# KT-NOS boards

This document describes a family of RTL930x switches that run one stock firmware, KT-NOS.
They are sold as Goodtop, Horaco, Lianguo, HRUI, Sodola and MokerLink products, among others.
It states how to tell which board a product carries, which products share a board, and what
differs between units of one board. What the boards share in software is in
[the stock firmware](stock-firmware.md).

"The reference unit" below means a ZX510P-7T1XS-280 sold by Goodtop. Its board is described
in [the 510P-7T1XS hardware reference](510p-7t1xs/hardware-reference.md).

## Three levels of identity

A product name does not identify the hardware. Three levels do, from the most to the least
significant for a device tree:

| Level | What it fixes | Where it is read | On the reference unit |
|---|---|---|---|
| Hardware profile | Which switch port, SerDes lane and PHY address serves each front port, and each lane's polarity | `boardmodel` in U-Boot's environment | `RTL9303_8264B_3X8261BE_XGE_POE` |
| Fitted parts | The chips that vary under one profile, such as the PoE controllers | The chip itself, at run time | Two RTL8239C |
| Product | The brand, the model name and the label | `modelname` in U-Boot's environment, and the web interface | Goodtop, ZX510P-7T1XS-280 |

Sources: [measured, 2026-12-24][ENV][WEB][OWLOG].

One device tree serves one hardware profile. A brand adds a name to it. A change of a fitted
part is handled by a driver that detects the part, or by a variant of the tree.

## Identifying a board

Any one of these names the board. The first needs no open case and no console:

1. Log in to the stock web interface, then request `/cgi/get.cgi?cmd=home_systemSet`. The
   answer carries `boardId`, the profile's number, and `sysid`, the model name [measured,
   2026-12-24][WEB].
2. Read `boardmodel` with `printenv` at the U-Boot prompt [source][C25715].
3. Read `boardmodel` from the `BDINFO` partition under OpenWrt (see
   [flash layout](stock-firmware.md#flash-layout)) [measured, 2026-12-24][ENV].

> [!CAUTION]
> **Compare the profile's name, not its number alone.** The numbers belong to one firmware
> build. KT-NOS 1.1.1.34 gives 9300023 to `RTL9303_8X8226`, an eight-port board [measured,
> 2026-12-24][FILES]. The [Hasivo S600WP-5XGT-1S+](../hasivo-s600wp-5xgt-1s-plus/hardware-reference.md#switch-ports)
> firmware gives the same number to `RTL9303_5x8261BE_2XGE_ZHIHUI`.

These do not identify a board:

- **The brand.** Horaco sells KT-NOS boards and also Hasivo boards. Its ZX-SW82TS-L2P is a
  Hasivo S1300WP-8GT-2S+ (see
  [the Hasivo SDK shell](../hasivo-s600wp-5xgt-1s-plus/stock-firmware.md#the-sdk-diagnostic-shell)).
- **The port count.** The 510S-7T1XS and the 510P-7T1XS carry the same ports and PHYs, wired
  differently (see [the two 7T1XS boards](#the-two-7t1xs-boards)).
- **The firmware file.** One KT-NOS image carries the tables of ten boards (see
  [the boards of KT-NOS 1.1.1.34](#the-boards-of-kt-nos-11134)). It picks one at boot.

### The maker

The reference unit's MAC address begins `1C:2A:A3`, a prefix registered to Shenzhen HongRui
Optical Technology [measured, 2026-12-24][WEB], [source][OUI]. That company is the HRUI brand's
owner by its name [inferred]. So HRUI is the likely maker of the reference unit [inferred]. The
prefix on other brands' units is not collected.

The stock SNMP object ID starts `1.3.6.1.4.1.27282`, which is Realtek's own enterprise number
[measured, 2026-12-24][WEB], [source][IANA]. It does not name the maker.

## The boards of KT-NOS 1.1.1.34

The firmware's switch SDK carries 40 RTL930x hardware profiles, and its board module configures
ten of them [measured, 2026-12-24][FILES]:

| Number | Hardware profile (`boardmodel`) | The board module's name | PoE table |
|---|---|---|---|
| 9300015 | `RTL9303_8XGE` | `RTL9303-8XGE` | |
| 9300018 | `RTL9302D_6x8224_2XGE` | `RTL9302D-24MGE-4XGE` | |
| 9300032 | `RTL9303_8x8261N` | `RTL9303-8x8261N` | |
| 9300033 | `RTL9302D_4x8224_2XGE` | `RTL9302D-16MGE-4XGE` | |
| 9300034 | `RTL9303_8264B_2XGE` | `RTL9303-4XGE-2XGEF` | Yes |
| 9300035 | `RTL9302D_6x8224N_2XGE` | `RTL9302D-24MGE-4XGE` | Yes |
| 9300037 | `RTL9303_8264B_8261BE` | `RTL9303-5XGE` | |
| 9300038 | `RTL9303_8264B_3X8261BE_XGE` | `RTL9303-7XGE-XGEF` | |
| 9300039 | `RTL9303_8264B_3X8261BE_XGE_POE` | `RTL9303-7XGE-XGEF_POE` | Yes |
| 9300040 | `RTL9303_8264B_8264B` | `RTL9303-8XGE` | |

Two columns mislead when read alone [measured, 2026-12-24][FILES]:

- The board module names both 9300015 and 9300040 `RTL9303-8XGE`. The first has eight SFP+
  cages, and the second has eight copper ports behind two RTL8264B.
- 9300034 and 9300035 carry PoE tables, and their names do not say so.

## Products by board

Each row is one product name. A new brand adds a row here, with its own evidence:

| Hardware profile | Brand | Model | Basis |
|---|---|---|---|
| `RTL9303_8264B_3X8261BE_XGE_POE` | Goodtop | ZX510P-7T1XS-280 | `boardmodel` read [measured, 2026-12-24][ENV] |
| | MokerLink | POE-10G07110GSM | Profile named by the author of its OpenWrt tree [source][MKHW] |
| `RTL9303_8264B_3X8261BE_XGE` | Horaco | ZX510S-7T1XS | The tree's port map matches the profile [source][OWDTS], [measured][FILES]. `boardmodel` is not published [inferred] |
| | Lianguo | LG510S-7T1XS | Listed as the same board in OpenWrt [source][OWMK] |
| | Goodtop | ZX510S-7T1XS | Model name only [inferred] |
| `RTL9303_8264B_2XGE` | Lianguo | LG510S-4T2XS | The profile has the tree's four copper and two SFP+ ports [source][OWDTS], [measured][FILES]. `boardmodel` is not published [inferred] |
| | GoodTop | LG510S-4T2XS | Listed as the same board in OpenWrt [source][OWMK] |
| | Horaco | ZX510S-4T2XS | As above [source][OWMK] |
| | HRUI | HR510S-4T2XS | As above [source][OWMK] |
| | MokerLink | 10G04210GSM | As above [source][OWMK] |
| | Sodola | SL510S-4T2XS | As above [source][OWMK] |
| `RTL9303_8XGE` | Lianguo | LG-SWTGW3C8F | `boardmodel` read, and GPIOs, flash layout and image magic compared with the Horaco tree [source][C25715] |
| | GoodTop | GT-SWTXG8FM | `boardmodel` read [source][C25391] |
| | Horaco | ZX-SWTGW2C8F | Same tree as the two above [source][OWDTS] |

The model names follow a pattern, a brand's prefix and then the maker's stem [inferred]. `ZX`
is Horaco, `LG` is Lianguo, `HR` is HRUI and `SL` is Sodola. In the stem, `510S` has no PoE and
`510P` has it, and `7T1XS` counts seven copper ports and one SFP+ cage. The prefix does not
settle who sold a unit: Goodtop sells under `ZX` and `LG` names as well as its own `GT`.
MokerLink's names do not follow the stem.

Products that share the image magic and the flash layout, with no profile known:

- MokerLink 2G080GM, an RTL9303 with eight 2.5G ports on RTL8221B PHYs [source][C25193]
- Horaco ZX-SWTGW2C48NS, an RTL9313 with four copper ports and eight SFP+ cages, whose stock
  firmware reports 1.1.1.34 [source][C25575]. HRUI's HR-SWTGW2C48NS and Sodola's
  SL-SWTGW2C48NS are marketed as the same design, and no unit of either was tested
  [source][C25575]

## The two 7T1XS boards

The PoE board is not the other board with PoE added. The stock firmware's two profiles put the
PHYs on different ports [measured, 2026-12-24][FILES]:

| Switch port | SerDes | 510S-7T1XS, profile 9300038 | 510P-7T1XS, profile 9300039 |
|---|---|---|---|
| 0 | 2 | RTL8264B, bus 0 address 0, receive inverted | RTL8261BE, bus 1 address 0 |
| 8 | 3 | RTL8264B, bus 0 address 1, transmit inverted | RTL8261BE, bus 2 address 0 |
| 16 | 4 | RTL8264B, bus 0 address 2, receive inverted | RTL8261BE, bus 3 address 0 |
| 20 | 5 | RTL8264B, bus 0 address 3, transmit inverted | RTL8264B, bus 0 address 0, receive inverted |
| 24 | 6 | RTL8261BE, bus 1 address 0 | RTL8264B, bus 0 address 1, transmit inverted |
| 25 | 7 | RTL8261BE, bus 2 address 0 | RTL8264B, bus 0 address 2, receive inverted |
| 26 | 8 | RTL8261BE, bus 3 address 0 | RTL8264B, bus 0 address 3, transmit inverted |
| 27 | 9 | SFP+ | SFP+ |

A lane with no note runs at normal polarity. The profile states the polarity of the switch's
side of each lane. The PHY's side is in
[the 510P-7T1XS lane polarity](510p-7t1xs/hardware-reference.md#lane-polarity).

> [!CAUTION]
> **Do not install the ZX510S-7T1XS image on a 510P-7T1XS.** Its tree looks for each copper PHY
> on the wrong bus and address, so the seven copper ports are expected to stay down [expected].
> The SFP+ cage is on the same port and SerDes on both. OpenWrt's tree for the ZX510S-7T1XS
> follows the 9300038 map [source][OWDTS].

## What varies within one board

These differ between units or products of one hardware profile. The profile's name does not
show them:

| Item | Variants | How to tell | What it changes |
|---|---|---|---|
| PoE controllers, profile 9300039 | RTL8239C or RTL8239-VB | Read the chip (see [PoE controllers](510p-7t1xs/hardware-reference.md#poe-controllers)) | Which firmware image the chips need |
| Console rate, profile 9300015 | 38400 baud on the GoodTop GT-SWTXG8FM [source][C25391], 115200 on the Lianguo LG-SWTGW3C8F [source][C25715] | `baudrate` in U-Boot's environment | The console setting in the device tree |
| U-Boot build date | 2025-02-20 on the reference unit [measured, 2026-12-24][ENV]. December 2024 on a MokerLink POE-10G07110GSM [source][MKHW] | U-Boot's banner | Nothing known. Both are version 2011.12.(1.0.0.2) |

The flash chip varies across the family. Most boards carry a Winbond W25Q128, and the
MokerLink 2G080GM carries a Fudan FM25Q128 [source][C25193]. Both are 16 MiB.

No variant above is tied to a brand by evidence. Each is known from one unit per product, so a
second unit of the same product can differ.

## Sources

Citation keys:

- `[OWDTS]`: OpenWrt `target/linux/realtek/dts/`, main branch at commit `f5545b5f381c`
  (2026-12-24): `rtl9303_horaco_zx510s-7t1xs.dts`, `rtl9303_lianguo_lg510s-4t2xs.dts` and
  `rtl9303_horaco_zx-swtgw2c8f.dtsi`.
- `[OWMK]`: OpenWrt `target/linux/realtek/image/rtl930x.mk` at the same commit, with its
  `DEVICE_ALT` names.
- `[C25193]`, `[C25391]`, `[C25575]`, `[C25715]`: OpenWrt pull requests of those numbers on
  GitHub, and the commit messages of those merged. They add the MokerLink 2G080GM, the GoodTop
  GT-SWTXG8FM, the Horaco ZX-SWTGW2C48NS and the Lianguo LG-SWTGW3C8F.
- `[MKHW]`: `docs/01-hardware.md` in the public repository `rcawston/mokerlink-openwrt` on
  GitHub, at commit `55af60e` (2026-12-22). Its author read it from one MokerLink
  POE-10G07110GSM.
- `[OUI]`: the IEEE's public MA-L registry, read on 2026-12-24.
- `[IANA]`: IANA's Private Enterprise Numbers registry, read on 2026-12-24.

Captures from the reference unit, kept with its evidence outside this repository:

- `[WEB]`: the stock web interface's system page and the answer to its `home_systemSet`
  request, on 2026-12-24.
- `[ENV]`: U-Boot and its environment, from the flash read under OpenWrt on 2026-12-24.
- `[FILES]`: the files of the stock KT-NOS 1.1.1.34 image, extracted on 2026-12-24. The
  profiles are read from `rtcore.ko`, with the structure layout of `parse_hwp.py` in the public
  repository `mensi/rtl930x_tools` on GitHub. The board table is read from `board_conf.ko`.
- `[OWLOG]`: kernel logs under OpenWrt on 2026-12-24.
