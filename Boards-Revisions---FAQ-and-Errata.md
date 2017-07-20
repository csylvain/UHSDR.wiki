# Introduction

## Board FAQ

### I2C EEPROM
#### Q: Which I2C EEPROM to use for my board?
#### A: All 24LC I2C EEPROMS work on all boards. 

Some need modification, some are too small to be useful (memory size below 32kByte).

 * 24LC1025 -> best choice for ver 0.6 boards, just solder in U7, other I2C EEPROM require pin 3 to be bent up and    solder to pin 2 or pin 4 (i.e. GND).
 * 24LC1026 -> best choice for ver 0.4 and 0.5 boards, just solder in U7. 24LC1025 needs pin3 to be bent, solder wire to pin8 (Vcc).

#### Q: Shall I fit an I2C EEPROM or not?
#### A: It is not required to have an I2C EEPROM solder in. 
It is highly recommended, though. If not soldering in an I2C EEPROM you should as quickly as possible migrate to latest 2.0.x firmware, since older firmwares wear out flash much more quickly due to a programming mistake. 

The reason why is that the EEPROM has a much higher write rate before failure (as in 1000 times more compared to the STM). The virtual EEPROM in the STM has never been designed to write that mucgh (at every power off). Replacing an 8 pin EEPROM is easier than am STM.

## Revison 0.6

First read the change document provided by Chris, M0NKA: [Changes from 0.5 to 0.6](http://www.m0nka.co.uk/wp-content/uploads/2016/03/changes_0.6.pdf)

#### EEPROM U7 Layout Change Breaks Compatbility With Most I2CEEPROMs

Layout was changed to directly support 24LC1025 (which requires Vcc at pin 3). This unfortunately breaks compatibility with many I2C EEPROMS especially with the 24LC1026. 

Workaround: Except for the 1025 do not solder pin 3 (A2) to the pad on the pcb, but to the neighbor pin 2 (which is GND). See above in general section.

## Revision 0.5

First read the change document provided by Chris, M0NKA: [Changes from 0.4 to 0.5](http://www.m0nka.co.uk/wp-content/uploads/2016/03/changes_0_5.pdf)


Has its own page for now: [FAQ-and-Errata-0.5-Boards](FAQ-and-Errata-0.5-Boards)