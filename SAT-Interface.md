This interface uses pySMT library to implement combinational SAT attack as proposed
in [here](https://ieeexplore.ieee.org/abstract/document/7140252) and the sequential SAT attack as originally proposed
in [this](https://ieeexplore.ieee.org/abstract/document/8203757)
paper. pySMT is a high-level API that let the user defines formulas in an independent way from the underlying SAT or SMT
solver. The provided tool in this repository generates necessary formulas based on the original and obfuscated circuit
inputs to perform combinational or sequential SAT attack.

# Installation

Install the following prerequisites:

1. Install Python 3.9, python-ply, Cython, Pyverilog
2. Install pySMT and Yices 2 by following [this](https://github.com/pysmt/pysmt) guide. Make sure each individual tool
   could be executed without error.
5. Clone the repository

    ```.sh
    git clone https://github.com/gate-lab/RANE.git
    cd RANE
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
obfuscated using 100 random keys with this command:

```console
>> python3 main_sat.py -b benchmarks/bench/iscas/s1196.bench -o benchmarks/bench/rnd/s1196_100.bench
  _____            _   _ ______ 
 |  __ \     /\   | \ | |  ____|
 | |__) |   /  \  |  \| | |__   
 |  _  /   / /\ \ | . ` |  __|  
 | | \ \  / ____ \| |\  | |____ 
 |_|  \_\/_/    \_\_| \_|______|
      by GATE Lab, George Mason University

[00:01:29.0611 bench2circuit WARNING] circuit: s1196_100, inputs: 14, outputs: 14, keyinputs: 100
[00:01:29.0613 bench2circuit WARNING] circuit: s1196, inputs: 14, outputs: 14, keyinputs: 0
[00:01:29.0670 perform WARNING] initial value for boundary=10, step=5, stop=30
[00:01:29.0671 perform WARNING] solver=btor
[00:01:29.0943 perform WARNING] iteration=1, depth=1
[00:01:29.0985 perform WARNING] iteration=2, depth=1
[00:01:30.0029 perform WARNING] iteration=3, depth=1
...
[00:01:34.0641 perform WARNING] increasing unroll depth to 10
[00:01:34.0651 perform WARNING] uc failed
[00:01:34.0719 ce_check WARNING] ce successful
[00:01:34.0722 print_keys WARNING] number of iterations=63, highest depth=2
[00:01:34.0722 print_keys WARNING] key=1110110000000011000010001111100100001000111001010100110110111001010011101101110100000101001110101010
[00:01:34.0726 execution_time WARNING] total time: 5.12s

```

`main_sat.py` reads the original circuit from the path defined by `-b` and the obfuscated circuit from the path defined
by `-o` options. These files could be in both (simplified gate level) Verilog or `bench` format.

These are the available options for `main_sat.py`:

```console
>> python main_sat.py -h
  _____            _   _ ______ 
 |  __ \     /\   | \ | |  ____|
 | |__) |   /  \  |  \| | |__   
 |  _  /   / /\ \ | . ` |  __|  
 | | \ \  / ____ \| |\  | |____ 
 |_|  \_\/_/    \_\_| \_|______|
      by GATE Lab, George Mason University

usage: main_sat.py [-h] [-p P] -b B -o O [-t T] [-s S]

Sequential SAT attack implementation with pySMT

optional arguments:
  -h, --help  show this help message and exit
  -p P        print info=1 and debug=2, default warning=0
  -b B        original benchmark path
  -o O        obfuscated benchmark path
  -t T        timeout in seconds, default=7200
  -s S        solver: btor, msat, z3, yices, picosat, cvc4
```

In this repository, `comb_attack.py` is also provided as a simple implementation of the original SAT attack. This tool
could perform SAT attack on combinational circuits and is implemented in only 230 lines of code. It is also a good
starting point to understand the modules and code structure for further development.

**Note:** In `main_sat.py`, boundary and step (for BMC) is hardcoded in the code as `depth = 5` and `step = 5` and can
be changed there.

# Benchmarks

The original ISCAS'85/89 benchmark suite is provided in this repository. These benchmarks are modified for this tool by
removing unnecessary signals like VDD and GND. More information about benchmarks could be found
[here](wiki/Benchmarks).

You can generate new benchmark files using n-bit keys for key controlled xor/xnor gates in random places with this
command:

```.sh
python3 sat/enc_sat.py -b benchmarks/bench/iscas/s1196.bench -k n
```

The output file will be written in `benchmarks/bench/rnd/s1196_n.bench`.

For obfuscated benchmarks in `bench` format, keys should be defined as `keyinputX` where X is an integer number that
represents Xth-bit of the key (see the provided examples for more info).

# Solver Support

pySMT supports various SAT/SMT solvers for different modes of operation. Also, this tool provides support to any SAT/SMT
tool that accepts SMT-Lib format as its input.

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

# Solutions to Common Issues

None so far.