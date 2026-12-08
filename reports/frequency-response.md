# Frequency-selective filters

[Analog electronics lab report, April 2026, pp. 19–31](analog-electronics-labs-1-3.pdf)

The experiments followed the same workflow: calculate the expected response, simulate with QUCS, build the circuit, generate signals using PicoScope's arbitrary waveform generator, and compare the measurements with the predicted behavior.

## RL high-pass

Output was measured across the inductor. For R = 1 kΩ and L = 10 mH, the theoretical cutoff was approximately 15.9 kHz. Measurements at several frequencies, including 1, 16, 40 and 80 kHz, showed attenuation at lower frequencies and transmission at higher frequencies. The report places the observed transition near 16 kHz.

## RC low-pass

Output was measured across the capacitor. The predicted cutoff was approximately 5.3 kHz; the closest observed value was approximately 4.5 kHz. The report discusses nonideal components and instrumentation as possible reasons for the discrepancy, without isolating the cause.

## RLC band-pass

The predicted center frequency was approximately 5.03 kHz. Measurements near 5 kHz showed transmission, with reduced output farther away from the center (tests included 1, 4, 7 and 10 kHz).

## Time and frequency domain

The report compares sinusoidal and square-wave inputs near 5 kHz using both waveform and spectrum views. The spectrum of the square wave shows multiple frequency components, illustrating how a band-pass circuit changes the harmonic content of a signal.

Figures 66 and 68 show the square-wave input and filtered output in the time and frequency domains. Both captures are visible in the [project gallery](../README.md#a-band-pass-filter-on-the-bench). The [frequency comparison](../images/filter-frequency-comparison.svg) summarizes the reported results for all three filters.
