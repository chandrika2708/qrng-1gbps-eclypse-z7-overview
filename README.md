# Vacuum-Fluctuation QRNG (1 Gbps) — Project Overview

A real-time Quantum Random Number Generator on the **Digilent Eclypse Z7**
(Xilinx Zynq-7020) that derives entropy from optical vacuum fluctuations, applies
randomness extraction in the programmable logic, and streams the result at
**1 Gbps over Gigabit Ethernet**.

## Highlights
- True-quantum entropy source sampled via a high-speed Zmod ADC front end.
- Real-time randomness extraction (privacy-amplification style post-processing).
- Sustained ~1 Gbps output over the RJ45 Gigabit Ethernet interface.
- End-to-end PL-to-PS-to-network data path on a Zynq-7000 class device.

## Tech & skills
`Verilog` · `Zynq-7000` · `AXI DMA` · `AXI4-Stream` · `Gigabit Ethernet / lwIP` ·
`Vivado` · `Vitis` · `randomness extraction`

---
*Public overview only. The RTL, testbenches, and design documentation are private and available on request.*
