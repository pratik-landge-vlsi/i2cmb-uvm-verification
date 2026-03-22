# I2CMB UVM Coverage-Driven Verification Environment

**Domain:** ASIC Functional Verification
**Tools:** SystemVerilog, UVM, Synopsys VCS, Synopsys Verdi
**Course:** ECE 745 – ASIC Verification, NC State University

---

## Project Overview

This project implements a full **UVM-based layered verification environment** for an I2C Multi-Bus Controller (I2CMB) design.
The controller bridges a **Wishbone register interface** to one or more **I2C bus channels**.

The verification environment was built from scratch with a complete UVM hierarchy, functional coverage model, and self-checking scoreboard.

---

## Architecture

```
UVM Testbench
├── uvm_test
│   └── uvm_env (i2cmb_env)
│       ├── wb_agent  (Wishbone side)
│       │   ├── wb_driver
│       │   ├── wb_monitor
│       │   └── wb_sequencer
│       ├── i2c_agent (I2C side)
│       │   ├── i2c_BFM (Bus Functional Model)
│       │   └── i2c_monitor
│       ├── predictor / reference model
│       └── scoreboard (self-checking)
└── Coverage Collector
```

---

## Key Features

- UVM layered testbench with driver, monitor, sequencer, scoreboard, and predictor
- Wishbone register-level stimulus generation (CSR, DPR, CMDR registers)
- Interrupt-driven and polling-based command sequencing
- Cycle-accurate I2C protocol checking (START/STOP, ACK/NACK, SDA/SCL timing at 100 kHz)
- Functional coverage model across 7-bit and 8-bit address modes
- 97 directed tests + regression suite achieving 100% pass rate and coverage closure
- Waveform-based root-cause analysis using Synopsys Verdi

---

## Test Results

| Metric | Result |
|---|---|
| Directed Tests | 97 |
| Regression Pass Rate | 100% |
| Functional Coverage | Closed |
| Code Coverage | Closed |
| Protocol Violations Caught | Yes |

---

## Repository Structure

```
i2cmb-uvm-verification/
├── rtl/                  # DUT source files (I2CMB controller)
├── tb/
│   ├── agents/           # wb_agent, i2c_agent, BFM
│   ├── env/              # UVM env, scoreboard, predictor
│   ├── sequences/        # UVM sequences and virtual sequences
│   ├── tests/            # UVM test classes
│   └── coverage/         # Functional coverage groups
├── sim/
│   ├── run.sh            # Simulation run script (VCS)
│   └── Makefile
├── results/
│   ├── coverage_report/
│   └── waveforms/
└── docs/
    └── testplan.md
```

---

## How to Run

```bash
# Compile and run with VCS
cd sim/
make run TEST=directed_test

# Open waveform in Verdi
make verdi
```

---

## Skills Demonstrated

- UVM testbench architecture design
- Protocol-level verification (I2C, Wishbone)
- Coverage-driven verification methodology
- Regression testing and debug
- Synopsys VCS simulation and Verdi waveform analysis
