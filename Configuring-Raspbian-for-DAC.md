This section of the documentation describes how to configure the DAC module in the _Raspbian_ operating system. The steps mentioned below are tested on _Raspberry Pi 3 Model B+_ with _Raspbian Buster_ (_2019-07-10_) release.

Before continuing these steps make sure that the **J1** port is connected to Raspberry Pi and the DAC module is powered on. The connection layout for _Raspberry Pi_ is illustrated and described in the [Connectivity](https://github.com/dilshan/max2-audio-dac/wiki/Connectivity#j1-i2s-input-header) page of this documentation.

1. Clone or download all three files at [max2-audio-dac/RPi3-driver/](https://github.com/dilshan/max2-audio-dac/tree/master/RPi3-driver) directory.
2. Copy both "_max3-dac-overlay.dtbo_" and "_max3-dac-overlay.dts_" into home directory of Raspberry Pi (_/home/pi_).
3. To update the "_max3-dac-overlay.dtbo_" file, issue the following command:

`dtc -@ -H epapr -O dtb -o max3-dac-overlay.dtbo -Wno-unit_address_vs_reg max3-dac-overlay.dts`

4. Copy updated "_max3-dac-overlay.dtbo_" file into "_/boot/overlays/_" directory with following command:

`sudo cp ./max3-dac-overlay.dtbo /boot/overlays/`

5. Open "_/boot/config.txt_" file using preferred text file editor and add the following line to the bottom of the file:

`dtoverlay=max3-dac-overlay`

6. To disable the Raspberry Pi's built-in audio devices create "_alsa-blacklist.conf_" file in "_/etc/modprobe.d_" directory with the following entry:

`blacklist snd_bcm2835`

7. To control the output volume, create [_ALSA softvol_](https://alsa.opensrc.org/How_to_use_softvol_to_control_the_master_volume) device configuration in the home directory (_/home/pi_) with the filename "_.asoundrc_" and copy all the contents of "[_asound.conf_](https://github.com/dilshan/max2-audio-dac/blob/master/RPi3-driver/asound.conf)" into that file.

![softvol configuration file](https://raw.githubusercontent.com/wiki/dilshan/max2-audio-dac/rpi-asoundrc.jpg)

8. After the above changes restart the Raspberry Pi. In next boot, the DAC is listed at the audio section as below:

![MAX2 entry in Raspbian desktop](https://raw.githubusercontent.com/wiki/dilshan/max2-audio-dac/raspi-audio-devices-1.jpg)

9. You can also check the device availability with the following command:

`aplay -l`

![APLAY device list result](https://raw.githubusercontent.com/wiki/dilshan/max2-audio-dac/raspi-audio-devices-2.jpg)

Now DAC board is identified by the system and ready to use. To test the output use _speaker-test_ with following parameters:

`speaker-test -c2`

To test the specific frequency use following parameters with _speaker-test_:

`speaker-test -c2 -t sine -X -f 500`

In the above command specify the required frequency into _-f_ option.

To play an audio stream or MP3 clip uses _mpg123_ or any [ALSA driver compatible application](https://www.alsa-project.org/wiki/Applications).