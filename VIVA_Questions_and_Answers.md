# Viva Questions & Answers
## Communication Simulink Toolbox Laboratory (ECE23607A)

> A complete viva preparation guide with **simple, easy-to-say answers**.
> Part A covers the basic concepts examiners love to ask (modulation, convolution, DSP, blocks, functions).
> Part B has question–answers for each of the 10 experiments.
>
> **Tip:** Keep answers short and confident. Say the one-line definition first; explain more only if asked.

---

# PART A — Fundamental Concepts (Most Commonly Asked)

## A1. MATLAB & Simulink Basics

**1. What is MATLAB?**
MATLAB (Matrix Laboratory) is software used for mathematical calculations, data analysis, and programming using a command/text-based interface.

**2. What is Simulink?**
Simulink is a tool inside MATLAB used to model, simulate and analyze systems using **block diagrams** instead of writing code.

**3. How is Simulink different from MATLAB?**
MATLAB is text/code-based; Simulink is graphical (drag-and-drop blocks and connect them with wires).

**4. How do you open Simulink?**
Type `simulink` in the MATLAB command window, or click the Simulink icon, then create a New → Model.

**5. What is the Library Browser?**
It is the panel that contains all the ready-made blocks (Sources, Sinks, Math, Communications, DSP, etc.) that we drag into our model.

**6. What is a block in Simulink?**
A block is a basic building unit that performs one function (like generating a signal, adding, filtering, or displaying).

**7. What is a Source block and a Sink block?**
A **Source** produces a signal (e.g., Sine Wave, Ramp). A **Sink** receives/displays a signal (e.g., Scope, Display).

**8. What is the Scope block?**
It is like an oscilloscope — it displays the waveform of a signal versus time.

**9. What is "simulation time" / "stop time"?**
It is the total time for which the model runs during simulation (e.g., 0.01 s).

**10. What is a solver in Simulink?**
The solver is the method Simulink uses to compute the output at each time step (e.g., `ode45`). It can be fixed-step or variable-step.

**11. What is sample time?**
It is the time gap between two consecutive samples of a signal. Smaller sample time = more accurate (smoother) waveform.

**12. What is the difference between continuous and discrete signals in Simulink?**
Continuous signals are defined at every instant of time; discrete signals are defined only at sample points.

---

## A2. Signals & Systems Basics

**1. What is a signal?**
A signal is a quantity (like voltage or current) that carries information and varies with time.

**2. What is a system?**
A system is something that takes an input signal and produces an output signal (e.g., a filter).

**3. What is amplitude?**
The maximum value (height) of a signal from its zero/reference level.

**4. What is frequency?**
The number of cycles a signal completes in one second, measured in Hertz (Hz).

**5. What is phase?**
Phase tells the position of the wave at a starting point in time, measured in degrees or radians.

**6. What is a periodic signal?**
A signal that repeats itself after a fixed time period (e.g., sine wave).

**7. What is the difference between analog and digital signals?**
Analog signals are continuous and can take any value; digital signals have only fixed levels (like 0 and 1).

**8. What is bandwidth?**
The range of frequencies present in a signal or allowed by a system (highest − lowest frequency).

**9. What is an impulse response?**
The output of a system when the input is a single sharp spike (impulse). It fully describes a linear system.

**10. What is SNR (Signal-to-Noise Ratio)?**
It is the ratio of signal power to noise power. Higher SNR means a cleaner, better-quality signal.

---

## A3. Modulation Basics

**1. What is modulation?**
Modulation is the process of changing a property (amplitude, frequency, or phase) of a high-frequency carrier signal according to the message signal.

**2. Why is modulation needed?**
For long-distance transmission, smaller antenna size, allowing many signals together (multiplexing), and reducing noise.

**3. What is a carrier signal?**
A high-frequency signal that carries the low-frequency message/information.

**4. What is demodulation?**
The reverse process of modulation — recovering the original message from the modulated signal at the receiver.

**5. What is the difference between analog and digital modulation?**
In analog modulation the message is continuous (AM, FM, PM); in digital modulation the message is binary data (ASK, FSK, PSK).

