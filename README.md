\# Linear Timer Circuit



A discrete analog/digital one-shot appliance timer designed in \*\*LTspice\*\* and \*\*Altium Designer\*\* (Team: \*IC Controllers\*, EE 322: Analog \& Mixed Signal Circuits). Instead of relying on an exponential RC charging curve, this circuit uses a 12-bit binary counter and an R-2R resistor ladder to generate a linear voltage ramp, automatically powering off a load after a user-set duration and latching OFF until manually reset.



\## System Architecture

1\. \*\*Master Clock (NE555):\*\* Configured in astable mode to generate steady square-wave clock pulses to drive the timer.

2\. \*\*12-Bit Binary Counter (CD4040B):\*\* Counts incoming clock pulses in binary.

3\. \*\*Digital-to-Analog Converter (R-2R Ladder):\*\* Converts the binary count into a linearly rising staircase analog voltage (`Vbuf`).

4\. \*\*Buffer \& Comparator (LM358):\*\*

&#x20;  - \*Stage A (Voltage Follower):\* Prevents loading effects on the R-2R ladder.

&#x20;  - \*Stage B (Comparator):\* Compares the buffered ramp `Vbuf` against a potentiometer reference (`Vref`).

5\. \*\*Load Switching \& Auto-Stop Latch (transistor `BC548`, `12V` Relay, Buzzer, diodes `1N4007` and `1N4148`):\*\*

&#x20;  - \*\*Active Window:\*\* While `Vcomp` is HIGH, it drives the base of an NPN \*\*`BC548` transistor\*\* (through base bias resistors), turning it ON to energize the \*\*`12V` relay\*\* and power the connected appliance.

&#x20;  - \*\*Timeout \& Protection:\*\* The instant `Vbuf` crosses `Vref`, `Vcomp` drops to LOW, cutting off the `BC548` and de-energizing the relay to disconnect the load (with an optional \*\*`12V` buzzer\*\* for audible indication). A \*\*`1N4007` flyback diode\*\* across the relay coil absorbs the high-voltage inductive kickback spike at turn-off to protect the transistor.

&#x20;  - \*\*Auto-Stop Latch:\*\* At the same time, the `1N4148` diode pulls `NE555P` Pin 4 (Reset) LOW, freezing the clock so the counter cannot roll over and turn the appliance back on.

6. \*\*Manual Start \& Reset (Tactile Pushbutton + `10 kΩ` Pull-Down):\*\*

&#x20;  Pressing the momentary pushbutton sends a brief HIGH pulse to the Reset pin of the `CD4040B` counter, clearing its count to zero.


\## Simulation \& Verification

Simulated in LTspice with `Vref = 6V`. When the linear ramp `V(vbuf)` crosses `6V` at `t = 1.97s`, the comparator output `V(vcomp)` snaps LOW, cutting off the BC548 base drive and de-energizing the relay.



!\[LTspice Schematic](media/LTspice\_schematic.png)

!\[Simulation Waveforms](media/simulation\_waveform.png)



\## PCB Design (Altium Designer)

Designed as a custom PCB in Altium Designer with verified ERC and DRC checks. Full source files are in `/hardware/PCB\_design` and manufacturing-ready Gerber/drill files are in `/hardware/Gerber\_files`.



!\[Altium PCB Schematic](media/pcb\_schematic.png)

!\[2D PCB Layout](media/pcb\_layout\_2d.png)

!\[3D PCB View](media/pcb\_3d\_view.png)



\## Hardware Prototype
The circuit was first prototyped on a breadboard and then hand-soldered onto a General Purpose PCB (perfboard) for demonstration.


!\[Breadboard Prototype](media/breadboard\_prototype.jpeg)

!\[General Purpose PCB Prototype](media/perfboard\_prototype.jpeg)



\## Repository Contents

\- \*\*`/docs`\*\*: \[Project Proposal](docs/Project\_Proposal.pdf), \[Simulation Report](docs/Simulation\_Report.pdf), and \[PCB Design \& Verification Report](docs/PCB\_Design\_and\_Verification\_Report.pdf)

\- \*\*`/hardware/PCB\_design`\*\*: Altium Designer project, schematic, PCB layout, and libraries

\- \*\*`/hardware/Gerber\_files`\*\*: Fabrication-ready Gerber files, NC drill files, and DRC reports

\- \*\*`/media`\*\*: Simulation plots, 2D/3D PCB renders, and hardware prototype photos

