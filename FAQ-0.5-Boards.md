## General questions
* Q: Does the 0.4 firmware run on the 0.5 boards?

  A: Yes. 

## Touchscreen
* Q: If I connect the touchscreen according to the 0.5 schematics (R30-R34), will it work?

  A: Yes, but not with the firmware for 0.3/0.4 boards. You should connect the wires according to the instructions for 0.4 MCU pinwise (see below). Probably at some point more details will show up in the Modifications page in this wiki.
 To use v0.4 firmware on v0.5 boards with touch enabled:
  * fit 0R R30-R32, since these are connected to the right Touch Panel MISO,MOSI,SCK on v0.5. This was not the case on v0.4.
  * Do not fit R33/R34, use the PA4/PA9  pins of the MCU to link IRQ and CS. PA9 is available on the ESP8266 header.


* Q: What if I connected the touchscreen as shown in the 0.5 schematics, is there a way to get this to work?

  A1: Yes, should someone contribute code to detect the different connection types reliably, this will be possible. Since the 0.5 touchscreen pins (PA13/14) are the live debugging pins, no live debugging possible if the touchscreen connections for CS and IRQ are fitted as intended in 0.5 schematic. This makes it not very attractive for the developers to develop support for this touchscreen configuration, since this means loosing a real time and pain saver.

  A2: Yes, but you need development environment (arm cross compiler).
    *  make EXTRACFLAGS=-DMCHF_BOARD_0P5 clean all

  wii make mchf.bin for 0.5 board. See pull request #582 for more infomation.

## Wifi with ESP8266-01 module?
* Q: Does the firmware support the Wifi ESP8266-01 option?

  A: No.
* Q: Will it be supported in future?

  A: If someone contributes software for talking to the ESP8266 module, yes. Challenge is here that the ESP8266 module uses the some pins of the STM32F4 which are used in 0.4 boards for touchscreen operation (PA9). 

* Q: Will you integrate my Wifi code?

  A: As long as it is cool and does not break firmware usability for others without the module, why not?


  

 