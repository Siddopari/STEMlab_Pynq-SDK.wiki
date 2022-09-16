# Inspiration behind this fork
This particular repo. will aim to provide VIVADO and SDK-based solutions, initially fully following the PYNQ-based method of execution.

## The motivation behind the Main Repository by Dr. Pau Gómez
I discovered my passion for FPGAs during my PhD in (quantum) physics. The first months were quite challenging,where learning VHDL/Verilog, understanding the chipset architecture and using the vast Xilinx/Intel toolchain involved a steep initial learning curve and a significant amount of frustration. In fact, one of the biggest limitation was the lack of simple programming examples and hands-on tutorials. But once these hurdles were overcome, I became capable of designing my own signal generation/acquisition systems and I replaced multiple of the old [OP-27](https://www.analog.com/media/en/technical-documentation/data-sheets/op27.pdf) circuits with an FPGA running a few lines of code.

## About these notes
The intention is to speed up the initial learning curve by providing working examples that incrementally incorporate new FPGA programming concepts. The hardware and software platforms I use for this are:

* **[Redpitaya STEMlab 125-14]**(https://www.redpitaya.com/Catalog/p20/stemlab-125-14-starter-kit?cat=c105): development board around the Xilinx Zynq-7010 SoC, which combines an ARM processor and an FPGA. The board includes digital IOs and 14-bit ADCs/DACs that operate at 125MSa/s.

* **[Xilinx Vivado WebPACK]**(https://www.xilinx.com/products/design-tools/vivado.html): free version of this very complete FPGA design tool.

* **[PYNQ](http://www.pynq.io/)**: Python environment to control FPGA designs and stream data into/out of them. It is based on Jupyter Notebooks that are executed on the ARM processor of the Zynq SoC.
