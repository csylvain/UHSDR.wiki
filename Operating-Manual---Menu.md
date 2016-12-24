# Menu Entries Explained

Can't see the menu entry you are looking for? Document it for your fellow mcHF users! This page is filled in an opportunistic mode (i.e. entries are only documented as needed).

The menu entry is documented but now in a different menu? Move it around. You could describe it better? Do it!

In general the entries will cover the newest version of the software, comments will make sure if there are important differences to older version.


## Standard Menu

|Name          | Value Range | Default |  Explanation | Comment|
|-----------------|-------------|---------|--------------|--------|
| A | Dummy    |  0 | 1 |  Entry | For you |

## Configuration Menu

|Name          | Value Range | Default |  Explanation | Comment|
---------------|-------------|---------|--------------|--------|
| TX Initial Muting Time| 0 - 250ms |  10 |  When switching from RX to TX the audio and HF output will be muted for roughly VALUE ms. This does not apply in CW mode. | From 1.5.4 shown as milliseconds (before was 1 == 10ms).  <br/> Default changed to 10ms, was 0.<br/> There are now several minimum times for muting defined in the firmware:<br/><br/> Input from Mic: 100ms<br/> Input from Line In: 50ms<br/> Digital USB Audio  (USB DIG): 20ms<br> Digital Inputs (CW, USB IQ): about 1.33ms.<br/><br/> If the user defined "TX Initial Muting Time" is set to more than zero, the maximum of both fixed input time and user defined time is used.|
| XVTR Offs/Mult | OFF, 1-10   |  OFF |  When connecting to an transverter, set this to 1 and set the XVERTER Offset to the LO Frequency of it. | The mcHF frequency is multiplied by this factor before the offset is added, so anything but 1 will result in each Hz in the mcHF being displayed as 2 to 10 Hz change on display.|
| XVTR Offset | 0 Hz - ~4GHz   |  0 |  When transverter mode is enabled this value is added to the mcHF frequency after being multiplied with the XVTR Offs/Mult. | Use Step+ to set a good step width, much less turns if it is set to 1Mhz |

# Menu Overview (Automatically Generated)
We will improve the generation process for the documentation below so that it will become the reference documentation for the menu entries straight from code! Do not comment or change anything below in the Wiki itself. 


