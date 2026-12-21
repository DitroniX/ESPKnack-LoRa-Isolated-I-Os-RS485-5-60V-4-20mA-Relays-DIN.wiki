# Board devices and functions

<!-- board-diagram:start -->
## Graphical board overview

[Board devices and interfaces diagram](https://github.com/DitroniX/ESPKnack-LoRa-Isolated-I-Os-RS485-5-60V-4-20mA-Relays-DIN/wiki/Board-Devices-and-Interfaces-Diagram) · [Board devices and functions](https://github.com/DitroniX/ESPKnack-LoRa-Isolated-I-Os-RS485-5-60V-4-20mA-Relays-DIN/wiki/Board-Devices-and-Functions)

<a href="https://github.com/DitroniX/ESPKnack-LoRa-Isolated-I-Os-RS485-5-60V-4-20mA-Relays-DIN/blob/508cb1373e813f23690d78ca7a3fd4124c31cbe7/Datasheets%20and%20Information/Diagrams/espknack-Board-Devices-and-Interfaces-1.2604.105-r2.pdf?v=44405c88ac93b95b" target="_blank" rel="noopener noreferrer">Printable PDF — ESPKnack — A3 landscape</a>

<a href="https://raw.githubusercontent.com/DitroniX/ESPKnack-LoRa-Isolated-I-Os-RS485-5-60V-4-20mA-Relays-DIN/508cb1373e813f23690d78ca7a3fd4124c31cbe7/Datasheets%20and%20Information/Diagrams/espknack-Board-Devices-and-Interfaces-1.2604.105-r2.png?v=fd536dbf4d13fceb" target="_blank" rel="noopener noreferrer"><img src="https://raw.githubusercontent.com/DitroniX/ESPKnack-LoRa-Isolated-I-Os-RS485-5-60V-4-20mA-Relays-DIN/508cb1373e813f23690d78ca7a3fd4124c31cbe7/Datasheets%20and%20Information/Diagrams/espknack-Board-Devices-and-Interfaces-1.2604.105-r2.png?v=fd536dbf4d13fceb" alt="ESPKnack board devices and interfaces diagram" /></a>

Open a diagram in a new tab. The browser fits it to the window; click the image there to zoom to 100%. The diagram page also provides vector artwork and the device and interface overview.
<!-- board-diagram:end -->

This is the canonical device reference for **ESPKnack**. It explains what the main devices do and how firmware communicates with them. Code READMEs link here rather than maintaining another copy of the inventory.

## Hardware source and revision

Latest local schematic reviewed: **ESPKnack ESP32-C6 SX1262 SDK 1.2604.105 Schematic.pdf** (1 sheet).

The fitted components, selected jumpers, and board revision determine the available functions. Optional expansion devices are not automatically fitted.

## Devices and firmware interfaces

| Device or circuit | Purpose | How to communicate with it |
| --- | --- | --- |
| ESP32-C6 | Runs the application and provides the board GPIO and wireless interfaces. | ESP32-C6 framework; peripheral GPIO, I2C, SPI, and UART APIs |
| SX1262 radio module | Provides the LoRa radio interface. LoRaWAN requires the corresponding firmware stack and network settings. | SPI plus reset, busy, and interrupt signals; module-specific radio configuration |
| ADS1115 | Four-channel, 16-bit ADC for the connected analogue sensor and divider circuits. | I2C; ADS1115 driver or explicit register access; scaling is board-specific |
| TMP102 | Measures temperature at the PCB sensor location and provides an alert output. | I2C; TMP102 driver or register access |
| DS3231SN | Provides real-time clock and alarm functions with a backup-battery connection. | I2C; DS3231 driver or register access |
| 24C64-family EEPROM | Stores application parameters or other persistent data. | I2C with a 16-bit memory address; EEPROM driver or register transactions |
| TCA6408A GPIO expander | Adds register-controlled GPIO used by the board output and control circuits. | I2C; TCA6408A register access or matching driver |
| Relay outputs and drivers | Switch external circuits through the fitted relay contacts. The coil driver is controlled separately from the contact circuit. | GPIO or the board GPIO expander; see the pin matrix for control assignments |
| USB-to-UART bridge | Provides a host serial connection for flashing and console output. | USB host driver and MCU UART; no separate board application library is normally required |
| WS2812B status LED | Provides an addressable RGB status indication. | LED data GPIO; use the LED driver selected by the example |
| Galvanically isolated RS-485 transceiver | Connects the MCU UART to the isolated RS-485 side. | UART and direction-enable GPIO; isolation does not implement Modbus or DMX |
| Optocoupled inputs and output | Provide the board isolated digital input/output paths. | GPIO or GPIO-expander input/output states |
| 4–20 mA input conditioning | Converts the current-loop input into a signal for the ADC. | Read the associated ADS1115 channel and apply the board conversion |

## Interface and component references

- [24C64 EEPROM](https://github.com/DitroniX/ESPKnack-LoRa-Isolated-I-Os-RS485-5-60V-4-20mA-Relays-DIN/wiki/24C64-EEPROM)
- [ADC ADS1115](https://github.com/DitroniX/ESPKnack-LoRa-Isolated-I-Os-RS485-5-60V-4-20mA-Relays-DIN/wiki/ADC-ADS1115)
- [ESPKnack Galvanically Isolated RS485](https://github.com/DitroniX/ESPKnack-LoRa-Isolated-I-Os-RS485-5-60V-4-20mA-Relays-DIN/wiki/ESPKnack-Galvanically-Isolated-RS485)
- [Firmware Development Drivers Framework](https://github.com/DitroniX/ESPKnack-LoRa-Isolated-I-Os-RS485-5-60V-4-20mA-Relays-DIN/wiki/Firmware-Development-Drivers-Framework)
- [GP2 Mixed Mode GPIO](https://github.com/DitroniX/ESPKnack-LoRa-Isolated-I-Os-RS485-5-60V-4-20mA-Relays-DIN/wiki/GP2-Mixed-Mode-GPIO)
- [GPIO Pin Matrix](https://github.com/DitroniX/ESPKnack-LoRa-Isolated-I-Os-RS485-5-60V-4-20mA-Relays-DIN/wiki/GPIO-Pin-Matrix)
- [RS‐485](https://github.com/DitroniX/ESPKnack-LoRa-Isolated-I-Os-RS485-5-60V-4-20mA-Relays-DIN/wiki/RS%E2%80%90485)
- [Schematic Diagrams](https://github.com/DitroniX/ESPKnack-LoRa-Isolated-I-Os-RS485-5-60V-4-20mA-Relays-DIN/wiki/Schematic-Diagrams)
- [TCA6408A GPIO Expander](https://github.com/DitroniX/ESPKnack-LoRa-Isolated-I-Os-RS485-5-60V-4-20mA-Relays-DIN/wiki/TCA6408A-GPIO-Expander)
- [TMP102 Temperature Sensor](https://github.com/DitroniX/ESPKnack-LoRa-Isolated-I-Os-RS485-5-60V-4-20mA-Relays-DIN/wiki/TMP102-Temperature-Sensor)
- [What is RS‐485](https://github.com/DitroniX/ESPKnack-LoRa-Isolated-I-Os-RS485-5-60V-4-20mA-Relays-DIN/wiki/What-is-RS%E2%80%90485)

## Firmware and libraries

A board device does not require the same external library in every example. The project source and build configuration determine whether it uses a third-party library, a bundled driver, or framework register access. Power-supply, protection, and simple switching circuitry do not each need a software library.

Start with the [code README](https://github.com/DitroniX/ESPKnack-LoRa-Isolated-I-Os-RS485-5-60V-4-20mA-Relays-DIN/blob/main/Code/README.md). Arduino sketches identify their drivers through their includes and local setup instructions. PlatformIO dependency declarations are listed below without implying that every declared library is exercised by every test.

### ESPKnack_Initial_BringUp

[Build configuration](https://github.com/DitroniX/ESPKnack-LoRa-Isolated-I-Os-RS485-5-60V-4-20mA-Relays-DIN/blob/main/Code/PlatformIO/ESPKnack_Initial_BringUp/platformio.ini) · [Project README](https://github.com/DitroniX/ESPKnack-LoRa-Isolated-I-Os-RS485-5-60V-4-20mA-Relays-DIN/blob/main/Code/PlatformIO/ESPKnack_Initial_BringUp/README.md)

- `robtillaart/I2C_EEPROM @ ^1.9.4`
- `robtillaart/TCA6408A @ ^0.1.1`
- `adafruit/Adafruit NeoPixel @ ^1.15.5`

<details>
<summary>Power, sleep, and current information</summary>

This section can be extended with source-backed operating modes, software power controls, and measured current. Record the supply voltage, device mode, and evidence for every figure. Chip sleep capability is different from the power behaviour of the assembled board. Datasheet values must remain separate from whole-board measurements. No unverified consumption or system sleep figures are asserted here.

</details>
