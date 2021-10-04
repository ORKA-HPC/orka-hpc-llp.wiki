ORKA-HPC LLP
============

ORKA-HPC LLP (Low Level Platform) is a C/C++/TCL based library for running C/C++ Kernels on FPGAs.

### Key features:
- Generating IP from C/C++ Source Code
- Generating Bitstreams for Xilinx and Intel FPGAs
- C-API for Host-FPGA Communication via USB/Ethernet/PCIe

### [Getting Started](Getting-Started)


License information
-------------------

ORKA-HPC LLP is licensed under the Apache 2.0 License.

### Third-party Software

Portions of the code use the following third-party libraries:

- [CmdLine](https://github.com/abolz/CmdLine)
- [TinyXML2](https://github.com/leethomason/tinyxml2)
- [JSON for Modern C++](https://github.com/nlohmann/json)
- [tiny-json](https://github.com/rafagafe/tiny-json)

For convenience we also include copies of PCIe Drivers:
- [Intel FPGA PCIe Driver](https://www.intel.com/content/www/us/en/programmable/documentation/fcx1474252944895.html)
  Published under GPL2
- [Xilinx XDMA Driver](https://github.com/Xilinx/dma_ip_drivers/tree/master/XDMA/linux-kernel)
  Published under BSD, we include a [bugfix](https://github.com/HellmannM/dma_ip_drivers/tree/centos8fix) for CentOS8