**6. What are the types of analog modulation?**
- **AM** (Amplitude Modulation): carrier amplitude changes with message.
- **FM** (Frequency Modulation): carrier frequency changes with message.
- **PM** (Phase Modulation): carrier phase changes with message.

**7. What is ASK?**
Amplitude Shift Keying — the carrier amplitude is switched between levels to send 0s and 1s.

**8. What is FSK?**
Frequency Shift Keying — the carrier frequency is changed to represent 0s and 1s.

**9. What is PSK?**
Phase Shift Keying — the carrier phase is changed to represent the data.

**10. What is BPSK?**
Binary PSK — uses two phases (0° and 180°), sending **1 bit per symbol**.

**11. What is QPSK?**
Quadrature PSK — uses four phases (45°, 135°, 225°, 315°), sending **2 bits per symbol**.

**12. What is DPSK?**
Differential PSK — data is encoded in the **phase difference** between consecutive bits, so no reference carrier is needed at the receiver.

**13. What is QAM?**
Quadrature Amplitude Modulation — changes **both amplitude and phase** to send more bits per symbol (e.g., 16-QAM, 64-QAM).

**14. What is GMSK?**
Gaussian Minimum Shift Keying — a smooth form of FSK used in GSM mobile phones; it has a narrow bandwidth and constant amplitude.

**15. What is a symbol and a bit?**
A bit is a single binary digit (0 or 1). A symbol is a group of bits sent together at one time (QPSK sends 2 bits = 1 symbol).

**16. What is a constellation diagram?**
A graph showing the possible symbol points in the I-Q plane. Each dot represents one symbol/phase state.

**17. What is bit rate vs symbol rate?**
Bit rate is bits per second; symbol rate (baud) is symbols per second. For QPSK, bit rate = 2 × symbol rate.

---

## A4. Digital Signal Processing (DSP) Basics

**1. What is DSP?**
Digital Signal Processing means processing signals (filtering, transforming, analyzing) using digital methods/computers.

**2. What is sampling?**
Converting a continuous (analog) signal into discrete points by taking values at regular time intervals.

**3. What is the Sampling Theorem (Nyquist)?**
To recover a signal correctly, the sampling frequency must be **at least twice** the highest frequency in the signal (fs ≥ 2·fmax).

**4. What is the Nyquist rate?**
The minimum sampling rate = 2 × maximum signal frequency.

**5. What is aliasing?**
A distortion that happens when sampling is too slow; high frequencies appear as wrong/lower frequencies. It is avoided by proper sampling and anti-aliasing filters.

**6. What is convolution?**
Convolution is a mathematical operation that combines an input signal with a system's impulse response to give the output signal.

**7. What is the difference between linear and circular convolution?**
Linear convolution is the normal output of a system; circular convolution is used in periodic/DFT-based systems (like OFDM) and wraps around.

**8. What is correlation?**
A measure of similarity between two signals. (Convolution combines signals; correlation compares them.)

**9. What is the Fourier Transform?**
It converts a signal from the **time domain** to the **frequency domain**, showing which frequencies it contains.

**10. What is DFT?**
Discrete Fourier Transform — the Fourier Transform for discrete (sampled) signals.

**11. What is FFT?**
Fast Fourier Transform — a fast algorithm to compute the DFT quickly.

**12. What is IFFT?**
Inverse FFT — converts a signal from the **frequency domain back to the time domain**.

**13. What is a filter?**
A circuit or system that allows some frequencies to pass and blocks (attenuates) others.

**14. What are FIR and IIR filters?**
- **FIR** (Finite Impulse Response): no feedback, always stable, linear phase.
- **IIR** (Infinite Impulse Response): uses feedback, needs fewer coefficients, but can be unstable.

**15. What is cutoff frequency?**
The frequency at which the filter starts blocking the signal; output power drops to half (−3 dB) at this point.

**16. What is a Butterworth filter?**
A filter with a **maximally flat** response in the passband (no ripples) and a smooth roll-off.

**17. What is filter order?**
It decides the sharpness of the filter. Higher order = sharper cutoff but more complex.

---

## A5. Noise Basics

**1. What is noise?**
Noise is any unwanted random signal that mixes with the desired signal and degrades its quality.

**2. What is random noise?**
Noise whose value cannot be predicted; it changes randomly with time.

