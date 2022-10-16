1. Arduino official Wiring bootloader is buggy: it corrupts data when reading EEPROM
* https://github.com/arduino/ArduinoCore-avr/issues/23

Fix is already posted in the pull request 24 but it has not been integrated.
* https://github.com/arduino/ArduinoCore-avr/issues/24

2.Arduino Uno or Mega2560 ATmega16U2 DFU FW issue -- not able to read the device signature properly.
* https://github.com/arduino/ArduinoCore-avr/issues/490
I found this in avrdude issue 1043.
* https://github.com/avrdudes/avrdude/issues/1043

3. Arduino Nano Every jtag2updi FW issue -- EEPROM write issue
* https://github.com/arduino/ArduinoCore-megaavr/issues/120