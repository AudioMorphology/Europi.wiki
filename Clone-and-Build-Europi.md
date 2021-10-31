Once all of the preceeding steps have been completed, it is time to clone and build the Europi project.

Clone the repository (MAKE SURE you are not still in the /raylib/src sub-directory! :

    sudo git clone https://github.com/AudioMorphology/Europi.git
    cd Europi

Build it - The build command varies depending on the Target Platform:

For Pi Zero,1,2 & 3

    sudo make PLATFORM=PLATFORM_RPI

For RPi 4 in NATIVE Mode (ie with no desktop running):

    sudo make PLATFORM=PLATFORM_DRM

For RPi 4 running within the default desktop

    sudo make PLATFORM=PLATFORM_DESKTOP GRAPHICS=GRAPHICS_API_OPENGL_21

And finally, Run it:

    sudo ./europi
