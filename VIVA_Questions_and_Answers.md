# Viva Questions & Answers — Communication Simulink Lab (ECE23607A)

> 120 quick questions with simple one-line answers. Just read and revise.

---

## MATLAB & Simulink Basics

1. **What is MATLAB?** — Software for mathematical calculations, analysis and programming using code.
2. **What is Simulink?** — A graphical tool in MATLAB to model and simulate systems using blocks.
3. **How is Simulink different from MATLAB?** — MATLAB is code-based; Simulink is drag-and-drop block diagrams.
4. **How do you open Simulink?** — Type `simulink` in the command window or click the Simulink icon.
5. **What is the Library Browser?** — The panel that contains all ready-made blocks we drag into a model.
6. **What is a block?** — A basic unit that performs one function like generating, adding or filtering a signal.
7. **What is a Source block?** — A block that produces a signal, like Sine Wave or Ramp.
8. **What is a Sink block?** — A block that displays or receives a signal, like a Scope.
9. **What is the Scope block?** — It displays the waveform of a signal, like an oscilloscope.
10. **What is a solver?** — The method Simulink uses to calculate outputs at each time step (e.g. ode45).
11. **What is simulation/stop time?** — The total time for which the model runs.
12. **What is sample time?** — The time gap between two samples of a signal.
13. **What is a Gain block?** — It multiplies the signal by a constant value.
14. **What is a Sum/Add block?** — It adds or subtracts two or more signals.
15. **What is a Product block?** — It multiplies two signals together (used in modulation).
16. **What is a Mux block?** — It combines several signals so they can be viewed together.
17. **What is a Display block?** — It shows the numerical value of a signal.
18. **What is a Spectrum Analyzer?** — It shows the frequency spectrum (power vs frequency).

---

## Signals & Systems Basics

19. **What is a signal?** — A quantity that carries information and varies with time.
20. **What is a system?** — Something that takes an input signal and produces an output signal.
21. **What is amplitude?** — The maximum value (height) of a signal from its reference level.
22. **What is frequency?** — The number of cycles per second, measured in Hertz (Hz).
23. **What is phase?** — The position of a wave at a given starting time, in degrees or radians.
24. **What is a period?** — The time taken to complete one full cycle.
25. **What is a periodic signal?** — A signal that repeats after a fixed time, like a sine wave.
26. **What is the difference between analog and digital signals?** — Analog is continuous; digital has only fixed levels (0 and 1).
27. **What is bandwidth?** — The range of frequencies in a signal (highest − lowest).
28. **What is an impulse response?** — A system's output when the input is a single sharp spike.
29. **What is SNR?** — Signal-to-Noise Ratio; ratio of signal power to noise power.
30. **What is a sine wave?** — A smooth periodic wave used as a carrier in communication.
31. **What is a square wave?** — A wave that switches between high and low levels; used as a clock.
32. **What is a triangular wave?** — A wave with linearly rising and falling slopes.
33. **What is a ramp signal?** — A signal that increases linearly with time.
34. **How is a triangular wave generated?** — By integrating a square or sine wave using an Integrator block.

---

## Modulation Basics

35. **What is modulation?** — Changing amplitude, frequency or phase of a carrier as per the message signal.
36. **Why is modulation needed?** — For long-distance transmission, smaller antennas, and multiplexing.
37. **What is a carrier signal?** — A high-frequency signal that carries the information.
38. **What is demodulation?** — Recovering the original message from the modulated signal.
39. **What is AM?** — Amplitude Modulation; carrier amplitude changes with the message.
40. **What is FM?** — Frequency Modulation; carrier frequency changes with the message.
41. **What is PM?** — Phase Modulation; carrier phase changes with the message.
42. **What is ASK?** — Amplitude Shift Keying; amplitude switches to send 0s and 1s.
43. **What is FSK?** — Frequency Shift Keying; frequency changes to send 0s and 1s.
44. **What is PSK?** — Phase Shift Keying; phase changes to send the data.
45. **What is BPSK?** — Binary PSK; uses two phases and sends 1 bit per symbol.
46. **What is QPSK?** — Quadrature PSK; uses four phases and sends 2 bits per symbol.
47. **What is DPSK?** — Differential PSK; data is sent as the phase difference between bits.
48. **What is QAM?** — Quadrature Amplitude Modulation; changes both amplitude and phase.
49. **What is GMSK?** — A smooth form of FSK used in GSM mobile phones.
50. **What is a bit?** — A single binary digit, 0 or 1.
51. **What is a symbol?** — A group of bits sent together at one time.
52. **What is a dibit?** — A pair of two bits, sent as one QPSK symbol.
53. **What is a constellation diagram?** — A plot of symbol points in the I-Q plane.
54. **What are I and Q components?** — In-phase and Quadrature carriers, 90° apart.
55. **What is bit rate vs symbol rate?** — Bits per second vs symbols per second.
56. **Why is QPSK better than BPSK?** — It sends double the data in the same bandwidth.
57. **What is coherent detection?** — Detection that needs a synchronized reference carrier.
58. **What is non-coherent detection?** — Detection without a reference carrier (used in DPSK).

---

## DSP Basics

