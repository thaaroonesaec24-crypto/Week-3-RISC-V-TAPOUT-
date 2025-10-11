

---

#  OpenSTA + VSDBabySoC Timing Analysis

A **complete Docker-based guide** to installing and running [OpenSTA](https://github.com/parallaxsw/OpenSTA) for:

* basic STA on example designs
* full **VSDBabySoC** post-synthesis timing
* **multi-corner PVT** verification

Here’s a clean, well-structured **Table of Contents (ToC)** you can paste **right after your title**
(`OpenSTA + VSDBabySoC Timing Analysis`) in your `README.md`:

---

## 📑 Table of Contents

1. [Overview](#overview)
2. [Objective](#objective)
3. [Key Features](#key-features)
4. [Repository Structure](#repository-structure)
5. [Project Architecture Overview](#project-architecture-overview)
6. [Core Tools Used](#core-tools-used)
7. [⚙️ Installation Steps](#️-installation-steps)
8. [Inline Timing Analysis](#inline-timing-analysis)
9. [Yosys Synthesis Example](#yosys-synthesis-example)
10. [SPEF-Based Analysis](#spef-based-analysis)
11. [Advanced Reports](#advanced-reports)
12. [TCL Script Automation](#tcl-script-automation)
13. [VSDBabySoC Timing Analysis](#vsdbabysoc-timing-analysis)
14. [Understanding the Flow](#understanding-the-flow)
15. [Verifying and Interpreting Results](#verifying-and-interpreting-results)
16. [⚠️ Common Errors and Fixes](#️-common-errors-and-fixes)
17. [PVT Corner Analysis](#pvt-corner-analysis)
18. [Output Reports](#output-reports)
19. [Timing Summary](#timing-summary)
20. [References and Further Reading](#references-and-further-reading)

---

✅ **Tip:**
At the bottom of your README, you can optionally add this section:

```markdown
## References and Further Reading
- [OpenSTA GitHub Repository](https://github.com/The-OpenROAD-Project/OpenSTA)
- [VSDBabySoC GitHub Repository](https://github.com/kunalg123/VSDBabySoC)
- [SkyWater Sky130 PDK Documentation](https://skywater-pdk.readthedocs.io/)
- [Yosys Open Synthesis Suite](https://yosyshq.net/yosys/)
```

Would you like me to **add this ToC into your current README** (with improved section headers and anchor links formatted properly)?
That would make it fully ready for GitHub rendering.


---

A **comprehensive Docker-based guide** for performing **Static Timing Analysis (STA)** on both simple designs and the complete **VSDBabySoC** system.  
This repository demonstrates how to integrate OpenSTA with post-synthesis netlists, PVT-corner analysis, and realistic parasitic data.

<p align="center">
  <img src="https://img.shields.io/badge/OpenSTA-Docker-blue?style=for-the-badge">
  <img src="https://img.shields.io/badge/Technology-Sky130-orange?style=for-the-badge">
  <img src="https://img.shields.io/badge/SoC-VSDBabySoC-green?style=for-the-badge">
  <img src="https://img.shields.io/badge/License-MIT-lightgrey?style=for-the-badge">
</p>

---

##  Objective

Introduction to Static Timing Analysis (STA) concepts with practical 
experiments using OpenSTA. 

---

##  Key Features

-  **Fully automated Docker build** (no local dependencies)
-  **Post-synthesis STA** for complete SoC (VSDBabySoC)
-  **Setup, Hold, and Slew** analysis via TCL automation
-  **Multi-corner (PVT) timing exploration**
-  **Parasitic-aware (SPEF)** delay extraction
-  **Power, capacitance, and fanout reporting**
-  **Reusable, script-driven flow** for any RTL/SoC

---

##  Repository Structure

| Path                                             | Description                          |
| ------------------------------------------------ | ------------------------------------ |
| `Dockerfile.ubuntu22.04`                         | Builds OpenSTA image on Ubuntu 22.04 |
| `examples/example1.v`                            | Sample Verilog netlist               |
| `examples/nangate45_*.lib.gz`                    | Liberty timing libraries             |
| `examples/min_max_delays.tcl`                    | TCL script for example 1             |
| `examples/BabySoC/`                              | VSDBabySoC design files              |
| `examples/BabySoC/vsdbabysoc_min_max_delays.tcl` | Full SoC timing script               |
| `examples/BabySoC/sta_across_pvt.tcl`            | PVT corner sweep                     |
| `examples/BabySoC/STA_OUTPUT/`                   | Generated timing reports             |
| `examples/BabySoC/timing_libs/`                  | Liberty libs for SoC                 |

---

## Project Architecture Overview

Below is the conceptual workflow from RTL → Timing Reports:



RTL / Synthesized Netlist
│
▼
Liberty (.lib) files ──► OpenSTA Engine
│ │
▼ ▼
SDC (Constraints) ──► Setup & Hold Analysis
│
▼
STA Reports / Slack Summary


**Core Tools Used:**

| Tool / Library | Purpose |
| --------------- | -------- |
| **OpenSTA** | Static Timing Analyzer for gate-level and SoC designs |
| **Yosys** | Logic synthesis and schematic generation |
| **Sky130 PDK** | Standard-cell libraries for open-source process node |
| **Docker** | Encapsulates all dependencies for reproducibility |

## ⚙️ Installation Steps

| Step  | Command                                                      | Purpose                      |
| ----- | ------------------------------------------------------------ | ---------------------------- |
| **1** | `git clone https://github.com/parallaxsw/OpenSTA.git`        | Clone official OpenSTA       |
|       | `cd OpenSTA`                                                 | Enter source directory       |
| **2** | `docker build --file Dockerfile.ubuntu22.04 --tag opensta .`![](https://github.com/thaaroonesaec24-crypto/Week-3-RISC-V-TAPOUT-/blob/main/images/docker%20run%20-i%20-v%20%24HOME_data%20opensta%20week%203.png)                                                               | Build Docker image           |
| **3** | `docker run -i -v $HOME:/data opensta`![](https://github.com/thaaroonesaec24-crypto/Week-3-RISC-V-TAPOUT-/blob/main/images/docker%20run%20-i%20-v%20%24HOME_data%20opensta%20%20week%203.png) | Launch interactive container |

> You should now see the `%` prompt → **OpenSTA shell** ready.

---

##  Inline Timing Analysis

| Command                                                | Function                 | Explanation                              |
| ------------------------------------------------------ | ------------------------ | ---------------------------------------- |
| `read_liberty /OpenSTA/examples/nangate45_slow.lib.gz` | Load library             | Reads slow-corner Liberty (setup corner) |
| `read_verilog /OpenSTA/examples/example1.v`            | Load netlist             | Reads gate-level Verilog                 |
| `link_design top`                                      | Link modules             | Connects design with cell libs           |
| `create_clock -name clk -period 10 {clk1 clk2 clk3}`   | Define clock             | 10 ns period on three inputs             |
| `set_input_delay -clock clk 0 {in1 in2}`               | Apply delay              | 0 ns input delay                         |
| `report_checks`  ![](https://github.com/thaaroonesaec24-crypto/Week-3-RISC-V-TAPOUT-/blob/main/images/Timing%20Analysis%20week%203.png)                                        | Report setup paths       | Default = `-path_delay max`              |
| `report_checks -path_delay min_max` | Report both setup & hold | Dual-corner check                        |
| `report_checks -path_delay min`![](https://github.com/thaaroonesaec24-crypto/Week-3-RISC-V-TAPOUT-/blob/main/images/min%20delaay%20timing%20week%203.png)                        | Report hold paths        | Hold-only timing check                   |


---

##  Yosys Synthesis Example

| Command                                | Description              |
| -------------------------------------- | ------------------------ |
| `read_liberty -lib nangate45_slow.lib` | Load Liberty for mapping |
| `read_verilog example1.v`              | Read design              |
| `synth -top top`                       | Synthesize design        |
| `show`                                 | Generate schematic       |

![](https://github.com/thaaroonesaec24-crypto/Week-3-RISC-V-TAPOUT-/blob/main/images/netlist%20diagram%20week%203.png)

| Cell Type | Count |
| --------- | ----- |
| `AND2_X1` | 1     |
| `BUF_X1`  | 1     |
| `DFF_X1`  | 3     |

---

##  SPEF-Based Analysis

| Command                                      | Description               |
| -------------------------------------------- | ------------------------- |
| `read_spef /OpenSTA/examples/example1.dspef` | Load parasitics (RC data) |
| `report_checks`                              | Run STA with RC delays    |

![](https://github.com/thaaroonesaec24-crypto/Week-3-RISC-V-TAPOUT-/blob/main/images/spef%20based%20analysis%20week%203.png)

Includes **post-layout RC** effects → realistic delay/slack calculation.

---

##  Advanced Reports

| Report Command  / Output                                                    | Purpose                                     |
| ----------------------------------------------------------------- | ------------------------------------------- |
| `report_checks -digits 4 -fields capacitance`![](https://github.com/thaaroonesaec24-crypto/Week-3-RISC-V-TAPOUT-/blob/main/images/Report%20Timing%20with%20Capacitance%2C%20Slew%2C%20Input%20Pins%2C%20and%20Fanout%20week%203.png.png)                     | Show net capacitance per stage              |
| `report_checks -fields [list capacitance slew input_pins fanout]` | Add slew/fanout data                        |
| `report_power`![](https://github.com/thaaroonesaec24-crypto/Week-3-RISC-V-TAPOUT-/blob/main/images/report%20power%20week%203.png)                                                   | Display internal, switching & leakage power |
| `report_pulse_width_checks` ![](https://github.com/thaaroonesaec24-crypto/Week-3-RISC-V-TAPOUT-/blob/main/images/report%20pulse%20width%20week%203.png)                                      | Verify min pulse width on clocks            |
| `report_units` ![](https://github.com/thaaroonesaec24-crypto/Week-3-RISC-V-TAPOUT-/blob/main/images/report%20unit%20week%203.png)                                                   | Show unit definitions (ns, fF, mA, nW…)     |

---

##  TCL Script Automation

**File:** `min_max_delays.tcl`

```
read_liberty -max /data/VLSI/VSDBabySoC/OpenSTA/examples/nangate45_slow.lib.gz
read_liberty -min /data/VLSI/VSDBabySoC/OpenSTA/examples/nangate45_fast.lib.gz
read_verilog /data/VLSI/VSDBabySoC/OpenSTA/examples/example1.v
link_design top
create_clock -name clk -period 10 {clk1 clk2 clk3}
set_input_delay -clock clk 0 {in1 in2}
report_checks -path_delay min_max
```

| Command                                                                          | Purpose                                        |
| -------------------------------------------------------------------------------- | ---------------------------------------------- |
| `read_liberty -max /data/VLSI/VSDBabySoC/OpenSTA/examples/nangate45_slow.lib.gz` | Load slow-corner Liberty file (setup analysis) |
| `read_liberty -min /data/VLSI/VSDBabySoC/OpenSTA/examples/nangate45_fast.lib.gz` | Load fast-corner Liberty file (hold analysis)  |
| `read_verilog /data/VLSI/VSDBabySoC/OpenSTA/examples/example1.v`                 | Load the Verilog netlist                       |
| `link_design top`                                                                | Link the top-level design                      |
| `create_clock -name clk -period 10 {clk1 clk2 clk3}`                             | Define a 10 ns clock on specified inputs       |
| `set_input_delay -clock clk 0 {in1 in2}`                                         | Apply 0 ns input delay to input ports          |
| `report_checks -path_delay min_max`                                              | Generate combined setup and hold timing report |

**Run via Docker:**

```
bash docker run -it -v /home/vboxuser:/data opensta /data/VLSI/VSDBabySoC/OpenSTA/examples/timing_libs/examples/BabySoC/sta_across_pvt.tcl
```

---

##  VSDBabySoC Timing Analysis

Create two directories — timing_libs and BabySoC — within the examples folder, and populate them with the required files.

| Folder                  | Content                                                              | Description               |
| ----------------------- | -------------------------------------------------------------------- | ------------------------- |
| `examples/timing_libs/` | `avsddac.lib`, `avsdpll.lib`, `sky130_fd_sc_hd__tt_025C_1v80.lib`    | Liberty files             |
| `examples/BabySoC/`     | `vsdbabysoc.synth.v`, `vsdbabysoc_synthesis.sdc`, `gcd_sky130hd.sdc` | SoC netlist & constraints |

**TCL Script:** `vsdbabysoc_min_max_delays.tcl`
```
read_liberty -min /data/VLSI/VSDBabySoC/OpenSTA/examples/sky130_fd_sc_hd__tt_025C_1v80.lib 
read_liberty -max /data/VLSI/VSDBabySoC/OpenSTA/examples/sky130_fd_sc_hd__tt_025C_1v80.lib
read_liberty -min /data/VLSI/VSDBabySoC/OpenSTA/examples/avsdpll.lib 
read_liberty -max /data/VLSI/VSDBabySoC/OpenSTA/examples/avsdpll.lib
read_liberty -min /data/VLSI/VSDBabySoC/OpenSTA/examples/avsddac.lib 
read_liberty -max /data/VLSI/VSDBabySoC/OpenSTA/examples/avsddac.lib
read_verilog /data/VLSI/VSDBabySoC/OpenSTA/examples/timing_libs/examples/BabySoC/vsdbabysoc_synth.v
link_design vsdbabysoc
read_sdc /data/VLSI/VSDBabySoC/OpenSTA/examples/timing_libs/examples/BabySoC/vsdbabysoc_synthesis.sdc
report_checks -path_delay min_max
```

| Command                                                                                                 | Purpose                                                  |
| ------------------------------------------------------------------------------------------------------- | -------------------------------------------------------- |
| `read_liberty -min /data/VLSI/VSDBabySoC/OpenSTA/examples/sky130_fd_sc_hd__tt_025C_1v80.lib`            | Load standard-cell Liberty file for hold (min) analysis  |
| `read_liberty -max /data/VLSI/VSDBabySoC/OpenSTA/examples/sky130_fd_sc_hd__tt_025C_1v80.lib`            | Load standard-cell Liberty file for setup (max) analysis |
| `read_liberty -min /data/VLSI/VSDBabySoC/OpenSTA/examples/avsdpll.lib`                                  | Load PLL IP Liberty file for hold (min) analysis         |
| `read_liberty -max /data/VLSI/VSDBabySoC/OpenSTA/examples/avsdpll.lib`                                  | Load PLL IP Liberty file for setup (max) analysis        |
| `read_liberty -min /data/VLSI/VSDBabySoC/OpenSTA/examples/avsddac.lib`                                  | Load DAC IP Liberty file for hold (min) analysis         |
| `read_liberty -max /data/VLSI/VSDBabySoC/OpenSTA/examples/avsddac.lib`                                  | Load DAC IP Liberty file for setup (max) analysis        |
| `read_verilog /data/VLSI/VSDBabySoC/OpenSTA/examples/timing_libs/examples/BabySoC/vsdbabysoc_synth.v`   | Load the synthesized VSDBabySoC Verilog netlist          |
| `link_design vsdbabysoc`                                                                                | Link the top-level VSDBabySoC design                     |
| `read_sdc /data/VLSI/VSDBabySoC/OpenSTA/examples/timing_libs/examples/BabySoC/vsdbabysoc_synthesis.sdc` | Load the SDC constraint file for the SoC                 |
| `report_checks -path_delay min_max`                                                                     | Perform setup and hold timing analysis                   |

**Run:**

```bash
bash docker run -it -v /home/vboxuser:/data opensta /data/VLSI/VSDBabySoC/OpenSTA/examples/timing_libs/examples/BabySoC/vsdbabysoc_min_max_delays.tcl
```

---

##  Understanding the Flow

The **VSDBabySoC** timing flow uses OpenSTA in combination with:
1. **Liberty (.lib)** files for standard cells and IPs (DAC, PLL)
2. **Synthesized Verilog (.v)** for gate-level representation
3. **SDC files** for defining timing constraints (clocks, I/O)
4. **TCL scripts** for automating PVT sweeps and analysis

Each analysis step includes:
- Loading of appropriate PVT libraries  
- Netlist linking  
- Constraint application  
- Setup/Hold checks and reporting  

---

##  Verifying and Interpreting Results

| Metric | Description | Ideal Condition |
| ------- | ------------ | ---------------- |
| **WNS (Worst Negative Slack)** | Indicates the worst setup violation | ≥ 0 ns |
| **TNS (Total Negative Slack)** | Sum of all setup violations | 0 ns |
| **Hold Slack** | Indicates timing margin between data and clock | ≥ 0 ns |
| **Capacitance / Slew / Fanout** | Electrical characteristics of each path | Within limits defined by .lib |

**Example Interpretation:**
- If `WNS = -0.45ns → Setup violation exists`
- If `Hold Slack = +0.08ns → Hold margin safe`
- If `TNS = 0 → Timing closed successfully`

---

## ⚠️ Common Error & Fix

| Error Message                         | Cause                                 | Fix                                  |
| ------------------------------------- | ------------------------------------- | ------------------------------------ |
| `syntax error line 54 in avsdpll.lib` | `//` comment not supported in Liberty | Replace with `/* … */` block comment |
| `default_fanout_load is 0.0`          | Benign warning                        | Can ignore                           |
| `library already exists`              | Duplicate read_liberty                | Remove redundant call                |


There are a total of three lines containing syntax errors.
---

##  PVT Corner Analysis

| Corner Type              | Examples                                      | Timing Focus       |
| ------------------------ | --------------------------------------------- | ------------------ |
| **Setup-critical (Max)** | `ss_LowTemp_LowVolt`, `ss_HighTemp_LowVolt`   | Slow paths → setup |
| **Hold-critical (Min)**  | `ff_LowTemp_HighVolt`, `ff_HighTemp_HighVolt` | Fast paths → hold  |

**Script:** `sta_across_pvt.tcl`

| Command                   | Description             |
| ------------------------- | ----------------------- |
| `report_worst_slack -max` | Worst setup slack (WNS) |
| `report_worst_slack -min` | Worst hold slack        |
| `report_tns`              | Total negative slack    |
| `report_wns`              | Worst negative slack    |

**TCL Script:** `sta_across_pvt.tcl`
```
# List of Liberty files for different PVT corners
set list_of_lib_files {
    "sky130_fd_sc_hd__tt_025C_1v80.lib"
    "sky130_fd_sc_hd__ff_100C_1v65.lib"
    "sky130_fd_sc_hd__ff_100C_1v95.lib"
    "sky130_fd_sc_hd__ff_n40C_1v56.lib"
    "sky130_fd_sc_hd__ff_n40C_1v65.lib"
    "sky130_fd_sc_hd__ff_n40C_1v76.lib"
    "sky130_fd_sc_hd__ss_100C_1v40.lib"
    "sky130_fd_sc_hd__ss_100C_1v60.lib"
    "sky130_fd_sc_hd__ss_n40C_1v28.lib"
    "sky130_fd_sc_hd__ss_n40C_1v35.lib"
    "sky130_fd_sc_hd__ss_n40C_1v40.lib"
    "sky130_fd_sc_hd__ss_n40C_1v44.lib"
    "sky130_fd_sc_hd__ss_n40C_1v76.lib"
}

# Read common timing libraries
read_liberty /data/VLSI/VSDBabySoC/OpenSTA/examples/timing_libs/avsdpll.lib
read_liberty /data/VLSI/VSDBabySoC/OpenSTA/examples/timing_libs/avsddac.lib

foreach lib_file $list_of_lib_files {

    read_liberty /data/VLSI/VSDBabySoC/OpenSTA/examples/timing_libs/examples/BabySoC/skywater-pdk-libs-sky130_fd_sc_hd/timing/$lib_file
    read_verilog /data/VLSI/VSDBabySoC/OpenSTA/examples/timing_libs/examples/BabySoC/vsdbabysoc_synth.v
    link_design vsdbabysoc
    current_design
    read_sdc /data/VLSI/VSDBabySoC/OpenSTA/examples/timing_libs/examples/BabySoC/vsdbabysoc_synthesis.sdc
    check_setup -verbose

    report_checks -path_delay min_max -fields {nets cap slew input_pins fanout} -digits 4 \
        > /data/VLSI/VSDBabySoC/OpenSTA/examples/timing_libs/examples/BabySoC/STA_OUTPUT/min_max_$lib_file.txt

    exec echo "$lib_file" >> /data/VLSI/VSDBabySoC/OpenSTA/examples/timing_libs/examples/BabySoC/STA_OUTPUT/sta_worst_max_slack.txt
    report_worst_slack -max -digits 4 >> /data/VLSI/VSDBabySoC/OpenSTA/examples/timing_libs/examples/BabySoC/STA_OUTPUT/sta_worst_max_slack.txt

    exec echo "$lib_file" >> /data/VLSI/VSDBabySoC/OpenSTA/examples/timing_libs/examples/BabySoC/STA_OUTPUT/sta_worst_min_slack.txt
    report_worst_slack -min -digits 4 >> /data/VLSI/VSDBabySoC/OpenSTA/examples/timing_libs/examples/BabySoC/STA_OUTPUT/sta_worst_min_slack.txt

    exec echo "$lib_file" >> /data/VLSI/VSDBabySoC/OpenSTA/examples/timing_libs/examples/BabySoC/STA_OUTPUT/sta_tns.txt
    report_tns -digits 4 >> /data/VLSI/VSDBabySoC/OpenSTA/examples/timing_libs/examples/BabySoC/STA_OUTPUT/sta_tns.txt

    exec echo "$lib_file" >> /data/VLSI/VSDBabySoC/OpenSTA/examples/timing_libs/examples/BabySoC/STA_OUTPUT/sta_wns.txt
    report_wns -digits 4 >> /data/VLSI/VSDBabySoC/OpenSTA/examples/timing_libs/examples/BabySoC/STA_OUTPUT/sta_wns.txt

}

# Remember to add set_input_delay and set_output_delay commands in your SDC file for all I/O pins
# to avoid warnings about missing input/output delays.
```

| Command / Block                                                                                                                | Purpose                                                                                                                                         |
| ------------------------------------------------------------------------------------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------- |
| `set list_of_lib_files { ... }`                                                                                                | Defines a list of multiple **Liberty (.lib)** files representing different **PVT corners** (Process, Voltage, Temperature) for timing analysis. |
| `read_liberty /data/VLSI/VSDBabySoC/OpenSTA/examples/timing_libs/avsdpll.lib`                                                  | Loads the **PLL IP Liberty file** used across all corners.                                                                                      |
| `read_liberty /data/VLSI/VSDBabySoC/OpenSTA/examples/timing_libs/avsddac.lib`                                                  | Loads the **DAC IP Liberty file** used across all corners.                                                                                      |
| `foreach lib_file $list_of_lib_files { ... }`                                                                                  | Iterates over each Liberty file in the list to perform analysis for every PVT corner.                                                           |
| `read_liberty /data/VLSI/.../skywater-pdk-libs-sky130_fd_sc_hd/timing/$lib_file`                                               | Reads the corresponding **standard-cell Liberty file** for the current PVT corner.                                                              |
| `read_verilog /data/VLSI/.../vsdbabysoc_synth.v`                                                                               | Loads the **synthesized VSDBabySoC Verilog netlist**.                                                                                           |
| `link_design vsdbabysoc`                                                                                                       | Links the design hierarchy with the loaded libraries.                                                                                           |
| `current_design`                                                                                                               | Sets **vsdbabysoc** as the current active design for analysis.                                                                                  |
| `read_sdc /data/VLSI/.../vsdbabysoc_synthesis.sdc`                                                                             | Loads the **SDC (Synopsys Design Constraints)** file containing clock and I/O timing constraints.                                               |
| `check_setup -verbose`                                                                                                         | Performs a **setup consistency check** to ensure design constraints and libraries are correctly loaded.                                         |
| `report_checks -path_delay min_max -fields {nets cap slew input_pins fanout} -digits 4 > .../STA_OUTPUT/min_max_$lib_file.txt` | Generates a **detailed setup and hold timing report** including capacitance, slew, and fanout data for the current corner.                      |
| `exec echo "$lib_file" >> sta_worst_max_slack.txt` <br> `report_worst_slack -max -digits 4 >> sta_worst_max_slack.txt`         | Appends the **worst setup slack (WNS)** for the current corner to a summary file.                                                               |
| `exec echo "$lib_file" >> sta_worst_min_slack.txt` <br> `report_worst_slack -min -digits 4 >> sta_worst_min_slack.txt`         | Appends the **worst hold slack (WHS)** for the current corner to a summary file.                                                                |
| `exec echo "$lib_file" >> sta_tns.txt` <br> `report_tns -digits 4 >> sta_tns.txt`                                              | Records the **Total Negative Slack (TNS)** for the current corner.                                                                              |
| `exec echo "$lib_file" >> sta_wns.txt` <br> `report_wns -digits 4 >> sta_wns.txt`                                              | Records the **Worst Negative Slack (WNS)** across all paths for the current corner.                                                             |
| `}`                                                                                                                            | Ends the `foreach` loop after all PVT corners are analyzed.                                                                                     |
| `# Remember to add set_input_delay and set_output_delay ...`                                                                   | Reminder to define I/O delays in the SDC file to avoid timing constraint warnings.                                                              |

**Run:**
```bash
bash docker run -it -v /home/vboxuser:/data opensta /data/VLSI/VSDBabySoC/OpenSTA/examples/timing_libs/examples/BabySoC/sta_across_pvt.tcl
```

---

##  Output Reports

| File Name                 | Description                  |
| ------------------------- | ---------------------------- |
| `min_max_<lib>.txt`       | Detailed timing per corner   |
| `sta_worst_max_slack.txt` | Worst setup slack summary    |
| `sta_worst_min_slack.txt` | Worst hold slack summary     |
| `sta_tns.txt`             | Total negative slack summary |
| `sta_wns.txt`             | Worst negative slack summary |

---

![](https://github.com/thaaroonesaec24-crypto/Week-3-RISC-V-TAPOUT-/blob/main/images/Screenshot%202025-10-11%20102223.png)

**Timing Summary**

![](https://github.com/thaaroonesaec24-crypto/Week-3-RISC-V-TAPOUT-/blob/main/images/timing%20summary%20week%203.png)

#### 1. sta_tns.txt timing graph

![](https://github.com/thaaroonesaec24-crypto/Week-3-RISC-V-TAPOUT-/blob/main/images/sta_tns%20week%203.png)

#### 2. sta_wns.tex timing graph

![](https://github.com/thaaroonesaec24-crypto/Week-3-RISC-V-TAPOUT-/blob/main/images/sta_wns%20week%203.png)

#### 3. sta_worst_max_slac.txt timing graph

![](https://github.com/thaaroonesaec24-crypto/Week-3-RISC-V-TAPOUT-/blob/main/images/sta_worst_max_slack%20week%203.png)

#### 4. sta_worst_min_slac.txt timing graph

![](https://github.com/thaaroonesaec24-crypto/Week-3-RISC-V-TAPOUT-/blob/main/images/sta_worst_min_slack%20week%203.png)
