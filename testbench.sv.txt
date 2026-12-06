module tb_optical_encoder;

reg clk;
reg reset;
reg A, B;

wire direction;
wire pulse;
wire [7:0] position;

// DUT Instantiation
optical_rotary_encoder_interface uut (
    .clk(clk),
    .reset(reset),
    .encoder_A(A),
    .encoder_B(B),
    .direction(direction),
    .pulse(pulse),
    .position(position)
);

// Clock Generation
always #5 clk = ~clk;

// Apply Encoder States
task apply_state;
    input a, b;
    begin
        A = a;
        B = b;
        #40;
    end
endtask

// Test Sequence
initial begin

    clk = 0;
    reset = 1;
    A = 0;
    B = 0;

    #20 reset = 0;
    #20;

    // CLOCKWISE ROTATION
    $display("CLOCKWISE ROTATION");

    apply_state(0,1);
    apply_state(1,1);
    apply_state(1,0);
    apply_state(0,0);

    #40;

    // ANTICLOCKWISE ROTATION
    $display("ANTICLOCKWISE ROTATION");

    apply_state(1,0);
    apply_state(1,1);
    apply_state(0,1);
    apply_state(0,0);

    #50;

    $display("FINAL POSITION = %d", position);

    $finish;
end

// Monitor
initial begin
    $monitor(
    "Time=%0t | A=%b B=%b | Direction=%b | Pulse=%b | Position=%d",
    $time, A, B, direction, pulse, position
    );
end

// Waveform Generation
initial begin
    $dumpfile("dump.vcd");
    $dumpvars(0, tb_optical_encoder);
end

endmodule
