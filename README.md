"C:\Users\harsh\Downloads\WhatsApp Image 2026-12-26 at 11.48.47 AM.jpeg"
3.verilog design codemodule 
specify_logic(
input A, B, C,
output Y
);
assign Y = (A & B) | (~C);
endmodulemodule tb;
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
4.testbenchcode
"C:\Users\harsh\Downloads\WhatsApp Image 2026-12-26 at 11.48.47 AM (1).jpeg"

