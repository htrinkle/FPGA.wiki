# Analog Board

[[FPGA Analogue Board]]

# Hardware Design

## FPGA Selection

The Altera/Intel Cyclone 2 EP2C5T144 was selected as it was cheaply available and had sufficient block-RAM for implementing analog acquisition buffers and DDS waveform tables.  The EP2C5T144 has 4K LUTs which is ample for the intended use-case.  It also comes in a hand-solderable TQFP package.  

The main down-side of the EP2C5T144 is that it is now an old FPGA and vendor tool support requires use of legacy toolchains.  At this stage there is no open-source FPGA toolchain for this device.

Possible cost-effective alternatives for future developments are the Lattic ICE40 or Gowin LittleBee series of devices. 