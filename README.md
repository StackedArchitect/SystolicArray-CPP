# Systolic Array Hardware Accelerator

A high-level synthesis (HLS) implementation of a systolic array for matrix multiplication, designed using SystemC and NVIDIA MatchLib. This project includes the complete flow from behavioral modeling to physical design implementation.

## Overview

This project implements a configurable **N×N systolic array** architecture for efficient matrix-matrix multiplication. The design is written in SystemC with NVIDIA MatchLib libraries and can be synthesized to RTL using Catapult HLS. The generated RTL can then be taken through a complete physical design flow using Synopsys tools.

### Key Features

- **Configurable Array Size**: Default 8×8 processing element array
- **Weight-Stationary Dataflow**: Weights are preloaded and stationary in PEs
- **Pipelined Data Movement**: Systolic data flow pattern for efficient computation
- **Banked Memory Architecture**: ArbitratedScratchpad for input data storage
- **Complete Design Flow**: From SystemC to GDSII physical implementation

## Project Structure

```
SysArr_CPP/
├── README.md                          # This file
├── cmod/                              # C++/SystemC behavioral models
│   ├── SysPE/                         # Processing Element module
│   │   ├── SysPE.h                    # PE implementation (MAC unit)
│   │   ├── testbench.cpp              # PE unit testbench
│   │   └── Makefile                   # Build configuration
│   │
│   ├── SysArray/                      # Systolic Array module
│   │   ├── SysArray.h                 # N×N PE array interconnection
│   │   ├── testbench.cpp              # Array testbench
│   │   └── Makefile                   # Build configuration
│   │
│   └── SysTop/                        # Top-level system module
│       ├── SysTop.h                   # Top wrapper connecting all components
│       ├── InputSetup.h               # Input data setup and memory controller
│       ├── ArbitratedScratchpad.h     # Banked SRAM with arbitration
│       ├── testbench.cpp              # System-level testbench
│       └── Makefile                   # Build configuration
│
├── hls/                               # High-Level Synthesis configuration
│   ├── hls_Makefile                   # HLS build system
│   ├── nvhls_exec.tcl                 # Main HLS execution script
│   ├── run_hls_global_setup.tcl       # Global HLS setup
│   ├── design_checker_summary.py      # Design checker analysis script
│   ├── SysArray/                      # HLS project for SysArray
│   │   ├── Makefile                   # HLS build for SysArray
│   │   ├── go_hls.tcl                 # HLS synthesis script
│   │   └── Catapult/                  # Catapult output directory
│   ├── SysPE/                         # HLS project for SysPE
│   └── SysTop/                        # HLS project for SysTop
│
└── build_SysArray/                    # Physical design implementation
    ├── Makefile                       # Main build targets
    ├── run_physical_design.sh         # Automated design flow script
    ├── iterate.py                     # Parameter iteration script
    ├── test.sh                        # Testing script
    ├── scripts/                       # Synopsys tool scripts
    │   ├── compile.tcl                # DC synthesis script
    │   ├── core_config.tcl            # Design configuration
    │   ├── tech.tcl                   # SAED32 technology setup
    │   ├── constraints_sysarray.tcl   # Timing constraints
    │   ├── design_planning.tcl        # Floorplanning
    │   ├── floorplan.tcl              # Floorplan definitions
    │   ├── floorplan_top.tcl          # Top-level floorplan
    │   ├── place_opt.tcl              # Placement optimization
    │   ├── clock_opt.tcl              # Clock tree synthesis
    │   ├── route_opt.tcl              # Routing optimization
    │   ├── path_groups_sysarray.tcl   # Path group definitions
    │   ├── power_rail.tpl             # Power rail template
    │   ├── macro_rail.tcl             # Macro power rails
    │   ├── init_invs.tcl              # Innovus initialization
    │   ├── icc_gui.tcl                # ICC GUI setup
    │   └── rtl_src/                   # Generated RTL source
    └── cadence/                       # Cadence tool scripts
        ├── run_v2lvs.pl               # LVS verification script
        ├── streamingds_font.map       # Streaming font map
        └── streamingds_liblist.map    # Streaming library list
```

## Architecture

### Processing Element (SysPE)

Each PE performs a multiply-accumulate (MAC) operation:

- **Inputs**: 8-bit signed integers for weights and activations
- **Output**: 32-bit signed accumulator
- **Operation**: `accum_out = act_in × weight_reg + accum_in`
- **Data Flow**: Weight flows down, activation flows right, accumulation flows down

