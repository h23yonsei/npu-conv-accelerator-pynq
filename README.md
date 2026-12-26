# Configurable Convolution Accelerator on PYNQ-Z2

[![checks](https://github.com/h23yonsei/npu-conv-accelerator-pynq/actions/workflows/checks.yml/badge.svg)](https://github.com/h23yonsei/npu-conv-accelerator-pynq/actions/workflows/checks.yml)

A convolution accelerator in SystemVerilog for the Zynq-7020 on the PYNQ-Z2 board. Its channel
counts, kernel size, tile size and stride are set at run time in AXI4-Lite registers. Each start
computes one output tile of an int8 × int8 → int32 convolution with a single multiply-accumulate
(MAC) unit. Started in the summer 2025 internship program of the Intelligent Systems Lab at Yonsei
University, after the course EEE3551 Intelligent System Design and Applications, and completed later
as an independent project.

- **In simulation**, driven through its registers, it matches a Python golden model on all 5,742
  output words of five tiles. One of them is the whole first layer of a CNN.
- **Implemented in Vivado 2022.1**, it meets timing at 50 MHz in 12% of the device's LUTs.
- **Not yet run on a board.**

## How it works

```text
                         Zynq PS (M_AXI_GP0)
                                  │
                          AXI SmartConnect
       ┌─────────────────┬────────┴────────┬─────────────────┐
BRAM controller   BRAM controller   BRAM controller          │ S_AXI
       │ A               │ A               │ A               │
   IFM 64 KB      weights 128 KB      OFM 256 KB          npu_top
       │ B               │ B               │ B               │
       └─────────────────┴─────────────────┴─────────────────┘
```

The processor writes a tile's window of the input feature map (IFM) and the weights into block RAM,
sets the registers and starts the tile. [`conv_engine`](rtl/conv_engine.sv) runs the six nested
loops of the convolution, with two clock cycles per MAC and one more per output word. Then the
processor reads the tile of the output feature map (OFM).
[`docs/register_map.md`](docs/register_map.md) has the details and a PYNQ driver.

The CNN in `data/` recognizes handwritten digits. Its first convolution takes 102,755 cycles, or
2.06 ms at 50 MHz. The other three need their inputs requantized to int8, which is not implemented.

## Results

The five tiles cover strides of 1, 2 and 3, non-square shapes, a 1×1 kernel and the extreme sums of
64 channels (±9.4 million). The golden model of the whole CNN classifies 19 of the first 20 test
images correctly; the provided reference outputs have all 20 right.

Post-route results of the whole block design, from [`reports/`](reports/):

| Resource | Used (share) |
| --- | ---: |
| LUTs | 6,507 (12%) |
| FFs | 6,599 (6%) |
| BRAM tiles | 112 (80%) |
| DSPs | 10 (5%) |

The setup slack of 4.529 ns implies a limit of about 65 MHz. Most of the logic is AXI
infrastructure: synthesized alone, `npu_top` takes about 600 LUTs and all 10 DSPs, which compute
addresses.

## Running it

```bash
pip install -r requirements.txt
python tools/run_sims.py --vivado C:/Xilinx/Vivado/2022.1   # all checks, a few minutes
python tools/run_sims.py --sim verilator                    # with Verilator 5, as on GitHub
vivado -mode batch -nojournal -source tools/build.tcl       # bitstream, .hwh: build/; reports/
```

The checks need Python 3, and the build needs Vivado 2022.1.

## Credits and license

The internship program provided:

- the task, with the tiled convolution loop nest that the hardware implements and an example
  register layout
- the CNN, its weights and the test data in `data/`
- NumPy example code, which `conv2d_6for` and `conv2d_9for` in `golden_model/conv2d.py` follow

Everything else was written for the project. It is under the [MIT License](LICENSE), except `data/`
and those two functions, which remain the program's.
