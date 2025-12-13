# HALF_ADDER_SUBTRACTOR
Implementation-of-Full-Adder-and-Full-subtractor-circuit
AIM:
To design a Full Adder and Full Subtractor circuit and verify its truth table in Quartus using Verilog programming.


Equipments Required:

Hardware – PCs, Cyclone II , USB flasher

Software – Quartus prime

Full Adder and Full Subtractor

Full Adder

Full adder is a digital circuit used to calculate the sum of three binary bits. It consists of three inputs and two outputs. Two of the input variables, denoted by A and B, represent the two significant bits to be added. The third input, Cin, represents the carry from the previous lower significant position. Two outputs are necessary because the arithmetic sum of three binary digits ranges in value from 0 to 3, and binary 2 or 3 needs two digits. The two outputs are sum and carry.


Sum =A’B’Cin + A’BCin’ + ABCin + AB’Cin’ = A ⊕ B ⊕ Cin


Carry = AB + ACin + BCin



Figure -1 FULL ADDER

<img width="635" height="315" alt="Screenshot 2025-12-13 205309" src="https://github.com/user-attachments/assets/a1f37ab1-7809-4e29-b5c9-1430b6c3f43b" />

Full Subtractor

<img width="759" height="307" alt="Screenshot 2025-12-13 205408" src="https://github.com/user-attachments/assets/9038eaee-2e10-4c4e-9e0d-7acd51471cfc" />

A full subtractor is a combinational circuit that performs subtraction involving three bits, namely minuend, subtrahend, and borrow-in . It accepts three inputs: minuend, subtrahend and a borrow bit and it produces two outputs: difference and borrow.

Diff = A ⊕ B ⊕ Bin


Borrow out = A'Bin + A'B + BBin


#Procedure
Procedure to Design a Half Adder

Identify the two single-bit binary inputs A and B.

Construct the truth table showing Sum (S) and Carry (C) for all input combinations.

From the truth table, derive the Boolean expressions: S = A ⊕ B, C = A · B.

Implement the Sum using an XOR gate and the Carry using an AND gate.

Verify the circuit output for all input combinations using the truth table.




Procedure to Design a Half Subtractor

Identify the two single-bit inputs A (minuend) and B (subtrahend).

Prepare the truth table showing Difference (D) and Borrow (Bo) for all cases.

Derive the Boolean expressions: D = A ⊕ B, Bo = A̅ · B.

Implement the Difference using an XOR gate and the Borrow using NOT and AND gates.

Check the correctness of outputs by comparing them with the truth table.


#Program:
Half Adder
```
// Half Adder in Verilog
module half_adder (
    input  wire a, b,     // Inputs
    output wire sum,      // Sum output
    output wire carry     // Carry output
);

    // Logic equations
    assign sum   = a ^ b;   // XOR for sum
    assign carry = a & b;   // AND for carry

endmodule
```
Half Subtractor
```
// Half Subtractor in Verilog
module half_subtractor (
    input  wire a, b,         // Inputs
    output wire diff, borrow  // Outputs
);

    // Logic equations
    assign diff   = a ^ b;     // XOR for difference
    assign borrow = ~a & b;    // Borrow when a < b

endmodule
```

Developed by: VANATHI T
RegisterNumber: 25013590

#RTL Schematic : 
HALF ADDER:
<img width="1920" height="1020" alt="Screenshot 2025-12-08 155633" src="https://github.com/user-attachments/assets/97ee1bab-b3be-4272-af20-00aa052201fc" />

HALF SUBTRACTOR:
<img width="1920" height="1020" alt="Screenshot 2025-12-08 161745" src="https://github.com/user-attachments/assets/9201e20d-3596-4482-bfb1-cedbc927397e" />


Output Timing Waveform:
Result: Thus, the Full Adder and Full Subtractor circuits are designed and the truth tables is verified using Quartus software.