59. **What is DSP?** — Digital Signal Processing; processing signals using digital methods.
60. **What is sampling?** — Converting a continuous signal into discrete points.
61. **What is the Sampling Theorem?** — Sampling rate must be at least twice the highest frequency.
62. **What is the Nyquist rate?** — Two times the maximum frequency of the signal.
63. **What is aliasing?** — Distortion caused by sampling too slowly.
64. **How is aliasing avoided?** — By proper sampling and an anti-aliasing filter.
65. **What is convolution?** — Combining input and impulse response to get the output.
66. **What is linear convolution?** — Normal convolution giving the system output.
67. **What is circular convolution?** — Convolution that wraps around, used in OFDM/DFT.
68. **Which functions do convolution in MATLAB?** — `conv` for linear, `cconv` for circular.
69. **What is correlation?** — A measure of similarity between two signals.
70. **What is the Fourier Transform?** — It converts a signal from time domain to frequency domain.
71. **What is DFT?** — Discrete Fourier Transform; Fourier transform for sampled signals.
72. **What is FFT?** — Fast Fourier Transform; a fast way to compute the DFT.
73. **What is IFFT?** — Inverse FFT; converts frequency domain back to time domain.
74. **What is a filter?** — A system that passes some frequencies and blocks others.
75. **What is an FIR filter?** — A filter with no feedback; always stable, linear phase.
76. **What is an IIR filter?** — A filter with feedback; fewer coefficients but can be unstable.
77. **What is cutoff frequency?** — The frequency where the filter starts blocking; output drops to −3 dB.
78. **What is a Butterworth filter?** — A filter with a maximally flat passband and smooth roll-off.
79. **What is filter order?** — It decides cutoff sharpness; higher order means sharper cutoff.
80. **What is passband?** — The range of frequencies the filter allows through.
81. **What is stopband?** — The range of frequencies the filter blocks.

---

## Noise Basics

82. **What is noise?** — Any unwanted random signal that degrades the desired signal.
83. **What is random noise?** — Noise whose value cannot be predicted.
84. **What is Gaussian noise?** — Noise with a bell-shaped (normal) distribution.
85. **What is uniform noise?** — Noise where all values in a range are equally likely.
86. **What is white noise?** — Noise with equal power at all frequencies.
87. **What is AWGN?** — Additive White Gaussian Noise; added channel noise, white and Gaussian.
88. **What is a histogram?** — A bar graph showing how often each value occurs.
89. **What is Rayleigh fading?** — A fading model used when there is no direct line-of-sight path.
90. **What is Rician fading?** — A fading model used when a strong direct path exists.
91. **Where does Gaussian noise come from?** — Mainly thermal noise in electronic components.

---

## Experiment-Specific Questions

92. **Which block generates random binary data?** — The Bernoulli Binary Generator.
93. **Which block generates random integers?** — The Random Integer Generator.
94. **What does the AWGN Channel block do?** — Adds white Gaussian noise to simulate a real channel.
95. **What does the Delay (Z⁻¹) block do?** — Delays the signal by one sample (used in DPSK).
96. **What does the Relational Operator do?** — Compares the signal with a threshold to give 0 or 1.
97. **What is differential encoding?** — Encoding where the output depends on the current and previous bit.
98. **Why is DPSK useful?** — It needs no reference carrier, making the receiver simpler.
99. **What is the disadvantage of DPSK?** — Slightly higher bit error rate.
100. **Give applications of DPSK.** — Wi-Fi, Bluetooth, RFID, and satellite communication.
101. **What is a multiband signal?** — A signal with energy in several separate frequency bands.
102. **What is carrier aggregation?** — Combining several carriers into one channel to boost data rate.
103. **What does the Multiband Combiner do?** — Shifts and combines signals into one multiband signal.
104. **What is equalization?** — Reversing channel distortion so the output matches the input.
105. **Why is equalization needed?** — Because the channel distorts the signal due to multipath/fading.
106. **What is a cyclic prefix?** — A copy of a symbol's end added to its front as a guard interval.
107. **Why is cyclic prefix added?** — To prevent ISI and allow simple one-tap equalization.
108. **What is the disadvantage of cyclic prefix?** — It adds overhead and reduces data rate.
109. **What is ISI?** — Inter-Symbol Interference; one symbol overlapping into the next.
110. **What is OFDM?** — A technique that splits data into many orthogonal subcarriers.
111. **Why is OFDM used?** — It resists multipath fading and uses spectrum efficiently.
112. **What is orthogonality in OFDM?** — Subcarriers are spaced so they do not interfere.
113. **What is the role of IFFT in OFDM?** — It combines subcarriers into one time-domain signal (modulation).
114. **What is the role of FFT in OFDM?** — It separates the subcarriers at the receiver (demodulation).
115. **Give applications of OFDM.** — Wi-Fi, 4G LTE, 5G, digital TV and DSL.
116. **What is BER?** — Bit Error Rate; number of error bits divided by total bits.
117. **What does the Error Rate Calculation block do?** — Compares sent and received bits to find BER.
118. **What is an eye diagram?** — Overlapped signal segments shaped like an eye, showing signal quality.
119. **What does a wide-open eye mean?** — Good signal quality with low noise.
120. **What is Grey (Gray) coding?** — Coding where adjacent symbols differ by only one bit, reducing errors.

---

## Filters Quick Reference

121. **What is a Low Pass Filter (LPF)?** — Passes low frequencies and blocks high frequencies.
122. **What is a High Pass Filter (HPF)?** — Passes high frequencies and blocks low frequencies.
123. **What is a Band Pass Filter (BPF)?** — Passes only a selected band of frequencies.
124. **What is a Band Reject/Notch Filter?** — Blocks a selected band and passes the rest.
125. **How is a band pass filter made?** — By combining an HPF and an LPF.
126. **Give an application of a notch filter.** — Removing 50/60 Hz power-line hum.
127. **Difference between analog and digital filters?** — Analog uses R, L, C; digital uses algorithms.
128. **Give an application of LPF.** — Smoothing signals and anti-aliasing.
129. **Give an application of HPF.** — Removing DC offset or low-frequency hum.
130. **What decides the sharpness of a filter?** — The filter order.

---

*Viva support guide for Communication Simulink Toolbox Laboratory (ECE23607A), Dept. of ECE, Global Academy of Technology.*