[//]: # (                                                                              )
[//]: # ( WARNING: generated data!  DO NOT EDIT MANUALLY ! ! !                         )
[//]: # (                                                                              )
[//]: # ( generated from  <${BUILD_ID}>  at  2016-12-24T03:08:56  by  ui_menu_graph.py )
[//]: # (                                                                              )
[//]: # ( mcHF SDR TRX - Menu Structure Diagram as MarkDown-Table                      )
[//]: # (                                                                              )
[//]: # ( see <https://help.github.com/categories/writing-on-github/>                  )
[//]: # (                                                                              )
    

## Standard Menu (STD, `MENU_BASE`)

| LABEL                         ( ID) | DESCRIPTION                                             | 
| ----------------------------------- | ------------------------------------------------------- | 
| **LSB/USB Auto Select      ** (031) | :soon:                                                  | 
| **Digital Modes            ** (030) | :soon:                                                  | 
| **CW Mode                  ** (030) | :soon:                                                  | 
| **AM Mode                  ** (030) | :soon:                                                  | 
| **SyncAM Mode              ** (SAM) | :soon:                                                  | 
| **FM Mode                  ** (040) | :soon:                                                  | 
| **FM Sub Tone Gen          ** (041) | :soon:                                                  | 
| **FM Sub Tone Det          ** (042) | :soon:                                                  | 
| **FM Tone Burst            ** (043) | :soon:                                                  | 
| **FM Deviation             ** (045) | :soon:                                                  | 
| **AGC Mode                 ** (050) | :soon:                                                  | 
| **RF Gain                  ** (051) | :soon:                                                  | 
| **Custom AGC (+=Slower)    ** (052) | :soon:                                                  | 
| **RX Codec Gain            ** (053) | :soon:                                                  | 
| **RX NB Setting            ** (054) | :soon:                                                  | 
| **RX/TX Freq Xlate         ** (055) | :soon:                                                  | 
| **Mic/Line Select          ** (060) | :soon:                                                  | 
| **Mic Input Gain           ** (061) | :soon:                                                  | 
| **Line Input Gain          ** (062) | :soon:                                                  | 
| **TX Audio Compress        ** (065) | :soon:                                                  | 
| **TX ALC Release Time      ** (063) | :soon:                                                  | 
| **TX ALC Input Gain        ** (064) | :soon:                                                  | 
| **DSP NR Strength          ** (010) | :soon:                                                  | 
| **TCXO Off/On/Stop         ** (090) | :soon:                                                  | 
| **TCXO Temp. (C/F)         ** (091) | :soon:                                                  | 
| **Backup Config            ** (197) | :soon:                                                  | 
| **Restore Config           ** (198) | :soon:                                                  | 
| **Restart Codec            ** (198) | :soon:                                                  | 


## Configuration Menu (CON, `MENU_CONF`)

| LABEL                         ( ID) | DESCRIPTION                                             | 
| ----------------------------------- | ------------------------------------------------------- | 
| **Save Out-Of-Band Freq.   ** (232) | :soon:                                                  | 
| **TX on Out-Of-Band Freq.  ** (207) | :soon:                                                  | 
| **Transmit Disable         ** (203) | :soon:                                                  | 
| **Menu SW on TX disable    ** (204) | :soon:                                                  | 
| **TX Mute LineOut          ** (205) | :soon:                                                  | 
| **TX Initial Muting Time   ** (206) | :soon:                                                  | 
| **Max Volume               ** (210) | :soon:                                                  | 
| **Max RX Gain (0=Max)      ** (211) | :soon:                                                  | 
| **Key Beep                 ** (212) | :soon:                                                  | 
| **Beep Frequency           ** (213) | :soon:                                                  | 
| **Beep Volume              ** (214) | :soon:                                                  | 
| **CAT Mode                 ** (220) | :soon:                                                  | 
| **CAT Running In Sandbox   ** (530) | :soon:                                                  | 
| **CAT-IQ-FREQ-XLAT         ** (400) | :soon:                                                  | 
| **XVTR Offs/Mult           ** (280) | :soon:                                                  | 
| **XVTR Offset              ** (281) | :soon:                                                  | 
| **Step Button Swap         ** (201) | :soon:                                                  | 
| **Band+/- Button Swap      ** (202) | :soon:                                                  | 
| **Reverse Touchscreen      ** (122) | :soon:                                                  | 
| **Voltmeter Cal.           ** (208) | :soon:                                                  | 
| **Freq. Calibrate          ** (230) | :soon:                                                  | 
| **Pwr. Det. Null           ** (271) | :soon:                                                  | 
| **FWD/REV ADC Swap.        ** (276) | :soon:                                                  | 
| **RX IQ Balance (80m)      ** (240) | :soon:                                                  | 
| **RX IQ Phase   (80m)      ** (241) | :soon:                                                  | 
| **RX IQ Balance (10m)      ** (242) | :soon:                                                  | 
| **RX IQ Phase   (10m)      ** (243) | :soon:                                                  | 
| **TX IQ Balance (80m)      ** (250) | :soon:                                                  | 
| **TX IQ Phase   (80m)      ** (251) | :soon:                                                  | 
| **TX IQ Balance (10m)      ** (252) | :soon:                                                  | 
| **TX IQ Phase   (10m)      ** (253) | :soon:                                                  | 
| **DSP NR BufLen            ** (310) | :soon:                                                  | 
| **DSP NR FFT NumTaps       ** (311) | :soon:                                                  | 
| **DSP NR Post-AGC          ** (312) | :soon:                                                  | 
| **DSP Notch ConvRate       ** (313) | :soon:                                                  | 
| **DSP Notch BufLen         ** (314) | :soon:                                                  | 
| **DSP Notch FFTNumTap      ** (315) | :soon:                                                  | 
| **NB AGC T/C (<=Slow)      ** (320) | :soon:                                                  | 
| **Reset Config EEPROM      ** (341) | :soon:                                                  | 


## Display Menu (DIS, `MENU_DISPLAY`)

| LABEL                         ( ID) | DESCRIPTION                                             | 
| ----------------------------------- | ------------------------------------------------------- | 
| **LCD Auto Blank           ** (090) | :soon:                                                  | 
| **Step Size Marker         ** (091) | :soon:                                                  | 
| **Filter BW Display        ** (092) | :soon:                                                  | 
| **Spectrum Type            ** (109) | :soon:                                                  | 
| **Spectrum Magnify         ** (105) | :soon:                                                  | 
| **Spectrum Size            ** (117) | :soon:                                                  | 
| **Spectrum Filter          ** (101) | :soon:                                                  | 
| **Spec FreqScaleClr        ** (104) | :soon:                                                  | 
| **Spectrum LineClr         ** (108) | :soon:                                                  | 
| **Spectrum FFT             ** (340) | :soon:                                                  | 
| **Scope Light              ** ( 99) | :soon:                                                  | 
| **Scope 1/Speed            ** (100) | :soon:                                                  | 
| **Scope AGC Adj.           ** (106) | :soon:                                                  | 
| **Scope Trace Colour       ** (102) | :soon:                                                  | 
| **Scope Grid Colour        ** (103) | :soon:                                                  | 
| **Scope Div.               ** (107) | :soon:                                                  | 
| **Scope NoSig Adj.         ** (115) | :soon:                                                  | 
| **Wfall 1/Speed            ** (114) | :soon:                                                  | 
| **Wfall Colours            ** (110) | :soon:                                                  | 
| **Wfall Step Size          ** (111) | :soon:                                                  | 
| **Wfall Brightness         ** (112) | :soon:                                                  | 
| **Wfall Contrast           ** (113) | :soon:                                                  | 
| **Wfall NoSig Adj.         ** (116) | :soon:                                                  | 
| **S-Meter                  ** (121) | :soon:                                                  | 
| **Meter Colour Up          ** (122) | :soon:                                                  | 
| **Meter Colour Down        ** (123) | :soon:                                                  | 
| **dBm display              ** (120) | :soon:                                                  | 
| **Disp. Pwr (mW)           ** (270) | :soon:                                                  | 


## CW Mode Settings (CW , `MENU_CW`)

| LABEL                         ( ID) | DESCRIPTION                                             | 
| ----------------------------------- | ------------------------------------------------------- | 
| **CW Keyer Mode            ** (070) | :soon:                                                  | 
| **CW Keyer Speed           ** (071) | :soon:                                                  | 
| **CW Sidetone Gain         ** (072) | :soon:                                                  | 
| **CW Side/Off Freq         ** (073) | :soon:                                                  | 
| **CW Paddle Reverse        ** (074) | :soon:                                                  | 
| **CW TX->RX Delay          ** (075) | :soon:                                                  | 
| **CW Freq. Offset          ** (076) | :soon:                                                  | 


## Filter Selection (FIL, `MENU_FILTER`)

| LABEL                         ( ID) | DESCRIPTION                                             | 
| ----------------------------------- | ------------------------------------------------------- | 
| **SSB Filter 1             ** (600) | :soon:                                                  | 
| **SSB Filter 2             ** (600) | :soon:                                                  | 
| **SSB Filter 3             ** (600) | :soon:                                                  | 
| **SSB Filter 4             ** (600) | :soon:                                                  | 
| **CW Filter 1              ** (600) | :soon:                                                  | 
| **CW Filter 2              ** (600) | :soon:                                                  | 
| **CW Filter 3              ** (600) | :soon:                                                  | 
| **CW Filter 4              ** (600) | :soon:                                                  | 
| **AM Filter 1              ** (600) | :soon:                                                  | 
| **AM Filter 2              ** (600) | :soon:                                                  | 
| **AM Filter 3              ** (600) | :soon:                                                  | 
| **AM Filter 4              ** (600) | :soon:                                                  | 
| **SAM Filter 1             ** (600) | :soon:                                                  | 
| **SAM Filter 2             ** (600) | :soon:                                                  | 
| **SAM Filter 3             ** (600) | :soon:                                                  | 
| **SAM Filter 4             ** (600) | :soon:                                                  | 
| **AM  TX Audio Filter      ** (330) | :soon:                                                  | 
| **SSB TX Audio Filter2     ** (332) | :soon:                                                  | 


## PA Configuration (POW, `MENU_POW`)

| LABEL                         ( ID) | DESCRIPTION                                             | 
| ----------------------------------- | ------------------------------------------------------- | 
| **Tune Power Level         ** (P00) | :soon:                                                  | 
| **Tune Tone (SSB)          ** (P99) | :soon:                                                  | 
| **Reduce Power on Low Bands** (P0A) | :soon:                                                  | 
| **CW PA Bias (If >0 )      ** (260) | :soon:                                                  | 
| **PA Bias                  ** (261) | :soon:                                                  | 
| **2200m 5W PWR Adjust      ** (P01) | :soon:                                                  | 
| **630m  5W PWR Adjust      ** (P02) | :soon:                                                  | 
| **160m  5W PWR Adjust      ** (P03) | :soon:                                                  | 
| **80m   5W PWR Adjust      ** (P04) | :soon:                                                  | 
| **60m   5W PWR Adjust      ** (P05) | :soon:                                                  | 
| **40m   5W PWR Adjust      ** (P06) | :soon:                                                  | 
| **30m   5W PWR Adjust      ** (P07) | :soon:                                                  | 
| **20m   5W PWR Adjust      ** (P08) | :soon:                                                  | 
| **17m   5W PWR Adjust      ** (P09) | :soon:                                                  | 
| **15m   5W PWR Adjust      ** (P10) | :soon:                                                  | 
| **12m   5W PWR Adjust      ** (P11) | :soon:                                                  | 
| **10m   5W PWR Adjust      ** (P12) | :soon:                                                  | 
| **6m    5W PWR Adjust      ** (P13) | :soon:                                                  | 
| **4m    5W PWR Adjust      ** (P14) | :soon:                                                  | 
| **2m    5W PWR Adjust      ** (P15) | :soon:                                                  | 
| **70cm  5W PWR Adjust      ** (P16) | :soon:                                                  | 
| **23cm  5W PWR Adjust      ** (P17) | :soon:                                                  | 
| **2200m Full PWR Adjust    ** (O01) | :soon:                                                  | 
| **630m  Full PWR Adjust    ** (O02) | :soon:                                                  | 
| **160m  Full PWR Adjust    ** (O03) | :soon:                                                  | 
| **80m   Full PWR Adjust    ** (O04) | :soon:                                                  | 
| **60m   Full PWR Adjust    ** (O05) | :soon:                                                  | 
| **40m   Full PWR Adjust    ** (O06) | :soon:                                                  | 
| **30m   Full PWR Adjust    ** (O07) | :soon:                                                  | 
| **20m   Full PWR Adjust    ** (O08) | :soon:                                                  | 
| **17m   Full PWR Adjust    ** (O09) | :soon:                                                  | 
| **15m   Full PWR Adjust    ** (O10) | :soon:                                                  | 
| **12m   Full PWR Adjust    ** (O11) | :soon:                                                  | 
| **10m   Full PWR Adjust    ** (O12) | :soon:                                                  | 
| **6m    Full PWR Adjust    ** (O13) | :soon:                                                  | 
| **4m    Full PWR Adjust    ** (O14) | :soon:                                                  | 
| **2m    Full PWR Adjust    ** (O15) | :soon:                                                  | 
| **70cm  Full PWR Adjust    ** (O16) | :soon:                                                  | 
| **23cm  Full PWR Adjust    ** (O17) | :soon:                                                  | 
| **2200m Coupling Adj.      ** (C01) | :soon:                                                  | 
| **630m Coupling Adj.       ** (C02) | :soon:                                                  | 
| **160m Coupling Adj.       ** (C03) | :soon:                                                  | 
| **80m  Coupling Adj.       ** (C04) | :soon:                                                  | 
| **40m  Coupling Adj.       ** (C05) | :soon:                                                  | 
| **20m  Coupling Adj.       ** (C06) | :soon:                                                  | 
| **15m  Coupling Adj.       ** (C07) | :soon:                                                  | 
| **6m   Coupling Adj.       ** (C08) | :soon:                                                  | 
| **2m   Coupling Adj.       ** (C09) | :soon:                                                  | 
| **70cm Coupling Adj.       ** (C10) | :soon:                                                  | 
| **23cm Coupling Adj.       ** (C11) | :soon:                                                  | 


## System Info (INF, `MENU_SYSINFO`)

| LABEL                         ( ID) | DESCRIPTION                                             | 
| ----------------------------------- | ------------------------------------------------------- | 
| **Display                  ** (I01) | :soon:                                                  | 
| **Disp. Controller         ** (I02) | :soon:                                                  | 
| **SI570                    ** (I02) | :soon:                                                  | 
| **EEPROM                   ** (I03) | :soon:                                                  | 
| **Touchscreen              ** (I04) | :soon:                                                  | 
| **CPU                      ** (I07) | :soon:                                                  | 
| **Flash Size (kB)          ** (I07) | :soon:                                                  | 
| **RAM Size (kB)            ** (I08) | :soon:                                                  | 
| **Firmware                 ** (I08) | :soon:                                                  | 
| **Build                    ** (I08) | :soon:                                                  | 
| **Bootloader               ** (I08) | :soon:                                                  | 
| **RF Bands Mod             ** (I05) | :soon:                                                  | 
| **V/UHF Mod                ** (I06) | :soon:                                                  | 


## Debug/Exper. Settings (INF, `MENU_DEBUG`)

| LABEL                         ( ID) | DESCRIPTION                                             | 
| ----------------------------------- | ------------------------------------------------------- | 
| **TX Audio via USB         ** (028) | :soon:                                                  | 


[//]: # ( EOFILE                                                                       )

 