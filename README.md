# Serial-Adder-Using-Verilog
## Reg No: 212226370006
## Name: SUBASHRI M
## EXPT. NO. :4 DESIGN OF SERIAL ADDER USING VERILOG
## Aim:
To design and simulate a Serial Adder using Verilog HDL, implement the
design in Xilinx Vivado, and verify the operation through waveform analysis.
## Requirement:
1. System Verilog-supported software (ModelSim or Xilinx Vivado)
2. Computer system with a supported operating system (Windows/Linux/Mac)
## Verilog Code:
a. Serial Adder Design (serial_adder.v)
```
module serial_adder ( input clk, reset,
input a, b, output reg sum,
 output reg carry
);
 reg carry_ff; // Flip-Flop to store carry
 // Full Adder Logic
 always @(posedge clk or posedge reset) begin
if (reset) begin sum <= 0; carry
<= 0; carry_ff <= 0;
 end
else begin
 sum <= a ^ b ^ carry_ff; // Sum = A XOR B XOR Carry
carry <= (a & b) | (a & carry_ff) | (b & carry_ff); // Carry
carry_ff <= carry; // Store carry for next cycle end
 end
endmodule
```
b. Testbench (serial_adder_tb.v)
```
module serial_adder_tb;
reg clk, reset; reg a,
b;
 wire sum, carry;
 // Instantiate the Serial Adder
 serial_adder uut (
 .clk(clk),
 .reset(reset),
 .a(a),
 .b(b),
 .sum(sum),
 .carry(carry)
 );
 // Clock Generation
initial begin
 clk = 0; forever #5 clk = ~clk; // Clock
period of 10 ns end
 // Test Vectors
initial begin
 reset = 1; a = 0; b = 0;
 #10 reset = 0; // Deassert reset
 #10 a = 1; b = 0; // 1 + 0
 #10 a = 1; b = 1; // 1 + 1
 #10 a = 0; b = 1; // 0 + 1
 #10 a = 1; b = 1; // 1 + 1
 #10 a = 0; b = 0; // 0 + 0
 #10 $stop;
end
 // Monitor Outputs
initial begin
 $monitor("Time = %0d | a = %b | b = %b | sum = %b | carry = %b", $time, a,
b, sum, carry);
 end
endmodule
```
## Procedure:
1. Create a New Project:
• Launch Xilinx Vivado and create a new project.
• Select RTL Project and configure project settings.
2. Add Source Files:
• Add serial_adder.v as the design source.
• Add serial_adder_tb.v as the simulation source.
3. Design Verification:
• Click on Run Synthesis to verify syntax correctness.
• Resolve any errors or warnings.
4. Simulate Design:
• Right-click on the testbench (serial_adder_tb) and set it as Top.
• Select Run Behavioral Simulation.
5. View and Export Waveform:
6. • Once the simulation is complete
   • Right-click inside the waveform window and select Add All Signals
to Waveform.
 • Use the Zoom and Fit to Screen options to view the waveform clearly.
 • Export the waveform by selecting File > Export > Waveform in .png
or .pdf format.

## Output:
<img width="1600" height="676" alt="image" src="https://github.com/user-attachments/assets/889a07f8-0c9a-4a59-9277-776908adc2da" />


## Conclusion:
• The Serial Adder was successfully designed and simulated.
• The waveform analysis confirms that the design correctly performs serial
addition and propagates carry across clock cycles.
• This implementation is simple and efficient for low-resource environments
but slower compared to parallel adders. 
