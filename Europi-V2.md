### Snagging list

* I got the 4th Element of the OPA4130 the wrong way round!!
* Holes for 14-Way screen connector could be slightly larger (can fab house do countersinks?)
* could do with decals around tactile switches to make them more visible
* Holes in front panel for screen mount won't take an M3 screw
* holes for switch side of encoder too small for leads
* I had forgotten that the PCF8574 and PCF8574A actually have two different base addresses (0x20 and 0x38)
* I'd connected the LED outputs of the PCF8574 in reverse order 4,3,2,1 rather then matching the Gate order 1,2,3,4 - easily fixed in software, though a bit annoying.
* Need a jumper to (optionally) power the Pi from the Europi 5v regulator

### Wishlist of features for Europi Version 2

* Per-step CV & Gate probability would be cool

* Move to predominantly surface mount for the majority of components to save space, but also for simplicity and DFM reasons. 0805 or 1206 are my personal preference - I don't like hand soldering 0603 or smaller, as I keep losing them. SOD-123 for Diodes. Also, and this might seem a slightly odd reason - the larger surface mount components actually give you space to route tracks **_between the pads_** (OK, with smaller components, you can route round them more easily, but I quite like routing the odd track between the pads).

* Re-design each channel to have CV, Mod and Gate outputs, rather than just CV + Gate. This seems more flexible, and is more in line with 'traditional' sequencer design. Should be able to fit this configuration onto the Europi front panel, though it will probably mean reducing actually reducing the gate count of the Minions. This doubly makes sense when you consider that there are currently two unused analogue output channels on the DAC8574

* Add Analogue inputs to the Minions? The I2C interconnect bus re-design brings Interrupt capability to the Minions, which makes analogue input more of a reality

* Normalise the Internal clock with the External clock input
This would remove the need for the Int/Ext switch on the front panel, and would also save the clock source switch (PIN 38 GPIO_20) input though might need the output to be buffered.

* Physical re-design around the [2.4" SPI Touchscreen TFTs](http://www.lcdwiki.com/2.4inch_SPI_Module_ILI9341_SKU:MSP2402)
This means moving the front panel cutout & soft buttons to the right to accommodate the connectors on the screen.

* Analogue Input
We've got no way to record analogue inputs, which seems a bit of an omission

* Hardwire LED Backlight to +3v3
At present, PIN 11 (GPIO_17) is used for the TFT Backlight, though rather than tie up a GPIO PIN for this, it can be hard-wired to +3v3. Using a GPIO Pin to control the backlight only really makes sense if it is buffered and PWM'd in order to control brightness. The only issue is whether the driver will get upset if this GPIO is used for other purposes. (Experimentation required)

* IRQ from minions
Particularly from the MIDI Minion, the lack of an in-bound IRQ was a serious omission, meaning that we had to poll for in-bound MIDI Data
This probably also means I should move to an 8-Pin ribbon to connect the Minions, and use GPIO4 on Pin7 for the IRQ. In order to maintain pin-compatibility with the lower pins on the Pi, this would also bring UART TXD out on PIN 8 by changing the UART Clock to 2441406 we can run the TX UART at MIDI Speeds, for a possible MIDI Out, though there's little point in doing this as the MIDI Minion has its own UART.

* Reset Input to Minions
Providing a Reset input to each minion would increase flexibility, enabling that Minions 4 tracks to be reset to step 1

For some reason I'd opted to use GPIOs 4,14 & 15 for the rotary encoder, so I'll need to re-locate GPIOs 4 & 14 so the rotary encoder uses pins 12,14,16 & 18 which are all general purpose GPIO Pins.

This leaves the following unused pins, which could be put to better use:

* PIN 10 (GPIO_15) this is UART RXD, but can also be used as a general purpose I/O pin
* PIN 11 (GPIO_17) Possibly not used if TFT Backlight is hardwired to +3v3 BUT the TFT driver might not like this
* PIN 22 (GPIO_25)
* PIN 27 (Reserved)
* PIN 28 (Reserved)
* PIN 38 (GPIO_20) This becomes available if the Int/Ext switch is removed
* PIN 40 (GPIO_21)

### Minion Version 2

In order to match the move to CV+Mod+Gate outputs, the Minions need to be re-designed around a similar paradigm.

There is enough space on the front panel top accommodate 4 channels each with CV+Mod+Gate. The Gate outputs with accompanyng LEDs won't need to be altered - they can still be driven by the 8-Channel MCP23008, but we will need 8 channels of Analogue output so the DAC8574 will need to be replaced with an 8-Channel equivalent (Eg. MAX5825), and 2 x 4-Channel OpAmps to scale & buffer the outputs.

**_However_** the MAX5825 only has 2 x Address lines, so the I2C bus can only support 4 of them, so 16 Channels. I need to decide whether this is a significant-enough restriction, or whether to stick with the DAC8574 - this is a 4-Channel device, BUT has a 3-Bit address. ie STILL just 16 channels!

### Thoughts on Modulation

Having a MOD output on each channel opens a range of creative possibilities - the MOD output could, for example, be assigned to a free-running LFO, with various different shapes (Ramp, triangle, square, sine).

MOD Output could be set on a per-step basis - similar to the CV outputs, with AD or ADSR profiles. Thinking about it, it would be MUCH better to move the existing AD/ADSR profiles from the CV Channel to the MOD channel!

The MOD Thread would need to be **_per-track_**

MOD could be set to Euclidian patterns to provide rhythmic emphasis

MOD could be set randomly per-step

I quite like the idea of a free-running LFO - this can be launched as a separate thread when the sequencer starts, though we need a mechanism for thread termination, adjusting performance, setting periodicity etc.

### Thoughts on Swing

Swing is an important timing element. The swing implementation in Roger Linn's LM-1 (and MPC etc), is very straightforward (see [Here](Swing)), and should be simple to implement - we just need to pass a swing percentage to the Gate and Mod threads. The threads themselves can decide whether they are odd or even beats, they know the step length (in ticks), so can delay themselves appropriately.
