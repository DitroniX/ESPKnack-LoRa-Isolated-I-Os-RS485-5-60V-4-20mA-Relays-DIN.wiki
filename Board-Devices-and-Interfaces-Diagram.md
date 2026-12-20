# Board devices and interfaces diagram

Graphical device, interface, and power overviews for the board revisions below. Each variant is checked against its own schematic.

[Board devices and functions](https://github.com/DitroniX/ESPKnack-LoRa-Isolated-I-Os-RS485-5-60V-4-20mA-Relays-DIN/wiki/Board-Devices-and-Functions) is the canonical device and firmware reference. [Schematic diagrams](https://github.com/DitroniX/ESPKnack-LoRa-Isolated-I-Os-RS485-5-60V-4-20mA-Relays-DIN/wiki/Schematic-Diagrams) provide the component-level wiring.

## ESPKnack — 1.2604.105

<a href="https://github.com/DitroniX/ESPKnack-LoRa-Isolated-I-Os-RS485-5-60V-4-20mA-Relays-DIN/blob/main/Datasheets%20and%20Information/Diagrams/espknack-Board-Devices-and-Interfaces-1.2604.105-r2.pdf" target="_blank" rel="noopener noreferrer">Printable PDF — ESPKnack — A3 landscape</a> · <a href="https://raw.githubusercontent.com/DitroniX/ESPKnack-LoRa-Isolated-I-Os-RS485-5-60V-4-20mA-Relays-DIN/main/Datasheets%20and%20Information/Diagrams/espknack-Board-Devices-and-Interfaces-1.2604.105-r2.svg" target="_blank" rel="noopener noreferrer">Vector SVG</a>

<a href="https://raw.githubusercontent.com/DitroniX/ESPKnack-LoRa-Isolated-I-Os-RS485-5-60V-4-20mA-Relays-DIN/main/Datasheets%20and%20Information/Diagrams/espknack-Board-Devices-and-Interfaces-1.2604.105-r2.png" target="_blank" rel="noopener noreferrer"><img src="https://raw.githubusercontent.com/DitroniX/ESPKnack-LoRa-Isolated-I-Os-RS485-5-60V-4-20mA-Relays-DIN/main/Datasheets%20and%20Information/Diagrams/espknack-Board-Devices-and-Interfaces-1.2604.105-r2.png" alt="ESPKnack board devices and interfaces diagram" /></a>

**Click the image to open it full size in a new tab.** The PDF is one A3 landscape page with 8 mm print margins; scale it to the paper size selected in your print dialog.

- TCA6408A controls additional I/O and relays.
- CA-IS2092 provides the isolated RS485 interface.
- SSP9481 → 5 V; NCP167 → 3.3 V; SX1308 boost.

Schematic source: **ESPKnack ESP32-C6 SX1262 SDK 1.2604.105.sch**, 1 sheet. The source fingerprint is recorded in the coverage file. Assembly options and user-added peripherals are not automatically fitted.

<details>
<summary>Schematic-to-diagram coverage — 246 physical parts</summary>

Every packaged part in the reviewed schematic is accounted for below. Named devices appear on the diagram; resistors, capacitors, protection devices, connectors, and test points may be grouped in a functional block or supporting-circuit detail. Drawing frames and supply symbols are not physical devices.

[Download coverage CSV](https://raw.githubusercontent.com/DitroniX/ESPKnack-LoRa-Isolated-I-Os-RS485-5-60V-4-20mA-Relays-DIN/main/Datasheets%20and%20Information/Diagrams/espknack-Board-Devices-and-Interfaces-1.2604.105-r2-coverage.csv) · [Coverage JSON and source fingerprint](https://raw.githubusercontent.com/DitroniX/ESPKnack-LoRa-Isolated-I-Os-RS485-5-60V-4-20mA-Relays-DIN/main/Datasheets%20and%20Information/Diagrams/espknack-Board-Devices-and-Interfaces-1.2604.105-r2-coverage.json)

| Reference | Device / value | Schematic sheet | Diagram block or associated detail |
| --- | --- | --- | --- |
| K1 | SRD-05VDC | 1 | GPIO, analogue, and local control |
| K2 | SRD-05VDC | 1 | GPIO, analogue, and local control |
| H1 | HOLE-PAD | 1 | Supporting circuitry and interconnect |
| H3 | HOLE-PAD | 1 | Supporting circuitry and interconnect |
| U2 | CA-IS2092 | 1 | Serial interfaces and programming |
| TB9 | TB3-OR | 1 | Supporting circuitry and interconnect |
| TB1 | TB3-BK | 1 | GPIO, analogue, and local control |
| TB3 | TB3-BK | 1 | GPIO, analogue, and local control |
| TB8 | TB3-GY | 1 | GPIO, analogue, and local control |
| TB6 | TB3-GN | 1 | Supporting circuitry and interconnect |
| TB10 | TB3-OR | 1 | Supporting circuitry and interconnect |
| TB7 | TB3-GN | 1 | GPIO, analogue, and local control |
| TB5 | TB3-GY | 1 | Supporting circuitry and interconnect |
| TB2 | TB3-BK | 1 | Serial interfaces and programming |
| TB4 | TB3-GN | 1 | Supporting circuitry and interconnect |
| H4 | HOLE-PAD | 1 | Supporting circuitry and interconnect |
| H2 | HOLE-PAD | 1 | Supporting circuitry and interconnect |
| U16 | TMP102 | 1 | I²C devices |
| C37 | 100n 10V | 1 | Supporting circuitry and interconnect |
| S1 | SW | 1 | Serial interfaces and programming |
| C40 | 100n 10V | 1 | Serial interfaces and programming |
| D16 | RB168VAM150 | 1 | Supporting circuitry and interconnect |
| J4 | TYPE C 16P | 1 | Serial interfaces and programming |
| R72 | 5K1 | 1 | Supporting circuitry and interconnect |
| R73 | 5K1 | 1 | Supporting circuitry and interconnect |
| U19 | UMH3N | 1 | Serial interfaces and programming |
| U17 | TPD4E1U06DCKR | 1 | Serial interfaces and programming |
| C53 | 100n 10V | 1 | Supporting circuitry and interconnect |
| C55 | 22u 10V | 1 | Supporting circuitry and interconnect |
| C58 | 100n 10V | 1 | Supporting circuitry and interconnect |
| U4 | ESP32-C6 U.FL | 1 | Controller and host |
| U20 | SSP9481 | 1 | Supply and power distribution |
| L1 | 15u 850mA | 1 | Supporting circuitry and interconnect |
| R74 | 124K | 1 | Supporting circuitry and interconnect |
| R79 | 23K7 | 1 | Supporting circuitry and interconnect |
| C48 | 100n 10V | 1 | Supporting circuitry and interconnect |
| D20 | RB168VAM150 | 1 | Supporting circuitry and interconnect |
| C47 | 100n 100V | 1 | Supporting circuitry and interconnect |
| R78 | 124K | 1 | Supporting circuitry and interconnect |
| C49 | 22u 10V | 1 | Supporting circuitry and interconnect |
| C50 | 22u 10V | 1 | Supporting circuitry and interconnect |
| D14 | Blue | 1 | Supporting circuitry and interconnect |
| F1 | 500mA/1A | 1 | Supporting circuitry and interconnect |
| D17 | RB168VAM150 | 1 | Supporting circuitry and interconnect |
| U18 | CH343P | 1 | Serial interfaces and programming |
| R76 | 124K | 1 | Supporting circuitry and interconnect |
| R77 | 23K7 | 1 | Supporting circuitry and interconnect |
| D19 | Green | 1 | Supporting circuitry and interconnect |
| C44 | 10u 100V | 1 | Supporting circuitry and interconnect |
| C45 | 10u 100V | 1 | Supporting circuitry and interconnect |
| C46 | 10u 100V | 1 | Supporting circuitry and interconnect |
| C54 | 22u 10V | 1 | Supporting circuitry and interconnect |
| D21 | Green | 1 | Supporting circuitry and interconnect |
| R75 | 23K7 | 1 | Supporting circuitry and interconnect |
| C5 | 100n 10V | 1 | Supporting circuitry and interconnect |
| D12 | WS2812B | 1 | GPIO, analogue, and local control |
| C29 | 100n 10V | 1 | Supporting circuitry and interconnect |
| S2 | SW | 1 | Serial interfaces and programming |
| C4 | 22u 10V | 1 | Supporting circuitry and interconnect |
| C41 | 100n 10V | 1 | Serial interfaces and programming |
| C42 | 100n 100V | 1 | Supporting circuitry and interconnect |
| C52 | 22u 10V | 1 | Supporting circuitry and interconnect |
| C35 | 100n 10V | 1 | Supporting circuitry and interconnect |
| C31 | 22u 10V | 1 | Supporting circuitry and interconnect |
| C30 | 22u 10V | 1 | Supporting circuitry and interconnect |
| C32 | 100n 10V | 1 | Supporting circuitry and interconnect |
| R42 | 5K1 | 1 | I²C devices |
| R1 | 5K1 | 1 | Serial interfaces and programming |
| R5 | 5K1 | 1 | Supporting circuitry and interconnect |
| R3 | 5K1 | 1 | Serial interfaces and programming |
| U21 | NCP167BMX330 | 1 | Supply and power distribution |
| R7 | 120R | 1 | Serial interfaces and programming |
| R4 | 5K1 | 1 | Serial interfaces and programming |
| R8 | 5K1 | 1 | Serial interfaces and programming |
| D3 | SM712 | 1 | Serial interfaces and programming |
| R16 | 124K | 1 | I²C devices |
| R18 | 124K | 1 | I²C devices |
| R19 | 124K | 1 | I²C devices |
| R14 | 124K | 1 | Supporting circuitry and interconnect |
| R15 | 124K | 1 | Supporting circuitry and interconnect |
| R17 | 5K1 | 1 | Supporting circuitry and interconnect |
| 60V | TP | 1 | Supporting circuitry and interconnect |
| 5V | TP | 1 | Supporting circuitry and interconnect |
| D4 | Red | 1 | Serial interfaces and programming |
| VDC | TP | 1 | I²C devices |
| C13 | 100n 10V | 1 | I²C devices |
| R20 | 5K1 | 1 | Supporting circuitry and interconnect |
| D15 | Red | 1 | Supporting circuitry and interconnect |
| R63 | 5K1 | 1 | Controller and host |
| U3 | E22-900M22S | 1 | SPI, radio, and storage |
| C56 | 22u 10V | 1 | Supporting circuitry and interconnect |
| JP1 | 2P | 1 | Supporting circuitry and interconnect |
| JP4 | PINHD-1X4R | 1 | I²C devices |
| C57 | 22u 10V | 1 | Supporting circuitry and interconnect |
| C10 | 100n 10V | 1 | Supporting circuitry and interconnect |
| R25 | 5K1 | 1 | Controller and host |
| R24 | 5K1 | 1 | Controller and host |
| R26 | 5K1 | 1 | Controller and host |
| R29 | 5K1 | 1 | Controller and host |
| R31 | 5K1 | 1 | I²C devices |
| R33 | 5K1 | 1 | I²C devices |
| R35 | 5K1 | 1 | Serial interfaces and programming |
| R36 | 5K1 | 1 | Serial interfaces and programming |
| R38 | 5K1 | 1 | Controller and host |
| C9 | 22u 10V | 1 | Supporting circuitry and interconnect |
| C51 | 22u 10V | 1 | Supporting circuitry and interconnect |
| D8 | Red | 1 | Supporting circuitry and interconnect |
| C17 | 100n 10V | 1 | Controller and host |
| C18 | 1n | 1 | Supporting circuitry and interconnect |
| R10 | 5K1 | 1 | Controller and host |
| U9 | P24C64C | 1 | I²C devices |
| C21 | 100n 10V | 1 | Supporting circuitry and interconnect |
| C22 | 22u 10V | 1 | Supporting circuitry and interconnect |
| C11 | 100n 10V | 1 | Supporting circuitry and interconnect |
| R11 | 5K1 | 1 | Controller and host |
| R62 | 5K1 | 1 | SPI, radio, and storage |
| U6 | 2N7002DW | 1 | GPIO, analogue, and local control |
| R12 | 5K1 | 1 | SPI, radio, and storage |
| C12 | 100n 10V | 1 | SPI, radio, and storage |
| R13 | 124K | 1 | SPI, radio, and storage |
| C34 | 22u 10V | 1 | Supporting circuitry and interconnect |
| C14 | 100n 10V | 1 | Supporting circuitry and interconnect |
| 3V3 | TP | 1 | Supporting circuitry and interconnect |
| ALM | TP | 1 | I²C devices |
| U10 | LMV321 | 1 | GPIO, analogue, and local control |
| U11 | LMV321 | 1 | GPIO, analogue, and local control |
| J3 | JST12P | 1 | I²C devices |
| JP7 | 3P | 1 | Supporting circuitry and interconnect |
| JP2 | 2P | 1 | Serial interfaces and programming |
| C2 | 100n 10V | 1 | Supporting circuitry and interconnect |
| C3 | 22u 10V | 1 | Supporting circuitry and interconnect |
| C6 | 22u 10V | 1 | Supporting circuitry and interconnect |
| C7 | 100n 10V | 1 | Supporting circuitry and interconnect |
| C43 | 100n 10V | 1 | Supporting circuitry and interconnect |
| U22 | SX1308 | 1 | Supply and power distribution |
| L2 | 15u 850mA | 1 | Supporting circuitry and interconnect |
| D18 | RB168VAM150 | 1 | Supporting circuitry and interconnect |
| C59 | 100n 100V | 1 | Supporting circuitry and interconnect |
| C60 | 10u 100V | 1 | Supporting circuitry and interconnect |
| F2 | 500mA/1A | 1 | Supporting circuitry and interconnect |
| C63 | 22u 10V | 1 | Supporting circuitry and interconnect |
| C62 | 100n 10V | 1 | Supporting circuitry and interconnect |
| R82 | 5K1 | 1 | Supporting circuitry and interconnect |
| R81 | 100K | 1 | Supporting circuitry and interconnect |
| D22 | Green | 1 | Supporting circuitry and interconnect |
| R80 | 124K | 1 | Supporting circuitry and interconnect |
| U5 | ADS1115 | 1 | I²C devices |
| U14 | PC817C | 1 | GPIO, analogue, and local control |
| U8 | PC817C | 1 | GPIO, analogue, and local control |
| R55 | 5K1 | 1 | Supporting circuitry and interconnect |
| U7 | TCA6408A | 1 | I²C devices |
| R43 | 5K1 | 1 | GPIO, analogue, and local control |
| R47 | 5K1 | 1 | I²C devices |
| R52 | 5K1 | 1 | Controller and host |
| U15 | PC817C | 1 | GPIO, analogue, and local control |
| R56 | 5K1 | 1 | Supporting circuitry and interconnect |
| Z1 | BZX584C3V3 | 1 | Supporting circuitry and interconnect |
| R58 | 124K | 1 | Supporting circuitry and interconnect |
| D11 | Yellow | 1 | GPIO, analogue, and local control |
| R59 | 124K | 1 | Supporting circuitry and interconnect |
| D10 | Yellow | 1 | Supporting circuitry and interconnect |
| D2 | RB168VAM150 | 1 | Supporting circuitry and interconnect |
| D7 | RB168VAM150 | 1 | Supporting circuitry and interconnect |
| U1 | 2N7002DW | 1 | GPIO, analogue, and local control |
| R9 | 23K7 | 1 | I²C devices |
| R2 | 23K7 | 1 | I²C devices |
| R21 | 23K7 | 1 | Controller and host |
| D9 | Red | 1 | Supporting circuitry and interconnect |
| R22 | 23K7 | 1 | I²C devices |
| U12 | HCNR200-500E | 1 | GPIO, analogue, and local control |
| R37 | 100R | 1 | Supporting circuitry and interconnect |
| R41 | 100R | 1 | Supporting circuitry and interconnect |
| R44 | 100R | 1 | Supporting circuitry and interconnect |
| R48 | 100R | 1 | Supporting circuitry and interconnect |
| R30 | 23K7 | 1 | Supporting circuitry and interconnect |
| R34 | 5K1 | 1 | GPIO, analogue, and local control |
| R45 | 5K1 | 1 | GPIO, analogue, and local control |
| R49 | 5K1 | 1 | Supporting circuitry and interconnect |
| C24 | 1n | 1 | GPIO, analogue, and local control |
| TR1 | S9015W | 1 | Supporting circuitry and interconnect |
| R32 | 120R | 1 | Supporting circuitry and interconnect |
| C20 | 100n 10V | 1 | Supporting circuitry and interconnect |
| C19 | 1n | 1 | GPIO, analogue, and local control |
| R27 | 124K | 1 | Supporting circuitry and interconnect |
| R64 | 124K | 1 | Supporting circuitry and interconnect |
| R66 | 5K1 | 1 | I²C devices |
| R67 | 5K1 | 1 | Supporting circuitry and interconnect |
| JP5 | 2P | 1 | Supporting circuitry and interconnect |
| JP6 | 2P | 1 | Supporting circuitry and interconnect |
| R68 | 124K | 1 | Supporting circuitry and interconnect |
| R70 | 5K1 | 1 | I²C devices |
| R71 | 5K1 | 1 | Supporting circuitry and interconnect |
| C33 | 100n 10V | 1 | I²C devices |
| C36 | 100n 10V | 1 | I²C devices |
| D6 | Red | 1 | Supporting circuitry and interconnect |
| D1 | Red | 1 | Supporting circuitry and interconnect |
| JP3 | 2P | 1 | Serial interfaces and programming |
| R53 | 5K1 | 1 | I²C devices |
| U13 | DS3231SN | 1 | I²C devices |
| R40 | 5K1 | 1 | I²C devices |
| C26 | 100n 10V | 1 | Supporting circuitry and interconnect |
| J2 | Batt | 1 | Supporting circuitry and interconnect |
| R57 | 5K1 | 1 | I²C devices |
| Z2 | BZX584C3V3 | 1 | I²C devices |
| R39 | 23K7 | 1 | I²C devices |
| C25 | 100n 10V | 1 | I²C devices |
| R50 | 5K1 | 1 | I²C devices |
| J1 | PAD-SJ1W | 1 | I²C devices |
| C23 | 100n 10V | 1 | Supporting circuitry and interconnect |
| D13 | Yellow | 1 | Controller and host |
| R61 | 5K1 | 1 | Supporting circuitry and interconnect |
| R6 | 5K1 | 1 | Supporting circuitry and interconnect |
| D5 | Yellow | 1 | Serial interfaces and programming |
| JP8 | 2P | 1 | Supporting circuitry and interconnect |
| C38 | 100n 10V | 1 | Supporting circuitry and interconnect |
| C39 | 100n 10V | 1 | Supporting circuitry and interconnect |
| RV2 | VR25V | 1 | GPIO, analogue, and local control |
| RV1 | VR25V | 1 | Supporting circuitry and interconnect |
| R83 | 5K1 | 1 | Supporting circuitry and interconnect |
| C27 | 100n 10V | 1 | Supporting circuitry and interconnect |
| C28 | 100n 10V | 1 | Supporting circuitry and interconnect |
| C15 | 22u 10V | 1 | Supporting circuitry and interconnect |
| C1 | 100n 10V | 1 | I²C devices |
| C8 | 100n 10V | 1 | I²C devices |
| ADC2 | TP | 1 | I²C devices |
| ADC1 | TP | 1 | GPIO, analogue, and local control |
| ADC3 | TP | 1 | I²C devices |
| OP1 | TP | 1 | Supporting circuitry and interconnect |
| LED1 | TP | 1 | Supporting circuitry and interconnect |
| OUT1 | TP | 1 | Supporting circuitry and interconnect |
| C61 | 22u 10V | 1 | Supporting circuitry and interconnect |
| C64 | 10u 100V | 1 | Supporting circuitry and interconnect |
| R54 | 100R | 1 | Supporting circuitry and interconnect |
| R60 | 100R | 1 | Supporting circuitry and interconnect |
| R23 | 5K1 | 1 | I²C devices |
| C16 | 1n | 1 | Supporting circuitry and interconnect |
| R69 | 124K | 1 | I²C devices |
| R65 | 124K | 1 | I²C devices |
| R28 | 124K | 1 | GPIO, analogue, and local control |
| R51 | 5K1 | 1 | I²C devices |
| R84 | 124K | 1 | Supporting circuitry and interconnect |
| J5 | JST6P | 1 | Controller and host |
| R46 | 5K1 | 1 | Controller and host |
| P0 | TP | 1 | GPIO, analogue, and local control |
| P1 | TP | 1 | I²C devices |
| P2 | TP | 1 | I²C devices |

</details>

## Related references

- [Board devices and functions](https://github.com/DitroniX/ESPKnack-LoRa-Isolated-I-Os-RS485-5-60V-4-20mA-Relays-DIN/wiki/Board-Devices-and-Functions)
- [Schematic diagrams](https://github.com/DitroniX/ESPKnack-LoRa-Isolated-I-Os-RS485-5-60V-4-20mA-Relays-DIN/wiki/Schematic-Diagrams)
- [GPIO Pin Matrix](https://github.com/DitroniX/ESPKnack-LoRa-Isolated-I-Os-RS485-5-60V-4-20mA-Relays-DIN/wiki/GPIO-Pin-Matrix)
