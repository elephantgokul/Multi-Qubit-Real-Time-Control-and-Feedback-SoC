# Multi-Qubit Real-Time Control and Feedback SoC

## Overview
Digital control SoC for 4 qubit channels, designed in Verilog and taken
through synthesis and place-and-route with SAED32 (32 nm) libraries.
DAC/ADC interfaces are modelled digitally; no quantum hardware is used.

## Features
- 4 control channels with a shared event-driven scheduler
- Shared waveform templates with symmetric (half-envelope) storage
- I/Q generation with amplitude and phase calibration
- Integrate-and-threshold measurement decoder
- Hardware conditional feedback

## Blocks
| Module | Function |
|---|---|
| qc_loader | Stream loader, instruction / waveform / calibration storage |
| qc_scheduler | Instruction scheduling and feedback decision |
| qc_pulse_seq | Per-channel pulse sequencer |
| qc_phase_amp | Amplitude and phase engine |
| qc_meas_decoder | Measurement discrimination |
| qc_soc_top | Top level |

## Tools
VCS, Design Compiler, IC Compiler II

## Simulation (Icarus Verilog)
- Synchronized start on all 4 channels
- Conditional pulse taken / skipped as expected
- Feedback latency: 6 cycles (result valid to first DAC sample)

## Physical Design Results
| Metric | Value |
|---|---|
| Standard cells | 13,441 |
| Flip-flops | 3,309 |
| Combinational cells | 10,132 |
| Cell area | 57,035 um2 |
| Core area | 91,862 um2 |
| Chip area | 104,386 um2 |
| Utilization | 62.09 % |
| Wire length | 323,967 um |
| Ports | 167 |
| Target clock | 10 ns (100 MHz) |

## Status
- Timing, DRC, LVS: verification pending
- DFT (scan insertion): not done

## Limitations
- Memories are built from flip-flops (no SRAM macros)
- Single instruction stream in the scheduler
- Phase resolution: 64 steps
- Independent-scheduler comparison not yet implemented
