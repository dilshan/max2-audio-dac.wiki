This section of the documentation describes how to configure the DAC module in the _Raspbian_ operating system. The steps mentioned below are tested on _Raspberry Pi 3 Model B+_ with _Raspbian Buster_ (_2019-07-10_) release.

Before continuing these steps make sure that the **J1** port is connected to Raspberry Pi and the DAC module is powered on. The connection layout for _Raspberry Pi_ is illustrated and described in the [Connectivity](https://github.com/dilshan/max2-audio-dac/wiki/Connectivity#j1-i2s-input-header) page of this documentation.

1. Clone or download all three files at [max2-audio-dac/RPi3-driver/](https://github.com/dilshan/max2-audio-dac/tree/master/RPi3-driver) directory.
2. Copy both "_max3-dac-overlay.dtbo_" and "_max3-dac-overlay.dts_" into home directory of Raspberry Pi (_/home/pi_).
3. To update the "_max3-dac-overlay.dtbo_" file, issue the following command:

`dtc -@ -H epapr -O dtb -o max3-dac-overlay.dtbo -Wno-unit_address_vs_reg max3-dac-overlay.dts`