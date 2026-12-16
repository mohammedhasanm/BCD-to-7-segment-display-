# BCD-to-7-segment-display-
## NAME : MOHAMMED HASAN M
## REG NUM: 26019632
## EXPERIMENT 2: Design and Implementation of BCD to 7-Segment Display using Verilog
## AIM
To design and implement a BCD to 7-segment display decoder in Verilog HDL using Vivado.

## TOOLS REQUIRED
Vivado
Computer System with Windows OS

## THEORY
A BCD (Binary Coded Decimal) to 7-segment decoder converts a 4-bit binary input (0000–1001) into signals that can drive a 7-segment display (segments a–g).
Each segment lights up based on the combination of input bits representing decimal numbers 0–9.

## PROCEDURE
Open Vivado → Create new project.
Write Verilog code for bcd_to_7segment.v and save.
Write and save testbench tb_bcd_to_7segment.v.
Compile and simulate in vivado simulator.
Observe waveform to verify segment patterns.

## Verilog 
```
 // BCD to 7-Segment Decoder (Common Cathode)
module bcd_to_7seg (
    input  [3:0] bcd,     // 4-bit BCD input
    output reg [6:0] seg // {a,b,c,d,e,f,g}
);
    always @(*) begin
        case (bcd)
            4'b0000: seg = 7'b1111110; // 0
            4'b0001: seg = 7'b0110000; // 1
            4'b0010: seg = 7'b1101101; // 2
            4'b0011: seg = 7'b1111001; // 3
            4'b0100: seg = 7'b0110011; // 4
            4'b0101: seg = 7'b1011011; // 5
            4'b0110: seg = 7'b1011111; // 6
            4'b0111: seg = 7'b1110000; // 7
            4'b1000: seg = 7'b1111111; // 8
            4'b1001: seg = 7'b1111011; // 9
            default: seg = 7'b0000000; // blank (invalid BCD)
        endcase
    end
endmodule
```
## Testbench
```
timescale 1ns/1ps
module tb_bcd_to_7seg;
    reg  [3:0] bcd;
    wire [6:0] seg;
    // Instantiate the DUT
    bcd_to_7seg uut (
        .bcd(bcd),
        .seg(seg)
    );
    initial begin
        $monitor("Time=%0t | BCD=%b | SEG=%b", $time, bcd, seg);
        // Test all digits 0–9
        bcd = 4'b0000; #10; // 0
        bcd = 4'b0001; #10; // 1
        bcd = 4'b0010; #10; // 2
        bcd = 4'b0011; #10; // 3
        bcd = 4'b0100; #10; // 4
        bcd = 4'b0101; #10; // 5
        bcd = 4'b0110; #10; // 6
        bcd = 4'b0111; #10; // 7
        bcd = 4'b1000; #10; // 8
        bcd = 4'b1001; #10; // 9
        // Invalid inputs
        bcd = 4'b1010; #10;
        bcd = 4'b1111; #10;
        $finish;
    end
endmodule
```
## OUTPUT
<img width="500" height="272" alt="image" src="https://github.com/user-attachments/assets/37a4945d-bc02-4c59-98ab-a7d5b5bdf788" />


## RESULT
BCD to 7-segment display decoder successfully implemented and simulated.
