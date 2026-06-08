# AND Gate using Verilog HDL

This project demonstrates the design and implementation of a basic AND Gate using Verilog HDL.

## Objective
To understand the fundamentals of digital logic design using Verilog.

## Verilog Code

```verilog
module and_gate(
    input A,
    input B,
    output Y
);

assign Y = A & B;

endmodule
```

## Truth Table

| A | B | Y |
|---|---|---|
| 0 | 0 | 0 |
| 0 | 1 | 0 |
| 1 | 0 | 0 |
| 1 | 1 | 1 |

## Tools Used
- Verilog HDL
- Xilinx Vivado / ModelSim

## Learning Outcomes
- Digital Logic Design
- Verilog HDL Basics
- Combinational Circuits

## Author
Hiranya Reddy
