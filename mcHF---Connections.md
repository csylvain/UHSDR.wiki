## mcHF Connection Panels

### Right Panel

* Line In/Out (Line IN/Line OUT)

   Used for External device audio input and output.
   Not affected by Audio Gain setting.

* Microphone/PTT (MIC)

   Used for Microphone audio input and Push-To-Talk switching.

* Speaker/Phones (PHONES)

   Used for Headphones or External speaker. Level is controlled with Audio Gain setting.
   Auto-disconnects Internal speaker when a connector is inserted.  

   ![Attention](https://github.com/csylvain/UHSDR/blob/active-devel/wiki-images/warning-4x.png) **Be careful
   when wearing Headphones.** Audio Gain setting has to be properly adjusted to avoid damage to your ears!

* Power Connector (DC IN)

   Used for providing 9-15 VDC (center positive) to the mcHF.
   Internally has a 3A SMD fuse to protect from overcurrent.

* Paddle/Key (KEY)

   Used for suitable telegraphy key or paddles. Configured by menu entry.

* Accessory (ACC)

   Used for triggering Push-To-Talk in External linear amplifiers or other devices.

![Right panel](https://github.com/csylvain/UHSDR/blob/active-devel/wiki-images/right-panel.png)

### Left Panel

* USB-A (HOST)

   Used for loading Firmware updates into the mcHF. "USB-A" type.

* mini-USB (DFU)

   Used for Rig control (CAT: TS-817) and Digital audio in/out (48 kHz). "Mini-B" type.

* Antenna Connector (ANT)

   Used for 50Ω antenna network or known-good dummy load. RF in/out - "BNC" type.

![Left panel](https://github.com/csylvain/UHSDR/blob/active-devel/wiki-images/left-panel.png)

## mcHF Connector Details

### Power Connector (DC IN)

For fixed station use, a low-noise 12-14 VDC power supply is recommended. Any suitable 12V nominal battery is
recommended for portable station use.

![Attention](https://github.com/csylvain/UHSDR/blob/active-devel/wiki-images/warning-4x.png) **Maximum power output varies with input voltage.**

![Information](https://github.com/csylvain/UHSDR/blob/active-devel/wiki-images/info-4x.png) *Recommended voltage for full output power is 11-13.8 VDC.*

**DC IN** (J1-RF) is a female coaxial power connector to supply DC power to the transceiver.
The center is positive (+) and the outer shell is negative (-).

* Technical data: IEC 60130-10:1971; Type A: 5.5 mm OD, 2.1 mm ID

* Specific data for mcHF:
  * Maximum voltage: 15 V
  * Minimum voltage for full transmit power: 11.0 V
  * Min. voltage for reduced transmit power:  9.5 V
  * Min. voltage for receive-only: 6.5 V

#### DC Connector pinouts

![Coaxial connector: Right panel](https://github.com/csylvain/UHSDR/blob/active-devel/wiki-images/DC-F.png)

![Coaxial connector: from Power supply](https://github.com/csylvain/UHSDR/blob/active-devel/wiki-images/DC-M.png)

### Paddles/Key (KEY)

The 3.5 mm TRS **KEY** jack connects to telegraphy (morse) equipment. Connect a set of paddles or a straight key
to the transceiver, depending on the "CW Keyer Mode" menu configuration setting.

#### KEY pinout

![TRS jack](https://github.com/csylvain/UHSDR/blob/active-devel/wiki-images/paddle-F.png)

#### Straight key wiring

Simply consists of a N.O. (Normally Open) switch between *Ground* and *Dah* pins. Only two wires are needed.

![TRS plug](https://github.com/csylvain/UHSDR/blob/active-devel/wiki-images/paddle-S.png)

#### Paddles wiring

Consists of two N.O. switches sharing a common *Ground* pin. Three wires are needed.
The "CW Paddle Reverse" menu option settings reverses the sense of the *Dit* and *Dah* pins.

![TRS plug](https://github.com/csylvain/UHSDR/blob/active-devel/wiki-images/paddle-P.png)

### Accessory (ACC)

The 3.5 mm TRS (Tip-Ring-Sleeve) **ACC** jack is used to control the transceiver and make the Push-to-Talk (PTT)
signal available for external devices. Grounding the *Tip* pin keys the transceiver (puts the mcHF in transmit mode).
The transceiver grounds the *Ring* pin when keyed - typically used for keying an external amplifier. The *Tip* pin
can be considered "PTT In", and the *Ring* pin "PTT Out".

#### ACC pinout

![TRS jack](https://github.com/csylvain/UHSDR/blob/active-devel/wiki-images/acc-F.png)

#### External Amplifier wiring

This example will show how to connect the keying control line to a KXPA100 external linear amplifier.

![Attention](https://github.com/csylvain/UHSDR/blob/active-devel/wiki-images/warning-4x.png) **To avoid damage
to the transceiver and/or external device, double-check the control line "sink current" is a typical 100 mA or less,
and grounding the control line activates transmit mode.**  
You must ensure the control voltages and currents and the control signal sense are compatible. 

![TRS plug](https://github.com/csylvain/UHSDR/blob/active-devel/wiki-images/acc-EXT.png)

### Line In/Out (Line IN/Line OUT)

**Line IN** is a *Stereo* audio input jack, selected by the "Mic/Line Select" menu option or ***M3*** (long press).
The level is adjusted by the "Line Input Gain" menu option or ***ENC3*** in TX Mode.

**Line OUT** is a *Mono* audio output jack, with *L* and *R* internally connected. The level is adjusted by the
"Lineout Gain" menu option and is unaffected by the transceiver's "AF Gain" (AFG) setting.

#### Line IN/OUT pinouts

![TRS jack](https://github.com/csylvain/UHSDR/blob/active-devel/wiki-images/line-F.png)

#### Line IN/OUT wiring

Any standard 3.5 mm TRS plug stereo audio cable is suitable.

![Stereo cable](https://github.com/csylvain/UHSDR/blob/active-devel/wiki-images/line-C.png)

### Microphone/PTT (MIC)

The **MIC** TRS jack is used for both Mic Input and a PTT switch. This input is selected by the "Mic/Line Select"
menu option or ***M3*** (long press). The level is adjusted by the "Mic Input Gain" menu option
or ***ENC3*** in TX mode. A dynamic or electric mic type is selected by the "Mic Type" menu configuration setting.

![Information](https://github.com/csylvain/UHSDR/blob/active-devel/wiki-images/info-4x.png) *The transceiver
switch-over when activating PTT produces a "thump" (or "clunk"), particularly with electret mics. In most cases,
the "TX Initial Muting Time" default of 10 ms in the configuration menu is sufficient.*

#### MIC pinout

![TRS jack](https://github.com/csylvain/UHSDR/blob/active-devel/wiki-images/mic-F.png)

#### Microphone/PTT wiring

![TRS plug](https://github.com/csylvain/UHSDR/blob/active-devel/wiki-images/mic-D.png)

### Speaker/Phones (PHONES)

The **PHONES** jack is used to connect headphones or external speakers. Gain is adjusted by the "AF Gain" (AFG)
control ***ENC1***. The transceiver internal speaker disconnects when a plug is inserted.

![Attention](https://github.com/csylvain/UHSDR/blob/active-devel/wiki-images/warning-4x.png) **Be careful when
wearing headphones. Volume control (AFG) should be adjusted downward to avoid damage to your ears!**  

#### PHONES pinout

![TRS jack](https://github.com/csylvain/UHSDR/blob/active-devel/wiki-images/phones-F.png)

#### Speaker/Headphones wiring

![TRS plug](https://github.com/csylvain/UHSDR/blob/active-devel/wiki-images/phones-E.png)

### USB Ports (HOST and DFU)

### Antenna connector (ANT)
