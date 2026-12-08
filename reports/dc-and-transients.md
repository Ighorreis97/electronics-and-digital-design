# DC and time-dependent circuits

[Analog electronics lab report, April 2026, pp. 1–19](analog-electronics-labs-1-3.pdf)

## Lab 1 — DC measurements

Used Kirchhoff's voltage and current laws and Ohm's law to analyze a resistive network. Calculated resistance and power from measured voltage and current and compared the circuit with QUCS simulation. Explored Thévenin equivalents, Arduino digital output pins and LED behavior in series and parallel.

## Lab 2 — RL and RC transient response

The methodology combined hand calculations, QUCS simulation, breadboard construction and PicoScope measurements using a square-wave input.

The report records a theoretical RL time constant of approximately 10 µs and a simulation-derived estimate of 8.7 µs. It describes the measured exponential response as reasonably consistent with the calculations.

| Configuration | Reported time-constant estimate |
| --- | ---: |
| RL, series inductors | 19 µs |
| RL, parallel inductors | 4.5 µs |
| RC, baseline | 10 µs |
| RC, series capacitors | 6 µs |
| RC, parallel capacitors | 23 µs |

The report explains the opposite trends for series and parallel inductor versus capacitor combinations. The original PicoScope traces for the series and parallel comparisons appear on pages 11 and 16 of the report.

## Rectification and smoothing

Compared a diode rectifier with and without a parallel smoothing capacitor. The capacitor charged at positive peaks and reduced output ripple. An attempted op-amp buffer introduced noise; it was not used for the later supply-equivalent measurement.

For that experiment the report gives an open-circuit voltage of 0.29 V and a loaded voltage of 0.21 V with a 220 Ω load, corresponding to an estimated Thévenin resistance of 84 Ω. The report flags the low voltage and noisy buffer as limitations rather than claiming ideal agreement.
