**INCOMPLETE!**

# Setting up a server: Linux

Dump from this Google Doc: https://docs.google.com/document/d/1OpFTpXLBWvnyaCYebZfBO0OxjrPU1JtuvyDhxqr0cYM/edit#heading=h.v10gzaefd94o

In this document we will describe setting up Buendia on Google Compute Engine (GCE). This gives us known base configuration among the many possible linux configurations. 

If you are reasonably familiar with Linux it should be easy to adapt these instructions to your own machine. Or to try it out, just get your own GCE instance.

### Get a GCE instance
TODO

###Install OpenMRS, MySQL and Tomcat
TODO(kpy)

###Install the MVP/CIEL dictionary and Buendia data
TODO(kpy)

###Install the Buendia Module
The Buendia module is what allows the Buendia client app to talk to your OpenMRS database.
Download the latest master buendia module from builds.projectbuendia.org. The link will say something like release 0.3.4 .omod and the file will be called buendia-server-master-0.3.4.omod (about 200kb)

Go to http://host:8081/openmrs/index.htm in a web browser. Log in with the password you set above (probably admin,Admin123).

Click on “Administration”
Click on “Manage Modules” in the Modules section in the top right corner.
First you will need the XForms module.
Click on Add or Upgrade module
In the “Install from Module Repository” section, type in “xform” then hit return. 
 Search might take a little while
Click on “Install” next to the Xforms 4.3.1 module
Next you will need to install the buendia module
Click on the button labeled “Add or upgrade module”
In the Add Module section, click on “Choose file” and choose the omod file you downloaded earlier
Click on Upload

You should now be ready to go.

###Test with an Android device
Take your android device (ideally a Sony Experia Z2 tablet).
In a web browser on the tablet, go to http://builds.projectbuendia.org
Download client master to your device 
Open the APK and install it, accepting the permissions.
Click on settings
Under OpenMRS base URL choose the ip address of your GCE instance, eg http://192.168.56.42:8081/openmrs
Under the openmrs username use whatever you set earlier (probably “admin”)
Under the openmrs password use whatever you set earlier (probably “Admin123”)
The app should now connect and allow you to log in as a Guest User.
Enjoy!
