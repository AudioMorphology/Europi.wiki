RayLib is a graphics library developed by [RaySan5](https://github.com/raysan5/raylib) initially to support his work teaching videogame development.

However, due to its speed and simplicity, it is ideally suited to an application such as this, so the Europi GUI makes extensive use of the 2D Graphics, Touchscreen, Gesture & Text capabilities of RayLib.

Running the following instructions from a Raspberry Pi console will download and build the RayLib libraries

    sudo git clone https://github.com/raysan5/raylib.git
    cd raylib/src
    sudo make PLATFORM=PLATFORM_RPI RPI_CROSS_COMPILE=NO

It will print out a lot of warnings (mainly about unused variables) but, if it builds correctly towards the end of the listing it should say:

libraylib.a generated (static library)!

Next:

* [Clone and build Europi](Clone-and-Build-Europi)