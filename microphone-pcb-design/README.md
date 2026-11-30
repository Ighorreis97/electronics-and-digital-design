# Custom microphone PCB design

**KiCad · two-layer PCB routing · analog electronics · hardware integration**

An independent hardware design project exploring a microphone preamplifier PCB. The routed KiCad layout brings together analog signal-conditioning components, a power-conversion module, connectors and mechanical mounting features on a single board.

**Development status:** Routed layout documented. Fabrication, assembly and electrical validation are not established. This is a design-stage portfolio project, not a released manufacturing design.

## Design evidence

The original KiCad layout screenshot shows the following features:

| Feature | Observed design evidence |
| --- | --- |
| Analog preamplification | THAT1512 microphone preamplifier IC footprint |
| Power conversion | NMA0515SC DC–DC converter footprint |
| Discrete circuitry | BC557 transistor, resistors and capacitors |
| Interconnections | Multiple through-hole connector footprints |
| Routing | Visible red and blue copper routes, consistent with two copper layers |
| Mechanical integration | Rectangular board outline and four mounting holes |
| Component libraries | Custom KiCad symbol and footprint assets prepared in an earlier project archive |

The screenshot and prior design documentation support component placement and routing work. They do not establish an exact netlist, a complete bill of materials, or measured circuit performance. The original screenshot is not yet attached to this repository.

## Engineering considerations

This design brings electrical and physical constraints together. Important review topics include component footprints and pin assignments, supply and signal routing, return-current paths, coupling between power conversion and low-level audio signals, capacitor voltage and polarity, component clearances and enclosure fit.

These are design-review considerations, not claims that electrical compliance or noise performance has already been verified.

## Verification and next steps

| Stage | Status |
| --- | --- |
| Component placement and copper routing | Layout screenshot inspected |
| Custom component libraries | Earlier archive recorded; files not yet included here |
| Schematic and native PCB files | Pending inclusion and inspection |
| Electrical and design-rule checks | Final clean check not established |
| Gerber/drill files and BOM | Final manufacturing package not included |
| Fabrication and assembly | Not confirmed |
| Gain, noise and frequency response | Not measured or verified in the available evidence |

The next engineering milestone is to recover the complete KiCad project, check its library references and run ERC/DRC before manufacturing. A fabricated prototype would then allow measurement of supply rails, gain, frequency response and noise.

## Skills demonstrated

- Using KiCad for component placement and PCB routing.
- Working with custom component library assets.
- Integrating analog circuitry, power components and connectors into a physical layout.
- Considering electrical, mechanical and manufacturing constraints.

Ighor Halmenschlager Reis — independent engineering project, 2026.
