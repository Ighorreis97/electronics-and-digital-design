# Digital logic and physical circuit implementation

[IE1204 digital design lab report, October 2025, pp. 2–10 (public copy)](ie1204-digital-design.pdf)

## Lab 1 — Boolean functions and MOSFET implementation

Designed a combinational circuit from a truth table and simplified Boolean expressions, then implemented it using logic ICs and complementary MOSFET networks. Breadboard experiments used N-channel and P-channel devices, LEDs, switches and a 74HC04 inverter.

The troubleshooting record describes confusion over drain/source connections and the inversion required to translate a logic-gate implementation into pull-up and pull-down networks. Rebuilding the circuits helped connect Boolean expressions to transistor-level implementation.

## Lab 2 — Multiplexer-based logic

Used truth tables and Karnaugh maps to simplify logic, comparing an AND/OR/NOT circuit with a multiplexer-based implementation. Components included the 74HC253 dual 4:1 multiplexer, 74HC86 XOR, 74HC32 OR and 74HC04 inverter.

The report records debugging input ordering, inversion and select-bit assignments in Logisim and on the breadboard.

## Lab 3 — Finite-state machine

Translated the state diagram into a state table and Karnaugh maps for the next-state functions. Implemented the circuit using multiplexers, D flip-flops (74AC74) and logic gates. Explored alternative select-signal choices in Logisim and a NOR-based Schmitt trigger.

## Lab 4 — Counter, decoder and display

Built a sequential display circuit with a 74HC161 four-bit counter, 74HC138 decoder, 1N4148 diodes and a 4543B seven-segment decoder. The report describes intermittent failure to display zero when more diode connections were installed. The cause was not conclusively established.

Page 8 contains the Logisim simulation and a photograph of the assembled circuit. Both appear side by side in the [project gallery](../README.md#a-finite-state-machine-from-logisim-to-hardware). A [simplified circuit diagram](../images/fsm-architecture.svg) is also available.
