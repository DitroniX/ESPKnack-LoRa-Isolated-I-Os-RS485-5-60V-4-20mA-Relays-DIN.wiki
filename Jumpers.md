The **ESPKnack** has a number of PCB Header 2mm Jumpers, which are used to configure the board.

## Jumper Locations

![ESPKnack Jumpers](https://github.com/DitroniX/ESPKnack-LoRa-Isolated-I-Os-RS485-5-60V-4-20mA-Relays-DIN/blob/main/Datasheets%20and%20Information/ESPKnack%20Jumpers.PNG)

## Jumper Functions

### RS485

This enables the 120 Ohm RS485 Termination Resistor.  Normally, this would be fitted.

### LoRa Enable

This enables 3V3 Power to the LoRa E22-900M22S Module.  Normally, this would be fitted, if you are using LoRa.

### ADC3 HV Enable

This enables increase voltage to ADC 3 Input.  Normally, this would be fitted, if you are measuring 0 to 75V.

If the jumper is not fitted, the ADC 3 input, would be 0 to 3V3.  

* Important to ensure this voltage is not exceeded and for safety, fitting this jumper would help protect the ADC from accidental over-voltage.

### ADC2 HV Enable

This enables increase voltage to ADC 2 Input.  Normally, this would be fitted, if you are measuring 0 to 75V.

If the jumper is not fitted, the ADC 2 input, would be 0 to 3V3.  

* Important to ensure this voltage is not exceeded and for safety, fitting this jumper would help protect the ADC from accidental over-voltage.

### VCC Out Select

This enables the VCC Output to the Terminal Block, to be either 3V3 or 5V.  

### 24V Enable

This enables the 24V DC output to the Terminal Block.

If you do not require 24V DC out, then it would be safer to leave this jumper off.

### TCA6408A RST

The TCA6408A has a reset, which is normally in the high state, and pulled low to reset the GPIO Expander.

The TCA6408A device has internal circuitry that performs an automatic reset during power-up.

As the TCA6408A Register set does not feature an I2C Reset Command though software reset, by enabling this jumper, it 'ties' the TCA6408A reset with the ESP32-C6 MCU Reset.

Pressing the ESPKnack's Reset button will thus reset both the MCU and the TCA6408A.

Normally, this could be fitted, as it does not affect standard operation but is great to have especially during firmware development.





