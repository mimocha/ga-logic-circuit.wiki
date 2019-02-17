## FPGA Module

FPGA Design Software used is [Quartus Prime Lite 18.1 on Windows](http://fpgasoftware.intel.com/?edition=lite)

__Verilog HDL File Heirachy:__
```
main.v
└── cell_array.v (soc_system)
   ├── cell_row.v
   │   └── logic_cell.v
   ├── cell_row_lin.v
   │   └── logic_cell.v
   ├── decoder.v
   ├── windup_clock.v
   └── version.hex
sim_bench.v
```

#### main.v : Top-level entity

Edited version of Terasic's Golden-Hardware-Reference-Design (GHRD) file.
Defines HPS pins.
Calls the soc_system module, generated using Quartus' Platform Designer (formerly Qsys).

#### cell_array.v

Defines the Logical Cell Array module (LCA).
Generates a DIMX-by-DIMY LCA.

Module is part of the `soc_system` module,
generated using Quartus' Platform Designer (formerly Qsys).

#### cell_row.v & cell_row_lin.v

Generates one row of logical cells.
* cell_row.v -> generates every row except the bottom-most row
* cell_row_lin.v -> generates the bottom-most row of cells (connected to the HPS input)

#### logic_cell.v

Logical cell module definition. The cell function settings are currently defined as follows:

```
Bit functions:
MSB [    3 |    2 |     1 |     0 ] LSB
    [ NULL | NULL | RAM 1 | RAM 0 ]

Truth Table:
RAM 1 | RAM 0 |   Output
------+-------+----------
    0 |     0 |        0
    0 |     1 | Input [0]
    1 |     0 | Input [1]
    1 |     1 | NAND (Input [0], Input [1])
```

#### decoder.v

Simple N-to-One-hot binary decoder module.
Used as a "cell select" signal, selecting which cell "slots" to write data to.

i.e. Give it a *9-bit unsigned int N*, and it will return a *2^N-bit binary data* with 1 bit set to high.

#### windup_clock.v

Simple modules which produce the specified number of clock pulses to the LCA.
This is used to precisely control the number of update-iterations, of the synchronous LCA device;
allowing for reproducible results.

i.e. Give it a *16-bit unsigned int N*, and it will produce *N clock pulses*.

#### version.hex

Simple Hex file containing ASCII data.
Word size is 8-bits; contains a total of 16-bytes of data, or 16 ASCII letters.

#### sim_bench.v

Top-level entity file for Verilog simulations.