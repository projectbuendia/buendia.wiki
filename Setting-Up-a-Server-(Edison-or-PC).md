Hi! If you are interested in installing Project Buendia's Ebola medical records tool at a new site, then you are in the right place. This might be in the field or just to try it out. This page will tell you what you need, how to set it up, and design considerations you'll need to think about. First lets look at what you'll need:

  * one or more Android devices
  * a server
  * a local wireless network
  * power for the above
  * some work to configure all the above

First you will need to get all of these: see the [[Requirements]].
Then you will need to set them up.

# Setting it up

## The Server
After setting up the server it all of the following will have been added.

  * A working OpenMRS system
  * The CIEL standard concept dictionary
  * The Project Buendia additions to the standard dictionary
  * The Project Buendia module

Below are instructions for 4 situations you might be in, whether you are doing a field deployment, or just trying it out.

### Standard clean field deployment (Mac onto Edison)
If you are using our standard Edison boards, or a Debian Unix based system you can install all of these using package manager.

You can also get dfu-util from Openmoko Flasher: http://wiki.openmoko.org/wiki/Mac_OS_X#Graphical_Flashing_with_Openmoko_Flasher

  1. Make sure your mac is up to date. You will need the latest Xcode and homebrew to get dfu-util, used for flashing the edison over USB

    a. Install latest Xcode from Apple

    b. Follow the instructions at the bottom of this page for getting homebrew:  <https://communities.intel.com/docs/DOC-23193>

    c. type/run: ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"

    d. brew doctor (to check installation, then fix any errors)

    e. type/run: brew install dfu-util coreutils gnu-getopt gnu-tar

  2. Install HoRNDIS to allow ethernet over USB to your Edison as described here: <https://software.intel.com/en-us/forums/topic/534437>

    a. Download HoRNDIS from <http://joshuawise.com/horndis#available_versions>

    b. Install the package file you just downloaded

    c. Connect your Edison using a data USB cable (plugging and unplugging made my Mac reboot once. This may not be necessary, but got my system working :-( ) 

    d. Open Network preferences on the Mac

    e. Find the device with the yellow dot (in my case it said Edison 3) and set it to DHCP with Manual IP and choose `192.168.2.2`. You should then see the status dot turn green.
  3. Get the latest project buendia server scripts from github

    a. you don't need to get everything, but it doesn't hurt. Strictly speaking you only need the `devices/server` directory

    b. `git clone https://github.com/projectbuendia/buendia.git`

    c. `cd devices/server`
  4. Flash the edison

    a. Connect the edison with two USB cables (make sure they are data cables, not just charging

    b. Connect the console in a new shell window so you can see what it going on `screen /dev/cu.usbserial* 115200` (the filename may start with `cu.` or `tty.` and will end in a serial number). Try the cu one before the tty one.

    c. `./setup {root password} {wifi network with Internet} {site ID}. Eg ./setup password GoogleGuest msf-mg`

#### Test the installation
  
  1. First check you can ping the edison: `ping 192.168.2.15`

  2. See if you can ssh to it, using the root password you just entered `ssh root@192.168.2.15`

  3. The machine should be serving using the wifi network and password in the `buendia-networking` package (not what you used on the command line). Connect to the same Wi-Fi network using a computer. By default this will be the "buendia" network.

  4. In a web browser on you computer go to `192.168.2.15:9000/openmrs`. You should see the OpenMRS login page

#### Troubleshooting

  1. If you get an error: like "Warning: gnu-tar-1.28 already installed, it's just not linked" then try `brew link gnu-tar`

  2. If this fails with "Error: Could not symlink bin/gtar /usr/local/bin is not writable." then do `sudo chown -R $USER:admin /usr/local`

### Trying it out on a computer (Windows)
If you are installing just to try this out, and you are on an existing Mac with no OpenMRS, then you can do the following.

`TODO`

### Trying it out on a computer (Mac)
If you are installing just to try this out, and you are on an existing Mac with no OpenMRS, then you can do the following.

Install a [[standalone OpenMRS instance using the OpenMRS instructions|https://wiki.openmrs.org/display/docs/OpenMRS+Standalone]]. This will put standalone tomcat and MySQL on your computer.

Get the latest database dump from (`TODO where?`).

`TODO`

### Adding Project Buendia compatibility to an existing OpenMRS installation

This is by far the hardest, due to assumptions me make about locations and the OpenMRS Concept dictionary. In order to do this, you should be an experienced OpenMRS Implementer, and familiar with the OpenMRS concept dictionary. Please:
  * do NOT try this on a live system before trying it on a test system
  * BACK UP ALL YOUR DATA FIRST!


`TODO: work out if this is possible, and if so how they do it`
