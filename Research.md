## Components

##### Circuitry

- [ ] Voltage, current, and resistance: Ohm's Law and how it applies to LED circuits
- [ ] Power/watts: how to calculate load from voltage and current
- [ ] Series vs parallel circuits: and why LEDs are almost always run in parallel
- [ ] Earth/ground: what it means in a low-voltage DC system vs a mains system
- [ ] What voltage drop actually is, how it accumulates along a conductor, and why it matters for LEDs specifically
- [ ] Basic circuit protection: fusing, overcurrent/inrush protection, and why you need it

##### LEDs and ICs

- [ ] How addressable LEDs work: the IC embedded in each LED cluster, and how data is clocked through the strip
- [ ] Single-wire protocols (WS2812B) vs two-wire (APA102/SK9822): 
  - [ ] Timing sensitivity
  - [ ] Refresh rate
  - [ ] Trade offs
- [ ] Voltage choice (5V / 12V / 24V):
  - [ ] Voltage drop
  - [ ] PSU design
  - [ ] Connector current requirements/wire gauge
  - [ ] Pixel resolution / LED density: LEDs per metre vs. ICs per metre

##### Colour

- [ ] What CRI/R9 measures and why it matters for a fixture meant to serve as a task light to have dedicated W diode vs. RGB mixing.
- [ ] Binning and colour consistency: why strip-to-strip variation exists and how to mitigate it 

---

## Systems & Fixture Design

##### Control Architecture

- [ ] ESP32: 
  - [ ] GPIO count
  - [ ] Processing headroom
  - [ ] WiFi stack
- [ ] WLED:
  - [ ] How WLED assigns LED data to GPIO pins
  - [ ] Segments vs. outputs
  - [ ] Wireless connection via on-board broadcasting
  - [ ] Wired connection via sACN: how it receives universe data and maps it to LED outputs
- [ ] QuinLED Dig-Octa: 
  - [ ] Multi-output configuration: whether each of the 8 outputs can carry independent universe data simultaneously
  - [ ] Brainboard vs. powerboard
  - [ ] Calculating pixel count/channels per fixture w/r/t DMX universe capacity
- [ ] Protocols:
  - [ ] Unicast vs multicast: how sACN sends data across a network, and implications for larger multi-fixture setups or daisy-chaining
- [ ] TD
  - [ ] How TouchDesigner outputs sACN: the sACN CHOP/POP workflow
  - [ ] Frame rate and latency considerations: what refresh rates are achievable end-to-end

##### Power architecture

- [ ] How to calculate total power draw for your strip configuration (voltage × current per pixel × pixel count)
- [ ] PSU sizing, and ~80% derating
- [ ] Centralised vs distributed power: one PSU per fixture vs one PSU feeding multiple fixtures
- [ ] Power injection & conditioning
- [ ] PoE:
  - [ ] Viability/desirability
  - [ ] Power ceilings vs. demand
- [ ] Inrush current protection
- [ ] Fusing
- [ ] Cable sizing, current capacity and voltage drop over distance

##### Data integrity & signal

- [ ] LED data degradation over distance: signal rise time, impedance, capacitance
- [ ] Signal repeaters/buffers: when & how
- [ ] Daisy-chain data topology: how data passes from fixture to fixture and where corruption is most likely to occur

##### Connectors & I/O

- [ ] Combined data + power, or separate?
- [ ] Connector choice:
  - [ ] 3 pin XLR / aviation plugs (GX16, GX20) / etherCON
  - [ ] Current ratings
  - [ ] Durability/repairability
  - [ ] IP rating?

##### Thermal management

- [ ] How LEDs generate heat: junction temperature, reduced brightness for lifespan, WLED thermal stability
- [ ] Passive cooling: heatsinking, aluminium extrusion profiles, surface area requirements
- [ ] Active cooling: when fans become necessary, and the tradeoffs (noise, complexity, failure modes)

##### Modularity & daisy-chain design

- [ ] What signals need to travel between chained fixtures: 
  - [ ] Power & ground
  - [ ] Data in/out
- [ ] Whether each fixture needs its own WLED brain or whether one brain can drive multiple chained units
- [ ] Standardisation:
  - [ ] Connector pinouts
  - [ ] Voltage levels
  - [ ] Data protocols are consistent unit-to-unit
  - [ ] Address/universe planning: how to pre-configure or auto-configure each unit's sACN universe offset

---

## Physical Design & Fabrication

##### Materials

- [ ] Aluminium: extrusion profiles (common LED channel profiles), sheet, and plate; thermal properties; machinability; finishing options (anodising, powder coat)
- [ ] Steel: structural rigidity vs weight penalty; welding vs fastening
- [ ] Acrylic: diffusion properties, light transmission, scratch resistance, laser cutting vs CNC routing
- [ ] Polycarbonate: impact resistance vs acrylic; UV stability
- [ ] 3D-printable materials (PLA, PETG, ASA): where they're appropriate and where they fall short (heat tolerance near LEDs)
- [ ] Diffusion materials specifically: opal vs frosted vs clear; how source-to-diffuser distance affects hotspot suppression and colour mixing

##### CAD & Rhino fundamentals

- [ ] Rhino's core modelling paradigms: NURBS vs mesh; when each is appropriate
- [ ] Parametric thinking in Rhino: using Grasshopper for dimension-driven geometry (strip spacing, fixture length, mounting geometry)
- [ ] Modelling for fabrication: designing with material thickness, bend radii, and joinery in mind from the start
- [ ] Tolerancing: how to design parts that fit together after fabrication, accounting for material and process variance
- [ ] File formats for fabrication: DXF for laser/CNC, STL/OBJ for 3D print, STEP for sharing with fabricators

##### Fabrication methods

- [ ] Laser cutting: materials, kerf, living hinges, finger-joints
- [ ] CNC routing: deeper cuts, more materials, less precision than laser at small scales
- [ ] 3D printing: FDM for prototyping; resin for detail; limitations near heat sources
- [ ] Sheet metal bending: brake-formed aluminium or steel; designing for bend radii
- [ ] Fastening strategies: M3/M4 heat-set inserts in printed parts; rivnuts in sheet metal; adhesive bonding for diffusers

##### Fixture-specific design considerations

- [ ] Mounting: rigging points, yoke/bracket geometry, hanging vs standing vs wall-mount orientations
- [ ] Daisy-chain physical interface: how units connect end-to-end mechanically as well as electrically
- [ ] Serviceability: designing so strips, connectors, and the control board can be accessed and replaced without destroying the fixture
- [ ] Diffuser attachment: fixed vs magnetic vs clip-on; sealing vs venting for thermal reasons
- [ ] Cable management: where cables enter and exit, strain relief, internal routing
- [ ] Bonus feature scoping: motorised elements (pan/tilt, rotating diffusers): assessing feasibility, motor types (stepper vs servo vs DC), and control integration with WLED or a secondary microcontroller
