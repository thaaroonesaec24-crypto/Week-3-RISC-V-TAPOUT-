# Week-3-RISC-V-TAPOUT

## Gate-Level Synthesis Workflow

Gate-level synthesis transforms the RTL design into a **standard-cell-based netlist** suitable for ASIC or FPGA implementation.

### Step 1: Copy required include files

```bash
cp src/include/sp_verilog.vh .
cp src/include/sandpiper.vh .
cp src/include/sandpiper_gen.vh .
```

These files provide **macros, constants, and tool-generated definitions** needed during synthesis.

### Step 2: Run Yosys synthesis

```bash
yosys
read_verilog src/module/vsdbabysoc.v
read_verilog -I src/include src/module/rvmyth.v
synth -top vsdbabysoc
dfflibmap -liberty src/lib/sky130_fd_sc_hd__tt_025C_1v80.lib
opt
abc -liberty src/lib/sky130_fd_sc_hd__tt_025C_1v80.lib
```

| Step         | Purpose                                                           |
| ------------ | ----------------------------------------------------------------- |
| strash       | Structural hashing to reduce redundant logic                      |
| scorr        | Sequential sweeping for redundancy removal                        |
| ifraig       | Incremental FRAIGing: logic equivalence checking and optimization |
| retime;{D}   | Moves registers across combinational logic to optimize timing     |
| strash       | Re-run structural hashing after retiming                          |
| dch,-f       | Delay-aware combinational optimization in fast mode               |
| map,-M,1,{D} | Map logic to gates minimizing area and retime-aware               |

### Step 3: Additional optimization commands

```bash
flatten
setundef -zero
clean -purge
rename -enumerate
```

| Command           | Purpose / Usage                                             |
| ----------------- | ----------------------------------------------------------- |
| flatten           | Converts hierarchical design to a single-level netlist      |
| setundef -zero    | Replaces all undefined (x) values with logical 0            |
| clean -purge      | Removes unused wires, cells, and modules                    |
| rename -enumerate | Ensures all internal wires/cells have unique numbered names |

### Step 4: Export synthesized netlist

```bash
write_verilog vsdbabysoc_synth.v
```

| Command                            | Purpose                                                                                                      |
| ---------------------------------- | ------------------------------------------------------------------------------------------------------------ |
| `write_verilog vsdbabysoc_synth.v` | Saves the optimized gate-level netlist in Verilog format for post-synthesis simulation or further processing |

This netlist represents the **fully mapped, timing-optimized version of the design**.

---

## Post-Synthesis Simulation

Post-synthesis simulation verifies that the **optimized gate-level netlist behaves identically to the RTL design**.

```bash
iverilog -o /home/vboxuser/VLSI/VSDBabySoC/output/synth/vsdbabysoc.synth.v -DPOST_SYNTH_SIM -DFUNCTIONAL -DUNIT_DELAY=#1 -I /home/vboxuser/VLSI/VSDBabySoC/src/include -I /home/vboxuser/VLSI/VSDBabySoC/src/module -I  /home/vboxuser/VLSI/VSDBabySoC/src/gls_model /home/vboxuser/VLSI/VSDBabySoC/src/module/testbench.v
vvp vsdbabysoc_synth.vvp
gtkwave post_synth_sim.vcd 
```

![post synthesis simulation](https://github.com/thaaroonesaec24-crypto/Week-2-RISC-V-Tape-Out/blob/main/images/postsyth%20vsdbaby.png)

This simulation **ensures timing and logic optimizations did not alter functional behavior**, which is critical before hardware implementation.

---

## Comparative Analysis: Before vs After Synthesis

| Feature       | RTL (Pre-Synth)   | Gate-Level (Post-Synth)  |
| ------------- | ----------------- | ------------------------ |
| Functionality | Verified          | Verified                 |
| Clock         | Behavioral        | Mapped to standard cells |
| Output        | Matches CPU logic | Matches CPU logic        |

The post-synthesis netlist maintains **functional integrity while optimizing for area and timing**, demonstrating successful mapping to standard cells.

---

## Concluding Notes

* BabySoC demonstrates **CPU → PLL → DAC integration** in a compact educational SoC.
* Step-by-step simulation validates **signal integrity, module communication, and data flow**.
* Pre- and post-synthesis verification ensures **design correctness under timing constraints**.
* Tables and waveform snapshots provide a **clear view of system behavior and verification status**.

**Tips:**

* Use `vsdbabysoc_synth.v` for post-synthesis simulation.
* Adjust testbenches as needed to match synthesized netlist ports.
