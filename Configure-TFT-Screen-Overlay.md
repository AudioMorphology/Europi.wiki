If you are looking for instructions for the legacy fbtft_driver, they are now [here](Configure-TFT-Screen-(Older-versions-of-Rasbian)).

Europi is designed to use cheap readily-available 2.4" SPI TFT Screens that utilise the ili9341 controller chip, coupled with the ads7846 touch controller.

These screens are able to be driven using the default rpi-display overlay.

Check you have the overlay available:

    ls /boot/overlays/rpi-display.dtbo

By decompiling this, you can see the actual pin assignments

    dtc -Idtb -Odts /boot/overlays/rpi-display.dtbo | less

### Physical wiring



Next:

* [Install and Configure tslib](Install-and-configure-TSLIB)

