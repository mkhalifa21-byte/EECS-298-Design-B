# MobileNetV1 FPGA Accelerator (Design B)

This repository implements a streamed-weight MobileNetV1 inference accelerator on the AMD Kria K26 (`xck26-sfvc784-2LV-c`), written in C++ for Vitis HLS and running at **250 MHz** on the **KR260** board. Weights stay in DDR4 and are streamed in 16-output-channel tiles over a 128-bit AXI port, while 32 UltraRAM blocks hold each pointwise layer's full input feature map and feed a **16 × 16 = 256-MAC pointwise array**.

Model: MobileNetV1 (α = 0.5, 160 × 160 × 3 input, 1,001 ImageNet classes), int8 weights, int16 (Q8.8) feature maps, int32 accumulators, per-output-channel power-of-two requantization shifts.

This is **Design B** of our EECS 298 project. Design A (pinned weights in UltraRAM) is at https://github.com/chongj13/EECS-298-Design-A.

---

## Results (AMD Kria KR260, 250 MHz)

| Metric | Result |
|---|---|
| Board latency | **51.86 ms** per image (mean of 10 runs) |
| Throughput | **19.3 FPS**, 2.95 GOPS |
| Correctness | **Bit-exact** against the C reference model (0 of 1,001 scores differ) |
| Top-1 class | 505 (coffee mug), same as TensorFlow; correlation 0.926 |
| C/RTL co-simulation | 5,499,076 cycles = 22.0 ms at 4 ns |
| Unoptimized baseline (HLS estimate) | 108.2 M cycles = 1.08 s at 100 MHz |
| Timing | Met at 250 MHz, WNS +0.039 ns, 0 failing endpoints |
| Resources (post-implementation) | 34,037 LUTs (29.1%), 474 DSPs (38.0%), 30.5 BRAM tiles (21.2%), 32 URAM (50.0%) |

---

## Repository layout

```
HLS/       C++ source (mobilenet.h, mobilenet_top.cpp, mobilenet_kernels.cpp),
           C reference model (mobilenet_ref.cpp/.h), testbench (tb_mobilenet.cpp),
           Makefile, and the Vitis HLS / Vivado build scripts
Python/    Scripts that export the quantized weights from the TensorFlow-Slim checkpoint
Reports/   C/RTL co-simulation and Vivado utilization/timing reports
Deploy/    Prebuilt 250 MHz bitstream (mobilenet.bit, mobilenet.hwh), weights,
           test image, reference outputs, and the PYNQ host script (pynq_run.py)
```

---

# FPGA

## Platform

AMD Kria KR260 Robotics Starter Kit (K26 SOM), Ubuntu 22.04 with PYNQ.

## Software prerequisites

AMD Vitis HLS 2023.1 and Vivado 2023.1 (for building from source). Only PYNQ is needed to run the prebuilt demo.

## Directly run the demo on the FPGA

The host script `pynq_run.py` runs on the board's ARM processor. It loads the bitstream, sets the PL clock to 250 MHz, copies the weights, biases, shifts and image into DDR buffers, writes their addresses into the accelerator, runs it 10 times, and checks all 1,001 output scores against the C model (`logits_ref.bin`) and TensorFlow (`tf_logits.bin`).

### 1. Transfer files to the board

From your computer (replace `BOARD_IP` with the board's address from `hostname -I`):

```bash
scp -r ./Deploy ubuntu@BOARD_IP:~/design_b
```

### 2. Run the demo

Connect to the board over SSH or the serial console and run:

```bash
sudo -i
source /etc/profile.d/pynq_venv.sh
cd /home/ubuntu/design_b
python3 pynq_run.py
```

Expected output:

```
PL clock now:    250.00 MHz
Latency over 10 runs: mean 51.86 ms, min 51.85 ms, max 51.87 ms
Throughput: 19.3 FPS
Board top-5 classes: [505, 969, 726, 900, 506]
vs C model (logits_ref.bin): 0 mismatching scores -> BIT-EXACT PASS
vs TensorFlow: TF top-5 [505, 969, 900, 648, 726], top-1 agrees, correlation 0.9260
```

> **Note:** the accelerator's register map exposes each 64-bit buffer address as two 32-bit halves (`name_1`, `name_2`). `pynq_run.py` writes both halves explicitly. Assigning to a non-existent attribute such as `image_r` does not raise an error in PYNQ, so the address silently stays at 0 and the output is all zeros.

---

## Build the bitstream from scratch

All commands are run from the `HLS/` folder.

### 1. C simulation (bit-exact check)

Copy the `.bin` files from `Deploy/` into `HLS/` if they are not already there, then:

```bash
make run
```

This runs the kernel unit tests and the full network, and compares all 1,001 scores with the C reference model.

### 2. Vitis HLS (C synthesis and IP export at 250 MHz)

```bash
vitis_hls -f script_250.tcl
```

Targets `xck26-sfvc784-2LV-c` with a 4.0 ns clock, top function `mobilenet_top`, and exports the IP.

### 3. C/RTL co-simulation (optional, about 20 minutes)

```bash
vitis_hls -f cosim_250_full.tcl
```

Runs C simulation, synthesis and Verilog co-simulation at 4 ns. Our result is in `Reports/cosim_250MHz.rpt` (5,499,076 cycles, PASS).

### 4. Vivado (KR260 block design and bitstream at 250 MHz)

```bash
vivado -mode batch -source build_kr260_250.tcl
```

Creates the Zynq UltraScale+ block design for the KR260 (board part `kr260_som`): `pl_clk0` at 250 MHz, the accelerator's AXI-Lite control port on `M_AXI_HPM0_FPD`, and its four AXI master ports (`gmem0`–`gmem3`) through a SmartConnect to `S_AXI_HP0_FPD`. It uses the `Performance_ExplorePostRoutePhysOpt` implementation strategy and writes `mobilenet.bit` and `mobilenet.hwh`.

Vivado uses a lot of memory. On a shared machine, limit it, for example with `systemd-run --user --scope -p MemoryMax=10G vivado ...`.

### 5. Host

Copy `mobilenet.bit`, `mobilenet.hwh`, the `.bin` files and `pynq_run.py` to one folder on the board and run `python3 pynq_run.py` as shown above.

---

## Demo

Demo video of Design B running on the KR260: https://drive.google.com/file/d/1z45T0pz3olQ7KdnOTuHwj1Z6ZkdcdGEj/view?usp=sharing

Board run: 250 MHz, 51.86 ms per image, bit-exact against the C model, top-1 class 505.
<img width="879" height="670" alt="285d1bca-6cd8-45cd-9aa3-874ac8e43776" src="https://github.com/user-attachments/assets/80d61a65-9bd3-45dd-95d1-9f53d3022fd3" />

