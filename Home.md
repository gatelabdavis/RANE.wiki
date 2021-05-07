<p align="center">
  <img width="350" src="https://github.com/gate-lab/RANE/blob/master/Logo.png" />
</p>

This repository contains RANE, the research platform which was created at George Mason University's GATE Lab to 
investigate the use of formal verification tools for logic locking deobfuscation.

The source code is released under a BSD-3-Clause license as basis for further research.

# Introduction
This tool includes multiple modules to parse `bench` and verilog format and two separate interfaces to implement the 
so-called SAT attack on combinational and sequential circuits. This attack is based on the papers proposed by 
late [Pramod Subramanyan](https://ieeexplore.ieee.org/abstract/document/7140252) for combinational circuits and 
[El Massad](https://ieeexplore.ieee.org/abstract/document/8203757)


<object data="https://github.com/gate-lab/RANE/blob/master/sat.pdf" type="application/pdf" width="700px">
    <embed src="https://github.com/gate-lab/RANE/blob/master/sat.pdf">
        <p>This browser does not support PDFs. Please download the PDF to view it: <a href="http://yoursite.com/the.pdf">Download PDF</a>.</p>
    </embed>
</object>

an open source formal verification tool called SymbiYosys to perform
sequential SAT attack as originally proposed in 
paper. SymbiYosys could accept any design in Verilog. This tool generates necessary components in Verilog based on the provided
original and obfuscated circuits to perform sequential SAT attack. In each iteration of the attack, after finding a
distinguishing input sequence, it will be used as input(s) for a new copy of the circuit and then added to the main module.
The conditions for finding these inputs are defined using SystemVerilog assertions and assumptions.

There is two interfaces in this framework to implement the SAT attack:
* Formal Verification Interface
* SAT Interface

# Formal Verification Tools Interface
This interface uses Pyverilog to generate verilog modules to carry out the SAT attack. 
Details of this interface is available in [SAT Interface](wiki/SAT-Interface) page.

# SAT Interface
This interface uses pySMT to implement SAT attack. 
Details of this interface is available in [SAT Interface](wiki/SAT-Interface) page.

# Parsers


# Graph Interface 


# Benchmark Files
ISCAS'85, ISCAS'89, and MCNC circuits are provided in the benchmarks folder. These benchmarks are available in `.bench` and
`.v` format. For more information on the benchmark circuits check [Benchmarks](wiki/Benchmarks) page.