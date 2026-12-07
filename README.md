# Electronics and Digital Logic Engineering

[Engineering portfolio](https://github.com/Ighorreis97) · Circuit simulation · digital logic · measurements

A portfolio of physical circuit experiments and digital logic design completed during ICT engineering studies at KTH Royal Institute of Technology.

The work combines theoretical calculations, circuit simulation, breadboard prototyping, instrumentation and experimental troubleshooting.

## From Logisim to breadboard

I modeled the Lab 3 state machine in Logisim, then built it with logic gates, multiplexers and two D flip-flops. The schematic and prototype photo are from the original lab report.

| Logisim circuit | Breadboard prototype |
| --- | --- |
| [![Logisim simulation of the state machine with two flip-flops](images/fsm-logisim.png)](images/fsm-logisim.png) | [![Breadboard state machine with LEDs and physical push buttons](images/fsm-breadboard.jpg)](images/fsm-breadboard.jpg) |

[Read the digital logic lab notes](reports/digital-logic.md) · [View the simplified state-machine diagram](images/fsm-architecture.svg)

## Analog filter measurements

![Theoretical and observed filter frequencies](images/filter-frequency-comparison.svg)

Measured cutoffs are shown alongside the calculations from the original labs. In the RC low-pass experiment, I calculated 5.3 kHz and observed approximately 4.5 kHz.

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

### Experimental workflow

```mermaid
flowchart LR
    A[Theoretical circuit analysis] --> B[QUCS simulation]
    B --> C[Breadboard prototype]
    C --> D[PicoScope measurements]
    D --> E[Compare expected and observed behavior]
    E --> F[Troubleshooting and conclusions]
```

## Filter results

The following values come from the original laboratory report.

| Filter | Theoretical frequency | Reported observation | Expected behavior |
| --- | ---: | ---: | --- |
| RL high-pass | 15.9 kHz | Approximately 16 kHz | Attenuates low-frequency signals |
| RC low-pass | 5.3 kHz | Approximately 4.5 kHz | Attenuates high-frequency signals |
| RLC band-pass | 5.03 kHz center | Response observed near 5 kHz | Passes a range around its center frequency |

For the RL filter, output was measured across the inductor; for the RC filter, across the capacitor. The RLC circuit showed attenuation away from its center frequency.

The measured RC cutoff differed from the theoretical prediction. The report discusses nonideal components and measurement limitations as possible explanations, but does not independently establish a particular cause.

## Engineering lessons

- Translating mathematical models into physical implementations.
- Comparing ideal simulation results with measured signals.
- Understanding how component arrangement affects transient behavior.
- Diagnosing circuit wiring and digital logic errors.
- Recognizing measurement limitations: the report records a noisy operational-amplifier buffer that was not used for one experiment, and intermittent display issues in the counter experiment.

## Detailed laboratory reports

Read the browser-friendly technical reports below; no PDF viewer is required.

| Report | Contents |
| --- | --- |
| [Digital logic](reports/digital-logic.md) | MOSFET logic, multiplexers, finite-state machines and counters |
| [DC circuits and transients](reports/dc-and-transients.md) | DC circuits, RC/RL response, rectification |
| [Frequency response](reports/frequency-response.md) | RL, RC and RLC filter experiments |

[Full report index](reports/README.md). The portfolio includes selected original lab figures, browser-readable notes and a plot of the recorded filter results.

## Academic context

Ighor Halmenschlager Reis — KTH Royal Institute of Technology.

This README summarizes the original digital design laboratory report and electronics Labs 1–3. The measurements have not been independently repeated. Original assessed reports and personally identifying lab parameters are excluded from this public-facing summary.
