> I came across a post by a GitHub user called **Juj** on the Raspberry Pi forum about an alternative to using the Notro driver, and the FBCopy service.

His alternative is a display driver with an in-built cloning capability, and which can support much higher frame rates - apparently up to 60 fps.

So, this is just a placeholder so that I don't forget where the GitHub repository is. When I get a moment, I'll give this a test and see how it compares to the existing method I am using.

From reading the documentation, it might reduce the current lag between the HDMI and TFT displays, though possibly at the expense of higher CPU utilization which may, in turn, impact the performance of the Sequencer engine.

It also may reduce backward-compatibility with earlier versions of the Raspberry Pi.

Some potential issues are:

* > Currently incompatible with touch-screen displays, because:
> * the fbcp-ili9341 driver drives the SPI GPIO pins directly, so requires SPI to be disabled
> * The ADS7846 touch-screen controller utilises the SPI interface 


Github repository is here:

    https://github.com/juj/fbcp-ili9341 

Website:

    http://clb.demon.fi
