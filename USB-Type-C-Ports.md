The **ESPKnack** has two USB Type C connectors

Both USB Interfaces provide a COM port on the host PC and either can be used for flashing the board.

Either USB Port can also power 5V to the board.

# **UART Com Port**

 - This connection provides a standard Com port and allows for
   development, flashing and serial monitoring
   
 - This port maybe used to provide 5V power to the board, as well as
   for flashing applications to the ESP32-C6 chip
   
 - A CH343P UART provides the interface between the ESP32-C6 and the
   UART Com Port
   
 -  Auto control of the Reset and Programming mode is included.  This
   enables you to flash the board, without having to press any buttons

 -  Fast upload speed of 921,600 Baud

   
 -  This port maybe used at the same time as an External high voltage DC
   input and is protected by diodes

 -  This **ESPKnack** is DEVKIT interface compliant in Arduino IDE and PlatformIO as an [ESP32 C6 DevKitM 1](https://docs.espressif.com/projects/esp-dev-kits/en/latest/esp32c6/esp32-c6-devkitm-1/user_guide.html#getting-started)

# **ESP32-C6 USB Port**

 - The USB Type-C port on the ESP32-C6 chip compliant with USB 2.0 full speed

 - It is capable of up to 12 Mbps transfer speed

 - This port does not support the faster 480 Mbps high-speed transfer mode

 - This port maybe used to provide 5V power to the board, as well as for flashing applications to the ESP32-C6 chip

 - Communication with the ESP32-C6 chip using USB protocols, as well as for JTAG debugging

 - This port maybe used at the same time as an External high voltage DC input and is protected by diodes


# **Secondary ESP32-C6 USB Port**

If the **ESPKnack Panel Interface** is connected, then this has an additional Type C USB Port.  This is _paralleled _ with the main **ESPKnack** UART USB Interface.

_Note:_

__You cannot use both the **ESPKnack** UART USB and the **ESP32-C6 USB Port** at the same time._  You can though use the ESPKnack C6 USB and the **ESPKnack Panel Interface** USB ports simultaneously._

# **Secondary ESP32-C6 USB Port Power**

You can use the **ESPKnack Panel Interface** to power the complete **ESPKnack**, such as when developing firmware.

# **External DC Power and Type Connected**

You can safely power the ESPKnack using the 5-60V DC Input, whilst any (2 x Main USB or 1 x Panel USB), of the Type C interfaces are connected.

All of the boards USB ports are protected by separate Schottky diodes.
