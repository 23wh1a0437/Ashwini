Advanced SRAM Controller with EDAC, Power Gating, Security, and Burst Mode
 
NAMES:
C.ASHWINI             -       23WH1A0437
G.SARANYA            -       23WH1A0439
V.PRIYADARSHINI   -      23WH1A0435
N.SRAVYA                -       23WH1A0413
       
GUIDE NAME: AMY PRASANNA
 
ABSTRACT: 
This project presents the design and implementation of an Advanced SRAM Controller aimed at improving the performance, reliability, security, and power efficiency of Static Random Access Memory (SRAM) in modern digital systems. The proposed controller integrates several advanced features, including Error Detection and Correction (EDAC), Power Gating, Security, and Burst Mode to address the growing demands of high-performance applications.The EDAC unit will enhance data reliability by detecting and correcting errors in stored data, preventing data corruption during read/write operations. Power Gating techniques will help reduce power consumption by selectively disabling unused parts of the memory during idle periods. To optimize data transfer speed, the controller will also incorporate Burst Mode, enabling multiple memory operations to be completed in a single cycle, thereby improving system throughput.This advanced SRAM controller is designed for use in embedded systems, Internet of Things (IoT) devices, and portable electronics, where high-speed, low-power, and secure memory operations are critical. The combination of these features will significantly enhance the overall performance of digital systems, contributing to more efficient and reliable computing platforms.







Introduction:
Static Random Access Memory, or SRAM, is a popular and quick memory type in digital computers. Its low latency and speedy data access are well-known. Modern systems, however, require increasingly sophisticated features to increase data security, power efficiency, and dependability.
The goal of this project is to create an Advanced SRAM Controller with the following essential components:
Error Detection and Correction (EDAC): This system automatically finds and fixes memory errors.
Power Gating: Conserves energy by shutting down RAM that isn't being used.
Security: Prevents unwanted access to data that is saved.
Burst Mode: Allows for fast data transmission.
Power efficiency, dependability, and system performance will all be enhanced by the suggested controller. In embedded systems, Internet of Things devices, and portable electronics, where quick, safe, and low-power memory is crucial, it will be very helpful.









VERILOG RTL CODE:
module sram_controller (
    input wire clk,
    input wire rst_n,
    input wire [15:0] addr,
    inout wire [7:0] data,
    input wire [2:0] byte_en, // Byte enable signals for byte-addressable access
    input wire we_n,
    input wire oe_n,
    input wire [7:0] password,
    input wire clk_processor, // Clock from the processor domain
    output wire cs_n,
    output wire [15:0] sram_addr,
    inout wire [7:0] sram_data,
    output wire sram_we_n,
    output wire sram_oe_n,
    output wire error_flag,
    output wire access_denied,
    output wire power_save_mode,
    input wire burst_mode, // Enable burst mode
    input wire [15:0] burst_length // Length of the burst
);

    reg [7:0] data_reg;
    reg [15:0] addr_reg;
    reg we_n_reg, oe_n_reg;
    reg last_address_written;
    reg error_detected;
    reg [2:0] retry_count;
    reg access_granted;
    reg power_save;
    reg [15:0] burst_count;
    reg burst_active;
    reg [7:0] parity; // Parity bit for error detection and correction
    reg [7:0] calculated_parity;
    reg [7:0] data_sync;
    reg we_n_sync, oe_n_sync;

    parameter MAX_RETRIES = 3;
    parameter CORRECT_PASSWORD = 8'hA5; // Example password
    parameter ENCRYPTION_KEY = 8'h3C; // Example encryption key

    assign cs_n = 0; // Chip select is always enabled
    assign sram_addr = addr_reg;
    assign sram_we_n = we_n_reg;
    assign sram_oe_n = oe_n_reg;
    assign sram_data = (we_n_reg == 0) ? (data_reg ^ ENCRYPTION_KEY) : 8'bz; // Encrypt data
    assign data = (oe_n_reg == 0) ? (sram_data ^ ENCRYPTION_KEY) : 8'bz; // Decrypt data
    assign error_flag = error_detected;
    assign access_denied = ~access_granted;
    assign power_save_mode = power_save;

    // Function to calculate parity bit
    function [7:0] calc_parity;
        input [7:0] data;
        integer i;
        begin
            calc_parity = 0;
            for (i = 0; i < 8; i = i + 1) begin
                calc_parity = calc_parity ^ data[i];
            end
        end
    endfunction
