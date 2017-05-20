# Generating DSA Files

After completing your hardware platform design and generating a valid bitstream using the Vivado Design Suite, you are ready to create a Device Support Archive (DSA) file for use with the SDAccel Development Environment. A DSA is a single-file capture of the hardware platform, to be handed off by the platform developer for use with the SDAccel Environment.

_**These properties are not saved in the Vivado project so they must be set**_
_**each time a DSA is created. You can create a TCL script to run prior to creating the DSA.**_

The following three properties are required by the write_dsa Tcl command, and must be defined
prior to generating a DSA. If these properties are not found, the write_dsa command will issue an
error and stop. 
The values shown are example values.
> 1. set_property dsa.vendor "xilinx" [current_project]
> 2. set_property dsa.name "1ddr" [current_project]
> 3. set_property dsa.boardId "adm-board" [current_project]