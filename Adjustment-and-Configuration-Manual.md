### **Basic BIAS Adjustment**
1. Choose mode LSB or USB, the band is not important. 
1. [Optional] Connect dummy load or antenna. Since no actual RF is being produced if every goes right, the mcHF doesn't have to be connected to an dummy load or antenna. But to play safe, it doesn't hurt and is required for the next calibration steps anyway.
1. Connect a microphone to your mchf. 
1. Put an amperemeter in the positive power supply line (range 2A) and switch on mcHF
1. Write down current which is drawn in RX mode.
1. Enter "PA Configuration Menu", "PA Bias". 
1. Press PTT without talking into microphone. It is important that *no RF is produced*. 
1. Now adjust bias so that current is 500mA higher than in RX mode.

### **TX: Adjustment for maximum RF power**  
Before this step the PA Bias should be set 500mA, see previous step. 
It is mandatory to connect a dummy load or properly tuned antenna.
You will need a way to measure the generated RF power. Best is to use an oscilloscope or proper RF power meter. The power meter of the mcHF can be used but since it is not calibrated initially, it is only a rough estimation tool.

Procedure to setup RF power in `Full Power` menu for each frequency band:  
1. set the gain up to the point, where RF power stays at maximum and only DC current increases  
1. reduce the gain back to get approximately 1dB less RF power (down-to 79%). To avoid possible instability of the PA a setting power back -1.5dB (down to 70%) is recommended. 

### **TX: FM and digital modes**  
Please, mind that transmitting FM or digital modes means there is a continuous carrier of a chosen power present at the RF output. It is highly advisable to have an adequate cooling of PA stage.  
