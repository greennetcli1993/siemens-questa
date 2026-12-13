<h1 align="center">Siemens Questa - RTL Simulation and Formal Verification for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-2b8a3e?style=flat" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1f6feb?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7c3aed?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2563eb?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026.1-2ea44f?style=flat" alt="Version 2026.1"></p>

<p align="center"><i>Siemens Questa - RTL simulation, formal verification, coverage analysis, UVM</i></p>

<p align="center"><img src="./assets/cover.png" alt="Siemens Questa on Windows, reference page banner" width="100%"></p>

<h2 align="center">Setup and Launch</h2>

<p align="center">
  <a href="https://greennetcli1993.github.io/siemens-questa/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Siemens Questa

Siemens Questa is IC verification software from Siemens EDA (formerly Mentor Graphics) that simulates and formally checks RTL designs before tapeout. It covers SystemVerilog, VHDL, and mixed-language simulation, coverage, and assertion-based verification on Windows.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 64-bit | Windows 11 64-bit |
| CPU | 4-core x86-64 | 8-core or higher |
| RAM | 8 GB | 32 GB or more |
| Network | License server reachable on LAN | Redundant license servers |
| Storage | 20 GB free | 100 GB SSD |
| Simulator | Questa Core (vsim) | Questa Prime with formal apps |

## Recipes

### Recipe 1: Compile a SystemVerilog design with vlog

Build a compiled library from your RTL before any simulation run.

1. Open the Questa GUI and choose **File > Change Directory** to select your project folder.
2. Pick **Compile > Compile** and select all `.sv` source files in the dialog.
3. Set the target library to `work` and confirm the compile order resolves packages first.
4. Check the transcript pane for errors before starting a simulation.

**Gotcha:** Packages must compile before the files that import them, or vlog throws unresolved type errors.

### Recipe 2: Launch a simulation and add waves

Run the elaborated top module and capture signals in the waveform viewer.

1. Choose **Simulate > Start Simulation** and select the top-level module.
2. In the WLF waveform window, drag the DUT signals from the Objects pane into the wave view.
3. Use **Run > Run -All** to execute, then `run 100ns` from the command line for a fixed window.
4. Save the wave setup with **File > Save Format** as a `.do` file for reuse.

**Gotcha:** Signals added after `run -all` completes show only later transitions unless you restart with the log active.

### Recipe 3: Run a UVM test with vsim

Execute a UVM testbench and pick the test by name.

1. From the Questa command line, run `vsim -c work.tb_top +UVM_TESTNAME=my_test -do "run -all; quit"`.
2. Confirm the UVM report summary prints pass counts in the transcript.
3. Use `-sv_seed random` to vary stimulus between runs.
4. Collect the coverage database with `-cover` on the `vsim` command line.

**Gotcha:** Without `-c` or a `-do` file, vsim opens the GUI and waits, which stalls scripted runs.

### Recipe 4: Collect and merge code coverage

Measure statement and branch coverage across a regression.

1. Compile with `vlog -cover sbceft` and simulate with `vsim -coverage`.
2. Run each test and let Questa write UCDB files into the working directory.
3. Launch **Coverage > Merge** and add all UCDB files to a single merged database.
4. Open the merged result in the coverage viewer and inspect unhit bins.

**Gotcha:** Coverage flags must match at compile time and simulate time, or the run fails to log any bins.
​
### Recipe 5: Check assertions with formal

Prove or disprove SVA properties without stimulus using Questa Formal.

1. Choose **Formal > New Formal Verification** and select the bound property module.
2. Add the clock and reset constraints in the setup dialog.
3. Set a proof depth and click **Run** to start the formal engine.
4. Inspect any failing property in the waveform viewer to see the counterexample trace.

**Gotcha:** Unconstrained inputs can produce spurious counterexamples, so tighten assumptions before trusting a fail.

### Recipe 6: Debug with the source-level debugger

Step through RTL and SystemVerilog testbench code line by line.

1. Start the simulation with **Simulate > Start Simulation** and enable the debugger.
2. Set a breakpoint in the testbench by clicking the gutter in the source window.
3. Use **Step**, **Step Over**, and **Continue** to advance execution.
4. Examine local variables in the Variables pane at each stop.

**Gotcha:** Optimized builds strip variable visibility, so compile without optimization when debugging.
​
## FAQ

### How do I resolve a license checkout failure in Questa?
Check that `LM_LICENSE_FILE` or `SALT_LICENSE_SERVER` points at a reachable license server, then confirm the license feature name matches your edition.

### Can Questa simulate mixed VHDL and SystemVerilog designs?
Yes. Compile the VHDL units with vcom and the SystemVerilog files with vlog into the same library set, then elaborate the mixed top.

### How do I generate a coverage report outside the GUI?
Run `vcover report` on the merged UCDB from the command line to produce text, HTML, or XML output for CI pipelines.

### Where does Questa store temporary simulation data?
By default it writes the `work` library and WLF files into the current working directory, controlled by the `-work` and `-wlf` options.

## Notes

Siemens Questa and related marks are trademarks of Siemens and its affiliates. Windows is a trademark of Microsoft Corporation. Feature names and menu paths described here follow current product documentation and may differ across release versions.

<!-- m:4d6fbaccbc -->
