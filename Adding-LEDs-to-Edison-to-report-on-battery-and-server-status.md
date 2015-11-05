First we need to deactivate the Buendia Server to connect to LAN internet.  This is covered in more detail here.

    cd /home/root/debian/usr/share/buendia/site/
    
    echo "NETWORKING_AP=0
    NETWORKING_DHCP_DNS_SERVER=0
    NETWORKING_SSID=MSF_Public
    NETWORKING_PASSWORD=4MSFwifi" > 99-local
    
    reboot

When it comes back up test internet with

    curl icanhazip.com


## GPIO Setup

GPIO connection appears to only work on the Yocto side.  The Debian OS that Buendia operates on sits on top of Yocto and is accessed via a 'chroot jail'.  You can step into Debian with:

    chroot /home/root/debian/ /bin/bash

.. and get back to Yocto with 'exit'.  Yocto comes pre-installed with GPIO libraries, but does require one to be updated.  Yocto's package manager (equivalent of `apt-get`) is opkg, and work's in pretty much the same way.

    opkg opkg update
    opkg install libmraa0


To test GPIO works:

    mkdir /home/root/gpio
    cd /home/root/gpio
    
    echo "import mraa
    import time
    
    # Setup
    x = mraa.Gpio(32)
    x.dir(mraa.DIR_OUT)
    
    # Loop
    while True:
        x.write(1)
        time.sleep(0.5)
        x.write(0)
        time.sleep(0.5)" > blink.py

# connect an LED to your Edison's GPIO Block - high to 'GPIO44', low to 'GND'
# make sure you add a e.g. 1k resistor in series to protect the LED

    python blink.py

You should now be blinking.


## 


