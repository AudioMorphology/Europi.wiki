
**_This is a work in progress - I will add to it as development progresses_**

# Prerequisites & Dependencies

Note that the steps described below are necessary to get to a position where the Europi software can be installed on a Raspberry Pi. 

## Initial steps

Starting with a new, clean install of Raspbian, perform all the usual steps to get it connected to the Internet, secured etc., I am not going to try and document that process here, as it is better to simply refer to [www.raspberrypi.org](http://raspberrypi.org). Suffice it to say that the minimal steps are:

* sudo apt-get update
* sudo apt-get upgrade
* sudo raspi-config
  * Set Locale
  * Expand File System
  * Enable SPI and I2C
* Sudo apt-get install libopenal1 libopenal-dev automake libtool 

* [Clone, build and install tslib](https://github.com/AudioMorphology/Europi/wiki/Install-and-configure-TSLIB)
* [Clone, build and install RayLib](https://github.com/AudioMorphology/Europi/wiki/Clone-and-build-RayLib)

