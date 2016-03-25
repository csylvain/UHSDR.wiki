### **TX: Adjustment for maximum RF power**  
Before this step a PA_bias should be setup to achieve roughly 500mA DC current increase on transmit without any modulation.  

Procedure to setup RF power in `Full Power` menu for each frequency band:  
* set the gain up to the point, where RF power stays at maximum and only DC current increases  
* set the gain back to get approximately 1dB less RF power (down-to 79%)  
To avoid possible instability of the PA a setting power back -1.5dB (down to 70%) is recommended. 

### **TX: FM and digital modes**  
Please, mind that transmitting FM or digital modes means there is a continuous carrier of a chosen power present at the RF output.  
It is highly advisable to have an adequate cooling of PA stage.  
