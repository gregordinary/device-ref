# EAIDK-310 corrections and gotchas

This document covers the EAIDK-310, an RK3228H board. It records device-tree values in
circulation that the board's schematic contradicts, and the traps of a mainline bring-up. The
[hardware reference](hardware-reference.md) states every value here correctly.

Each corrected value rests on the schematic, and on the factory device tree where it states the
same thing.

## Corrected claims

The wrong values come from one published mainline device tree [LJJ13], the most complete one for
the board.

### vccio3 is the SD card's rail, not 1.8 V

The published tree gives `vccio3-supply = <&vcc_18>` [LJJ13].

`vccio3` is fed by `VCCIO_SD`, which starts at 3.3 V [source][SCH]. The wrong supply sets the
SD pads for 1.8 V while the rail is at 3.3 V, which can damage them [inferred]. Name the
switchable SD rail as `vccio3-supply`.

`vccio4` is the domain that is fixed at 1.8 V. It serves the Wi-Fi module.

### The SD voltage select is gpio2 PC0

The published tree switches the SD I/O voltage with gpio1 PD4 [LJJ13].

The pin is gpio2 PC0: high is 3.3 V, and low is 1.8 V [source][SCH]. Gpio1 PD4 is the SoC's
32 kHz output, and its path is not fitted. With the wrong pin, Linux moves a card to 1.8 V
signaling while the bus stays at 3.3 V.

### The USB 3.0 port's power enable is gpio0 PA0

The published tree has one USB supply, on gpio0 PA2, and never drives gpio0 PA0 [LJJ13].

Gpio0 PA0 enables the USB 3.0 port's 5 V, active high [source][SCH][VDTS]. Gpio0 PA2 has no
effect, because its series resistor is not fitted. Without gpio0 PA0, the USB 3.0 port
probably has no power [inferred].

### The Ethernet LEDs are gpio2 PC5 and PC6

The published tree puts them on gpio2 PB5 and PB6 [LJJ13]. The schematic puts link on PC5 and
data on PC6, both active high [source][SCH].

The same tree also has LEDs on the RK805's GPIOs. Those reach only header pins 37 and 38, and
the board has no LED there.

## Traps

### The internal PHY takes the header's i2c0 pins

`rk3328.dtsi` gives the internal PHY two LED pins that are `i2c0` on this board. Both cannot
work at once. Remove `pinctrl-names` and `pinctrl-0` from the `phy` node to use `i2c0`
[source][LINUX].

### The factory loader ignores a bootable card

The BootROM tries eMMC before SD (see [the boot order](../boot-firmware.md#boot-order)). With
the factory loader on the eMMC, a card laid out for mainline u-boot does not start. The board
starts its factory system instead [measured, 2026-12-28][LOG].

[Hold Maskrom through reset](hardware-reference.md#starting-from-a-card-with-the-emmc-in-place)
to start the card. The first lines of the serial console show which loader ran.

### A 4K monitor slows the whole board

A console at 3840x2160 and 60 Hz leaves the processor about a tenth of its memory bandwidth
[measured, 2026-12-28, 7.4.0][LOG]. Linux chooses that mode by itself on a 4K monitor. Turn the
display off before measuring anything, or select a smaller mode.
[The cost of 4K](../display-reference.md#the-bandwidth-cost-of-4k) has the figures.

### Bluetooth waits for the RK805 clock

A tree that takes the module's 32 kHz clock from the RK805 needs `CONFIG_COMMON_CLK_RK808`.
Without it, the Bluetooth driver defers its probe forever [reported][LJJ13]. Arm64's
`defconfig` sets it [source][LINUX].

### Header pin 26 selects the eMMC voltage

Header pin 26 is gpio2 PB4, which the SoC reads at reset to choose the eMMC pads' voltage
[source][SCH]. A device that pulls the pin low during reset selects 3.3 V for pads whose rail
is at 1.8 V. The eMMC can then fail to start [inferred].

## Sources

Citation keys:

- `[SCH]`: the board schematic, `EAIDK310_MAINBOARD` V0.1, 2019-05-08, from the vendor's
  download package.
- `[VDTS]`: `rk3228h-eaidk.dtsi`, from the vendor's 4.4.167 kernel source package.
- `[LOG]`: serial console and shell captures of the reference unit, 2026-12-28, kept outside this
  repository.
- `[LINUX]`: Linux at tag `v7.4`: `arch/arm64/boot/dts/rockchip/rk3328.dtsi` and
  `arch/arm64/configs/defconfig`.
- `[LJJ13]`: github.com/ljj13/EAIDK-310 at commit `cd68a7a`,
  `kernel/linux-6.18.71-eaidk310-wifi3/dts/rk3328-eaidk-310.dts`.
