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

### Standard clean field deployment

First [prepare a flash station](https://github.com/projectbuendia/buendia/wiki/Preparing-a-flash-station).  Then:

1. Connect the Edison with two USB cables (make sure they are data cables, not just charging cables).

2. In a new shell window, connect to the console so you can see what is going on:

  ```
  screen /dev/tty.usbserial* 115200`   # on Mac, or
  screen /dev/ttyUSB* 115200`          # on Linux
  ```

3. Open another terminal window.  Clone the Buendia repository:
  ```
  git clone http://github.com/projectbuendia/buendia
  cd devices/server
  ```

4. Start the flash script by typing `./setup {root password} {wifi network with Internet} {site ID}. Eg ./setup password GoogleGuest msf-mg`

5. Follow the instructions in your terminal.  Flashing should be done after about 45 minutes.

#### Final configuration steps

  1. First check that you can ping the Edison: `ping 192.168.2.15`

  2. See if you can ssh to it, using the root password you entered: `ssh -p 9022 root@192.168.2.15`

  3. If you need to set the wifi password or the OpenMRS password, do this now by adding a text file in /usr/share/buendia/site with a higher number than any of the existing files (e.g. `60-passwords`) and put one or both of these lines in the file, filling in your desired password as needed:
```
    NETWORKING_PASSWORD=wifipasswordgoeshere
    SERVER_OPENMRS_PASSWORD=openmrspasswordgoeshere    
```

  4. If you did step 3, run the command `buendia-reconfigure` to apply your password changes.

  5. [Get the latest "client master" .apk file](http://builds.projectbuendia.org/) and copy it to the Edison so that it's available for easy installation on tablets:

```scp -P 9022 client-0.4.apk root@server:/usr/share/buendia/packages/buendia-client-0.4.apk`

#### Test the installation
  
  1. The machine should be serving using the wifi network and password in the `buendia-networking` package (not what you used on the command line). Connect to the same Wi-Fi network using a computer. By default this will be the "buendia" network.

  2. In a web browser on you computer go to `http://server:9000/openmrs`. You should see the OpenMRS login page.

#### Troubleshooting

  1. If you get an error: like "Warning: gnu-tar-1.28 already installed, it's just not linked" then try `brew link gnu-tar`

  2. If this fails with "Error: Could not symlink bin/gtar /usr/local/bin is not writable." then do `sudo chown -R $USER:admin /usr/local`

### Trying it out on a computer (Windows)
See the document [[Setting up a server: Windows|https://docs.google.com/document/d/1A6T0szbydLS2IeA0qD8LjvOq4U4MGBN1UzZ-Xsgs3cs/edit]].

### Trying it out on a computer (Mac)
See the document [[Setting up a server: Mac|https://docs.google.com/document/d/1ji0Z4vImxsuiSjJ8EswVjKW02ZEDXwl_i8nAvRDExJo/edit]].


### Adding Project Buendia compatibility to an existing OpenMRS installation

This is by far the hardest, due to assumptions me make about locations and the OpenMRS Concept dictionary. In order to do this, you should be an experienced OpenMRS Implementer, and familiar with the OpenMRS concept dictionary. Please:
  * do NOT try this on a live system before trying it on a test system
  * BACK UP ALL YOUR DATA FIRST!


`TODO: work out if this is possible, and if so how they do it`