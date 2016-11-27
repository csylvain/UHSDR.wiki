**THIS PAGE APPLIES TO 0.4 UI BOARDS ONLY**

1) Remove R30, R31, R32. These three bridges connect MOSI, MISO and SCK to the positions of the "old" HY28A and should only be applied if you use old HY28A *AND* want to run SPI mode.

**Attention:**
**If you run LCD in parallel mode and do not remove R30...R32 you will get a white screen when you use firmware newer than 219.24**

2) Add three wires to the new locations of the signals for HY28B:
- R33 --> Pin16 LCD (LCD_SDO)
- R34 --> Pin17 LCD (LCD_SDI)
- R35 --> Pin13 LCD (LCD_SCK)

You can verify pinout on LCD if you pull off from ui board.

In this state ui board mod is ready for work with HY28B. If you jumper LCD to parallel it will work in parallel mode, if you jumper to SPI (upper from the both possibilities) display will work in SPI mode if you use firmware > 0.219.4.0

**Attention:**
Only add this modification if you run HY28B LCD in SPI mode. **If you run LCD in parallel mode and do this mod you will get a white screen.**

--------------------------------------------------------------------------------------------------------------

Message '5208' from the Group may make this (above) clearer:-

5208Re:: Query on LCD for MCHF

Expand Messages
•	df8oe

16 Feb

The Firmware supports
- HY28A and HY28B in 16bit parallel
- HY28A and HY28B in SPI default (IM0 and IM1 set)
If you want to use SPI mode, please pay attention:
When using HY28A you have to solder R30...R32 and set jumpers IM0 and IM1 on LCD
When using HY28B you must REMOVE (!!) R30...R32 and add some wires because of pinout for SPI changes in this version. Here you can find a schematics: 
http://www.amateurfunk-sulingen.de/data/uploads/modifikationen_ui-04-021.png

	 		http://www.amateurfunk-sulingen.de/data/uploads/modifika... 

			View on www.amateurfunk-sul... 
Preview by Yahoo 	

 
When using actual firmware >= 219.27.0 there will be no significant difference in speed between parallel and SPI mode.
vy 73 de
Andreas, DF8OE         

