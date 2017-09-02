## How does the frequency snap mode work ?
The automatic tuning process is based on determining the difference between your tuning frequency and the carrier frequency of the station you are listening to. It is based on the results of a complex FFT (which is executed on demand when you use the SNAP button, but we could also use the FFT of the spectrum display, so the data is already there and does not consume additional computing resources). The values of the complex FFT are magnitude values of signal strength for 256bins across the whole spectrum of 48000Hz. That means, one calculated value for one bin holds the average magnitude for a bin bandwidth (binBW) of 187.5Hz = 48000Hz / 256. A bin bandwidth of 187.5Hz is of course not accurate enough for precision tuning, as necessary for DSB or StereoAM listening. We would need an accuracy of a few Hz to be able to listen to a signal in these modes without annoying heterodynes or oscillations of the signal. This is achievable by inter‐ bin three‐point quadratic interpolation! You use the magnitude values of three bins adjacent to each other and use these values to interpolate a quadratic curve (which stands on its “head”) (Jacobsen & Kootsookos 2007, www.ericjacobsen.org, Thanks vladn for pointing me to this method and this and other papers!). That’s all. Now you would set up a tuning process:
 
I used a very simple process, only two frequency steps are sufficient for very
accurate tuning to the carrier:
1. determine the bin numbers, between which the maximum FFT magnitude is being searched for(bins within the passband, as I can use different USB & LSB bandwidths in DSB tuning (passband tuning) mode)
2. search for maximum FFT magnitude value in that frequency range
3. coarse tune to that bin (delta = deltabins * binBW)
4. interpolate with three‐point‐quadratic interpolater (equation (4) of Jacobsen & Kootsookos 2007) with the three bins in the centre of my frequency 
5. fine tune: set freq to that interpolation ‐‐> delta = binBW * (1.36 * (bin3 ‐ bin1)) / (bin1 + bin2 +
bin3); for maximum accuracy, this requires the FFT window type to be set to Hanning !
6. done!

I tested several formulas (eg. Lyons (2011)): The paper by Jacobsen & Kootsookos (2007) had the final implementation formula. As I used a complex FFT library, that already calculated magnitudes, I was looking for a formula for magnitudes. Also I wanted to use Hanning, so their equation (4) solved my problem: delta = binBW * (1.36 * (bin3 ‐ bin1)) / (bin1 + bin2 + bin3);
This is astonishingly accurate! With a fs = 48000Hz and 256point FFT I have an accuracy of 2‐3Hz with
strong signals, and 4‐5Hz with very noisy signals. Thats perfect with a binBW of 187.5Hz in my view.

AT THE MOMENT SNAP MODE IS DISABLED BECAUSE OF HIGH MEMORY CONSTRAINTS ON THE STM32F4

However, another usage of this method could be a fine tuning graphical helper for zero beat tuning in CW.
You could do the following:

•  we have the FFT already done for spectrum display/waterfall display 

•  take the bins from the display FFT and search in the bins that are in the filter passband (which is usually quite narrow in CW) for the loudest signal (do averaging over several FFT loops). Note the number of that bin 

•  take the signal values of that bin, the bin below and the bin above (do that several times and average to account for pauses between the dits and dahs) and calculate a three-bin quadratic interpolation to exactly determine the frequency of that signal (with the formula shown above) 

•  calculate the deviation of the received CW signal from Rx frequency +- CW sidetone 

•  show this deviation graphically inside the spectrum display or waterfall display

This method should be accurate to at least 5Hz in the lowest magnify mode (1x) and become even more accurate with higher magnify modes.
The plan is to implement this CW zero beat tuning helper in the next weeks until October/November 2017. 

Jacobsen, & Kootsookos (2007): Fast, accurate frequency estimators. - IEEE SIGNAL PROCESSING MAGAZINE [125] MAY 2007. https://www.researchgate.net/publication/3321864_Fast_Accurate_Frequency_Estimators_DSP_Tips_Tricks

Lyons, R.S. (2011): Understanding Digital Signal Processing, Prentice-Hall, 3rd Ed. 

http://www.embedded.com/design/configurable-systems/4007643/DSP-Tricks-Spectral-peak-location-algorithm


