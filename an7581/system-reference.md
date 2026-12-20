# AN7581 system reference

This document covers the Airoha AN7581's processor, boot security, memory, address map, UARTs,
pin mux, PCIe, thermal sensors and crypto engines. The reader is writing a device tree, a
bootloader port or a driver for an AN7581 board. The [network reference](network-reference.md)
covers the packet path: the GDMs, QDMA, the switch, the PCS blocks, the PPE and the NPU.

Conditions: the facts rest on one board, the Gemtek W1700K, and on OpenWrt's `an7581.dtsi`.
One W1700K reference unit, a HW2.1 unit, was measured on 2026-12-04 (see the
[W1700K boot chain](gemtek-w1700k/boot-and-flash.md)). Its results are `[measured]`, and
every other claim is `[source]`, `[consensus]` or `[reported]`.

## Overview

| Property | Value |
|---|---|
| Part | Airoha AN7581, also named EcoNet EN7581. Marked AN7581GT |
| CPU | 4x Arm Cortex-A53 r0p4, one cluster, 1200 MHz |
| Interrupt controller | GICv3 |
| Memory | DDR4, from `0x8000_0000` |
| Packet engines | Frame engine, 2x QDMA, PPE, NPU, GbE switch |
| PCIe | Three controllers. Two can pair as one x2 port |
| Crypto | Inside Secure EIP93, an inline IPsec engine, a TRNG |
| Storage controllers | SPI NAND (SNFI), eMMC |
| USB | Two xHCI controllers |

Sources: [source][DTSI], [consensus][T50][T2701][B166].

OpenWrt's trees declare `compatible = "airoha,an7581", "airoha,en7581"` [source][DTSI]. The
vendor's own tree uses `econet,en7581` [reported][T30]. EcoNet's EN7529CT datasheet, version
1.3, describes an earlier revision of the part [reported][T657].

## Silicon revisions

| Product ID | Revision | Seen on |
|---|---|---|
| 1 | Before E2 | W1700K HW1.0 |
| 2 | E2 | W1700K HW1.1 and HW2.1 |

