# Preparation #
You will need an SD card and [Raspberry Pi Imager](https://www.raspberrypi.com/software/). Run the imager and find MainsailOS. This will be under "Other specific-purpose OS" -> "3D Printing". The usual recommendation is to use the 32bit version, but we will use the 64bit version due to some compatibility issues with some dependencies of [linear_movement_analysis](https://github.com/worksasintended/klipper_linear_movement_analysis). When you've picked the OS, click CHOOSE STORAGE to select the drive you're installing on. 

Before clicking WRITE, click the gear icon and verify your settings. Here you'll want to make sure ssh and wifi enabled, as well as update the hostname. You can connect to the printer via <hostname>.local. The files in this repo also assume your system username is "pi", so ensure that's the case and give it a good password as well. Once everything is checked over, click SAVE then click WRITE.

It will ask you to confirm, and when you do the writing process will take quite a while. When it's done, safely remove the SD card and insert it into the Pi.

# Initial boot #
Make sure all peripheral devices are plugged in, including the printer MCU, webcams, network cables, etc. Then turn on the device and let it boot up. The first start of MainsailOS will take some time to expand your file system. The larger the SD card, the longer the first start-up process will take.

On a Raspberry Pi, the green LED indicates SD card activity. As soon as it only flashes occasionally, the process should be completed which may take up to 5 minutes. When this process is done, you can navigate to <hostname>.local or the default http://mainsailos.local/ if you didn't change the hostname.

# Update #
Navigate to the Machine section and run a check for updates on the Update Manager. It will initially look broken, but this is normal for a first boot. When the check is complete, click UPDATE ALL COMPONENTS. During this the printer will reboot and when finished we can go on to [Configuration].