1) Remove R30, R31, R32. These three bridges connect MOSI, MISO and SCK to the positions of the "old" HY28A

2) Add three wires to the new locations of the signals for HY28B:
- R33 --> Pin16 LCD (LCD_SDO)
- R34 --> Pin17 LCD (LCD_SDI)
- R35 --> Pin11 LCD (LCD_SCK)

You can verify pinout on LCD if you pull off from ui board.

In this state ui board mod is ready for work with HY28B. If you jumper LCD to parallel it will work in parallel mode, if you jumper to SPI (upper from the both possibilities) display will work in SPI mode if you use related firmware (09-15-2015 this is "devel"-branch).