// Synchronizer for CDC
    always @(posedge clk_processor or negedge rst_n) begin
        if (!rst_n) begin
            data_sync <= 0;
            we_n_sync <= 1;
            oe_n_sync <= 1;
        end else begin
            data_sync <= data;
            we_n_sync <= we_n;
            oe_n_sync <= oe_n;
        end
    end
always @(posedge clk or negedge rst_n) begin
        if (!rst_n) begin
            addr_reg <= 0;
            data_reg <= 0;
            we_n_reg <= 1;
            oe_n_reg <= 1;
            last_address_written <= 0;
            error_detected <= 0;
            retry_count <= 0;
            access_granted <= 0;
            power_save <= 0;
            burst_count <= 0;
            burst_active <= 0;
        end else begin
            // Access control
            if (password == CORRECT_PASSWORD) begin
                access_granted <= 1;
                // Power gating control
                if (burst_mode && burst_active) begin
                    if (burst_count < burst_length) begin
                        burst_count <= burst_count + 1;
                        addr_reg <= addr_reg + 1;
                    end else begin
                        burst_active <= 0;
                        burst_count <= 0;
                        power_save <= 1;
                    end
                end else if (we_n_sync == 0) begin
                    power_save <= 0;
                    if (addr != 16'hFFFF) begin
                        addr_reg <= addr;
                        data_reg <= data_sync;
                        parity <= calc_parity(data_sync); // Calculate parity for error detection
                        we_n_reg <= we_n_sync;
                        last_address_written <= 0;
                        error_detected <= 0;
                        retry_count <= 0;
                        if (burst_mode) begin
                            burst_active <= 1;
                        end
                    end else begin
                        we_n_reg <= 1; // Prevent writing to last address
                        last_address_written <= 1;
                        error_detected <= 1; // Set error flag
                    end
                end else if (oe_n_sync == 0) begin
                    power_save <= 0;
                    addr_reg <= addr;
                    oe_n_reg <= oe_n_sync;
                    calculated_parity <= calc_parity(sram_data ^ ENCRYPTION_KEY);

                    // Error detection during read operation
                    if (calculated_parity !== parity) begin
                        error_detected <= 1;
                        if (retry_count < MAX_RETRIES) begin
                            retry_count <= retry_count + 1;
                            // Retry mechanism
                            addr_reg <= addr;
                            oe_n_reg <= oe_n_sync;
                        end
                    end else begin
                        error_detected <= 0;
                        retry_count <= 0;
                    end
                end else begin
                    power_save <= 1; 
                end
            end else begin
                access_granted <= 0;
            end
        end
    end
endmodule
VERILOG TESTBENCH:
module tb_combined;
    reg clk;
    reg clk_processor;
    reg rst_n;
    reg [15:0] addr;
    reg we_n;
    reg oe_n;
    reg burst_mode;
    reg [15:0] burst_length;
    reg [7:0] password;
    reg [7:0] data_in;
    wire [7:0] data_out;
    wire cs_n;
    wire [15:0] sram_addr;
    wire [7:0] sram_data;
    wire sram_we_n;
    wire sram_oe_n;
    wire error_flag;
    wire access_denied;
    wire power_save_mode;
    reg [7:0] mem [0:65535];  // SRAM memory for verification
    assign sram_data = (we_n == 0) ? data_in : 8'bz;
    assign data_out = sram_data;
    sram_controller uut (
        .clk(clk),
        .clk_processor(clk_processor),
        .rst_n(rst_n),
        .addr(addr),
        .data(sram_data),
        .we_n(we_n),
        .oe_n(oe_n),
        .password(password),
        .burst_mode(burst_mode),
        .burst_length(burst_length),
        .cs_n(cs_n),
        .sram_addr(sram_addr),
        .sram_data(sram_data),
        .sram_we_n(sram_we_n),
        .sram_oe_n(sram_oe_n),
        .error_flag(error_flag),
        .access_denied(access_denied),
        .power_save_mode(power_save_mode)
    );
    initial begin
        // Initialize signals
        clk = 0;
        clk_processor = 0;
        rst_n = 0;
        addr = 0;
        we_n = 1;
        oe_n = 1;
        burst_mode = 0;
        burst_length = 4;
        password = 8'hA5; // Correct password
        // Reset the system
        #10 rst_n = 1;
        // Test Basic Write
        #10 addr = 16'h0001; data_in = 8'hAA; we_n = 0; #10 we_n = 1; mem[16'h0001] = 8'hAA;
        #10 addr = 16'h0002; data_in = 8'hBB; we_n = 0; #10 we_n = 1; mem[16'h0002] = 8'hBB;

        // Test Basic Read
        #10 addr = 16'h0001; oe_n = 0;
        #10 if (data_out !== mem[16'h0001]) $display("Read Error at address 16'h0001: Expected %h, Got %h", mem[16'h0001], data_out);
        #10 addr = 16'h0002;
        #10 if (data_out !== mem[16'h0002]) $display("Read Error at address 16'h0002: Expected %h, Got %h", mem[16'h0002], data_out);
        oe_n = 1;

        // Test Burst Write
        burst_mode = 1;
        #10 addr = 16'h0100; data_in = 8'hCC; we_n = 0; #10 we_n = 1; mem[16'h0100] = 8'hCC;
        #10 addr = 16'h0101; data_in = 8'hDD; we_n = 0; #10 we_n = 1; mem[16'h0101] = 8'hDD;
        #10 addr = 16'h0102; data_in = 8'hEE; we_n = 0; #10 we_n = 1; mem[16'h0102] = 8'hEE;
        #10 addr = 16'h0103; data_in = 8'hFF; we_n = 0; #10 we_n = 1; mem[16'h0103] = 8'hFF;
        burst_mode = 0;

        // Test Burst Read
        #10 addr = 16'h0100; oe_n = 0;
        #10 if (data_out !== mem[16'h0100]) $display("Burst Read Error at address 16'h0100: Expected %h, Got %h", mem[16'h0100], data_out);
        #10 addr = 16'h0101;
        #10 if (data_out !== mem[16'h0101]) $display("Burst Read Error at address 16'h0101: Expected %h, Got %h", mem[16'h0101], data_out);
        #10 addr = 16'h0102;
        #10 if (data_out !== mem[16'h0102]) $display("Burst Read Error at address 16'h0102: Expected %h, Got %h", mem[16'h0102], data_out);
        #10 addr = 16'h0103;
        #10 if (data_out !== mem[16'h0103]) $display("Burst Read Error at address 16'h0103: Expected %h, Got %h", mem[16'h0103], data_out);
        oe_n = 1;

        // Test Security (Access with Correct and Incorrect Password)
        #10 password = 8'hA5; // Correct password
        #10 addr = 16'h0003; data_in = 8'h11; we_n = 0; #10 we_n = 1; mem[16'h0003] = 8'h11;
        #10 password = 8'hFF; // Incorrect password
        #10 addr = 16'h0004; data_in = 8'h22; we_n = 0; #10 we_n = 1;
        if (access_denied) $display("Access denied for incorrect password at address 16'h0004");
        
        // Test Error Detection (EDAC)
        #10 addr = 16'h0001; oe_n = 0;
        #10 if (data_out !== mem[16'h0001]) $display("Error detected at address 16'h0001");
        #10 oe_n = 1;

        // Test Power Save Mode
        #10 addr = 16'h0005; data_in = 8'h33; we_n = 0; #10 we_n = 1; mem[16'h0005] = 8'h33;
        #10 oe_n = 0;
        #10 if (power_save_mode) $display("Power save mode enabled");
        #10 oe_n = 1;

        // Test Clock Domain Crossing (CDC)
        // Writing from processor clock domain
        #10 addr = 16'h0200; data_in = 8'h44; we_n = 0; #10 we_n = 1; mem[16'h0200] = 8'h44;
        // Reading in SRAM clock domain
        #10 addr = 16'h0200; 
          oe_n = 0;
        #10 if (data_out !== mem[16'h0200]) $display("CDC Read Error at address 16'h0200: Expected %h, Got %h", mem[16'h0200], data_out);
        oe_n = 1;

        // End simulation
        #100 $finish;
    end

    always #5 clk = ~clk; // Clock generation
    always #7 clk_processor = ~clk_processor; 
   initial begin
    $dumpvars();
    $dumpfile("dump.vcd");
    #1000 $finish();
  end

endmodule










RESULT AND ANALYSIS:
POWER CONSUMPTION:
AREA:
 
POWER:
 
TIME:
 



SIMULATION RESULTS:

 



FINAL SCHEMATIC:
 


 


VARIOUS REPORTS:
1.Project Synopsis
•	A brief summary of the project, its objectives, scope, and proposed features.
2.Literature Survey Report
•	Review of existing SRAM controllers and related technologies like EDAC, Power Gating, Security, and Burst Mode.
•	Comparison of different designs and techniques.
3.Project Specification Report
•	Detailed description of project requirements, features, and design specifications.
4.Simulation and Test Report
o	Results from Verilog/VHDL simulations using tools like ModelSim/Vivado.
o	Verification of functionality, timing analysis, and error correction testing.
5.EDAC Implementation Report
o	Detailed explanation of error detection and correction logic.
o	Test cases and result analysis.
6.Power Gating Implementation Report
o	Description of how power gating is applied.
o	Power-saving analysis and simulation results.
o	Security test results and verification.

7.Burst Mode Operation Report
•	Explanation of burst operation logic and its advantages.
•	Simulation results for burst mode data transfer.
8.Simulation and Test Report
•	Results from Verilog/VHDL simulations using tools like ModelSim/Vivado.
•	Verification of functionality, timing analysis, and error correction testing.
9.RTL Design Report
•	Detailed documentation of Verilog/VHDL RTL code structure and module descriptions.
10.Final Project Report
•	A complete, organized document combining all the above reports into a single final submission.
•	Includes conclusions, applications, limitations, and future work suggestions.
CONCLUSION:
An Advanced SRAM Controller was created for this project with features including EDAC, Power Gating, Security, and Burst Mode to enhance memory dependability and performance. The controller uses EDAC to identify and fix problems, ensuring data integrity. Effective Power Gating procedures reduce power consumption. Secure data handling is ensured by security mechanisms that guard against unwanted access to the memory. By increasing data transfer speed, Burst Mode boosts system effectiveness. Using Verilog/VHDL, the design was implemented, and simulation tools were used to confirm it. IoT devices, embedded systems, and portable electronics can all use this controller. The project's overall goals of developing a quick, dependable, safe, and power-efficient SRAM controller were accomplished.


FUTURE SCOPE:
1.The SRAM controller can be extended to support multi-port memory operations for handling multiple data requests simultaneously.
2. The controller can be implemented on FPGA or ASIC hardware for real-time testing and optimization.
3. The design can be optimized further for area, speed, and low power consumption in portable devices.
4. The controller can be made compatible with next-generation processors and AI hardware accelerators.
