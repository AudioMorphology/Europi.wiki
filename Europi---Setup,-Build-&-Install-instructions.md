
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

* sudo apt-get update
* sudo apt-get upgrade (this can take some time)

Install some programs we'll need later:

* Sudo apt-get install i2c-tools libopenal1 libopenal-dev automake libtool 

Install the PIGPIO Library:

    wget abyz.co.uk/rpi/pigpio/pigpio.zip
    unzip pigpio.zip
    cd PIGPIO
    make -j4
    sudo make install

Load the Frame Buffer TFT driver:

sudo nano /etc/modules-load.d/modules.conf

add the following 2 lines at the end of the file:

spi-bcm2835
fbtft_device

sudo nano /boot/config.txt

Make sure the following lines are un-commented:
dtparam=i2c_arm=on
dtparam=spi=on

Add the following lines beneath the line that says #framebuffer_height=720

framebuffer_width=1280
framebuffer_height=960
hdmi_group=2
hdmi_mode=32
hdmi_cvt 1280 960 60 1 0 0 0

Add the following lines to the bottom of the file:
avoid_warnings=1
dtoverlay=ads7846,penirq=17,speed=1600000,xohms=100

* [Clone, build and install tslib](Install-and-configure-TSLIB)
* [Clone, build and install RayLib](Clone-and-build-RayLib)

