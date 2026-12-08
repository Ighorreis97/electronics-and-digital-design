# Electronics and Digital Logic Engineering

Breadboard experiments from my ICT studies at KTH Royal Institute of Technology. I used QUCS to simulate analog circuits, PicoScope to measure their response, and Logisim to design digital logic before wiring it on the bench.

[Analog electronics lab report (31 pages)](reports/analog-electronics-labs-1-3.pdf) · [IE1204 digital design lab report (10 pages, public copy)](reports/ie1204-digital-design.pdf) · [Engineering portfolio](https://github.com/Ighorreis97)

## A band-pass filter on the bench

The RLC filter had a calculated center frequency of **5.03 kHz**. On the breadboard, a **5 kHz** sine wave passed through with little change. At **1 kHz** and **10 kHz**, the output was visibly smaller. The red curve in the QUCS plot shows gain, and the blue curve shows phase.

<p>
<a href="images/lab-figures/rlc-breadboard.jpg"><img src="images/lab-figures/rlc-breadboard.jpg" width="370" alt="Probes connected to the RLC filter on the breadboard"></a>
<a href="images/lab-figures/rlc-simulated-response.jpg"><img src="images/lab-figures/rlc-simulated-response.jpg" width="370" alt="QUCS frequency sweep showing a red gain peak near 5 kHz"></a>
</p>

**What happens to a square wave?** The blue PicoScope trace shows the 5 kHz square-wave input. The red output is nearly sinusoidal. The filter attenuates the higher harmonics that give a square wave its sharp edges.

[![PicoScope capture of the blue square-wave input and the rounded red output](images/lab-figures/rlc-square-wave.jpg)](images/lab-figures/rlc-square-wave.jpg)

**The same measurement in the frequency domain.** The input has peaks at 5, 15 and 25 kHz. The linear-scale spectrum shows that the 5 kHz fundamental dominates the output.

[![Spectrum of the same signal showing a dominant 5 kHz peak and higher input harmonics](images/lab-figures/rlc-square-wave-spectrum.jpg)](images/lab-figures/rlc-square-wave-spectrum.jpg)

[Analog report, figures 57–58, 66 and 68 on pages 26–27 and 30–31](reports/analog-electronics-labs-1-3.pdf)

## A finite-state machine from Logisim to hardware

Two D flip-flops hold the current state, Q1 and Q0. The gates and multiplexers determine what those bits become on the next clock pulse. On the breadboard, the build uses a 74HC253 dual multiplexer and a 74AC74 dual D flip-flop. The LEDs make the logic levels visible.

<p>
<a href="images/lab-figures/fsm-logisim.png"><img src="images/lab-figures/fsm-logisim.png" width="370" alt="Logisim circuit showing two multiplexers feeding the Q1 and Q0 flip-flops"></a>
<a href="images/lab-figures/fsm-breadboard.jpg"><img src="images/lab-figures/fsm-breadboard.jpg" width="370" alt="Wired finite-state machine with illuminated LEDs and labels for the logic chips"></a>
</p>

[IE1204 report, state table and Karnaugh maps on page 7, simulation and hardware on page 8](reports/ie1204-digital-design.pdf)

## Independent hardware design

[Custom microphone PCB design](https://github.com/Ighorreis97/microphone-pcb-design) — a routed KiCad board integrating a microphone preamplifier, DC–DC converter and through-hole components. The PCB has been fabricated and is awaiting component soldering and electrical testing.

## Tools and components

- Logisim for digital logic simulation.
- QUCS for analog circuit simulation.
- PicoScope oscilloscope and arbitrary waveform generator for measurements.
- Breadboards, resistors, capacitors, inductors, diodes, MOSFETs, logic ICs and displays.

## Digital logic — IE1204

| Experiment | Implementation | Concepts demonstrated |
| --- | --- | --- |
| Combinational logic | Equivalent logic-gate and CMOS MOSFET circuits | Boolean algebra, pull-up/pull-down networks |
| Multiplexer implementation | Logic-gate circuit and multiplexer-based alternative | Karnaugh maps, select inputs, circuit simplification |
| Finite-state machine | State table, next-state logic, D flip-flops and multiplexers | Sequential logic, state transitions and hardware implementation |
| Counter and display | Binary counter, diode connections, decoder and seven-segment display | Counters, decoding and digital output |

The experiments progressed from Boolean expressions to simulated logic and physical circuits. Troubleshooting included identifying transistor terminals correctly, checking signal inversions, verifying multiplexer input ordering and diagnosing unreliable display output.

## Analog electronics

| Experiment | Investigation |
| --- | --- |
| DC circuits | Resistor and LED behavior, voltage and current relationships |
| Time-dependent circuits | RL and RC step response, time constants, series/parallel components |
| Rectification | Diode circuits and capacitor smoothing |
| Frequency-selective circuits | RL high-pass, RC low-pass and RLC band-pass filters |

## Filter results

The analog lab compared each filter’s calculated frequency with a series of measurements on the breadboard.

| Filter | Theoretical frequency | Reported observation | Expected behavior |
| --- | ---: | ---: | --- |
| RL high-pass | 15.9 kHz | Approximately 16 kHz | Attenuates low-frequency signals |
| RC low-pass | 5.3 kHz | Approximately 4.5 kHz | Attenuates high-frequency signals |
| RLC band-pass | 5.03 kHz center | Response observed near 5 kHz | Passes a range around its center frequency |

We measured the RL output across the inductor and the RC output across the capacitor. The RLC circuit showed attenuation away from its center frequency.

For the RC filter, 4.5 kHz came closest to the expected cutoff gain (about 0.707). The two scope captures on page 24 show why we checked a second frequency.

## Lab notes

- [Digital logic](reports/digital-logic.md) covers MOSFET implementation, multiplexer input ordering, state transitions and an intermittent fault on the seven-segment display.
- [DC circuits and transients](reports/dc-and-transients.md) compares RL and RC time constants and documents a diode rectifier with and without a smoothing capacitor.
- [Frequency response](reports/frequency-response.md) covers all three filters and the square-wave spectrum.

[Full reports and page guide](reports/README.md)
