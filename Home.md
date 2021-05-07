# RANE: Reversal Assessment of Netlist Encryption
This repository contains the research platform which was created at George Mason University's GATE Lab to investigate the use of formal verification tools for logic locking deobfuscation.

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

## Usage
All these commands have been tested in Ubuntu 21.04. You can execute the attack for the provided `s1196` circuit
obfuscated using 10 random keys with this command:

```console
>> python3 main_formal.py -b benchmarks/verilog/iscas/s1196.v -o benchmarks/verilog/rnd/s1196_10.v
  _____            _   _ ______ 
 |  __ \     /\   | \ | |  ____|
 | |__) |   /  \  |  \| | |__   
 |  _  /   / /\ \ | . ` |  __|  
 | | \ \  / ____ \| |\  | |____ 
 |_|  \_\/_/    \_\_| \_|______|
      by GATE Lab, George Mason University

[16:20:11.0484 verilog2circuit WARNING] circuit: s1196, inputs: 15, outputs: 14, keyinputs: 0
[16:20:11.0485 verilog2circuit WARNING] circuit: s1196_obf, inputs: 15, outputs: 14, keyinputs: 10
[16:20:11.0485 perform WARNING] initial values for boundary=20, step=5
[16:20:11.0485 perform WARNING] timeout=7200s
[16:20:12.0124 dis_gen WARNING] iteration: 1, dip seq length: 2
[16:20:13.0077 dis_gen WARNING] iteration: 2, dip seq length: 2
[16:20:14.0076 dis_gen WARNING] iteration: 3, dip seq length: 2
[16:20:15.0214 dis_gen WARNING] iteration: 4, dip seq length: 2
[16:20:16.0390 dis_gen WARNING] iteration: 5, dip seq length: 3
[16:20:17.0639 dis_gen WARNING] iteration: 6, dip seq length: 4
[16:20:18.0757 dis_gen WARNING] there is no more dis(es) within boundary
[16:20:19.0762 check_uc WARNING] uc passed!
[16:20:20.0789 perform WARNING] key: 10'b0010010010
[16:20:20.0790 execution_time WARNING] total time: 9.31s
```
`main.py` reads the original circuit from the path defined by `-b` and the obfuscated circuit from the path
defined by `-o` options.
Both of these files should be in Verilog format and include the top module with the same name as the original circuit
filename (`s1196` for original circuit and `s1196_obf` for obfuscated circuit in here).


These are the available options for `main_formal.py`:
```console
>> python main.py -h
usage: main.py [-h] [-p P] -b B -o O [-l]

Sequential SAT attack implementation with SymbiYosys

optional arguments:
  -h, --help  show this help message and exit
  -p P        print info=1 and debug=2, default warning=0
  -b B        original benchmark path
  -o O        obfuscated benchmark path
  -l          load dis from file
  -t T        timeout in seconds, default=7200
```

The original and obfuscated circuit modules should have ports in specific orders.
The order of parameters of the original circuit should be as following:
```
module filename(clk, input1, input2, ..., inputn, output1, output2, ..., outputn);
```

For the obfuscated module this order is:
```
module filename_obf(clk, input1, input2, ..., inputn, output1, output2, ..., outputn, keys);
```

In the current implementation `keys` is only one parameter and its width is defined within the module (see the provided
examples for more info).

As mentioned above, this tool only accepts designs in Verilog format. For `.bench` files you need to convert them
to Verilog format using the following command:
```console
python converter.py -b cicuit.bench
```

**Note:** In this tool, boundary and boundary increase step (for BMC) is hardcoded in the code as `depth = 5` and 
`step = 5`. They can be changed in `main_formal.py`.

**Note:** A working directory named `lockbox` will be created in the home directory of the current user for storing the
intermediate files during execution.

## Benchmarks
The original ISCAS'89 benchmark suite is provided in this repository. These benchmarks are modified for this tool 
by removing unnecessary signals like VDD and GND. We have also changed the names of primitive gates to standard
Verilog names.

You can generate new benchmark files using n-bit keys for key controlled xor/xnor gates in random places with this command:
```.sh
python3 enc_formal.py -b benchmarks/verilog/iscas/s1196.v -m rnd -k n
```
The output file will be written in `benchmarks/verilog/rnd/s1196_n.v`.

## Solver Support
SymbiYosys supports various SAT/SMT solvers for different modes of operation. 
Also, this tool provides support to any formal verification tool that accepts SMT2 format file as its input.

The list of available solvers is as follows:

| Solver      | Modes   | Description                                   
|-------------|---------|--------------------------------
| Yices 2     | BMC     | Yices SMT solver by SRI                       
| Z3          | BMC     | z3 SMT solver from Microsoft                 
| boolector   | BMC     | Boolector SMT Solver for the theories of fixed-size bit-vectors [[Link](https://boolector.github.io/)]
| mathsat     | BMC     | [[Link](https://mathsat.fbk.eu/)]
| cvc4        | BMC     | [[Link](https://cvc4.github.io/)]
| super_prove | UMC     | An unbounded model checker based on ABC [[Link](https://bitbucket.org/sterin/super_prove_build/src/default/)]
| avy         | UMC     | Avy is an AIGER Model Checker that combines Interpolation and Property Directed Rachability [[Link](https://arieg.bitbucket.io/avy/)]

Currently, Yices 2 is hardcoded as the only option in the code but it could be changed in `main_formal.py`.

## Optimizations
By default, SymbiYosys generates a testbench and the corresponding VCD file for
the counterexample in each iteration. Usually, VCD is a very large file and takes a long time
to be written and is unnecessary in the deobfuscation process. VCD generation can not be
disabled through SymbiYosys input options and should be disabled by commenting the related part in its code.

This can be done by editing `SymbiYosys/sbysrc/sby_engine_smtbmc.py` by changing:

```python
task = SbyTask(job, taskname, job.model(model_name),
        "cd {}; {} {} -t {} --append {} --dump-vcd {p}.vcd --dump-vlogtb {p}_tb.v --dump-smtc {p}.smtc model/design_{}.smt2".format
                (job.workdir, job.exe_paths["smtbmc"], " ".join(smtbmc_opts), t_opt, job.opt_append, model_name, p=trace_prefix),
        logfile=open(logfile_prefix + ".txt", "w"), logstderr=(not progress))
```

to

```python
    task = SbyTask(job, taskname, job.model(model_name),
        "cd {}; {} {} -t {} --append {} --dump-vlogtb {p}_tb.v model/design_{}.smt2".format
                (job.workdir, job.exe_paths["smtbmc"], " ".join(smtbmc_opts), t_opt, job.opt_append, model_name, p=trace_prefix),
        logfile=open(logfile_prefix + ".txt", "w"), logstderr=(not progress))
```

And then you need to install Symbiyosys again:

    ```.sh
    cd symbi_attack
    sudo make install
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

# Common Issues
#### libreadline.so.6 not found when executing suprove
```console
cd /lib/x86_64-linux-gnu
sudo ln -s libreadline.so.8.0 libreadline.so.6
```