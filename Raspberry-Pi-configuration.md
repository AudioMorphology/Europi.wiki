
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

### Note: Raspberry Pi 4 running Debian 10 (Buster)

Linux kernel version 5.4 onwards no longer supports / includes the fbtft_device, which means that the approach detailed below for adding and configuring the TFT Driver will have no effect, and the second framebuffer (fb1) will not be created.

Instead, TFT screens are supported through the use of Device Tree Overlays. See: [Device Trees, Overlays and Parameters](https://github.com/raspberrypi/documentation/blob/master/configuration/device-tree.md)

I intend to document the DTOverlay creation process [here](Device-Tree-Overlays)

## For Raspberry Pi versions 1,2,3 & Pi Zero running Debian 9 or earlier (Raspbian Stretch): 

Load the Frame Buffer TFT driver:

    sudo nano /etc/modules-load.d/modules.conf

add the following 2 lines at the end of the file:

    spi-bcm2835
    fbtft_device

Save and Exit: CTRL+X

Edit the config.txt file to change the default HDMI output to match the aspect ratio of the TFT, and to make sure the SPI and I2C busses are enabled.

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

Add the following lines to the bottom of the file - the first prevents the Pi displaying the 'lightning flash' power warning in the top right of the screen, the second adds the touchscreen overlay and the final line increases the i2c bus speed from the default of 100KHz to 400KHz

    avoid_warnings=1
    dtoverlay=ads7846,penirq=17,speed=1600000,xohms=100
    dtparam=i2c_baudrate=400000

Save and Exit: CTRL+X

Load the TFT drivers at boot time

    sudo nano /etc/modprobe.d/fbtft.conf

In this file, add the following line:

    options fbtft_device custom name=fb_ili9340 buswidth=8 speed=16000000 bgr=1 gpios=reset:27,dc:22 rotate=270

Save and Exit: CTRL+X

If you now reboot the Pi, the TFT drivers should load:

    sudo reboot

Test that the TFT drivers are working by moving the console to the TFT Screen:

    con2fbmap 1 1

And back again:

    con2fbmap 1 0

# Install an IDE

I use Visual Studio Code (VSCode) - there are plenty of other editors around, but I quite like this one.

Full instructions in this Adafruit tutorial:

https://learn.adafruit.com/visual-studio-code-for-the-raspberry-pi/vscode-installation 

Next:

* [Install and Configure tslib](Install-and-configure-TSLIB)

