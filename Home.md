# Welcome to the windlogger_firmware wiki!

Here is the wiki on the firmware for the windlogger.

## Software structure

### core improvement

A small trick was improved on the arduino core in order to permit to switch the millis and micro functions on the timer 2. see [HERE](https://github.com/netbomo/arduino_core_improvement)

### Upload the bootloader

In order to use the arduino's coding style, it needs to upload a bootloader in the atmega1284p.

The actual bootloader is located [HERE](https://github.com/netbomo/mighty-1284p).

### Project's libraries

Some libraries are needed to use the firmware :

 * Anemometer [HERE](https://github.com/netbomo/Anemometer)
 * Windvane [HERE](https://github.com/netbomo/Rtc_Pcf8563)
 * Rtc_pcf8566 [HERE](https://github.com/netbomo/Windvane)

In order to use it, copy them in your Arduino/libraries folder.

### Upload the firmware

To upload the firmware we use actually the Sloeber IDE.

Set Sloeber IDE to work on the firmware : [Here](IDE_config.md)