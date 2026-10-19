---
tags:
  - fpga
  - overview
  - asic
---

# FPGA Architecture

![[fpga-architecture.png]]

## Logic Element

K-Input look-up table (LUT) implements any k-input logic function
![[logic-element.png]]

### Example: 2-Input Look-Up Table

![[2-input-look-up-table-example.png]]

## Routing

![[routing.png]]

#### Comparison with ASIC (Traditional Chip)

In ASIC, the connections between gates are metal (hard-wired) connections
- Can't change the circuit
- FPGA needs programmable routing, so metal connections can't use in an FPGA

## Random-Access Memory (RAM)

High-speed, on-chip static random-access memory (SRAM)
- 20 kb - 100 kb in size
- Arranged in vertical columns across the chip

> [!info] Why using RAM?
> If not using RAM, we are forced to rely on flip flops within the logic units or configure 4-LUTs as distributed RAM to store data. 
> 
> While this might suffice for a few registers, attempting to store something like an entire row of pixels from an image or thousands of neural network weights would instantly exhaust all the LUTs and registers on the chip.

## Digital Signal Processing Block (DSP)

Hardware computational unit, known as a multiply-accumulate (MAC) unit

> [!info] Why using DSP?
> If not using DSP, we need hundreds or thousands of LEs to construct an 18x18-bit multiplier, resulting significant delays from carry chains and routing. This would cause the maximum clock frequency ($f_{max}$) to drop drastically.
> 
> These DSP blocks hardened on the chip not only occupies a fraction of the area required for a LUT-based implementation but also enables multiply-accumulate operations to run efficiently at high clock frequencies.

## Homogeneous vs. Heterogeneous FPGAs

**Homogeneous FPGA**
- Includes only LUTs and routings
- Problems: In real life, almost all large-scale algorithms needs to store large blocks of data and perform a large volume of multiplications.

**Heterogeneous FPGA**
- General control logic and miscellaneous glue logic -> FUT + D-type flip flops (DFF)
 - Bulk multiplication tasks -> DSP
 - RAM and DSP are embedded uniformly in columns to ensure seamless integration with surrounding interconnect network.

---

# Why FPGAs? Why Not Processors for Everything?

> [!info] Microprocessor
> 
> **Definition**
> A programmable computing unit based on an **ISA (Instruction Set Architecture)**.
> 
> ---
> 
> **Operating Mechanism**
>1. **Minimal Shared Hardware**:
>	* Contains a few fixed, universal Arithmetic Logic Units (ALUs) and a centralized Register File.
>2. **Instructions as Hardware Control Switches**:
>	* Assembly code (e.g., `add $t2, $t1, $t0`) translates into a binary instruction word (32-bit or 64-bit)].
>	* The control unit decodes these bits into hardware control signals that configure multiplexers (MUXes), set ALU opcodes, and trigger register write-enables.
> 3. **PC-Driven Sequential Execution**:
>	* The Program Counter (PC) holds the memory address of the current instruction.
>	* Cycle by cycle, it fetches, decodes, and executes instructions sequentially, updating the processor's state step by step.

## I/O

A processor's physical interfaces are permanently fixed at chip fabrication.
FPGAs have highly configurable I/O, allowing for flexible adaptation to various voltage levels, timing requirements, protocols, and even high-speed serial standards

## Performance

### Processors
- **Temporal Calculation** $\to$ Sequential
- Data Storage $\to$ Global/Centralized State: All data are stored in the register file
	- Bottleneck: In every calculation, data are needed to be read from the registers and sent to the ALU; After calculation, data are needed to be written from the ALU to the registers. (Delays)
 - Processors can extract limited "instruction" parallelism but needs lots of Hardware
![[microprocessor_performance_example.png]]

### FPGAs: 
- Intrinsically parallel
- Spatial computation $\to$ No central state
- Can replace some parts to specialized operators $\to$ Smaller and Faster e.g. change ALU to +

> [!note]
> - May not be much faster for 1 computation as critical path still goes through all operators -> adds delay/time
> - Some speed gain by removing register accesses

![[fpga_performance _example.png]]

---

# FPGA vs. ASIC (custom chip)

## Physical Gaps

- **Area Gap**: Area of FPGAs is 4x - 35x
- **Delay Gap**: Delay of FPGAs is 3x - 4x
- **Area-Delay Product Gap**: Disadvantage of FPGAs is 12x - 60x

## Economical Gap

### Cost

- FPGA: Buy it, program it, test it, and sell it
	- Total Cost = 0 NRE + Unit Cost * Volume
- ASIC: Design, test, manufacture, test more, sell
	- Total Cost = NRE + Unit Cost * Volume
- ASIC cheaper in high volume (smaller, faster), but needs custom manufacturing (more money, late to market)

### Time to market

![[fpga_vs_asic.png]]
