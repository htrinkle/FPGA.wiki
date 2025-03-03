# Data Sheets 

## Cautions

- The Channel A DAC re-uses the nCEO programming pin.  By default, this pin is assigned for programing and needs to be re-assigned for user IO.  On the assignment->device menu there is a button for "device_and_pin_options" which has a "Dual-Purpose Pins" category, where this assignment can be made.

## FPGA

[EP2C5T144](https://cdrdv2-public.intel.com/654376/cyc2_cii5v1.pdf)

## ADC

[AD9288 ADC](https://www.analog.com/static/imported-files/Data_Sheets/AD9288.pdf)

## DAC

[AD9708 DAC](https://www.analog.com/static/imported-files/Data_Sheets/AD9288.pdf)

## Lolin32 S2 mini (Wemos ESP32-S2 Mini)

[Wemos Product Wiki](https://www.wemos.cc/en/latest/s2/s2_mini.html)

[Schematic](https://www.wemos.cc/en/latest/_static/files/sch_s2_mini_v1.0.0.pdf)

[ESP32-S2 Data Sheet](https://www.espressif.com/sites/default/files/documentation/esp32-s2_datasheet_en.pdf)

# Pin-Out

## Board IO Connectors

<image src="https://github.com/htrinkle/FPGA/blob/main/images/FPGA%20Analog%20Board%20IO%20Headers.jpg">

- Blue-shaded pins are FPGA
- Yellow-shaded pins are ESP32 GPIO

## Clock

- Onboard crystal oscillator: Pin 17

## ADC and DAC Pinout

|       | CLK | D7  | D6  | D5  | D4  | D3  | D2  | D1  | D0  |
|-------|-----|-----|-----|-----|-----|-----|-----|-----|-----|
| DAC-A | 92  | 87  | 86  | 81  | 80  | 79  | 76  | 74  | 73  |
| ADC-A | 122 | 121 | 120 | 119 | 118 | 115 | 114 | 113 | 112 |
| DAC-B | 137 | 136 | 135 | 134 | 133 | 132 | 129 | 126 | 125 |
| ADC-B | 93  | 94  | 96  | 97  | 99  | 100 | 101 | 103 | 104 |

## ESP32-FPGA Communication Pinout

<image src="https://github.com/htrinkle/FPGA/blob/main/images/Lolin%20FPGA.jpg">

SPI Bus - ESP32 as master

|      | FPGA | ESP32 |
|------|------|-------|
| MISO | 57   | 37    |
| MOSI | 53   | 35    |
| SCK  | 55   | 36    |
| CS   | 52   | 34    |

General Purpose Pins

|      | FPGA | ESP32 |
|------|------|-------|
|      | 72   | 11    |
|      | 71   | 10    |
|      | 70   | 12    |
|      | 67   | 13    |
|      | 69   | 14    |
|      | 59   | 39    |
|      | 60   | 40    |
|      | 58   | 38    |
|      | 51   | 33    |
