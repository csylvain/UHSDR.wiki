A new noise blanker based on linear prediction analysis has been implemented. It was inspired by the noise blanker in the wdsp library by Warren Pratt, but was programmed from scratch by Michael []. 

The noise blanker consists of two parts, the detection of noise impulses and the interpolation of samples that have been detected as corrupted by noise impulses. These two parts are explained in more detail below (the theoretical background is explained in Vadeghi 2008):

# Detection of noise impulses:
* take one sample frame of 128 samples from the incoming audio
* calculate autocorrelation of the samples: R[i] = sum[n=0 -> 128-i](in[n] * in[n+i])
* use alternative Levinson-Durben-algorithm to calculate the LPCs (linear prediction coefficients)
* inverse FIR filter (10 taps, reversed LPC coeffs) performed on the input samples to eliminate voice and enhance the impulses
* matched FIR filter (10 taps, LPC coeffs) to detect impulses in the "voiceless" signal
* calculate sigma2 (variance) of the "voiceless" signal
* calculate LPC_power = sum of the power of the LPCs
* calculate impulse threshold as 2.5 * sqrt(sigma2 * LPC_power)
* search through all the 128 samples to detect impulses larger than the threshold

Now we have detected samples containing impulse noise in our 128 samples and can start to   
