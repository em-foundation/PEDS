# Renesas DA14531-00 Pro Development Kit · SmartBond SDK6

- INHERITS [Renesas DA1453x Pro Development Kit · DA14531-00](../elements/renesas/da1453x-devkt-p.md)

- Software stack: Renesas SmartBond SDK6 6.0.24.1464 with the DA14531 ROM BLE stack
- Toolchain: GNU Arm Embedded Toolchain 10.3-2021.10 (GCC 10.3.1)
- Build environment: Windows, Python build helper, size optimization and link-time optimization
- Programmer: SmartSnippets Toolbox 5.0.28.4280 via the onboard J-Link
- Boot path: application executes from SRAM; boot from motherboard SPI flash at 3.0 V Buck or load into SRAM via SWD at 1.5 V Boost
- Low-power clock: SDK6 internal RCX oscillator (`LP_CLK_RCX20`)
- Application sleep mode: SDK6 extended sleep (`ARCH_EXT_SLEEP_ON`)

## Basic BlueJoule GATT configuration

- Peripheral: Basic GATT using the native SDK6 build target `renesas-da14531-sdk6`
- Advertising: connectable, channel 37 only, requested TX power 0 dBm
- Current firmware recipe: nominal 30 ms advertising interval with advertising eligible to restart one second after connection establishment and after disconnect
- Benchmark supply (3V0-J): nominal 3.0 V, Buck mode, SPI-flash boot.
- Benchmark supply (1V5-J): nominal 1.5 V, Boost mode, SWD SRAM load; both motherboard J4 shunts removed, external supply through the analyzer to J4 pin 2 (V1), daughterboard J2 shunts fitted, and motherboard J1 V_FL (pins 1–2) open to isolate SPI flash from the boosted rail.
- Record actual voltage, analyzer connection, and firmware revision with each capture.

- [DA14531 product and SDK documentation](https://www.renesas.com/en/products/da14531)
- [SmartSnippets Toolbox documentation](https://lpccs-docs.renesas.com/UM-B-139-Getting-Started-with-DA14531-TINY-Module/Software_Development_Tools/Software_Development_Tools.html)
