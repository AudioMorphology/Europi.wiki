Europi uses raspi2fb to mirror the man display (fb0) to the TFT screen (FB1)

    git clone https://github.com/AndrewFromMelbourne/raspi2fb.git
    cd raspi2fb
    mkdir build
    cd build
    cmake ..
    make
    sudo make install
    sudo cp ../raspi2fb@.service /etc/systemd/system/
    sudo systemctl daemon-reload
    sudo systemctl enable raspi2fb@1.service
    sudo systemctl start raspi2fb@1

This should cause raspi2fb to be run as a service automatically, when the Pi is re-booted.
    
Next:

* [Clone and build RayLib](Clone-and-build-RayLib)