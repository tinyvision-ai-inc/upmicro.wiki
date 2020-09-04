## Requirements (high level!)
Here are some requirements from the UPduino 3.0 Discord channel:
- As small as possible (watch diameter is 2cm-5cm)
- Castellated (usually implies one side components!)
- Easy to connect to the main board
- Minimal (FPGA+Flash+Passives)
- No FTDI programmer required
- Low cost

### Nice to have
- On board oscillator if this wont increase cost a lot
- Support a breadboard
- Forward compatible with an NX FPGA

## Unknowns
- Should the 3 color LED be included?
- Connector vs castellation (eg. ESP32-WROOM, Lichee-tang)
  - Connector allows moving the SoM between projects
  - Castellation eliminates connector cost and provides high density but cannot move the SoM between projects any longer
- If connector, which connector to use? Chosen scheme must be low cost, easily available and relatively easy to solder on a board without a microscope.
  - Edge connector (increases board cost due to hard gold process and bevelled edges, baseboard must have an edge connector like FMC)
  - 1.27mm dual row socket


