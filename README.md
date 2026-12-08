# Design_and_Simulate_the_Memory_Design_using_verilog_HDL
# EXP NO:5. Design-and-Simulate the-Memory-Design-using-Verilog-HDL
# Aim 
To design and simulate a RAM,ROM,FIFO using Verilog HDL, and verify its functionality through a testbench in the Vivado 2023.1 environment. 

# Apparatus Required 
Vivado 2023.1 

# Procedure
1. Launch Vivado 2023.1 Open Vivado and create a new project.
2. Design the Verilog Code Write the Verilog code for the RAM,ROM,FIFO
3. Create the Testbench Write a testbench to simulate the memory behavior. The testbench should apply various and monitor the corresponding output.
4. Create the Verilog Files Create both the design module and the testbench in the Vivado project.
5. Run Simulation Run the behavioral simulation to verify the output.
6. Observe the Waveforms Analyze the output waveforms in the simulation window, and verify that the correct read and write operation.
7. Save and Document Results Capture screenshots of the waveform and save the simulation logs. These will be included in the lab report.

# Code

# RAM
## Verilog code
```
module ram_16x8 (
    input wire clk,
    input wire we,              // Write Enable (1 = Write, 0 = Read)
    input wire [3:0] addr,      // 4-bit address (16 locations)
    input wire [7:0] din,       // 8-bit data input
    output reg [7:0] dout       // 8-bit data output
);
    reg [7:0] mem [0:15];

    always @(posedge clk) begin
        if (we)
            mem[addr] <= din;
        else
            dout <= mem[addr];
    end
endmodule
```

## Test bench
```
`timescale 1ns / 1ps

module tb_ram_16x8;
    reg clk, we;
    reg [3:0] addr;
    reg [7:0] din;
    wire [7:0] dout;

    ram_16x8 uut (
        .clk(clk), .we(we), .addr(addr), .din(din), .dout(dout)
    );

    initial clk = 0;
    always #5 clk = ~clk;

    initial begin
        // Write phase
        we = 1;
        addr = 4'd0; din = 8'hA1; #10;
        addr = 4'd1; din = 8'hB2; #10;
        addr = 4'd2; din = 8'hC3; #10;

        // Read phase
        we = 0;
        addr = 4'd0; #10;
        addr = 4'd1; #10;
        addr = 4'd2; #10;

        $finish;
    end
endmodule
```
## output Waveform
<img width="1578" height="812" alt="image" src="https://github.com/user-attachments/assets/5479e698-2f86-4172-808f-529affeb43ee" />


# ROM

## write verilog code for ROM using $random
```
module rom_16x8 (
    input wire clk,
    input wire en,
    input wire [3:0] addr,
    output reg [7:0] dout
);
    reg [7:0] mem [0:15];
    integer i;

    initial begin
        for (i = 0; i < 16; i = i + 1) begin
            mem[i] = $random;
        end
    end

    always @(posedge clk) begin
        if (en)
            dout <= mem[addr];
    end
endmodule
```

## Test bench
```
`timescale 1ns / 1ps

module tb_rom_16x8;
    reg clk, en;
    reg [3:0] addr;
    wire [7:0] dout;

    rom_16x8 uut (
        .clk(clk), .en(en), .addr(addr), .dout(dout)
    );

    initial clk = 0;
    always #5 clk = ~clk;

    initial begin
        $monitor("Time=%0t | en=%b addr=%0d | dout=%h", $time, en, addr, dout);

        en = 0; addr = 4'd0; #10;
        en = 1;

        repeat (8) begin
            addr = $random;
            #10;
        end

        $finish;
    end
endmodule
```
## output Waveform
<img width="1575" height="811" alt="image" src="https://github.com/user-attachments/assets/5e2872ab-702b-4b70-b907-dd2e725669fc" />


# FIFO
```
module fifo_8x8 (
    input wire clk,
    input wire rst,
    input wire wr_en,
    input wire rd_en,
    input wire [7:0] din,
    output reg [7:0] dout,
    output wire full,
    output wire empty
);
    reg [7:0] mem [0:7];
    reg [2:0] wr_ptr, rd_ptr;
    reg [3:0] count;

    assign full  = (count == 4'd8);
    assign empty = (count == 4'd0);

    always @(posedge clk) begin
        if (rst) begin
            wr_ptr <= 3'd0;
            rd_ptr <= 3'd0;
            count  <= 4'd0;
            dout   <= 8'd0;
        end else begin
            case ({wr_en && !full, rd_en && !empty})
                2'b10: begin // Write only
                    mem[wr_ptr] <= din;
                    wr_ptr <= wr_ptr + 1;
                    count  <= count + 1;
                end
                2'b01: begin // Read only
                    dout   <= mem[rd_ptr];
                    rd_ptr <= rd_ptr + 1;
                    count  <= count - 1;
                end
                2'b11: begin // Simultaneous Read & Write
                    mem[wr_ptr] <= din;
                    dout   <= mem[rd_ptr];
                    wr_ptr <= wr_ptr + 1;
                    rd_ptr <= rd_ptr + 1;
                end
                default: ;   // Idle
            endcase
        end
    end
endmodule
```
## Test bench
```
`timescale 1ns / 1ps

module tb_fifo_8x8;
    reg clk, rst, wr_en, rd_en;
    reg [7:0] din;
    wire [7:0] dout;
    wire full, empty;

    fifo_8x8 uut (
        .clk(clk), .rst(rst), .wr_en(wr_en), .rd_en(rd_en),
        .din(din), .dout(dout), .full(full), .empty(empty)
    );

    initial clk = 0;
    always #5 clk = ~clk;

    initial begin
        // Reset
        rst = 1; wr_en = 0; rd_en = 0; din = 0; #10;
        rst = 0;

        // Write 4 values into FIFO
        wr_en = 1;
        din = 8'd11; #10;
        din = 8'd22; #10;
        din = 8'd33; #10;
        din = 8'd44; #10;
        wr_en = 0;

        // Read all 4 values out in FIFO order (11, 22, 33, 44)
        rd_en = 1;
        #40;
        rd_en = 0;

        #10;
        $finish;
    end
endmodule
```

## output Waveform
<img width="1573" height="811" alt="image" src="https://github.com/user-attachments/assets/b8d592b9-fa77-48ca-abc3-770b608d2681" />

# Conclusion
The RAM, ROM, FIFO memory with read and write operations was designed and successfully simulated using Verilog HDL. The testbench verified both the write and read functionalities by simulating the memory operations and observing the output waveforms. The experiment demonstrates how to implement memory operations in Verilog, effectively modeling both the reading and writing processes.
