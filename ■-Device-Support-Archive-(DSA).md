# Generating DSA Files

After completing your hardware platform design and generating a valid bitstream using the Vivado Design Suite, you are ready to create a Device Support Archive (DSA) file for use with the SDAccel Development Environment. A DSA is a single-file capture of the hardware platform, to be handed off by the platform developer for use with the SDAccel Environment.

_**These properties are not saved in the Vivado project so they must be set**_
_**each time a DSA is created. You can create a TCL script to run prior to creating the DSA.**_