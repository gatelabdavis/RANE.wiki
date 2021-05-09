The original ISCAS'85/89 and MCNC benchmark suites are provided in this repository.

# Directory Structure

```
📦benchmarks
 ┣ 📂bench 
 ┃ ┣ 📂dac12 - benchmark circuits obfuscated using dac12 method
 ┃ ┣ 📂original - original circuits in bench format
 ┃ ┗ 📂rnd - obfuscated circuits using random method in bench
 ┗ 📂verilog
 ┃ ┣ 📂lbll - obfuscated circuits using latch locking (work-in-progress)
 ┃ ┣ 📂original - original circuits in verilog format
 ┃ ┣ 📂rnd - obfuscated circuits using random method in verilog
 ┃ ┗ 📂test - some test circuits with specific termination conditions
```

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
| s208         | 96          | 11       | 2        | 8      | fractional multiplier
| s298         | 119         | 3        | 6        | 14     | traffic light controller
| s344         | 160         | 9        | 11       | 15     | similar to s349 after removing all redundancies in full-scan mode
| s349         | 161         | 9        | 11       | 15     | 4x4 add-shift multiplier
| s382         | 158         | 3        | 6        | 21     | similar to s400 after removing all redundancies in full-scan mode
| s386         | 159         | 7        | 7        | 6      | controller, synthesized from a high level description
| s400         | 162         | 3        | 6        | 21     | traffic light controller
| s420         | 196         | 19       | 2        | 16     | fractional multiplier
| s444         | 181         | 3        | 6        | 21     | traffic light controller
| s510         | 211         | 19       | 7        | 6      | controller, synthesized from a high level description
| s526         | 193         | 3        | 6        | 21     | traffic light controller
| s526n        | 194         | 3        | 6        | 21     | similar to s526 after removing all redundancies in full-scan mode
| s641         | 379         | 35       | 24       | 19     | similar to s713 after removing all redundancies in full-scan mode
| s713         | 393         | 35       | 23       | 19     | based on PLD devices
| s820         | 289         | 18       | 19       | 5      | similar to s832 after removing all redundancies in full-scan mode
| s832         | 287         | 18       | 19       | 5      | based on PLD devices
| s838         | 390         | 35       | 2        | 32     | fractional multiplier
| s953         | 395         | 16       | 23       | 29     | controller, synthesized from a high level description
| s1196        | 529         | 14       | 14       | 18     | similar to s1238 after removing all redundancies in full-scan mode
| s1238        | 508         | 14       | 14       | 18     | combinational circuit with randomly inserted flip-flops
| s1423        | 657         | 17       | 5        | 74     | 
| s1488        | 653         | 8        | 19       | 6      | similar to s1494 after removing all redundancies in full-scan mode
| s1494        | 647         | 8        | 19       | 6      | controller, synthesized from a high level description
| s5378        | 2779        | 35       | 49       | 179    | 
| s9234        | 5597        | 19       | 22       | 228    | real-chip based and rely on partial scan. some of the FFs have no path to POs!
| s13207       | 7951        | 31       | 121      | 669    | real-chip based and rely on partial scan
| s15850       | 9772        | 14       | 87       | 597    | real-chip based and rely on partial scan
| s35932       | 16065       | 35       | 320      | 1728   | 
| s38417       | 22179       | 28       | 106      | 1636   | real-chip based and rely on partial scan
| s38584       | 19253       | 12       | 278      | 1452   | real-chip based and rely on partial scan

**Note:** This information is reported from "Combinational Profiles of Sequential Benchmark Circuits" by F. Brglez et. al.