**3. What is Gaussian noise?**
Noise whose amplitude follows a bell-shaped (normal) distribution — most values are near the average.

**4. What is uniform noise?**
Noise where every value within a range is equally likely (flat distribution).

**5. What is white noise?**
Noise that has equal power at all frequencies (like white light contains all colors).

**6. What is AWGN?**
Additive White Gaussian Noise — a common channel noise model that is added to the signal, is white (all frequencies), and has a Gaussian amplitude.

**7. What is a histogram?**
A bar graph showing how often each value occurs — it shows the distribution/spread of the noise.

**8. What is Rayleigh and Rician noise/fading?**
Models for wireless fading: **Rayleigh** is used when there is no direct line-of-sight path; **Rician** is used when a strong direct path exists.

**9. Where does Gaussian noise come from?**
Mainly thermal noise in electronic components and channel noise in wireless links.

---

## A6. Common Simulink Blocks and Their Functions

| Block | Function (Simple) |
|---|---|
| **Sine Wave** | Generates a sine signal (set amplitude, frequency, phase). |
| **Signal Generator** | Produces sine, square, sawtooth or random waveforms. |
| **Ramp** | Produces a signal that increases linearly with time. |
| **Pulse Generator / Square** | Produces a square/pulse waveform. |
| **Integrator** | Integrates the input (used to make a triangular wave from a square/sine). |
| **Gain** | Multiplies the signal by a constant value. |
| **Sum / Add** | Adds (or subtracts) two or more signals. |
| **Product** | Multiplies two signals (used in modulation with carrier). |
| **Constant** | Gives a fixed constant value. |
| **Scope** | Displays the waveform (like an oscilloscope). |
| **Spectrum Analyzer** | Shows the frequency spectrum (power vs frequency). |
| **Mux / Multiport Switch** | Combines or selects signals to display together. |
| **Delay (Z⁻¹)** | Delays the signal by one or more samples (used in DPSK). |
| **Logical Operators (XOR, NOT)** | Perform binary logic — used for differential encoding. |
| **Relational Operator** | Compares signal with a threshold to give 0/1 output. |
| **Bernoulli Binary Generator** | Generates random binary data (0s and 1s). |
| **Random Integer Generator** | Generates random integers (used as symbols). |
| **AWGN Channel** | Adds white Gaussian noise to simulate a real channel. |
| **QPSK / DPSK / GMSK Modulator Baseband** | Performs the digital modulation. |
| **FFT / IFFT** | Convert between time and frequency domain (used in OFDM). |
| **Digital/Analog Filter Design** | Implements LPF, HPF, BPF, BRF filters. |
| **Error Rate Calculation** | Compares sent and received bits to compute BER. |
| **Constellation Diagram** | Shows symbol points in the I-Q plane. |
| **Histogram** | Shows distribution of values (used for noise). |
| **Array Plot** | Plots array/vector data (used to view histograms). |

---

# PART B — Experiment-Wise Viva Questions & Answers

---

## Experiment 1 — Generation of Basic Signals (Sine, Square, Triangular, Ramp)

**1. What is the aim of this experiment?**
To generate sine, square, triangular and ramp signals using Simulink and view them on the Scope.

**2. Name the basic signals generated.**
Sine wave, square wave, triangular wave, and ramp signal.

**3. What is a sine wave used for?**
It is used as a carrier in AM, FM and PM communication systems.

**4. What is a square wave used for?**
Used as clock signals in digital systems and in PWM. It contains only odd harmonics.

**5. How do you generate a triangular wave here?**
By passing/integrating a square (or sine) wave through an **Integrator** block.

**6. What is a ramp signal used for?**
For pulse shaping and in radar for linear frequency modulation (LFM) and sweep generation.

**7. Which block selects which signal to show on the Scope?**
The **Multiport Switch / Mux** block routes the chosen signal to the Scope.

**8. What is the function of the Gain block here?**
It scales (increases or decreases) the amplitude of the signal.

**9. What parameters can you set in the Sine Wave block?**
Amplitude, Frequency, Phase, and Sample time.

**10. What happens if the sample time is too large?**
The waveform becomes choppy/distorted because of fewer samples (poor sampling).

