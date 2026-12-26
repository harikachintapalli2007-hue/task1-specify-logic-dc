<img width="959" height="1035" alt="WhatsApp Image 2026-12-26 at 11 48 47 AM" src="https://github.com/user-attachments/assets/86507114-ca4f-4018-91b5-8452205a3d82" />
3.verilog design codemodule 
specify_logic(
input A, B, C,
output Y
);
assign Y = (A & B) | (~C);
endmodule
4.testbench code
module tb;
reg A, B, C;
wire Y;
specify_logic uut(A, B, C, Y);
initial begin
A=0; B=0; C=0;
#10 A=0; B=0; C=1;
#10 A=0; B=1; C=1;
#10 A=1; B=0; C=1;
#10 A=1; B=1; C=1;
#10 $finish;
end
initial begin
$monitor("A=%b B=%b C=%b Y=%b",A,B,C,Y);
end
endmodule
<img width="1080" height="809" alt="WhatsApp Image 2026-12-26 at 11 48 47 AM (1)" src="https://github.com/user-attachments/assets/5354664d-6f6d-4c59-a838-7fe0224cd2f6" />
<img width="1080" height="599" alt="WhatsApp Image 2026-12-26 at 12 14 12 PM" src="https://github.com/user-attachments/assets/83d70e3b-7ede-4c27-bfd9-afb88926927a" />



