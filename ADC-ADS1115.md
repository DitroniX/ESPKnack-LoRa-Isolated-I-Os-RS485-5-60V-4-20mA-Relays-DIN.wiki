The **ESPKnack** includes an onboard high-precision, 16-bit analog-to-digital converter (ADC) with 4-channel capability and a programmable gain amplifier (PGA)

Four inputs are assigned - ADC0 to ADC4.

* ADC 0 - DC Input Voltage Sensing.  This is scaled 0-3V3 to 0-80V DC.
* ADC 1 - 4-20mA Current Loop Voltage Sensing. This is scaled (0)4mA to 20mA to 0-3V3 DC.
* ADC 2 - DC Input Voltage Sensing.  This is scaled 0-3V3 to 0-80V DC.
* ADC 3 - DC Input Voltage Sensing.  This is scaled 0-3V3 to 0-80V DC.

ADS2 and ADC3, may be used either as 0 to 3V3 or scaled setting the high voltage jumpers on the board.  This scaling 0-80V DC to 0-3V3.

Scaling Approx. for ADC0, ADC2, ADC3).

05V - 0.17V

12V - 0.46V

20V - 0.78V

30V - 1.18V

40V - 1.57V

50V - 1.97V

60V - 2.36V

75V - 2.96V

80V - 3.16V


***


Test code in the repository provides the below example:

![ESPKnack ADC Example](https://github.com/DitroniX/ESPKnack-LoRa-Isolated-I-Os-RS485-5-60V-4-20mA-Relays-DIN/blob/main/Datasheets%20and%20Information/ADC%20Example%20Values.png)

## Related board reference

[Board devices and functions](https://github.com/DitroniX/ESPKnack-LoRa-Isolated-I-Os-RS485-5-60V-4-20mA-Relays-DIN/wiki/Board-Devices-and-Functions) connects the devices with their purpose, interfaces, and firmware references.
