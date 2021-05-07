This tool uses pySMT library to implement combinational SAT attack as proposed in [here](https://ieeexplore.ieee.org/abstract/document/7140252) and 
the sequential SAT attack as originally proposed in [this](https://ieeexplore.ieee.org/abstract/document/8203757)
paper. pySMT is a high-level API that let the user defines formulas in an independent way from the underlying SAT
or SMT solver. The provided tool in this repository generates necessary formulas based on the provided
original and obfuscated circuits to perform combinational or sequential SAT attack.


# Installation
Install the following prerequisites:

1. Install Python 3.9, python-ply, Cython, Pyverilog
2. Install pySMT and Yices 2 by following [this](https://github.com/pysmt/pysmt) guide.
Make sure each individual tool could be executed without error.
5. Clone the repository

    ```.sh
    git clone https://github.com/gate-lab/RANE.git
    cd symbi_attack
    git submodule update --init
    ```

# Directory Structure
This module is accessible using `main_sat.py` and its components are in the `sat` folder.
```
📦sat
 ┣ 📜__init__.py
 ┣ 📜attack_comps.py - helper module that generates required SAT caluses
 ┣ 📜besat.py - an implementation of BeSAT, does not include ternary simulation
 ┣ 📜comb_attack.py - a simple implementation of combinational SAT attack
 ┣ 📜enc_sat.py - implements random obfuscation
 ┗ 📜seq_attack.py - main module of the attack that implements the attack logic
```

# Usage
All these commands have been tested in Ubuntu 21.04. You can execute the attack for the provided `s1196` circuit
obfuscated using 10 random keys with this command:

```console
>> python3 main_sat.py -b benchmarks/bench/iscas/s1196.v -o benchmarks/bench/rnd/s1196_10.v
 _                _    ____            
| |              | |  |  _ \           
| |     ___   ___| | _| |_) | _____  __
| |    / _ \ / __| |/ /  _ < / _ \ \/ /
| |___| (_) | (__|   <| |_) | (_) >  < 
|______\___/ \___|_|\_\____/ \___/_/\_\ 
      by GATE Lab, George Mason University

[18:10:34.0565 <module> WARNING] preprocessing verilog inputs
[18:10:36.0321 perform WARNING] correcting wire orders
[18:10:36.0359 perform WARNING] correcting wire orders
[18:10:36.0451 dis_gen WARNING] initial values for boundary=5
[18:10:36.0679 dis_gen WARNING] iteration=1, depth=1
[18:10:36.0714 dis_gen WARNING] iteration=2, depth=1
[18:10:36.0742 dis_gen WARNING] iteration=3, depth=1
[18:10:36.0770 dis_gen WARNING] iteration=4, depth=1
[18:10:36.0797 dis_gen WARNING] iteration=5, depth=1
[18:10:36.0825 dis_gen WARNING] iteration=6, depth=1
[18:10:36.0855 dis_gen WARNING] iteration=7, depth=1
[18:10:36.0883 dis_gen WARNING] iteration=8, depth=1
[18:10:36.0977 dis_gen WARNING] increasing unroll depth to 2
[18:10:37.0067 dis_gen WARNING] iteration=9, depth=2
[18:10:37.0120 dis_gen WARNING] iteration=10, depth=2
[18:10:37.0170 dis_gen WARNING] iteration=11, depth=2
[18:10:37.0220 dis_gen WARNING] iteration=12, depth=2
[18:10:37.0220 dis_gen WARNING] uc successful
[18:10:37.0220 print_keys WARNING] print keys
key=000100100011111
User time                 (ru_utime  ) = 2.794757
System time               (ru_stime  ) = 0.09967
Max. Resident Set Size    (ru_maxrss ) = 83388
Block inputs              (ru_inblock) = 96
Block outputs             (ru_oublock) = 768

```
`seq_attack.py` reads the original circuit from the path defined by `-b` and the obfuscated circuit from the path
defined by `-o` options.
These files could be in both Verilog or Bench format.

These are the available options for `seq_attack.py`:
```console
>> python seq_attack.py -h
 _                _    ____            
| |              | |  |  _ \           
| |     ___   ___| | _| |_) | _____  __
| |    / _ \ / __| |/ /  _ < / _ \ \/ /
| |___| (_) | (__|   <| |_) | (_) >  < 
|______\___/ \___|_|\_\____/ \___/_/\_\ 
      by GATE Lab, George Mason University

usage: seq_attack.py [-h] [-p P] -b B -o O

Sequential SAT attack implementation with pySMT

optional arguments:
  -h, --help  show this help message and exit
  -p P        print info=1 and debug=2, default warning=0
  -b B        original benchmark path
  -o O        obfuscated benchmark path
```

In this repository, `comb_attack.py` is also provided as a simple implementation of the original SAT attack. 
This tool could perform SAT attack on combinational circuits and is implemented in only 230 lines of code.

**Note:** In `seq_attack.py`, boundary and boundary increase step (for BMC) is hardcoded in the code as `self.depth = 5` and 
`self.step = 5`. They can be changed in `seq_attack.py`.

## Benchmarks
The original ISCAS'89 benchmark suite is provided in this repository. These benchmarks are modified for this tool 
by removing unnecessary signals like VDD and GND. We have also changed the names of primitive gates to standard
Verilog names.

You can generate new benchmark files using n-bit keys for key controlled xor/xnor gates in random places with this command:
```.sh
python rnd_obf.py -b benchmarks/iscas/s1196.v -k n
```
The output file will be written in `benchmarks/rnd/s1196_n.v`.

For obfuscated benchmarks, keys should be defined as `keyinputX` where X is an integer number that represents 
Xth-bit of the key (see the provided examples for more info).

## Solver Support
pySMT supports various SAT/SMT solvers for different modes of operation. 
Also, this tool provides support to any SAT/SMT tool that accepts SMT-Lib format as its input.

The list of available solvers is as follows:

| Solver      | pySMT Name  | Description                                   
|-------------|---------|--------------------------------
| Yices 2     | yices   | Yices SMT solver by SRI [[Link](http://yices.csl.sri.com/)]
| Z3          | z3      | Z3 SMT solver from Microsoft Research [[Link](https://github.com/Z3Prover/z3/)]
| Boolector   | btor    | Boolector SMT Solver for the theories of fixed-size bit-vectors [[Link](https://boolector.github.io/)]
| MathSAT     | msat    | [[Link](https://mathsat.fbk.eu/)]
| CVC4        | cvc4    | [[Link](https://cvc4.github.io/)]
| CUDD        | bdd     | [[Link](http://vlsi.colorado.edu/~fabio/CUDD/)]
| PicoSAT     | picosat | [[Link](http://fmv.jku.at/picosat/)]

Currently, `yices` is configured in the code, but it could be changed in `main_sat.py` or `comb_attack.py`.

# Common Issues
None so far.