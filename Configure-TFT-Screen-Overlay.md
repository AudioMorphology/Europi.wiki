If you are looking for instructions for the legacy fbtft_driver, they are now [here](Configure-TFT-Screen-(Older-versions-of-Rasbian)).

Europi is designed to use cheap readily-available 2.4" SPI TFT Screens that utilise the ili9341 controller chip, coupled with the ads7846 touch controller.

These screens, which tend to have the designation TJCTM24024-SPI, have a 14-Pin Single in-line connector on one side of the board, and are able to be driven using the default rpi-display overlay.

Check you have the overlay available:

    ls /boot/overlays/rpi-display.dtbo

By decompiling this, you can see the actual pin assignments

    dtc -Idtb -Odts /boot/overlays/rpi-display.dtbo | less

### Physical wiring


### Enabling the rpi-display Overlay

    sudo nano /boot/config.txt

Scroll down to the bottom of the file, and add the following line beneath the [all] section:

    dtoverlay=rpi_display

Reboot and check that the MAIN HDMI Screen is mirrored to the TFT Screen.

Next:

* [Install and Configure tslib](Install-and-configure-TSLIB)

