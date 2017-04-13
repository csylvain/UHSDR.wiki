# Introduction

## Revison 0.6

First read the change document provided by Chris, M0NKA: [Changes from 0.5 to 0.6](http://www.m0nka.co.uk/wp-content/uploads/2016/03/changes_0.6.pdf)

#### EEPROM U7 Layout Change Breaks Compatbility With Most I2CEEPROMs

Layout was changed to directly support 24LC1025 (which requires Vcc at pin 3). This unfortunately breaks compatibility with many I2C EEPROMS especially with the 24LC1026. 

Workaround: Except for the 1025 do not solder pin 3 (A2) to the pad on the pcb, but to the neighbor pin 2 (which is GND).

## Revision 0.5

First read the change document provided by Chris, M0NKA: [Changes from 0.4 to 0.5](http://www.m0nka.co.uk/wp-content/uploads/2016/03/changes_0_5.pdf)


Has its own page for now: [FAQ-and-Errata-0.5-Boards](FAQ-and-Errata-0.5-Boards)