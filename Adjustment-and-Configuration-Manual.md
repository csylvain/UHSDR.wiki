## PA Power Calibration
### Basic BIAS Adjustment
1. Choose mode LSB or USB, the band is not important. 
1. [Optional] Connect dummy load or antenna. Since no actual RF is being produced if everything goes right, the mcHF doesn't have to be connected to a dummy load or antenna. But to play safe, it doesn't hurt and is required for the next calibration steps anyway.
1. Connect a microphone to your mchf. 
1. Put an amperemeter in the positive power supply line (range 2A) and switch on mcHF
1. Write down current which is drawn in RX mode.
1. Enter "PA Configuration Menu", "PA Bias". 
1. Press PTT without talking into microphone. It is important that *no RF is produced*. 
1. Now adjust bias so that current is 500mA higher than in RX mode.

### TX: RF Power Adjustment  
Before this step the PA Bias should be set 500mA, see previous step. 
It is mandatory to connect a dummy load or properly tuned antenna.
You will need a way to measure the generated RF power. Best is to use an oscilloscope or proper RF power meter. The power meter of the mcHF can be used but since it is not calibrated initially, it is only a rough estimation tool.

The standard mcHF supports 160m to 10m operation, although 160m transmit without additional between PA and antenna LPF is not recommended. Thus it is recommended to calibrate all bands from 160m to 10m.

#### 5W Power Adjustments
The mcHF is able to produce in most bands more than 5W. However, best signal quality is achieved with 5W or less.
All power levels below 5W are derived from the 5W settings, thus it is important to calibrate the 5W setting properly.

1. Choose mode LSB or USB. 
1. Set "PA Configuration Menu", "Tune Tone" to "Single". 
1. Enter "PA Configuration Menu", "*xx*m Full PWR Adjust" (replace *xx* with 10, 12, ... ,160). You will be able to change the value for a band only if the band is selected!
1. Press F5 - "Tune".  
1. Set gain to achieve 5W of output power.
1. Press F5 - "Tune" again.

#### TX: Adjustment For Maximum RF Power
Procedure to setup RF power in `Full Power` menu for each frequency band you intend to use, the standard mcHF supports 160m to 10m operation, although 160m transmit without additional between PA and antenna LPF is not recommended.

1. Choose mode LSB or USB. 
1. Set "PA Configuration Menu", "Tune Tone" to "Single". 
1. Enter "PA Configuration Menu", "*xx*m Full PWR Adjust" (replace *xx* with 10, 12, ... ,160). You will be able to change the value for a band only if the band is selected!
1. Press F5 - "Tune".  
1. Set the gain up to the point, where RF power stays at maximum and only DC current increases  
1. Reduce the gain back to get approximately 1dB less RF power (down-to 79%). To avoid possible instability of the PA a setting power back -1.5dB (down to 70%) is recommended.

Using the integrated two tone signal generator, you can also adjust for nice looking two tone signal with an oscilloscope instead of using the above procedure. Except lower maximum output power settings when using this method, since it will keep you in the (more) linear range of the PA.  

#### TX: Adjustment RF Power Meter
The RF Power Meter should be calibrated to show proper values. Calibration needs to be done for some but not all bands, the software calculates the values for other bands.

1. Choose mode LSB or USB. 
1. Choose 5W power
1. Set "PA Configuration Menu", "Tune Tone" to "Single".
1. Enter "PA Configuration Menu", "*xx*m Coupling Adj." (replace *xx* with 15, 20, 40, 80 ,160). You will be able to change the value for a band only if the band is selected!
1. Press F5 - "Tune".  
1. Set the coupling up to the point, where RF power meter shows roughly 5W.

### TX: FM And Digital Modes  
Please, keep in mind that transmitting FM or digital modes means there is a continuous carrier of a chosen power present at the RF output. It is highly advisable to have an adequate cooling of PA stage.  
