A digital logic project built in CircuitVerse that performs signed addition and subtraction using two's complement arithmetic, stores inputs in D flip-flop registers, and displays results in decimal via BCD conversion and 7-segment decoding.

<img width="1916" height="888" alt="image" src="https://github.com/user-attachments/assets/c7ba472d-dd38-4a63-98a5-3043900d6a6f" />

Features

Signed Arithmetic: Adds and subtracts positive and negative numbers using chained adders (Half Adder, Full Adder, 5 Bit Adder, 9 bit adder).

Two's Complement: Handles negative values and subtraction with a 4 Bit Inverter and 2s comp subcircuit.

Register Storage: Uses a 5-bit D flip-flop Register (A0–A3 + sign bit AS) to latch operands.

Binary-to-BCD Conversion: Implements the Double Dabble (shift-and-add-3) algorithm via shift 1 bit, Shift all digits, Ones Check, and bcd+3.

7-Segment Display Output: Decodes BCD digits into segments a–g (Predisplay, Seven 1), optimized with Karnaugh maps (K-maps).

How to Run

Download the .cv or .json file from this repository.

Open the CircuitVerse Simulator.

Go to Project → Open Offline (or import the file) to load and simulate the circuit.
