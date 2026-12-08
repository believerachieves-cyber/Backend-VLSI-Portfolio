# Backend VLSI & Physical Design Portfolio (2026–2027)

Structured 12-month journey covering Verilog RTL, self-checking verification, CMOS digital circuits, Static Timing Analysis (STA), open-source RTL-to-GDS implementation (OpenLane 2 / OpenROAD), and Linux/Tcl/Python automation.

## Repository Structure
- `/rtl` — Synthesizable Verilog modules and Parameterized Synchronous FIFO capstone RTL
- `/tb` — Self-checking testbenches and corner-case verification suites
- `/docs` — Architecture diagrams, waveform captures, STA reports, and design notes
- `/scripts` — OpenLane configurations and Tcl/Python log-parsing scripts

## Continuous Capstone Project
- **Design:** Parameterized Synchronous FIFO
- **Planned Flow:** RTL → Verification → Yosys Synthesis → SDC & OpenSTA → Floorplan, Placement, CTS & Routing (Sky130)
