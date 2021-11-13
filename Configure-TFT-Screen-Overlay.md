If you are looking for instructions for the legacy fbtft_driver, they are now [here](Configure-TFT-Screen-(Older-versions-of-Rasbian)).

Europi is designed to use cheap readily-available 2.4" SPI TFT Screens that utilise the ili9341 controller chip, coupled with the ads7846 touch controller.

These screens, which tend to have the designation TJCTM24024-SPI, have a 14-Pin Single in-line connector on one side of the board, and are able to be driven using the default rpi-display overlay.

The screens can run from any voltage between 3v3 and 5v - there is an on-board voltage regulator that generates the 3v3 the ili8341 needs. If you are running them from a 3v3 source, then a solder jumper (J1) can be added to bypass the regulator.

The LED Backlight can either be wired directly to 3v3 for maximum brightness. If running from a GPIO Output it is best to buffer it through a couple of transistors to prevent overloading the GPIOs current-driving capability.

Check you have the overlay available:

    ls /boot/overlays/rpi-display.dtbo

By decompiling this, you can see the actual pin assignments

    dtc -Idtb -Odts /boot/overlays/rpi-display.dtbo | less

### Physical wiring


### Enabling the rpi-display Overlay

    sudo nano /boot/config.txt

_On a Raspberry Pi 4 or 400_, enable the VC4 V3D driver on top of the dispmanx dispplay stack:

    dtoverlay=vc4-fkms-v3d

On all RPi versions scroll down to the bottom of the file, and add the following line beneath the [all] section. Note that the rotate=90 is due to the orientation of the screen within the Europi hardware.

    dtoverlay=rpi-display,rotate=90,swapxy=1

Set the default screen resolution to the same aspect ratio as the TFT screen: 

    framebuffer_width=1200
    framebuffer_height=800
    hdmi_group=2
    hdmi_mode=32
    hdmi_cvt 1200 800 1 0 0 0

Save & Exit from the Nano editor using Ctrl-X then Y

Reboot and check that the MAIN HDMI Screen is mirrored to the TFT Screen.

Next:

* [Install and Configure tslib](Install-and-configure-TSLIB)

