Assembling the DAC board is straightforward. As usual, we recommend to solder all SMD components first and after that solder all through-hole type components to the board. 

After assembling the board, adjust both _RV1_ and _RV2_ to **7.5K**. These potentiometers are introducing to eliminate the switching noise of the DAC. Based on our tests, we got optimal results when we set these potentiometers to 7.5K. 

![RV1 and RV2](https://raw.githubusercontent.com/wiki/dilshan/max2-audio-dac/rv1rv2adj.JPG)

As a next step, power on the board with 5V PSU and program the _U1_ CPLD. The programming process is described at the [Intel FPGA Download Cable II User Guide](https://www.intel.com/content/dam/www/programmable/us/en/pdfs/literature/ug/ug_usb_blstr_II_cable.pdf).

After finishing all alignments attach oscilloscope or frequency counter to PIN 12 of _U1_ (EPM240T100C5) and check for 50MHz clock. This clocking signal is essential to run the DAC process. 

If all the above steps are completed, the DAC board is ready to connect with Raspberry Pi. Refer [Connectivity](https://github.com/dilshan/max2-audio-dac/wiki/Connectivity) section of this documentation for more details. 