```
         weight_in
             │
             ▼
    ┌─────────────────┐
    │     weight_reg  │
act_in ──►│    MAC Unit   │──► act_out
    │     accum_reg   │
    └─────────────────┘
             │
             ▼
         accum_out
```

### Systolic Array (SysArray)

An N×N grid of interconnected PEs with:

- Weight inputs on top row, flowing downward
- Activation inputs on left column, flowing rightward
- Accumulation outputs on bottom row
- Systolic timing ensures proper data alignment

### Input Setup Module (InputSetup)

Handles data staging for the systolic array:

- **Banked SRAM**: ArbitratedScratchpad with N banks
- **Data Pattern Generation**: Creates diagonal read pattern for systolic timing
- **Memory Controller**: Manages write requests and read sequences

### Top Module (SysTop)

Integrates all components:

- SysArray (N×N PE grid)
- InputSetup (input memory and controller)
- External interfaces for weights, activations, and results

## Data Types

| Type      | Width         | Description             |
| --------- | ------------- | ----------------------- |
| InputType | 8-bit signed  | Weights and activations |
| AccumType | 32-bit signed | Accumulated results     |

## Dependencies

### Software Requirements

- **SystemC** (2.3.x or later)
- **NVIDIA MatchLib** (Connections, nvhls libraries)
- **Catapult HLS** (for RTL generation)
- **Synopsys Design Compiler** (for synthesis)
- **Synopsys IC Compiler** (for place & route)
- **GCC/G++** with C++11 support

### Technology Library

- **SAED32** - Synopsys 32nm Educational Design Kit

## Build Instructions

### 1. Behavioral Simulation

Navigate to a module directory and build the simulation:

```bash
# For SysPE unit test
cd cmod/SysPE
make
./sim_test

# For SysArray test
cd cmod/SysArray
make
./sim_test

# For full system test
cd cmod/SysTop
make
./sim_test
```

### 2. High-Level Synthesis

Run HLS to generate RTL:

```bash
cd hls/SysArray
make hls
```

The generated RTL will be in `Catapult/SysArray.v1/concat_rtl.v`

### 3. Physical Design Flow

Run the complete physical design flow:

```bash
cd build_SysArray

# Create directories
make dirs

# Logic synthesis
make compile

# Floorplanning
make design_planning

# Placement optimization
make place_opt

# Clock tree synthesis
make clock_opt

# Routing optimization
make route_opt
```

Or run the automated script:

```bash
./run_physical_design.sh
```

## Configuration

### Array Size

Modify the array dimension in `cmod/SysArray/SysArray.h`:

```cpp
const static int N = 8;  // Change to desired size
```

### Clock Period

Modify clock period in `hls/hls_Makefile`:

```makefile
export CLK_PERIOD ?= 2  # Clock period in nanoseconds
```

### Simulation Mode

Set simulation mode in `hls/hls_Makefile`:

```makefile
SIM_MODE ?= 1
# 0 = Synthesis view
# 1 = Cycle-accurate (CONNECTIONS_ACCURATE_SIM)
# 2 = TLM fast simulation (CONNECTIONS_FAST_SIM)
```

## Testbench

The testbenches perform matrix multiplication verification:

1. **Generate random matrices**: Weight (N×N) and Input (N×M)
2. **Load weights**: Stream weights into PE array (column by column)
3. **Store activations**: Write input data to scratchpad memory
4. **Start computation**: Trigger systolic data flow
5. **Verify results**: Compare hardware output against software reference

Example test configuration:

- Array size: 8×8
- Input columns: M = 3×N = 24
- Output: N×M matrix multiplication result

## Physical Design Reports

After running the physical design flow, reports are generated in:

- `build_SysArray/reports/compile/` - Synthesis reports
- `build_SysArray/reports/layout/` - Place & route reports
- `build_SysArray/reports/power/` - Power analysis
- `build_SysArray/reports/sta/` - Static timing analysis

## References

- NVIDIA MatchLib: High-level synthesis library for SystemC
- Catapult HLS: Mentor Graphics high-level synthesis tool
- Synopsys Design Compiler: RTL synthesis
- Synopsys IC Compiler: Physical design

## License

This project includes components licensed under the Apache License 2.0 (NVIDIA MatchLib components).

---

_This project was developed for VLSI design coursework (CS148/248)._