---

## Experiment 2 — DPSK Transmitter and Receiver

**1. What is DPSK?**
Differential Phase Shift Keying — data is sent as the **phase difference** between successive bits, not absolute phase.

**2. How is DPSK different from PSK?**
PSK uses absolute phase values; DPSK uses the change in phase, so no reference carrier is needed.

**3. Why is DPSK useful?**
It allows simpler **non-coherent** detection (no carrier recovery), reducing receiver complexity.

**4. What is the disadvantage of DPSK?**
Slightly higher bit error rate (BER), and one bit error can cause the next bit to be wrong too.

**5. What is differential encoding?**
Encoding where the current output depends on the present bit and the previous encoded bit (done using XOR/XNOR).

**6. Which block generates the input data?**
The **Bernoulli Binary Generator** generates random 0s and 1s.

**7. What is the role of the delay (Z⁻¹) block?**
It provides the previous bit to compare with the current bit for differential encoding/decoding.

**8. What is the role of the FIR filter in the demodulator?**
It acts as a low-pass filter to remove the carrier and smooth the signal before detection.

**9. What does the relational operator do here?**
It compares the signal with a threshold (0.5) to decide whether the bit is 0 or 1.

**10. Give applications of DPSK.**
Wi-Fi, Bluetooth, RFID, satellite and optical communication.

---

## Experiment 3 — Multiband Signal using Communications Toolbox

**1. What is a multiband signal?**
A signal whose energy is present in several separate frequency bands, with nothing in between.

**2. Why are multiband signals used?**
To use the spectrum efficiently and increase data rate by combining several carriers.

**3. What is carrier aggregation?**
Combining two or more carriers into one channel to increase data capacity (used in 4G/5G).

**4. What are the types of carrier aggregation?**
Intra-band contiguous, intra-band non-contiguous, and inter-band non-contiguous.

**5. Which modulators are used in this experiment?**
QPSK modulator (with Random Integer input) and GMSK modulator (with Bernoulli Binary input).

**6. What is the function of the upsampler (↑2)?**
It increases the sampling rate so the signals can be placed in different frequency bands.

**7. What does the Multiband Combiner do?**
It shifts each signal to its own frequency band and combines them into one multiband signal.

**8. Which block is used to view the output?**
The **Spectrum Analyzer**, which shows power versus frequency.

**9. What is GMSK and where is it used?**
Gaussian Minimum Shift Keying — a smooth FSK used in GSM mobile communication.

**10. What problem occurs if bands overlap?**
Interference and distortion (ISI); guard bands and filters are used to prevent it.

---

## Experiment 4 — Random Noise Generation and Histogram Plots

**1. What is the aim of this experiment?**
To generate random noise (Gaussian and Uniform) and plot their histograms.

**2. What is Gaussian noise?**
Noise with a bell-shaped (normal) distribution; most values lie near the mean.

**3. What is uniform noise?**
Noise where all values in a range are equally likely (flat-top distribution).

**4. What does the histogram show?**
The distribution — how frequently each noise value occurs.

**5. What shape is the Gaussian histogram?**
A bell-shaped curve, peaking at the center (mean).

**6. What shape is the uniform histogram?**
A flat rectangle — roughly equal bars across the range.

**7. Which block/function generates the noise?**
A **MATLAB Function block** (e.g., `wgn` for Gaussian, `rand` for uniform, `randn` for random normal values).

**8. What is the meaning of mean and variance set to 0 and 1?**
Mean 0 means centered at zero; variance 1 means the spread (power) of the noise is one unit.

**9. What do bins mean in a histogram?**
Bins are small value-ranges; the bar height shows how many samples fall in each range.

**10. Why study noise in communication?**
Because real channels always have noise; we test how well the system performs against it.

---

## Experiment 5 — Equalization, Convolution & Cyclic Prefix on OFDM

**1. What is convolution?**
A math operation that combines the input signal with the channel's impulse response to give the output.

**2. What is the difference between linear and circular convolution?**
Linear is the normal convolution; circular convolution wraps around and is used in OFDM/DFT systems.

**3. Which MATLAB functions are used?**
`conv` for linear convolution and `cconv` for circular convolution.

