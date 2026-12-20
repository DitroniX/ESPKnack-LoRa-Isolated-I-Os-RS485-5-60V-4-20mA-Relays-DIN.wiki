The TCA6408A GPIO Expander has 8 GPIOs and is controlled via I2C.

The ports are are connected as follows:

**Inputs**
* P0 - OPTO_ISO (Galvanically Isolated Differential Input)
* P1 - OPTO_24V (24V Tolerant Single Ended Input to GND)
* P2 - GPIO_P2_IN (5V Tolerant)
* P3 - GPIO_P3_IN (GPI or User Solder Pad)

**Outputs**
* P4 - OPTO_OUT (Via OPTO Isolator to Differential Output)
* P6 - GPIO_P6 Relay 1
* P7 - GPIO_P7 Relay 2

**Input or Output**
* P5 - GPIO_P5 (Direct Connection to Terminal Header)


### Datasheet

[TCA6408A Datasheet](https://github.com/DitroniX/ESPKnack-LoRa-Isolated-I-Os-RS485-5-60V-4-20mA-Relays-DIN/blob/main/Datasheets%20and%20Information/TCA6408A%208bit%20GPIO%20Datasheet.pdf)

### I2C

Control of the TCA6408A is via I2C.  The address is 0x21.

 * Hex 0x21 (33)	 TCA6408A GPIO Expander
 * Hex 0x49 (73)	 ADS1115 16-bit ADC
 * Hex 0x4A (74)	 TMP102 Temperature Sensor
 * Hex 0x50 (80)	 EEPROM
 * Hex 0x58 (88)	 EEPROM (Reserved Address)
 * Hex 0x68 (104)	 DS3231 RTC

### GPIO

The /INT output from the TCA6408A (Pin 11), is connected to The ESP32-C6 GPIO 0.  This is pulled HIGH by default.

This can be configured to detect input changes and maybe set a interrupt within your firmware.

## Related board reference

[Board devices and functions](https://github.com/DitroniX/ESPKnack-LoRa-Isolated-I-Os-RS485-5-60V-4-20mA-Relays-DIN/wiki/Board-Devices-and-Functions) connects the devices with their purpose, interfaces, and firmware references.
