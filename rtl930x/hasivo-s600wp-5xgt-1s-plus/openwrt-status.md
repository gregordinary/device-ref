# Hasivo S600WP-5XGT-1S+ OpenWrt status

This page states what OpenWrt drives on the S600WP-5XGT-1S+, one row per subsystem. The
[hardware reference](hardware-reference.md) states what the board is. The
[stock firmware](stock-firmware.md) page covers the vendor U-Boot that loads OpenWrt here.

## Builds

OpenWrt carries no tree for this board at main commit `e4f75793b06b` (2026-12-07)
[source][OWDTS]. A pull request proposes a tree for the non-PoE S600W-5XGT-1S+, with the
compatible `"hasivo,s600w-5xgt-1s+"` [source][OWPR]. The PoE and non-PoE versions share one
main board (see [identity](hardware-reference.md#identity)), and the reference unit runs that
tree. The tree describes the following [source][OWPR]:

- Five copper ports, `lan1` to `lan5`, on switch ports 0, 8, 16, 20 and 24, over USXGMII on
  SerDes 2 to 6
- An SFP+ cage, `lan6`, on switch port 26 and SerDes 8. Its module's I2C uses GPIO 7 for SCL
  and GPIO 6 for SDA, with presence on GPIO 9 and transmit disable on GPIO 8
- A reset button on GPIO 5, active low, and a status LED on GPIO 0
- Three port LEDs per port, driven through the switch's serial LED output
- The MAC address from U-Boot's `ethaddr`
- The stock kernel's seven flash partitions (see [flash layout](stock-firmware.md#flash-layout))

It describes no PoE controller and no fan control [source][OWPR].

## Evidence grades

Every result below is `[measured]` on the reference unit, on 2026-12-10, under Linux 6.18.36.
The unit booted an initramfs built from that tree from RAM, through the stock U-Boot, twice
[measured, 2026-12-10, 6.18.36][OWBOOT]. Nothing was written to its flash. The host on the
wired side links at 1G at most, so no port was tried at a higher speed under OpenWrt.

## Subsystem status

| Subsystem | Status on the reference unit | Evidence |
|---|---|---|
| Boot from RAM | Works: `tftpboot` to `0x84f00000` after `rtk network on`, then `bootm` (see [networking](stock-firmware.md#networking)) | [measured][OWBOOT] |
| Console | Works at 38400 baud | [measured][OWBOOT] |
| SPI NOR | Reads whole. The seven partitions cover the 32 MiB with no gap. Each byte read matches what the stock U-Boot reads at that address, wherever both read | [measured][IMAGE] |
| 10GBASE-T PHYs | All five bind as RTL8261BE (see [the PHYs](#the-phys)) | [measured][OWBOOT] |
| Copper ports at 1G | Each of the five links at 1G, in front-panel order as `lan1` to `lan5` | [measured][OWBOOT] |
| Copper ports at 2.5G, 5G and 10G | Not measured | |
| Port LEDs | At a 1G link, the green LED at the top right of the jack lights. The tree's three LED definitions are the stock profile's (see [switch ports](hardware-reference.md#switch-ports)) | [measured][OWBOOT][FILES] |
| SFP+ cage | Not measured, with no module fitted. The tree uses SerDes 8, one of the three SerDes ports the stock profile lists | [source][OWPR], [measured][FILES] |
| CPU port | Carries SSH. The whole flash was read over it | [measured][OWBOOT][IMAGE] |
| MAC address | Every interface takes U-Boot's placeholder (see [MAC address](#mac-address)) | [measured][OWBOOT] |
| Reset button | GPIO 5 does not follow the button (see [reset button](#reset-button)) | [measured][OWBOOT] |
| Temperature sensors | Each PHY and the SoC report a temperature (see [temperatures and fans](#temperatures-and-fans)) | [measured][OWBOOT] |
| PoE | Not driven. The tree describes no PoE controller. The stock firmware reaches it over GPIO 3 and 4 (see [buses and GPIOs](hardware-reference.md#buses-and-gpios)) | [source][OWPR], [measured][FILES] |
| Fans | Not driven by the tree | [source][OWPR] |

## The reference unit

### The PHYs

OpenWrt's RTL826x driver binds its `RTL8261BE 10Gbps PHY` entry to all five PHYs
[measured][OWBOOT]. That entry matches PHY ID `0x001c_caf3` only when MMD 30 register `0x104`,
masked with `0xffc0`, reads `0x1140` [source][OWPR]. Each of the five therefore reads `0x1140`
there [inferred].

That value carries `0x2` in bits 15:11. The W1700K's
[note on these PHYs](../../an7581/gemtek-w1700k/corrections-and-gotchas.md#phy-ids-do-not-tell-the-rtl8261n-from-the-rtl8261be)
gives `0x2` as the RTL8261N [reported]. The driver and that report disagree. U-Boot's board
model names the RTL8261BE [measured][UBOOT].

### MAC address

The tree takes the MAC address from U-Boot's `ethaddr` [source][OWPR]. The reference unit's
`ethaddr` is Realtek's placeholder (see [environment](stock-firmware.md#environment)). Every
interface therefore comes up as `00:e0:4c:00:00:00` [measured][OWBOOT].

The tree also reads `serialnumber`, `pse_bt_port_no`, `pse_existed_flag` and `pse_power_bank`
from that environment [source][OWPR]. The reference unit's environment carries none of them
[measured][UBOOT]. The unit's own address is in the stock file system (see
[factory data](stock-firmware.md#factory-data)).

### Reset button

GPIO 5 reads low before, during and after a press of SW2 [measured][OWBOOT]. With the tree's
active-low flag, the button reads as pressed the whole time [inferred]. On the non-PoE
S600W-5XGT-1S+, the button is reported on none of the SoC's GPIOs [reported][H520]. No stock
kernel module reads it either (see [buses and GPIOs](hardware-reference.md#buses-and-gpios)).

### Temperatures and fans

After an hour at idle, with one port linked at 1G, the sensors read as follows
[measured][OWBOOT]. Each PHY's port follows from its MDIO bus and address in the tree
[source][OWPR].

| Sensor | Part | Temperature |
|---|---|---|
| `realtek_mdio_0:00` | The PHY of `lan1` | 48 °C |
| `realtek_mdio_0:10` | The PHY of `lan2` | 51 °C |
| `realtek_mdio_1:00` | The PHY of `lan3` | 52 °C |
| `realtek_mdio_1:10` | The PHY of `lan4` | 54 °C |
| `realtek_mdio_2:00` | The PHY of `lan5`, the linked port | 67 °C |
| `cpu_thermal` | The SoC | 59 °C |

The fans ran audibly faster at about the same time [measured]. What sets their speed is not
identified.

## Sources

Citation keys:

- `[OWDTS]`: OpenWrt `target/linux/realtek/dts/`, main branch at commit `e4f75793b06b`
  (2026-12-07).
- `[OWPR]`: OpenWrt pull request 22106, at its head commit `f86d152d71`, "realtek: add
  hasivo,s600w-5xgt-1s+ switch". Its tree is
  `target/linux/realtek/dts/rtl9303_hasivo_s600w-5xgt-1sp.dts`. Its base is main of
  2026-06-27, which carries the RTL826x PHY driver and the `rtl838x_eth` Ethernet driver read
  here.
- `[H<n>]`: post n of the OpenWrt forum thread "Hasivo switches", topic 151758, read from a
  saved copy of posts 1 to 646. The last is dated 2026-12-07.

Captures from the reference unit, kept with its evidence outside this repository:

- `[UBOOT]`: a session at the stock U-Boot prompt on 2026-12-09. It carries `printenv`.
- `[IMAGE]`: the whole 32 MiB flash, read on 2026-12-10 partition by partition under OpenWrt,
  each partition's SHA-256 taken on the board and on the host. It also carries `LOADER`,
  `BDINFO`, `SYSINFO`, `JFFS2_CFG` and `JFFS2_LOG` read at the stock U-Boot prompt with `md.b`,
  each 64 KiB checked against U-Boot's `crc32`.
- `[OWBOOT]`: two boots of OpenWrt from RAM on 2026-12-10. They carry the U-Boot session that
  loaded each, both kernels' logs, console sessions under OpenWrt, and the host's link
  counters at one-second intervals.
- `[FILES]`: the stock firmware's files, extracted on 2026-12-10 from `[IMAGE]`, with the
  hardware profiles read from the stock `rtcore.ko`.
