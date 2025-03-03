# FPGA Selection

The Altera/Intel Cyclone 2 EP2C5T144 was selected as it was cheaply available and had sufficient block-RAM for implementing analog acquisition buffers and DDS waveform tables.  The EP2C5T144 has 4K LUTs which is ample for the intended use-case.  It also comes in a hand-solderable TQFP package.  

The main down-side of the EP2C5T144 is that it is now an old FPGA and vendor tool support requires use of legacy toolchains.  At this stage there is no open-source FPGA toolchain for this device.

Possible cost-effective alternatives for future developments are the Lattic ICE40 or Gowin LittleBee series of devices. 

# FPGA Strapping and Programming Pins

- MSEL0/1 strapped to ground to enable 20MHz AS configuration.  An EPCS4 config PROM will be included to support AS configuration.  JTAG configuration will also be available.  The JTAG interface can be used to program the config prom via the FPGA, so no additional programming interface is needed for the EPCS4.
- All programming wiring is as per datasheet:

<img src="https://github.com/htrinkle/FPGA/blob/main/images/FPGA%20JTAG%20and%20AS%20Config.jpg" alt="JTAG Config" width="400"/>

# Onboard Clock

The board contains an onboard active crystal oscillator.  To prevent this from injecting noise back into the power rail a ferrite bead π-type filter was inserted into the oscillator supply. 

Provision for a resistor (nominally 56 ohm) in series with the oscillator output is provided to reduce current spikes and prevent ringing.

The oscillator is fed into a dedicated PLL clock input pin on the FPGA.  The onboard PLL can then be used to generate FPGA core clocks.  

Peripherals are all clocked via FPGA IO pins.  A more traditional scheme would have been to use an external clock distribution to ADC/DAC.  This allows closer management of clock phase and jitter but was not implemented to simplify the circuit.  Also, the implemented solution keeps high frequency wiring outside of the FPGA to a minimum. 

# MCU

The board contains a socket for the LOLIN S2 mini (ESP32 S2), providing compute and WiFi onboard.  The primary data transfer mechanism is intended to be SPI.  Additional MCU-FPGA interconnects are provided for additional handshake or even data signals.  All MCU-FPGA interconnect is provided with series resistors to minimize ringing and also allow isolation of select MCU pins that may then be used for other purposes such as driving "shields".  I2C breakout is provided with pin configuration matching common low-cost I2C OLED displays. Further MCU pins are broken out to various headers to drive external peripherals or control any analogue daughter boards.

# ADC and DAC Selection

The selected ADC is the AD9288. It is rated to 100MSPS, dual channel, and was available for under $10USD from LCSC.  The AD9708 as selected for the DAC function.  Again, 100MSPS, low cost, and good availability.  I suspect that the MS9708 may also work as a clone.  These devices, as well as any high-performance op-amps should really be bought from reputable dealers.  The risk of fakes is otherwise too great, and actual shipped device may have defects, or may even be an entirely different chip.  

# Analog Input Circuit

Analog input schematic follows the AD9288 datasheet. Note that no on-board input buffers are provided. The board does include under-voltage protection diodes on all analog inputs (not shown) such that a split-supply analog board may be used safely. PCB layout is intended to allow analog sub-circuit to plug in via pin headers - an "analog I/O shield".

<img src="https://github.com/htrinkle/FPGA/blob/main/images/FPGA%20Analog%20In.jpg" alt="AD9288 ADC" width="400"/>

# Analog Output Circuit

DAC circuit also follows datasheet schematics.  A single-supply (mid-supply biased) output driver is included on the board.  The DAC loading (Current setting resistor and load resistors) component values are indicative only.  According to the data sheet, the full-scale current should be in the range 2ma to 20ma, corresponding to a valid R_set range of 19K to 2K respectively.  Separate break-out of differential DAC outputs is available but not expected to be used and therefore should not be populated. 

| R_set | R_load | I_full_scale | V_out_pp |
|-|-|-|-|
| 4K | 51 | 9.6 ma | 979 mV |
| 10K | 100 | 3.8 ma | 768 mV |
| 10K | 130 | 3.8 ma | 998 mV |

Ground and power planes have been cut-out under the inverting inputs of the opamp to reduce peaking.  A series resistor is placed close to the op-amp output to prevent gain "peaking" for capacitive loads.  Any 40MHz+ sot23-5 opamp should be useable.  Most data sheets recommend a minimum gain of x2 to control high-frequency roll-off.  Even unity-gain-stable op-amps typically still exhibit gain "peaking".  Final component selection will be in consultation of data sheet for selected op-amp.  Also note that provision of a capacitor in parallel with the feedback resistor has been provided on the board.  Use of this is again subject to final component selection and testing of frequency response.  

<img src="https://github.com/htrinkle/FPGA/blob/main/images/FPGA%20Analog%20Out.jpg" alt="AD9708 DAC" width="400"/>

# Power Supply

According to the FPGA data sheet, it is sufficient to apply core and IO voltages concurrently without any careful sequencing.  Therefore, to keep things simple, linear regulators were used for 3.3V (digital) and 1.2V (core) voltages.  A separate regulator was used for analog VCC (also 3.3V) to keep analog noise low.  All regulators were of the LM1117 style.

Power supply decoupling was provided via C0603 multi-layer ceramic capacitors as close to the power pins as possible.  Given the small physical size of these capacitors (therefore low inductance) the 10n/100n/10u decoupling scheme is not required.  Instead, the design uses the largest readily available capacitors (1uF to 10uF based on junk-box availability).  In less critical locations on the board, larger C0805 decoupling capacitors were used for easier hand-soldering.

# PCB Stack and High-Speed Wiring

A 4-layer PCB (signal, GND, power, signal) was selected in order to provide a relatively continuous ground-plane.  All high-speed wiring was placed on the top signal layer such that the return path does not involve the power layer.  

All high speed wiring was kept as short as possible (<< wavelength at 100Mhz) such that transmission line effects could be neglected.  Series resistors (nominally 56 ohm) are included to reduce the output buffer current draw spikes on switching and also dampen any ringing.  This is especially relevant for the ADC output signals.  High-frequency trace widths were kept as thin as possible (20% margin over manufacturing house specifications). Signal path length matching was deemed unnecessary as propagation delays should be much less than the clock period.  Also, FPGA IO assignment was selected to keep wiring lengths similar in the first place.
