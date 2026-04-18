As a **FreeRTOS** example for **ESPKnack**, some code was quickly required and as an experiment, **GROK** was used to create the base Arduino code and then this was updated to form working example code.

GROK's code certainly was not initially 100% but the base looked well formatted and commented.

The multi-threading (task scheduling), code needed some light nurturing, partly from my own learning curve of how to 'talk' to GROK.  Updates were initially carried out by adding GROK requests following the code output and then a final manual tweak to add the TTN data.

Appreciate this use of AI has implications but overall, I was impressed with what was produced, in such a small timeframe.  It certainly ticked the box, which in hardware development and testing, is a positive thing.

## What is FreeRTOS

[FreeRTOS](https://docs.espressif.com/projects/esp-idf/en/stable/esp32c6/api-reference/system/freertos.html) is an open source RTOS (real-time operating system) kernel that is integrated into ESP-IDF as a component. 

FreeRTOS code can be used in Arduino IDE and PlatformIO.  It's primarily uses tasks rather than threads, which are waiting for events, thus consume negligible CPU resources, allowing the system to run idle tasks, or enter low-power modes.

The FreeRTOS kernel is ported to many architectures.  All ESP-IDF applications, and many ESP-IDF components, are written based on FreeRTOS. 

## Code Requirements

Based on **ESPKnack** and the ESP32-C6, the requirements are to show a number of threads running, monitorng inputs, with an output going to the LoRa SX1262.  This could equally be the Wi-Fi, or Zigbee.

*ESPKnack and GROK Example*

![ESPKnack and GROK Example](https://github.com/DitroniX/ESPKnack-LoRa-Isolated-I-Os-RS485-5-60V-4-20mA-Relays-DIN/blob/main/Datasheets%20and%20Information/ESPKnack%20and%20GROK%20Example.jpg)

### Config

* Threaded code example for ESP32-C6
* Configure GPIOs
* Setup LoRa SX1262 device
* Configure SX2162 for TTN (Remember to add your device TTN info!!)
* Fixed GPS Location (Nice to have)
* Tactile User Button Input
* User LED Output
* RS485 UART and Enable RX

### LoRa Device

* LoRaWAN Band EU868
* Frequency plan Europe 863-870 MHz (SF9 for RX2 - recommended)
* LoRaWAN version LoRaWAN Specification 1.1.0
* Regional Parameters version RP002 Regional Parameters 1.0.4
* Based on RadioLib

### Functions

* LoRa Message to include fixed GPS location
* User Button to Send LoRa Message
* Heartbeat, 10 Mins, Send LoRa Message
* RS485 Receive Byte and Send Message

## GROK initial Instructions

 - Create esp32-c6 threaded code    
 - SX1262 spi on mosi gp18, miso gp20, sclk gp19, cs gp14, busy gp3, int    gp1, nrst gp21   
 - Configure SX1262 for  SF9
 - Button gp9    
 - LED gp22    
 - RS485 UART rxd gp4, txd gp5, en  gp23, baud 9600 
 - On Button Press, or rs485 packet, flash LED and  send TTN message    
 - Add fixed gps location    
 - Add 10 minute  heartbeat. send text hello    
 - Add radiolib expanded error code helper

## Code Example

The FreeRTOS code example can be found [here](https://github.com/DitroniX/ESPKnack-LoRa-Isolated-I-Os-RS485-5-60V-4-20mA-Relays-DIN/tree/main/Code).


## Important

Remember to add an antenna or RF Load to the LoRa radio, **before transmitting**!

## TTN Configuration

From the TTN Console - End Device, **you will need to create a new device (Register End Device)**. 

The below is an example of General information.

 - Frequency plan: Europe 863-870 MHz (SF9 for RX2 - recommended)
 - LoRaWAN version: LoRaWAN Specification 1.1.0
 - Regional Parameters version: RP002  Regional Parameters 1.0.4

Activation information

NB.  Clicking the 'Toggle Array Formatting' (</>), then copy and paste will save time. 
*Remember to enable toggle visibility first and hover).*

 - joinEUI = JoinEUI (You can leave this as 0000000000000000)
 - devEUI = DevEUI
 - appKey = AppKey
 - nwkKey = NwkKey

## GPS Coordinates

To find your preferred GPS coordinates, you can use the link below. 
[https://www.gps-coordinates.net/](https://www.gps-coordinates.net/)

## Code Output

Note that the first few tries, the device needs to handshake, so you will see the 1116./

`[LoRaWAN] Trigger received - sending fixed location`

`[LoRaWAN] Joining TTN...`

`[Join] No Join Accept (-1116) (code -1116)`

`[Button] Pressed → trigger fixed GPS uplink`

`[LoRaWAN] Trigger received - sending fixed location`

`[LoRaWAN] Joining TTN...`

`[Join] No Join Accept (-1116) (code -1116)`

`[Button] Pressed → trigger fixed GPS uplink`

`[LoRaWAN] Trigger received - sending fixed location`

`[LoRaWAN] Joining TTN...`

`[Join] New OTAA session created (code -1118)`

`[LoRaWAN] Fixed location uplink sent: Hello, Lat: 51.298481, Lon: 0.585560, Alt: 200.0m`

`[Heartbeat] 10 min → sending fixed location`

`[LoRaWAN] Trigger received - sending fixed location`

`[LoRaWAN] Fixed location uplink sent: Hello, Lat: 51.298481, Lon: 0.585560, Alt: 200.0m`

