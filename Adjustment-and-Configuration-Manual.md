### **TX: Adjustment for maximum RF power**  
Before this step a PA_bias should be setup to achieve roughly 500mA DC current increase on transmit without any modulation.  

Procedure to setup RF power in `Full Power` menu for each frequency band:  
* set the bias to the point, where RF power is at maximum and there is only increase in DC current  
* set the bias back to get approximately 1dB less RF power (down-to 79%)  

### **TX: FM and digital modes**  
Please bare in mind that transmitting FM or digital modes means there is a continuous carrier of a chosen power present at the RF output.  
It is highly advisable to have an adequate cooling of PA stage.  
