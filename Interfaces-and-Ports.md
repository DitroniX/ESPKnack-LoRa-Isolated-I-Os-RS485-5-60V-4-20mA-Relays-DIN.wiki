## Interfaces

The **ESPKnack** uses a mix of I2C, SPI and UART for interfacing to the related devices.

[Pin Matrix](https://github.com/DitroniX/ESPKnack-LoRa-Isolated-I-Os-RS485-5-60V-4-20mA-Relays-DIN/wiki/GPIO-Pin-Matrix)

## I2C

### GPIO Pin Mapping

I2C is connected to:

 - SDA - GPIO 06
 - SCL - GPIO 07

### Devices

 I2C is used for the following devices:

 - Hex **0x21** (33)	 **TCA6408A** GPIO Expander
 - Hex **0x49** (73)	 **ADS1115** 16-bit ADC
 - Hex **0x4A** (74)	 **TMP102** Temperature Sensor
 - Hex **0x50** (80)	 **EEPROM**
 - Hex 0x58 (88)	 EEPROM (Reserved Address)
 - Hex **0x68** (104)	 **DS3231SN** RTC


## SPI

### GPIO Pin Mapping

 - MOSI - GPIO 18
 - MISO - GPIO 20
 - SCLK - GPIO 19

### Devices

SPI  is used for the following device:

 - **LoRa** E22-900MM225
	 - Chip Select - GPIO 14

## UART

### GPIO Pin Mapping

 - RS485 RXD - GPIO 4
 - RS485 TXD - GPIO 5
 - RS485 RX Enable - GPIO 23

### Devices

 - **RS485** CS48520D  Interface

## RGB

### GPIO Pin Mapping

 - WS2812 - GPIO 8

## LED

### GPIO Pin Mapping

 - RED - GPIO 22
 - 
## FET

### GPIO Pin Mapping

 - PWM- GPIO 15 (Via Output FET)

## TCA6408A GPIO Expander

### Inputs
 - P0 - OPTO_ISO (Galvanically Isolated Differential Input) 
 - P1 - OPTO_24V (24V Tolerant Single Ended Input to GND)
 - P2 - GPIO_P2_IN (5V Tolerant)
 - P3 - GPIO_P3_IN (GPI or User Solder Pad)
 
### Outputs
- P4 - OPTO_OUT (Via OPTO Isolator to Differential Output)


### Input or Output
- P5 - GPIO_P5 (Direct Connection to Terminal Header)
- P6 - GPIO_P6 (Direct Connection to Terminal Header)
- P7 - GPIO_P7 (Direct Connection to Terminal Header)

## ADS1115 ADC 16bit

 - ADC0 - DCV (5-60V Voltage Monitor)
 - ADC1 - 4-20mA Current Loop
 - ADC2 - Analogue Voltage Input (Direct Connection to Terminal Header)
 - ADC3 - Analogue Voltage Input (Direct Connection to Terminal Header)


## Expansion Header

* 1 - Ground
* 2 - 3V3
* 3 - 5V
* 4 - GP02
* 5 - SCL
* 6 - SDA
* 7 - /PGM
* 8 - /RST
* 9 - RGB LED (GP08)
* 10 - USB UART D-
* 11 - USB UART D+
* 12 - Ground