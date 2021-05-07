# RANE: Reversal Assessment of Netlist Encryption
This repository contains the research platform which was created at George Mason University's GATE Lab to 
investigate the use of formal verification tools for logic locking deobfuscation.

The source code is released under a BSD-3-Clause license as basis for further research.

# Instructions
This tool uses an open source formal verification tool called SymbiYosys to perform
sequential SAT attack as originally proposed in [this](https://ieeexplore.ieee.org/abstract/document/8203757?casa_token=4xXF-5H6bVsAAAAA:H9iWDoD2k9OqdVYbBB_UXP--mPd_of8Ny1MR8_hfpHhBfblg4Wbx3AhaiggA5-TR-zoofYbRxw)
paper. SymbiYosys could accept any design in Verilog. This tool generates necessary components in Verilog based on the provided
original and obfuscated circuits to perform sequential SAT attack. In each iteration of the attack, after finding a
distinguishing input sequence, it will be used as input(s) for a new copy of the circuit and then added to the main module.
The conditions for finding these inputs are defined using SystemVerilog assertions and assumptions.

It is possible to replace SymbiYosys with any other formal verification tool by only modifying `main.py`.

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

    
# Report
You can learn more about this tool in our paper which explains how we adapted formal verification tools to 
find the key inputs of logic locked circuits.

[RANE: An Open-Source Formal De-obfuscation Attack for Reverse Engineering of Logic Encrypted Circuits](https://)

# Citation

```bibtex
@article{roshanisefat2021rane,
  title={RANE: An Open-Source Formal De-obfuscation Attack for Reverse Engineering of Logic Encrypted Circuits},
  author={Roshanisefat, Shervin and Mardani Kamali, Hadi and Homayoun, Houman and Sasan, Avesta},
  journal={Great Lakes Symposium on VLSI},
  year={2021}
}
```
