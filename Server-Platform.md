The server application runs on a platform built on Debian Linux, with some conventions and tools for managing configuration settings, deployment sites, and software updates.

## Sites and device types

The project may be deployed at many sites.  A site is a single facility, such as an Ebola Management Center.  From a software architecture perspective, a site is defined as corresponding to a single database shared among all clients and servers, in which each patient has a unique ID.  Each site is assigned its own unique identifier (e.g. "msf-mg" for the MSF center in Magburaka).

Each site has one **package server**, which is the repository for software packages and provides the packages to all other devices at the site.  The current system has just two types of devices:

* Linux server: a single unit that is both the package server and the application server
* Android tablet: many units, all configured the same

However, the design anticipates the possibility of arbitrarily many device types.  Each device type is defined by the set of software packages that it pulls from the package server and the configuration settings for those packages.

New software releases are delivered to sites on USB sticks.  When a new release is ready, someone at an office can download it from the Internet onto a USB stick, or save an e-mail attachment to a USB stick, or even receive a USB stick delivered by mail.  Upon insertion of the USB stick, the package server copies the relevant files onto its local storage, then serves them to all the other devices that need software updates.

Each device has a unique hostname.  Each device class has an associated device initialization script that performs the initial setup of devices in that class.

* Software is deployed to Android devices using Android packages (.apk).  Android devices consult the update server for new versions of Android packages, fetch them, and install them.

* Software is deployed to Linux devices as Debian packages (.deb).  Linux devices check for and install software updates by periodically running `apt-get install buendia`.



* [[Software Update]]
* [[Software Package Management]]