This page describes the functionality of each header in the DAC module PCB. When setting up the connections, always make sure to disconnect power to DAC module PCB.

In the given PCB design, all the header connections start with the letter **J**.

 - [J1 - I2S input header](https://github.com/dilshan/max2-audio-dac/wiki/Connectivity#j1-i2s-input-header)
 - [J2 - JTAG header](https://github.com/dilshan/max2-audio-dac/wiki/Connectivity#j2-jtag-header)
 - [J3 - Audio output](https://github.com/dilshan/max2-audio-dac/wiki/Connectivity#j3-audio-output)
 - [J4 - DC-IN](https://github.com/dilshan/max2-audio-dac/wiki/Connectivity#j4-dc-in)

![PCB connector layout](https://raw.githubusercontent.com/wiki/dilshan/max2-audio-dac/connectors2.svg)

### _J1_: I2S input header

This header is used to establish an _I2S_ connection with the host device/board. The maximum allowed voltage for this port is 3.3V. Applying voltages higher than 3.3V could damage the DAC module.

![I2S header](https://raw.githubusercontent.com/wiki/dilshan/max2-audio-dac/pinheader.svg)

 - **MUTE**: Set this pin to _HIGH_ or _open_ to mute the AF output lines of the DAC module. To get the AF output, set this pin to _LOW_.
 - **BCLK**: I2S bit clock input. 
 - **WCLK**: I2S frame sync (left-right clock) input. 
 - **DATA**: I2S serial data input.
 - **GND**: Ground.

Following diagram illustrates wiring layout for J1 with Raspberry Pi 3 board:

![RPi3 connection with J1](https://raw.githubusercontent.com/wiki/dilshan/max2-audio-dac/rpi-connection_bb2.jpg)

| Name | Raspberry Pi Pin    | DAC J1 header pin |
|------|---------------------|-------------------|
| MUTE | GND (6, 9, 14, 20)  | 1                 |
| BCLK | GPIO18 (12)         | 3                 |
| WCLK | GPIO 19 (35)        | 5                 |
| DATA | GPIO 21 (40)        | 7                 |
| GND  | GND (39, 34, 30)    | 2, 4, 6, 8        |

### _J2_: JTAG header

Port to attach FPGA download cable to the system. For more details refer [Intel FPGA Download Cable II User Guide](https://www.intel.com/content/dam/www/programmable/us/en/pdfs/literature/ug/ug_usb_blstr_II_cable.pdf).

![JTAG header](https://raw.githubusercontent.com/wiki/dilshan/max2-audio-dac/pinheader2.svg)

### _J3_: Audio output

This pin header can use to get the stereo AF output signal from DAC. The layout of this header is compatible with _[MPC audio output specifications](https://www.epanorama.net/documents/pc/cdrom_audio_wire.html)_ (standard _CD-ROM audio output interface_). This connector can directly connect with a headphone or AF power amplifier. 

![AF-OUTPUT](https://raw.githubusercontent.com/wiki/dilshan/max2-audio-dac/pinheader3.svg)

### _J4_: DC-IN

Power supply connector. The recommended supply voltage range for this DAC is 5V to 8V. 