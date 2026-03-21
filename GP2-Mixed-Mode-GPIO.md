The **ESPKnack** has an expansion port and this uses GP2 for Mixed Mode GPIO.  This is intended for the optional control panel.

The Panel GP button (General Purpose), is both a tactile button input and LED output - both on the same GPIO (GP02).

This means, GP2 is used for both Input and Output.

Example code can be found in the code folder, which facilitates the mixed mode GPIO.