module synchronizer (
    input clk,
    input reset,
    input async_in,
    output reg sync_out
);

reg stage1;

always @(posedge clk or posedge reset) begin
    if (reset) begin
        stage1 <= 0;
        sync_out <= 0;
    end
    else begin
        stage1 <= async_in;
        sync_out <= stage1;
    end
end

endmodule


module quadrature_decoder (
    input clk,
    input reset,
    input A,
    input B,
    output reg direction,
    output reg pulse
);

wire sync_A, sync_B;
reg [1:0] prev_state;
wire [1:0] current_state;

synchronizer sync1 (
    .clk(clk),
    .reset(reset),
    .async_in(A),
    .sync_out(sync_A)
);

synchronizer sync2 (
    .clk(clk),
    .reset(reset),
    .async_in(B),
    .sync_out(sync_B)
);

assign current_state = {sync_A, sync_B};

always @(posedge clk or posedge reset) begin

    if (reset) begin
        prev_state <= 2'b00;
        direction <= 0;
        pulse <= 0;
    end
    else begin

        pulse <= 0;

        case ({prev_state, current_state})

            // Clockwise
            4'b0001,
            4'b0111,
            4'b1110,
            4'b1000: begin
                direction <= 1;
                pulse <= 1;
            end

            // Anticlockwise
            4'b0010,
            4'b1011,
            4'b1101,
            4'b0100: begin
                direction <= 0;
                pulse <= 1;
            end

            default: pulse <= 0;

        endcase

        prev_state <= current_state;
    end
end

endmodule


module position_counter (
    input clk,
    input reset,
    input pulse,
    input direction,
    output reg [7:0] position
);

always @(posedge clk or posedge reset) begin

    if (reset)
        position <= 0;

    else if (pulse) begin

        if (direction == 1)
            position <= position + 1;

        else
            position <= position - 1;
    end

end

endmodule


// TOP LEVEL MODULE

module optical_rotary_encoder_interface (
    input clk,
    input reset,
    input encoder_A,
    input encoder_B,
    output direction,
    output pulse,
    output [7:0] position
);

quadrature_decoder decoder (
    .clk(clk),
    .reset(reset),
    .A(encoder_A),
    .B(encoder_B),
    .direction(direction),
    .pulse(pulse)
);

position_counter counter (
    .clk(clk),
    .reset(reset),
    .pulse(pulse),
    .direction(direction),
    .position(position)
);

endmodule
