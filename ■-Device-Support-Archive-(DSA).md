# Generating DSA Files

After completing your hardware platform design and generating a valid bitstream using the Vivado Design Suite, you are ready to create a Device Support Archive (DSA) file for use with the SDAccel Development Environment. A DSA is a single-file capture of the hardware platform, to be handed off by the platform developer for use with the SDAccel Environment.

_**These properties are not saved in the Vivado project so they must be set**_
_**each time a DSA is created. You can create a TCL script to run prior to creating the DSA.**_

The following three properties are required by the write_dsa Tcl command, and must be defined
prior to generating a DSA. If these properties are not found, the write_dsa command will issue an
error and stop. 
The values shown are example values.
***
> 1. set_property dsa.vendor "xilinx" [current_project]
> 2. set_property dsa.name "1ddr" [current_project]
> 3. set_property dsa.boardId "adm-board" [current_project]
***
The following properties have default values 
but can be defined to specify the DSA file version, 
enable the partial reconfiguration (PR) flow, 
or 
capture the synthesis checkpoint within the DSA.
***
Default value is 0.0

```tcl 
set_property dsa.version "1.0" [current_project]
set_property dsa.uses_pr true [current_project]
set_property dsa.static_synth_checkpoint false [current_project]
```
***
The following properties can be used to set the PCIe Id and Board attributes for the Board section if a
board file is not yet available.
> 
```tcl 
set_property dsa.pcie_id_vendor "0x10ee" [current_project]
set_property dsa.pcie_id_device "0x8038" [current_project]
set_property dsa.pcie_id_subsystem "0x0011" [current_project]
set_property dsa.board_name "alpha-data.com:adm-pcie3-ku3:1.0" [current_project]
set_property dsa.board_interface_type "gen3x8" [current_project]
set_property dsa.board_memories {{ddr3 8GB} {ddr4 16GB} [current_project]
set_property dsa.board_interface_name "PCIe" [current_project]
set_property dsa.board_vendor "alpha-data.com" [current_project]
```
***