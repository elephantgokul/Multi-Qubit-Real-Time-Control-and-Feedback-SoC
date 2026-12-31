# Multi-Qubit Real-Time Control and Feedback SoC

4-channel digital control SoC for qubit pulse generation, readout and hardware feedback, written in Verilog. ADC/DAC interfaces are modelled digitally.

## Features
- Shared event-driven instruction scheduler for 4 channels
- Shared waveform memory with symmetric (half-envelope) compression
- Per-channel phase and amplitude control with calibration values
- Integrate-and-threshold measurement decoder
- Hardware conditional feedback (6 cycles in simulation)
- Stream loader for instruction, waveform and calibration memory

## Blocks
| Module | Function |
|---|---|
| qc_loader | Loads memories from a data stream |
| qc_scheduler | Fetches and issues instructions |
| qc_pulse_seq | Plays waveform samples per channel |
| qc_phase_amp | Applies phase and amplitude |
| qc_meas_decoder | Decides qubit state from readout |
| qc_soc_top | Top level and feedback logic |

## Tools
Synopsys VCS, Design Compiler, IC Compiler II, SAED32 32nm library

## Implementation results (first run)
| Item | Result |
|---|---|
| Standard cells | 13,441 |
| Flip-flops | 3,309 |
| Cell area | 57,035 um2 |
| Utilization | 62% |
| Clock period | 10 ns |
| Worst setup slack | 4.20 ns |
| Hold violations | 0 |
| Clock tree | 69 buffers, 4 levels, 0.16 ns skew |

## Status
- Simulation: self-checking testbench passes (Icarus Verilog)
- Synthesis and place-and-route: first run complete
- **Open: VDD/VSS power network is not connected to the standard cells**
- Open: 152 routing DRC violations, 26 max capacitance violations
- Not done: DFT, PrimeTime sign-off

Timing is from a single scenario on the current layout and is not final sign-off. The current layout is not ready for fabrication.
