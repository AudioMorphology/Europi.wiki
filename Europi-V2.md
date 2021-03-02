### Wishlist of features for Europi Version 2

* Normalise the Internal Clock with the external
> This would remove the need for the Int/Ext switch on the front panel, though might need the output to be buffered.

* Physical re-design around the [2.4" SPI Touchscreen TFTs](http://www.lcdwiki.com/2.4inch_SPI_Module_ILI9341_SKU:MSP2402)
> This means moving the front panel cutout & soft buttons to the left

* Analogue Input
> We've got no way to record analogue inputs, which seems a bit of an omission

* IRQ from minions
> Particularly from the MIDI Minion, the lack of an in-bound IRQ was a serious omission, meaning that we had to poll for in-bound MIDI Data
> This probably also means I should move to an 8-Pi ribbon to connect the Minions, and use GPIO4 on Pin7 for the IRQ. In order to maintain pin-compatibility with the lower pins on the Pi, this would also bring UART TXD out on PIN 8 by changing the UART Clock to 2441406 we can run the TX UART at MIDI Speeds, for a possible MIDI Out?!
 