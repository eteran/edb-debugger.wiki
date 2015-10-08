![Screenshot](https://raw.githubusercontent.com/eteran/edb-debugger/master/doc/img/edb_disassembly.png)

The disassembly view is broken up into two parts, the actual code view, and the analysis view.

The code view is fairly string forward, it currently has 4 columns. 

1. The address (and possible the label) of each instruction
2. The bytes of the code at that address
3. The disassembly of those bytes
4. User comments. Future versions will have analysis generated comments as well

Below the disassembly is the analysis of the the code currently at the instruction pointer. Here you will see many different things such as the value of any expressions or registers used as operands, whether or not a condition jump will be taken, and in some cases a pseudo-C syntax version of a call to a known library function. It is planned to have the analysis be more predictive, and have the ability for user supplied function signatures as well.