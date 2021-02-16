# Overview
![image1](https://user-images.githubusercontent.com/54026963/107151769-a9b83580-6964-11eb-9f83-9bf0d68a1ce1.jpg) 

2 JKev sound chips (1 Left, 1 Right) called JKev_L and JKev_R. 
JKev produces 2 channels of synth sound. 
Each channel has 2 oscillators (A & B) able to produce an 8 bits range waveform. 
Oscillators can produce Square, Sawtooth, Triangle and Noise waveforms. 

* JKev_R_A_OSC0_WAVEAMPLITUDE
* JKev_R_A_OSC1_WAVEAMPLITUDE
* JKev_R_B_OSC0_WAVEAMPLITUDE
* JKev_R_B_OSC1_WAVEAMPLITUDE
* JKev_L_A_OSC0_WAVEAMPLITUDE
* JKev_L_A_OSC1_WAVEAMPLITUDE
* JKev_L_B_OSC0_WAVEAMPLITUDE
* JKev_L_B_OSC1_WAVEAMPLITUDE

 <table style="width:100%">
  <tr>
    <th>6b</th>
    <th>2b</th>
    <th>8b</th>
  </tr>
  <tr>
    <td>Unused</td>
    <td>Waveform (0=Square, 1=saw, 2=Triangle, 3=Noise)</td>
    <td>Amplitude</td>
  </tr>
</table> 

The output of Osc B is added to the PREMODOFF register, then the result is multiplied by the output of Osc A. 

The result is stored to an intern register (HOLD). It can be read from there (READOUT).
The current output is lerp-ed with the previous output (HOLD) according to the SMOOTH register.
Streaming to PREMODOFF using CPU/DMA is a way to playback sampled sound data.

Oscillators frequencies are controlled via 32b registers (OSCSTEP). The output frequency is calculated as follows: 
Freq = (OSCSTEP * ClockRef) / (2^32)
with ClockRef = 16 111 616 Hz.
So Min frequency (with OSCSTEP = 1) is 0.0037Hz (266.57s period).
Max frequency (with OSCSTEP = (2^32) - 1) is ~16 111 616 Hz.

OSCSTEP = int( (2^32) * Freq / ClockRef )