**4. What is equalization?**
The process of reversing channel distortion so the received signal looks like the transmitted one.

**5. Why is equalization needed?**
Because the channel distorts the signal (multipath, fading); the equalizer flattens the response.

**6. What is a cyclic prefix (CP)?**
A copy of the last part of an OFDM symbol added to its front, acting as a guard interval.

**7. Why is CP added?**
To prevent inter-symbol interference (ISI) and to turn linear convolution into circular convolution for easy equalization.

**8. What is the advantage of CP?**
It lets us use a simple **one-tap equalizer** per subcarrier and removes ISI.

**9. What is the disadvantage of CP?**
It adds overhead, so it reduces data rate and spectral efficiency.

**10. What is ISI (Inter-Symbol Interference)?**
When one symbol spreads and overlaps into the next symbol, causing errors.

---

## Experiment 6 — QPSK Transmitter and Receiver

**1. What is QPSK?**
Quadrature Phase Shift Keying — sends **2 bits per symbol** using four phase states.

**2. What is a dibit?**
A pair of two bits sent together as one symbol in QPSK.

**3. What are I and Q components?**
In-phase (I) and Quadrature (Q) — two carriers 90° apart, each carrying one bit of the dibit.

**4. Why is QPSK better than BPSK?**
It sends double the data in the same bandwidth (2 bits/symbol vs 1 bit/symbol).

**5. What does the AWGN Channel block do?**
It adds white Gaussian noise to simulate a real, noisy channel.

**6. What blocks make up the QPSK transmitter?**
Random Integer Generator → QPSK Modulator Baseband.

**7. What blocks make up the receiver?**
QPSK Demodulator Baseband → Scope (to compare with input).

**8. What is BER?**
Bit Error Rate = number of error bits ÷ total bits transmitted.

**9. What is phase offset (pi/4) in QPSK?**
It rotates the constellation so the four points sit at 45°, 135°, 225°, 315°.

**10. How do you view QPSK behavior in Simulink?**
Using a Scope, Constellation Diagram, or Scatter Plot.

---

## Experiment 7 — Low Pass and High Pass Filter

**1. What is a Low Pass Filter (LPF)?**
A filter that passes low frequencies and blocks high frequencies.

**2. What is a High Pass Filter (HPF)?**
A filter that passes high frequencies and blocks low frequencies.

**3. What is cutoff frequency?**
The frequency where the filter starts attenuating; output power falls to half (−3 dB).

**4. Which filter type is used here?**
A **Butterworth** analog filter (order 8).

**5. Why Butterworth?**
Because it has a maximally flat passband (no ripples) and smooth roll-off.

**6. What are the cutoff values used?**
LPF cutoff = 30 rad/s, HPF cutoff = 10 rad/s.

**7. Why add noise to the sine wave in this experiment?**
To create a noisy signal and then show that the filter removes unwanted frequency components.

**8. What does filter order decide?**
The sharpness of the cutoff — higher order means a sharper transition.

**9. Difference between analog and digital filters?**
Analog filters use R, L, C components (continuous-time); digital filters are algorithms (discrete-time), more flexible.

**10. Give applications of LPF and HPF.**
LPF: smoothing/audio bass, anti-aliasing. HPF: removing DC/low-frequency hum, sharpening signals.

---

## Experiment 8 — Band Pass and Band Reject Filter

**1. What is a Band Pass Filter (BPF)?**
A filter that allows only a particular band of frequencies to pass and blocks the rest.

**2. What is a Band Reject (Band Stop / Notch) Filter?**
A filter that blocks a particular band of frequencies and passes the rest.

**3. How is a band pass filter made?**
By combining an LPF and HPF so that the HPF cutoff is lower than the LPF cutoff (passing the band between them).

**4. How is a band reject filter made?**
By combining LPF and HPF in parallel so the band between their cutoffs is rejected.

**5. What is the relation between BPF and BRF?**
They are opposite — BPF passes a band, BRF blocks the same band.

**6. Give an application of a band reject filter.**
Removing 50/60 Hz power-line hum (interference) from a signal.

**7. Give an application of a band pass filter.**
Tuning to one radio/TV station; ECG/EEG biomedical signal processing.

