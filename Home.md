Welcome to the PiFlic wiki!

This wiki explains how to set up bluetooth on a Raspberry Pi so that it can be a base station for Flic.

Source:

[https://github.com/50ButtonsEach/fliclib-linux-dist](https://github.com/50ButtonsEach/fliclib-linux-dist)

Install a clean Raspberry Pi with Debian Jessie.

Then:

     sudo apt-get update

Install several libraries:

     sudo apt-get install libglib2.0-0
     sudo apt-get install libglib2.0-dev
     sudo apt-get install libdbus-1-dev
     sudo apt-get install libudev-dev
     sudo apt-get install automake
     sudo apt-get install lib tool
     sudo apt-get install libical-dev
     sudo apt-get install libreadline-dev

Install the correct version of bluez:

    git clone git://git.kernel.org/pub/scm/bluetooth/bluez.git
    
    cd bluez
    
    git checkout 5.37
    
    ./bootstrap
    
    ./configure --enable-experimental --enable-library
    
    make
    (this will take a long time)
    
    sudo make install

It is possible that ./configure --enable-experimental --enable-library produces an automake error. In that case do the following:

    automake --version

Note down the version of automaker, for instance 1.14.1

Now, go to the appropriate directory (and change the numbering according to the version you found):

    cd /usr/share/automake*

Now copy two files to the bluez directory:

    sudo cp config.guess /home/pi/bluez/config.guess
    sudo cp config.sub /home/pi/blue/config.sub

Now restart the process from:

    ./bootstrap

Download the flic library from here:

[https://github.com/50ButtonsEach/fliclib-linux-dist/releases](https://github.com/50ButtonsEach/fliclib-linux-dist/releases)

And copy the file into the /home/pi directory

Unpack the tar.gz file:

    cd
    tar xf fliclib-linux.tar.gz

