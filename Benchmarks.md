# ISCAS'85
ISCAS'85 includes the following combinational circuits:

| Circuit      | Total Gates |#inputs  | #outputs | Description                                   
|--------------|-------------|---------|----------|----------------------
| c432         | 160         | 36      | 7        | 27-channel interrupt controller
| c499         | 202         | 41      | 32       | 32-bit SEC circuit
| c880         | 383         | 60      | 26       | 8-bit ALU
| c1355        | 546         | 41      | 32       | 32-bit SEC circuit
| c1908        | 880         | 33      | 25       | 16-bit SEC/DED circuit
| c2670        | 1193        | 233     | 140      | 12-bit ALU and controller
| c3540        | 1669        | 50      | 22       | 8-bit ALU
| c5315        | 2307        | 178     | 123      | 9-bit ALU
| c6288        | 2406        | 32      | 32       | 16-bit Multiplier
| c7552        | 3512        | 207     | 108      | 32-bit adder/comparator

# MCNC
MCNC includes the following combinational circuits:

| Circuit      | Total Gates |#inputs  | #outputs | Description                                   
|--------------|-------------|---------|----------|----------------------
| apex2        | 610         | 39      | 3        | 
| apex4        | 5360        | 10      | 19       | 
| dalu         | 2298        | 75      | 16       | 
| des          | 6473        | 256     | 245      |
| ex1010       | 5066        | 10      | 10       | 
| ex5          | 1055        | 8       | 63       | 
| i4           | 338         | 192     | 6        | 
| i7           | 1315        | 199     | 67       | 
| i8           | 2464        | 133     | 81       | 
| i9           | 1035        | 88      | 63       | 
| k2           | 1815        | 46      | 45       | 
| seq          | 3519        | 41      | 35       | 

# ISCAS'89
The original ISCAS'89 benchmark suite is provided in this repository. These benchmarks are modified for this tool 
by removing unnecessary/unconnected signals like VDD and GND. We have also changed the names of primitive gates to standard
Verilog names.
ISCAS'89 includes the following sequential circuits:

| Circuit      | Total Gates | #inputs  | #outputs | #FFs   |  Description                                   
|--------------|-------------|----------|----------|--------|----------
| s27          | 10          | 4        | 1        | 3      | 
| s208.1     |  |  |  | | fractional multiplier
| s298     |  | | | | traffic light controller
| s344     |  | | | | 4x4 add-shift multiplier
| s349     |  | | | | 4x4 add-shift multiplier
| s382     |  |
| s386     |  | 
| s400     |  | 
| s420     |  |

# Directory Structure
