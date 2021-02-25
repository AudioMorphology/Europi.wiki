
**_This is a work in progress - I will add to it as development progresses_**

# Prerequisites & Dependencies

Note that the steps described below are necessary to get to a position where the Europi software can be installed on a Raspberry Pi. 

## Initial steps

Starting with a new, clean install of Raspbian, perform all the usual steps to get it connected to the Internet, secured etc., I am not going to try and document that process here, as it is better to simply refer to [www.raspberrypi.org](http://raspberrypi.org). Suffice it to say that the minimal steps, starting from a new, clean install of Raspbian Jessie are:

* open a terminal and type sudo raspi-config to open the Config utility
* Expand Filesystem
* Select Boot options, and choose Console Autologin (we don't want it booting into X all the time)
* Select Advanced, and enable SPI and I2C
* Finish and Reboot

Make sure the Pi is connected to the Internet, then run:

    sudo apt-get update
    sudo apt-get upgrade (this can take some time)

make sure the Pi is on the latest firmware:

    sudo rpi-update

Note: It will need to be re-booted after the firmware update

Install some programs we'll need later:

    Sudo apt-get install i2c-tools libopenal1 libopenal-dev automake libtool cmake libbsd-dev

Install the Kernel Headers (not included in the Lite version of the OS and, seemingly missing from the full Stretch version too)

    Sudo apt-get install libraspberrypi-dev raspberrypi-kernel-headers

Install the PIGPIO Library:

    wget https://github.com/joan2937/pigpio/archive/master.zip
    unzip master.zip
    cd pigpio-master
    make
    sudo make install    

### Install the TFT screen drive

Versions of Debian/Raspbian built upon Linux kernel version 5.4 onwards no longer supports / includes the fbtft_device driver. Instead, TFT screens are supported through the use of Device Tree Overlays. 

For instruction on installing the Legacy fbtft_driver see [these instructions](Configure-TFT-Screen-(Older-versions-of-Rasbian))

# Install an IDE

I use Visual Studio Code (VSCode) - there are plenty of other editors around, but I quite like this one.

Full instructions in this Adafruit tutorial:

https://learn.adafruit.com/visual-studio-code-for-the-raspberry-pi/vscode-installation 

Next:

* [Istall and Configure the TFT Screen Overlay]

* [Install and Configure tslib](Install-and-configure-TSLIB)

