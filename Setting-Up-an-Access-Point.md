The wireless access point used in the Buendia [reference configuration](Reference-Configuration) is the **Ubiquiti NanoStation M2**.

The following instructions describe how to configure the NanoStation M2 for use in the reference configuration.

## Quick Start

1. Factory reset (push the button inside the unit, near where the POE cable goes into the white body of the AP, for 10 seconds or more while power is on)
2. Connect to a computer using an Ethernet cable to the POE box (the LAN port) and configure the resulting wired connection with IP address 192.168.1.21 and netmask 255.255.255.0.
3. Visit http://192.168.1.20/ in a web browser.
    1. Initial login username/password is _ubnt_/_ubnt_.
    1. Set country to "United States"
    1. Select the checkbox to accept the terms of use
    1. Login to AirOS admin portal. ![NanoStation main tab](https://i.imgur.com/mxQZpye.png)
4. Download the [NanoStation M3 configuration](https://raw.githubusercontent.com/projectbuendia/buendia/dev/tools/nanostation-m3.cfg) from the Buendia GitHub repo.
5. Go to the _System_ tab, and click "Upload configuration". Select the `nanostation-m3.cfg` file from your local machine, and upload it to the NanoStation.
6. Confirm the changes in the admin interface.
7. Restart the NanoStation. At this point the NanoStation should be ready to use.

## Full Configuration

Follow these instructions if, for whatever reason, you need to configure a NanoStation M3 completely from scratch.

1. Factory reset and then log into the NanoStation admin portal, as described in Quick Start steps 1-3.
2. Go to the _Wireless_ tab.
    1. Set _Wireless Mode_ to `Access Point`.
    1. Set _SSID_ to `buendia`.
    1. Set _Channel Width_ to `20 MHz`. This is necessary for certain Wi-Fi clients to be able to connect to the NanoStation.
    1. Set _Frequency, MHz_ to `2412` (or some [other reasonable setting](https://en.wikipedia.org/wiki/List_of_WLAN_channels#2.4_GHz_(802.11b/g/n/ax))).
    1. Set _Security_ to `WPA2-AES`.
    1. Set _WPA Preshared Key_ to a good password. The default in `buendia-networking` is `plumpynut`.
    1. Click __Change__ before proceeding.  ![NanoStation wireless tab](https://i.imgur.com/S2q4O91.png)
3. The NanoStation will insist on having its administrator password changed. Enter _ubnt_/_ubnt_ and then pick a new, less obvious administrator password.![NanoStation password change](https://i.imgur.com/fgmyD7k.png)
4. Go to the _Network_ tab.
    1. Set _Network Mode_ to `Router`
5. Under _WAN settings_:
    1. Set _WAN interface_ to `BRIDGE0`.
    1. Set _static IP_ to `192.168.1.20`. This will keep the NanoStation admin page at the original address.
    1. Set _gateway IP_ to `192.168.1.1`
    1. Set _primary DNS_ to `8.8.8.8`
    1. Uncheck _Block Management access_.
6. Under _LAN settings_:
    1. Set _IP address_ to `10.0.0.1`
    1. Set _Netmask_ to `255.255.255.0` (it's probably already there by default)
    1. Enable _DHCP Server_.
    1. Set _DHCP range start_ to `10.0.0.10`.
    1. Set _Primary DNS server_ to `10.0.0.2`. (in the reference configuration, the NUC takes this address statically)
    1. Click __Change__ before proceeding.
    1. At the top of the screen, you will be prompted to apply the changes. Click _Apply_. ![NanoStation network tab](https://i.imgur.com/8z2lL7B.png)
7. Go to the first tab at the top with the Ubiquiti "swoosh" logo.
    1. Disable "AirMAX". This is actually a _must_ for ordinary Wi-Fi clients to connect to the NanoStation.
    1. Click __Change__.
    1. You will be prompted to apply the changes. Click _Apply_. ![NanoStation AirMax tab](https://i.imgur.com/kwNMUWI.png)
8. The NanoStation is ready to go at this point. You can go to the _System_ tab, and download the configuration for use on other devices.