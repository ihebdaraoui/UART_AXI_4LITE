# UART with AXI4-Lite interface

UART written in VHDL with an AXI4-Lite slave interface. A processor or any
AXI4-Lite master can set the baud rate, send bytes and read received bytes
through memory-mapped registers.

## Files

- `uart_core.vhd`: baud rate generator, transmitter, receiver, start/stop bit
  handling and parity.
- `uart_axi4lite.vhd`: AXI4-Lite slave wrapper around the core. It maps the
  control, status and data signals to registers.
- `uart_axi4lite_tb.vhd`: testbench.

## UART format

- 1 start bit, 8 data bits, 1 stop bit
- Optional parity: [none / even / odd]
- Baud rate = [f_clk / divisor], set through the baud divisor register
- Status flags: TX ready, RX valid, overrun error, framing error

## Registers

| Offset | Name    | Access | Description                                |
|--------|---------|--------|--------------------------------------------|
| 0x00   | DATA    | R/W    | Write: byte to send. Read: received byte.  |
| 0x04   | STATUS  | R      | TX ready, RX valid, overrun, framing error |
| 0x08   | CONTROL | R/W    | [parity enable, parity type]               |
| 0x0C   | BAUD    | R/W    | Baud rate divisor                          |

(Check the offsets and bit positions against the VHDL code.)

## Simulation

Tool: Questa .

    vlib work
    vcom uart_core.vhd uart_axi4lite.vhd uart_axi4lite_tb.vhd
    vsim -c work.uart_axi4lite_tb -do "run -all; quit"

The testbench [describe what it does, e.g. writes a byte through AXI, loops
TX back to RX, checks that the same byte is read back].

## Synthesis

Tool: Quartus , target: [FPGA device].

Resource usage: [logic elements / ALMs, registers].

## Known limits

- [e.g. no FIFO, single byte buffer]
- [e.g. WSTRB ignored, always responds OKAY]