**8. What is bandwidth of a BPF?**
The range of frequencies it allows = upper cutoff − lower cutoff.

**9. What is passband and stopband?**
Passband = frequencies allowed through; stopband = frequencies blocked.

**10. What is pass-band ripple and stop-band attenuation?**
Ripple is small variation in the passband; attenuation is how strongly the stopband is suppressed (in dB).

---

## Experiment 9 — Scatter Plots & Eye Diagrams of QPSK with AWGN

**1. What is a scatter plot / constellation diagram?**
A plot of received symbol points in the I-Q plane; it shows modulation quality and noise effect.

**2. What is an eye diagram?**
A display made by overlapping many signal segments; its shape looks like an eye and shows signal quality.

**3. What does a wide-open eye mean?**
Good signal quality, low noise, and a large margin for correct detection.

**4. What does a closed eye mean?**
High noise/distortion and a higher chance of errors.

**5. What is AWGN?**
Additive White Gaussian Noise — noise added by the channel, white in frequency and Gaussian in amplitude.

**6. How does noise affect the scatter plot?**
The points spread out into clouds instead of staying as sharp dots.

**7. How does SNR affect the eye and scatter plot?**
Higher SNR → wider eye, tighter points. Lower SNR → closing eye, scattered points.

**8. What SNR value is used here?**
10 dB.

**9. What is Grey (Gray) coding and why is it used?**
Neighboring symbols differ by only one bit, so a small error changes only one bit — reducing BER.

**10. What is the use of these plots?**
To visually analyze signal quality, noise, and timing/decision errors.

---

## Experiment 10 — OFDM Modulation and Demodulation

**1. What is OFDM?**
Orthogonal Frequency Division Multiplexing — it splits high-rate data into many low-rate parallel subcarriers.

**2. Why is OFDM used?**
It is robust against multipath fading and ISI, and it uses spectrum very efficiently.

**3. What does orthogonality mean in OFDM?**
The subcarriers are spaced so they don't interfere with each other, even though they overlap.

**4. What is the role of IFFT in OFDM?**
It combines all subcarriers into one time-domain signal at the transmitter (modulation).

**5. What is the role of FFT in OFDM?**
It separates the subcarriers back at the receiver (demodulation).

**6. Which modulation is combined with OFDM here?**
QPSK (mapping bits to symbols before IFFT).

**7. What is the use of the cyclic prefix in OFDM?**
It acts as a guard interval to prevent ISI from multipath.

**8. What does the Error Rate Calculation block do?**
It compares the transmitted and received bits to compute the BER.

**9. What happens if the cyclic prefix is too short?**
It cannot fully remove ISI, so the signal gets distorted and BER increases.

**10. Give applications of OFDM.**
Wi-Fi, 4G LTE, 5G, digital TV (DVB-T), and DSL broadband.

---

## Quick Rapid-Fire (One-Liners)

- **Modulation:** Adding info to a carrier by changing its amplitude/frequency/phase.
- **Convolution:** Input ✱ impulse response = output.
- **FFT:** Time domain → frequency domain (fast).
- **IFFT:** Frequency domain → time domain.
- **Sampling theorem:** fs ≥ 2 × fmax.
- **Aliasing:** Error from under-sampling.
- **QPSK:** 2 bits per symbol, 4 phases.
- **BPSK:** 1 bit per symbol, 2 phases.
- **DPSK:** Phase difference carries data; no reference needed.
- **AWGN:** Added white Gaussian channel noise.
- **BER:** Errors ÷ total bits.
- **Cyclic prefix:** Guard interval to stop ISI in OFDM.
- **LPF:** Passes low frequencies. **HPF:** Passes high frequencies.
- **BPF:** Passes a band. **BRF:** Blocks a band.
- **Butterworth filter:** Flat passband, smooth roll-off.
- **Scope:** Shows waveform. **Spectrum Analyzer:** Shows spectrum.
- **Histogram:** Shows distribution of values.
- **Orthogonality (OFDM):** Subcarriers don't interfere.

---

*Prepared as viva support for the Communication Simulink Toolbox Laboratory (ECE23607A), Dept. of ECE, Global Academy of Technology. Definitions follow the lab manual and standard communication/DSP references.*
