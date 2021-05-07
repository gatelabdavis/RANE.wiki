<p align="center">
  <img width="350" src="/gate-lab/RANE/blob/master/Logo.png" />
</p>

This repository contains RANE, the research platform which was created at George Mason University's GATE Lab to
investigate the use of formal verification tools for logic locking deobfuscation.

The source code is released under a BSD-3-Clause license as basis for further research.

# Introduction

This tool includes Python modules needed to implement the so-called SAT attack on combinational and sequential circuits.
The combinational attack is based on the paper proposed by
late [Pramod Subramanyan](https://ieeexplore.ieee.org/abstract/document/7140252) and has the following algorithm:

<p align="center">
  <img width="400" src="/gate-lab/RANE/blob/master/sat.png" />
</p>

[El Massad](https://ieeexplore.ieee.org/abstract/document/8203757) proposed an extension to this attack for sequential
circuits that requires creating a combinational equivalent of the sequential circuit and unrolling until one of the
termination criteria met:

<p align="center">
  <img width="400" src="/gate-lab/RANE/blob/master/seqsat.png" />
</p>

This package includes multiple modules to parse gate level netlists in `bench` and verilog format and to implement these
two attacks using two different interfaces using formal verification tools or directly using SAT solvers. Here is an
overview of the available modules and files in this package:

## Formal Verification Tools Interface

This interface uses Pyverilog to generate verilog modules to carry out the deobfuscation attack. These verilog modules
include SVA assumptions and assertions needed to find the desirable distinguishing inputs for the attack. This
interface, then, feeds these files to a formal verification tool to find a counterexample with desired values.

Currently, this interface supports SymbiYosys and Cadence JasperGold. One major feature of this interface is that it
could accept any valid Verilog input, including designs with multiple Verilog files and designs with hierarchies and complex blocks.
Also, by using formal verification tools, unrolling of the sequential circuit happens implicitly inside the tool, which
simplifies the attack implementation with much more flexibility.

Our main audience for developing this interface was hardware security research community. By using this tool it is
possible to implement and insert any logic locking structure/modification in high-level Verilog/SystemVerilog in
a Verilog circuit and evaluate it directly without any synthesis or structure simplification. This could provide
researchers with much higher flexibility and easier access to an evaluation platform.

Details of this interface and its usage is available in [SAT Interface](wiki/Formal-Tool-Interface) page.

## SAT Interface

This interface uses pySMT to implement Seq/SAT attack. Similar to the original SAT attack developed by Subramanyan, this
interface applies tseiting transform on circuit elements and supports only the primitive NOT/AND/NAND/XOR/XNOR gates.
Details of this interface is available in [SAT Interface](wiki/SAT-Interface) page.

## Parsers

Obfuscated and original circuit/designs needed to be parsed prior to the attack. Two parser is provided for `bench` and 
Verilog format that could read the necessary port definitions and also the complete structure of the circuit if it is 
needed for gate level netlists.

## Graph Interface

Some 

## Benchmark Files

ISCAS'85, ISCAS'89, and MCNC circuits are provided in the benchmarks folder. These benchmarks are available in `.bench`
and
`.v` format. For more information on the benchmark circuits check [Benchmarks](wiki/Benchmarks) page.

# Other Tools for Hardware Security Research

[NEOS](https://bitbucket.org/kavehshm/neos/src/master/): Closed-source tool developed by University of Florida for
comb/seq attack.

[SLD](https://bitbucket.org/spramod/host15-logic-encryption): Original tool developed by Subramanyan for SAT attack.

[Design-for-Excellence Lab](https://github.com/DfX-NYUAD): Github of research team in NYU Abu Dhabi.

[HAL](https://github.com/emsec/hal): a comprehensive netlist reverse engineering and manipulation framework by Ruhr
University.