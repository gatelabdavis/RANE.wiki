<p align="center">
  <img width="350" src="https://github.com/gate-lab/RANE/blob/master/Logo.png" />
</p>

This repository contains the research platform which was created at George Mason University's GATE Lab to 
investigate the use of formal verification tools for logic locking deobfuscation.

The source code is released under a BSD-3-Clause license as basis for further research.

## Instructions
This tool uses an open source formal verification tool called SymbiYosys to perform
sequential SAT attack as originally proposed in [this](https://ieeexplore.ieee.org/abstract/document/8203757?casa_token=4xXF-5H6bVsAAAAA:H9iWDoD2k9OqdVYbBB_UXP--mPd_of8Ny1MR8_hfpHhBfblg4Wbx3AhaiggA5-TR-zoofYbRxw)
paper. SymbiYosys could accept any design in Verilog. This tool generates necessary components in Verilog based on the provided
original and obfuscated circuits to perform sequential SAT attack. In each iteration of the attack, after finding a
distinguishing input sequence, it will be used as input(s) for a new copy of the circuit and then added to the main module.
The conditions for finding these inputs are defined using SystemVerilog assertions and assumptions.

There is two interfaces in this framework:
* Formal Verification Interface
* SAT Interface

## Formal Verification Interface

## SAT Interface
This interface uses pySMT to implement SAT attack. Details of this interface is available in [SAT Interface](wiki/SAT-Interface) page.

## Installation
Install the following prerequisites:

1. Install Swig, Python 3.9, Pyverilog, python-ply, libgmp3-dev   
2. Install Yosys, SymbiYosys, Yices2, Z3, and super_prove by following [this](https://symbiyosys.readthedocs.io/en/latest/quickstart.html) guide.
Make sure each individual tool could be executed without error.
3. Clone the repository

    ```.sh
    git clone https://github.com/gate-lab/RANE.git
    cd RANE
    git submodule update --init
    ```
## Benchmark Files
ISCAS'85 and ISCAS'89 circuits are provided in the benchmarks folder. These benchmarks are available in `.bench` and
`.v` format. For more information on the benchmark circuits check [Benchmarks](wiki/Benchmarks) page.