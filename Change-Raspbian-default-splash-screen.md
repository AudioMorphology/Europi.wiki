# Change the default splash screen

With Raspbian Jessie from around Nov 2016 onwards, it became possible to change the initial splash screen as the Pi boots.

To replace it with the Europi splash screen, do the following, which makes a backup copy of the default Pixel splash screen, then copies over the Europi splash screen - this is only 320x240 pixels, so it may be a bit small in the default boot mode.

    sudo cp /usr/share/plymouth/themes/pix/splash.png /usr/share/plymouth/themes/pix/splash_backup.png
    sudo cp resources/images/splash_screen.png /usr/share/plymouth/themes/pix/splash.png