## mcHF Connection Panels

### Right Panel

* Line In/Out

   Used for External device audio input and output.
   Not affected by Audio Gain setting.

* Microphone/PTT

   Used for Microphone audio input and Push-To-Talk switching.

* Speaker/Phones

   Used for Headphones or External speaker. Level is controlled with Audio Gain setting.
   Auto-disconnects Internal speaker when a connector is inserted.  

   ![Attention](images/warning-4px.png) Be careful when wearing Headphones.
   Audio Gain setting has to be properly adjusted to avoid damage to your ears!

* Power Connector (DC IN)

   Used for providing 9-15 VDC (center positive) to the mcHF.
   Internally has a 3A SMD fuse to protect from overcurrent.

* Paddle/Key

   Used for suitable telegraphy key or paddles. Configured by menu entry.

* Accessory

   Used for triggering Push-To-Talk in External linear amplifiers or other devices.

<p style="text-align:center">
![Right panel](https://github.com/csylvain/UHSDR/blob/active-devel/wiki-images/right-panel.svg)
</p>

### Left Panel

* USB-A (HOST)

   Used for loading Firmware updates into the mcHF. "USB-A" type.

* mini-USB (DFU)

   Used for Rig control (CAT: TS-817) and Digital audio in/out (48 kHz). "Mini-B" type.

* Antenna Connector (ANT)

   Used for 50Ω antenna network or known-good dummy load. RF in/out - "BNC" type.

<p style="text-align: center">
![Left panel](https://github.com/csylvain/UHSDR/blob/active-devel/wiki-images/left-panel.svg)
</p>

## mcHF Connector Details

### Power Connector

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

#### Power Connector Pinouts

<p style="text-align: center">
![Coaxial connector: Right panel](https://github.com/csylvain/UHSDR/blob/active-devel/wiki-images/DC-F.svg)
</p>

<p style="text-align: center">
![Coaxial connector: from Power supply](https://github.com/csylvain/UHSDR/blob/active-devel/wiki-images/DC-M.svg)
</p>
