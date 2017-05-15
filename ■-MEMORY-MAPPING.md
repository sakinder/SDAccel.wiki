# Memory mapping
## Host memory: attached to the host only 
* Memory accessed by kernels needs to be moved by openCLAPI 
## Constant and global memory 
* Typically placed into external SDRAM connected to FPGA 
* But can also be mapped to on-chip BlockRAM 
## Local memory 
* CU-local mapped on chip, in registers or BlockRAM 
## Private memory 
* Work-item-private mapped on chip, in registers or BlockRAM 
* Select carefully for the right size/latency/bandwidth trade-off 