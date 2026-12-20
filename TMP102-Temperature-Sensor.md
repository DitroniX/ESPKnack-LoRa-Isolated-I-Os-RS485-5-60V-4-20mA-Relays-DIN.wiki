The **ESPKnack** includes a Texas Instruments TMP102.

* Digital Temperature Sensor
* Accuracy 0.5°C (–25°C to +85°C)
* Low Quiescent Current (10uA)
* Resolution 12bit
* I2C Commands
* Supported by Various Libraries

### Datasheet

[TMP102 Datasheet](https://github.com/DitroniX/ESPuno-Pi-Zero_WiFi-BT-Zigbee-Thread-60V/blob/main/Datasheets%20and%20Information/TMP102%20Datasheet.pdf)

### I2C

Control of the TMP102 is via I2C.  The address is 0x4A.

 * Hex 0x21 (33)	 TCA6408A GPIO Expander
 * Hex 0x49 (73)	 ADS1115 16-bit ADC
 * Hex 0x4A (74)	 TMP102 Temperature Sensor
 * Hex 0x50 (80)	 EEPROM
 * Hex 0x58 (88)	 EEPROM (Reserved Address)
 * Hex 0x68 (104)	 DS3231 RTC

### GPIO

The /Alert output, from the TMP102 Pin 3, is connected to Test Point only.  This is pulled HIGH by default.

This outputs primary function is an Active LOW Output upon a preset temperature Alert.

## Related board reference

[Board devices and functions](https://github.com/DitroniX/ESPKnack-LoRa-Isolated-I-Os-RS485-5-60V-4-20mA-Relays-DIN/wiki/Board-Devices-and-Functions) connects the devices with their purpose, interfaces, and firmware references.
