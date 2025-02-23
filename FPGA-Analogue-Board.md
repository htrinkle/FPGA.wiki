# Analogue Acquisition Board

<img src="https://github.com/htrinkle/FPGA/raw/main/images/FPGA_Analog_Board_3d.jpg" alt="isolated" width="200"/>

## Motivation

The FPGA Analog Board is a testbed for exploring analogue signal processing.  There are affordable commercially available alternatives such as the Analog Devices ADLM2000 and Digilent Analog Discovery series, but where is the fun in that?  

The main differentiator of this board over commercial offerings is that it is modular, allowing different purpose-built analog front end designs to be developed and tested.

## Application Ideas

|------------------ -------|--------------------------------------------------------------------------------------------|
| Application              | Discussion                                                                                 |
|--------------------------|--------------------------------------------------------------------------------------------|
| DSO + Function Generator | Mainly for learning and testing things out.  There are plenty of better options available. | 
|--------------------------|--------------------------------------------------------------------------------------------|
| Bode Analyser            | Useful for PSU SMPS control loop analysis                                                  |
|--------------------------|--------------------------------------------------------------------------------------------|
| Impedance Analyser       | Especially allowing impedance to be analysed at various frequencies up to at least 2MHz    |
|--------------------------|--------------------------------------------------------------------------------------------|
| Software defined radio   | Why not?  Seems like everyone else has tried to do this.                                   |
|--------------------------|--------------------------------------------------------------------------------------------|

## Design Requirements

- Low cost.  Target ~$100AUD.  Needs to be cheaper than commercial alternatives.  
- Analog bandwidth 20MHz.  This means that board should be able to work up to ~2MHz without significant phase shift or roll-off.
- Reasonably low noise on analog front end.
- Readily available development environments for FPGA and MCU.

## Specifications

- Cyclone 2 EP2C5T144 FPGA
- 24MHz Osc
- 1x AD9288-100 Dual 8 Bit 100 MSPS ADC
- 2x AD9708 8 Bit 100 MSPS DAC
- Wemos ESP32-S2 mini (via socket) 

## User Guide
[[User Guide]]

## Hardware Design
[[Analogue Board Hardware Design]]
