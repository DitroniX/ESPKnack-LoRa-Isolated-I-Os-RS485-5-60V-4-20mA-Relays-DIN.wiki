The **ESPKnack** has two independent relays.

## Relays Specification

Normally Open and Closed contacts on the Terminal Block

* Maximum of 10A @ 30V DC
* Maximum of 10A @ 250V AC


### Mains Voltage Switching

Whilst the relays are capable of switching AC mains voltages, it is always better, and importantly safer, to only switch lower voltages on the board.  

Ideally, if needing to switch mains high voltages, using the **ESPKnack** relay to switch an external larger relay, or contactor, for Mains.

![ESPKnack Relays](https://github.com/DitroniX/ESPKnack-LoRa-Isolated-I-Os-RS485-5-60V-4-20mA-Relays-DIN/blob/main/Datasheets%20and%20Information/ESPKnack%20Relays.png)

## Interfacing

The relays are connected to the TCA6408A GPIO Expander via a FET to the 5V VCC.

* Relay 1 - GPIO P7
* Relay 2 - GPIO P6

Both relays have an associated courtesy LED indicator on the board.

## Galvanic Isolation

Galvanic Isolation is provided for both Relays, this enables DC, or AC Mains, to be safely switched (through multi-layer tracks), if required.

The Relay contacts NO/NC are also isolated from the PCB ground plane.

The **ESPKnack** uses Grounded mounting holes, for additional safety - this allows bonding to Earth via chassis - where required.

![ESPKnack Relay Galvanic Isolation](https://github.com/DitroniX/ESPKnack-LoRa-Isolated-I-Os-RS485-5-60V-4-20mA-Relays-DIN/blob/main/Datasheets%20and%20Information/ESPKnack%20Relay%20Galvanic%20Isolation.png)