The product ID is at `0x1fb0_005c`. Linux reads it with `devmem 0x1fb0005c`, and the vendor
U-Boot with `md.l 0x1fb0005c 1` [reported][T3235][T3247][T3331]. It reads 2 on the
reference unit [measured, 2026-12-04][STOCKLOG]. E2 is a fixed base silicon
[reported][T3816]. The receive calibration a 10G PCS needs depends on the revision (see the
[network reference](network-reference.md#pcs-and-serdes)).

The suffix grades the CPU clock: an AN7581GT is rated 1.3 GHz and an AN7581PT 1.2 GHz
[reported][T3816]. BL2 prints `pkg_type is BGA1` [consensus][T153][T2743]. The vendor U-Boot
prints the part name after its DRAM line: `AN7581GT` on the reference unit
[measured, 2026-12-04][STOCKLOG].

## CPU

| Property | Value |
|---|---|
| Cores | 4x Cortex-A53, `MIDR_EL1` `0x410f_d034` (r0p4) |
| Entry | Every core enters Linux at EL2 |
| L1 caches | 32 KiB instruction, 32 KiB data, per core |
| L2 | 512 KiB in the tree. The vendor firmware splits it into 256 KiB of cache and 256 KiB of SRAM |
| Timer | Arm generic timer at 25 MHz |
| PSCI | 1.1, through SMC |
| Performance monitor | `arm,cortex-a53-pmu`, on PPI 7, in the tree from 2026-11-23 |
| Crypto extensions | Absent |

Sources: [consensus][T50][T143][T3453], [source][DTSI], [reported][T3492]. The vendor firmware
prints `L2C_type:256K_L2C+256K_SRAM` [consensus][T143][TEARDOWN].

### Operating points

The tree gives 15 operating points, 500 to 1200 MHz in 50 MHz steps. Each maps to a level of
the SMCC power domain `airoha,en7581-cpufreq` [source][DTSI]. BL31 holds each level's voltage
in its own table [reported][YMXS]. The power-domain driver computes the frequency as
500 + 50 x level MHz [reported][YMXS].

OpenWrt's 6.18 kernels fail to register the frequency driver. They log
`ATF SMC not available, using direct PLL programming` and then `CPU frequency: 1200 MHz`
[consensus][T2979][T3311][B166]. The cores therefore run at 1200 MHz, with no scaling, as of
2026-11 [consensus][T4046]. The reference unit's two community builds differ:

- **`ubi2`, Linux 6.18.55:** it logs both lines
  [measured, 2026-12-04, 6.18.55][INSTALLLOG].
- **`SNAPSHOT`, Linux 6.18.64:** it logs neither. It logs
  `cpufreq: cpufreq_policy_online: ->get() failed` once per core, then
  `cpufreq-dt cpufreq-dt: failed register driver: -19`
  [measured, 2026-12-04, 6.18.64][INSTALLLOG]. Its clock tree reports the `cpu` clock at
  0 Hz [measured, 2026-12-04, 6.18.64][PROBE].

No driver in the `SNAPSHOT` build programs the CPU PLL, so the cores keep the rate the boot
chain set [inferred]. The `ubi2` build's two lines come from a later revision of the
community power-domain driver. Where BL31 does not answer its frequency call, that revision
falls back to the PLL. As it probes, it reads the rate from the PLL and logs it, before it
writes anything [source][PMDOMAIN618].

The `ubi2` build logged 1200 MHz on the same boot chain
[measured, 2026-12-04, 6.18.55][INSTALLLOG]. The `SNAPSHOT` build therefore runs at 1200 MHz
[inferred]. These registers hold the rate [source][PMDOMAIN]:

| Register | Bits | Meaning |
|---|---|---|
| `0x1fa2_02b4` | 30 to 24 | The CPU PLL's integer multiplier |
| `0x1fa2_02b8` | 6 to 4 | The post-divider: the PLL's output divides by 2 to this power |
| `0x1efb_e7c0` | 10, 9 | The cores' clock source: 1 for the CPU PLL, 3 for PLL2 at 400 MHz |

The CPU PLL runs at the multiplier times 50 MHz, halved once for each step of the
post-divider [source][PMDOMAIN]. At 1200 MHz the multiplier is 24 and the post-divider 0.

The W1700K keeps the vendor's BL31. Its frequency service implements only the calls that
lower and restore the clock. It ignores the calls that read and set the frequency, and
returns 0 for them. The `cpu` clock therefore reads 0 Hz, and `cpufreq-dt` does not register
[reported][CPUFREQPR]. Vendor firmware WXK001-05.00.31.10 carries the same BL31, byte for
byte [reported][CPUFREQPR].

An OpenWrt pull request, open as of 2026-12-20, adds a fallback to the power-domain driver.
The driver asks BL31 for the frequency once, as it probes. Where BL31 answers, the driver
sets the frequency through BL31. Where it does not, the driver programs the CPU PLL itself,
with the register sequence of newer BL31 releases, and leaves the voltage alone
[source][CPUFREQPR]. Its author scaled one W1700K from 500 MHz to 1.2 GHz under the
`ondemand` governor, on Linux 6.18.66 [reported][CPUFREQPR].

Under the fallback, every operating point runs at the voltage the boot chain set [inferred].
A point above 1200 MHz is then the case the caution below describes. The community builds
that carry the fallback are listed under
[community builds](gemtek-w1700k/openwrt-status.md#community-builds).

CoreMark scores 4074 at 1200 MHz, 3395 per GHz [reported][B487].

> [!CAUTION]
> **Raising a frequency without raising its voltage panics some units.** A table shifted
> 200 MHz up leaves each frequency on the voltage of the one 200 MHz below. Panics on such
> builds stopped once the CPU was capped at 1200 MHz [reported][YMXS]. One HW1.1 unit ran at
> 1.3 GHz and crashed at 1.35 GHz [reported][T3046]. One HW2.1 unit ran at 1.4 GHz and
> panicked at 1.5 GHz [reported][T3338].

## Boot security

The boot ROM loads BL2 from the start of flash. BL2 prints `Secure key exist` on parts whose
secure-boot key is fused, and the boot ROM then runs a BL2 signed with that key only
[consensus][T143][T472][T565]. BL31 verifies the vendor's firmware images against a SHA-512
digest of the root key, held in eFuse [source][SDR].

BL31 implements SMCCC v1.2 and PSCI 1.1, without SMCCC's `ARCH_SOC_ID`. Linux 6.18.64 logs
`SMCCC: SOC_ID: ARCH_SOC_ID not implemented` on the reference unit
[measured, 2026-12-04, 6.18.64][INSTALLLOG].

OpenWrt's 6.18 kernels read eFuse words through a BL31 service, SMC function ID
`0x8200_0005`, with the `airoha,an7581-efuses` driver. Before 2026-11-11 the driver called
`0x8200_0001`, which selects no eFuse service [source][NVMEM]. `an7581.dtsi` declares no eFuse
node [source][DTSI].

The boot ROM also has an XMODEM loader. Holding GPIO0 low at power-on starts it: the console
prints `Press x`, then `CCCC` [reported][T511][T565]. With the key fused, the loader accepts
only a FIP whose BL2 carries the key's signature. The FIP sits in the first 512 KiB of flash,
from offset 2 KiB [reported][T565].

## Memory

The SoC addresses DRAM from `0x8000_0000` [source][DTSI]. The tree reserves these regions on
every AN7581 board [source][DTSI]:

| Region | Start | Size | Holder |
|---|---|---|---|
| `atf` | `0x8000_0000` | 2 MiB | BL31 |
| `npu-binary` | `0x8400_0000` | 10 MiB | The NPU's firmware |
| `qdma0-buf` | `0x8700_0000` | 32 MiB | QDMA0's buffers |
| `qdma1-buf` | `0x8900_0000` | 16 MiB | QDMA1's buffers |

A board with an NPU-offloaded Wi-Fi chip reserves four more regions, 110 MiB in all (see the
[NPU](network-reference.md#npu)). Linux's kernel image loads at `0x8020_0000`
[reported][YMXS][T3453].

## Address map

The map lists the blocks OpenWrt's tree describes [source][DTSI]:

| Block | Base | Notes |
|---|---|---|
| GIC distributor | `0x0900_0000` | Redistributors at `0x0908_0000` |
| NPU | `0x1e90_0000` | 0x31_3000 bytes |
| Thermal sensor | `0x1efb_d000` | |
| eMMC | `0x1fa0_e000` | |
| PCS: PCIe, USB, PON, Ethernet | `0x1fa0_4000` to `0x1fa0_9000` | See the [network reference](network-reference.md#pcs-and-serdes) |
| SPI NAND (SNFI) | `0x1fa1_0000`, `0x1fa1_1000` | |
| Chip SCU and pin mux | `0x1fa2_0000` | |
| PCIe 2-lane PHY | `0x1fa5_a000` | Shared by pcie0 and pcie1 |
| TRNG | `0x1faa_1000` | |
| USB0 xHCI, PHY | `0x1fab_0000`, `0x1fac_0000` | |
| USB1 xHCI, PHY | `0x1fad_0000`, `0x1fae_0000` | |
| SCU: clocks and resets | `0x1fb0_0000` | |
| Frame engine | `0x1fb5_0000` | QDMA0 `0x1fb5_4000`, QDMA1 `0x1fb5_6000` |
| Switch | `0x1fb5_8000` | |
| EIP93 crypto | `0x1fb7_0000` | |
| hsuart3 | `0x1fbe_1000` | |
| Audio front end | `0x1fbe_2200` | |
| uart1 | `0x1fbf_0000` | |
| Watchdog | `0x1fbf_0100` | |
| GPIO, PWM | `0x1fbf_0200` | |
| uart2 | `0x1fbf_0300` | |
| uart4, uart5 | `0x1fbf_0600`, `0x1fbf_0700` | |
| i2c0, i2c1 | `0x1fbf_8000`, `0x1fbf_8100` | |
| pcie0, pcie1, pcie2 | `0x1fc0_0000`, `0x1fc2_0000`, `0x1fc4_0000` | |

## UARTs

| UART | Base | Driver | Clock |
|---|---|---|---|
| uart1 | `0x1fbf_0000` | `ns16550` | 1.8432 MHz |
| uart2 | `0x1fbf_0300` | `airoha,en7523-uart` | 7.3728 MHz |
| hsuart3 | `0x1fbe_1000` | `airoha,en7523-uart` | 7.3728 MHz |
| uart4 | `0x1fbf_0600` | `airoha,en7523-uart` | 7.3728 MHz |
| uart5 | `0x1fbf_0700` | `airoha,en7523-uart` | 7.3728 MHz |

Sources: [source][DTSI].

> [!CAUTION]
> **The `en7523-uart` ports run at the wrong baud for some settings on OpenWrt 6.18.** Asking
> for 230400 gives 115200 on uart2. On hsuart3, asking for 460800 gives 921600, while 230400
> gives 230400 [reported][T3788][T3804]. Measure the rate a setting gives before relying on
> it.

Two vendor registers set each port's rate. `XINCLKDR` divides the input clock, and `XYD`
scales the result by x/y, with y at 65000 [source][UART8250][UARTOWRT]. The mainline driver
takes that input as a fixed 20 MHz, whatever the tree's `clock-frequency` says
[source][UART8250]. Two drivers program the registers:

- **OpenWrt's 6.18 kernels:** a patch adds `8250_en7523.c`, bound through `8250_of`. It
  treats every `airoha,en7523-uart` port alike, with an 8-byte FIFO [source][UARTOWRT].
  OpenWrt's tree gives hsuart3 that compatible as well [source][DTSI].
- **Mainline Linux, from 7.4-rc1:** `8250_airoha.c` binds `airoha,en7523-uart` and
  `airoha,an7581-hsuart`. For the HSUART it halves x, and it gives the HSUART a 128-byte FIFO
  against the UART's 8 bytes [source][UART8250]. hsuart3 takes those settings only under the
  HSUART compatible.

## GPIO and pin mux

The GPIO controller and the PWM share the block at `0x1fbf_0200`. Inputs read at
`0x1fbf_0204` for GPIO0-31 and `0x1fbf_0270` for GPIO32-63 [reported][T3983]. A fix for
edge-triggered GPIO interrupts entered Linux 6.18.52 [reported][T3983].

The chip SCU's registers from `0x1fa2_0214` select pin functions [source][PINCTRL]:

| Register | Bits | Function |
|---|---|---|
| `0x1fa2_0214` | 14 | MDIO master |
| `0x1fa2_0214` | 3 to 10 | The two LED functions of each of switch ports 0 to 3 |
| `0x1fa2_021c` | 3, 4 | uart2, and its CTS and RTS |
| `0x1fa2_021c` | 5, 6 | hsuart, and its CTS and RTS |

`0x1fa2_0214` resets to `0x0000_4028`, which enables the MDIO master and the LED functions of
two switch ports [reported][T3737]. Those are its bits 14, 5 and 3. Bits 3 and 5 give GPIO33
and GPIO34, uart2's CTS and RTS pins, to the LEDs [source][PINCTRL]. The hsuart takes GPIO15
and GPIO16 for TX and RX, and GPIO13 and GPIO14 for CTS and RTS [source][PINCTRL]. The
W1700K's stock firmware writes `0x29` to `0x1fa2_021c` before it starts its GNSS daemon: the
PON, uart2 and hsuart functions [measured, 2026-12-04][DUMP].

Posters brought up a GNSS receiver on the HSUART by writing `0x4020` or `0x4000` to
`0x1fa2_0214` with `devmem` [reported][T3731][T3740]. The first clears bit 3, and the second
bits 3 and 5. Neither value touches the hsuart's pins or its bit in `0x1fa2_021c`
[source][PINCTRL]. How the write brings the receiver up is not established.

Bit 3 of the register at `0x1fb0_009c` routes the USB2
SerDes. It must be 0 for pcie2 to use that SerDes [reported][T276][T280].

## PCIe

| Controller | Base | Memory window | PHY |
|---|---|---|---|
| pcie0 | `0x1fc0_0000` | `0x2000_0000`, 64 MiB | The 2-lane PHY, lane 0 |
| pcie1 | `0x1fc2_0000` | `0x2400_0000`, 64 MiB | The 2-lane PHY, lane 1 |
| pcie2 | `0x1fc4_0000` | `0x2800_0000`, 64 MiB | The USB1 PHY's USB 3 SerDes |

Sources: [source][DTSI][SDR].

pcie0 can take pcie1's MAC as its second lane, as one x2 port. The board's tree then names
both MACs and both reset outputs on pcie0, and disables pcie1 [source][DTS]. The root ports
read `14c3:6899` [consensus][T2701][B166].

PCIe DMA is not cache-coherent: no `dma-coherent` property, no coherent interconnect
[source][SDR]. Software must invalidate each receive buffer before the CPU reads it.

The root ports' Max Payload Size is 128 bytes [reported][SDR]. ASPM L0s and L1 are on by
default. With them on, an MT7996's DMA into DRAM reached 0.32 GB/s, against 1.44 GB/s with
ASPM off [reported][SDR].

A pcie0 x2 link trains at Gen2 under OpenWrt's 6.18 kernels:
`8.000 Gb/s available ... limited by 5.0 GT/s PCIe x2 link` [consensus][T3014][T3683]. A
6.12 kernel retrained it to Gen3 by toggling the SerDes [reported][T3453].

> [!CAUTION]
> **A CPU read that the endpoint never completes hard-locks the SoC.** No panic and no AER log
> follow, even with completion timeouts enabled on both ends [reported][SDR]. Keep register
> reads to an endpoint's documented addresses.

The PCIe reset outputs (`PERSTOUT`) have a dedicated control in the SCU. For the PCIe
controller's reset logic, 0 asserts and 1 releases [source][ACK72].

## Thermal

The thermal block `airoha,en7581-thermal` sits at `0x1efb_d000`. Its sensor 0 reads the main
ADC and sensor 1 the CPU [source][DTSI]. The `cpu-thermal` zone's trips [source][DTSI]:

| Trip | Temperature | Action |
|---|---|---|
| Hot | 95 °C | Cools all four cores |
| Critical | 120 °C | Shuts down |

On the W1700K the CPU zone idles about 41 °C, and a full load on four cores raises it less than
1 °C [reported][SDR]. At 1.4 GHz under the `performance` governor it read 62-63 °C
[reported][YMXS].

## Crypto

### EIP93

The Inside Secure EIP93 at `0x1fb7_0000` is a look-aside engine, `inside-secure,safexcel-eip93ies`,
on SPI 44 [source][DTSI]. Linux identifies it as `EIP93:3:0:1,PE(0xfe007:0x41710041)`
[consensus][T50][B372].

Through AF_ALG, AES-128-CBC reaches about 101 MB/s with 16 KiB requests [reported][B374].
Software is faster below 512-byte requests, and for every hash [reported][B374]. OpenSSL's
AES-128-CTR runs 126.9 MB/s on the engine and 67.9 MB/s in software, at 16 KiB
[reported][T3863].

### Inline IPsec engine

A second engine processes IPsec ESP inline with the frame engine. The vendor tree names it
`ipsec@1fbfa000`, `econet,ecnt-ipsec`, on SPI 79 [reported][T3571]. It handles tunnel mode only,
at about 4-5 Gb/s [reported][T3571][B343]. It exposes no raw cipher, so it cannot accelerate
WireGuard [reported][B346][B354]. An RFC driver was posted to netdev on 2026-06-14
[reported][T3668].

### TRNG

The TRNG at `0x1faa_1000` runs in DRBG mode under Linux [reported][B166].

## Sources

Citation keys:

- `[DTSI]`: OpenWrt `target/linux/airoha/dts/an7581.dtsi`, main branch at commit
  `fb742de8e512` (2026-11-25).
- `[DTS]`: the same tree's `an7581-w1700k-ubi.dts` and `an7581-gemtek-common.dtsi`.
- `[NVMEM]`: the same tree's
  `patches-6.18/231-nvmem-airoha-smc-efuses-Fix-the-SMC-function-ID-for-eFuse-read.patch`,
  from commit `7445c6917638` (2026-11-11).
- `[UARTOWRT]`: the same tree's `patches-6.18/886-uart-add-en7523-support.patch`.
- `[UART8250]`: Linux commit `92a8133c44de`, "serial: 8250: Add Airoha SoC UART and HSUART
  support" (2026-09-23), first in v7.4-rc1. Read: `drivers/tty/serial/8250/8250_airoha.c`,
  and the port types the commit adds to `8250_port.c`.
- `[PINCTRL]`: Linux `drivers/pinctrl/airoha/pinctrl-an7581.c`, master branch read
  2026-12-04, last changed in commit `449938968136` (2026-09-01): the chip SCU's
  pin-function registers and the pin groups.
- `[SDR]`: h0m3us3r/w1700k-sdr at commit `0b0413e`: `include/hw/an7581/pcie.h`, `memmap.h`
  and `w1700k_board.h`. Its measurements were taken on the project's own W1700K units, so
  they are graded `[reported]` here.
- `[ACK72]`: ACK72/openwrt-w1700k-builds at commit `2ca01b7`, the description of
  `patches/w1700k/0004-airoha-initialize-perstout-reset-value.patch`.
- `[YMXS]`: ymxs/w1700k-openwrt at commit `fda97fb`, `BUG_REPORT.md`: the CPU table, the
  power-domain formula, three kernel panics and the thermal readings.
- `[PMDOMAIN]`: commit `767a8f98942b`, "airoha: fix cpufreq and PM domain drivers for
  AN7581" (2026-02-12). It sits in a fork in the openwrt/openwrt repository network, off the
  main branch, and forum post [T1884] links it. Read: its `airoha-cpu-pmdomain` driver, with
  the CPU PLL and clock-source registers its author took from the vendor BL31. This revision
  logs `CPU PLL frequency`, not the `ubi2` build's lines.
- `[PMDOMAIN618]`: Gilly1970/Gemtek-W1700K-6.18 at commit `5e15b8a02c1c` (2026-06-03),
  `openwrt-patches/999-02-01-pmdomain-airoha-Add-Airoha-CPU-PM-Domain-support.patch`: a later
  revision of the driver for Linux 6.18. It falls back to the PLL registers and logs both of
  the `ubi2` build's lines. The `ubi2` build's own copy is not pinned:
  OpenWRT-fanboy/OpenW1700k's `ubi2` branch at `814759483bbc`, its last commit before the
  build, does not carry these lines.
- `[CPUFREQPR]`: OpenWrt pull request 27661, "airoha: an7581: add cpufreq fallback for old
  ATF", opened 2026-12-19 and open as of 2026-12-20. Read: its description, which states the
  vendor BL31's frequency calls, the fallback and its author's test.
- `[TEARDOWN]`: hungvu.tech, "Quantum Fiber W1700K teardown, board view, and UART pins",
  2024-10-01: a stock boot log.
- `[T<n>]`: post n of the OpenWrt forum thread "Quantum Fiber W1700k support", topic 222776,
  read 2026-11-07 through post 4049 and 2026-11-25 through post 4084.
- `[B<n>]`: post n of the OpenWrt forum thread "Gemtek W1700K Community Builds", topic 249319,
  read 2026-11-07 through post 530 and 2026-11-25 through post 531.

Captures from the W1700K reference unit, a HW2.1 unit, kept with its evidence outside this
repository. All were taken on 2026-12-04:

- `[STOCKLOG]`: the console from power-on through the stock firmware's boot. At the vendor
  U-Boot's prompt it includes `md.l 0x1fb0005c 1`.
- `[INSTALLLOG]`: the console of the first boots of the community `ubi2` and `SNAPSHOT`
  builds.
- `[PROBE]`: sysfs, `/proc` and debugfs output from the running community `SNAPSHOT` build,
  Linux 6.18.64, the clock tree among it.
- `[DUMP]`: `nanddump` images of the stock partitions, read in the stock firmware's failsafe
  shell. The stock root filesystem's `/etc/init.d/anld` was read from them.
