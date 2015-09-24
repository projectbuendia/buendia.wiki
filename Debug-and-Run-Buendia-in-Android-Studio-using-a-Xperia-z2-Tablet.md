In order to Debug and Run Buendia in Android Studio using a Xperia Z2 Tablet, you need to follow a few steps:
(from - https://developer.android.com/tools/device.html)

1. Enable USB debugging on your device, it's in the Developer Options. 

    Reminder: In Android 4.2 and above, Developer Options is hidden, follow the link to learn how to find it
    http://www.androidpolice.com/2012/11/13/reminder-tip-developer-options-are-hidden-in-android-4-2-heres-how-to-find-them/

    Tip: it's also handy to enable "Power Button Bug Report" so you have an option to generate a bug report in the menu you get when holding down the power button.

2. Set up your system to detect your device.

    If you're developing on Windows, you need to install a USB driver for adb. For an installation guide and links to OEM drivers, see: https://developer.android.com/tools/extras/oem-usb.html.
    
    If you're developing on Mac OS X, it just works. Skip this step.
    
    If you're developing on Ubuntu Linux, you need to add a udev rules file that contains a USB configuration for each type of device you want to use for development. In the rules file, each device manufacturer is identified by a unique vendor ID. Sony VendorId: 054c

    To set up device detection on Ubuntu Linux:
    Log in as root and create this file: 
    /etc/udev/rules.d/51-android.rules.

    Using a text editor, add the following line and save the file:
    SUBSYSTEM=="usb", ATTR{idVendor}=="054c", MODE="0666", GROUP="plugdev"

    then execute:
    chmod a+r /etc/udev/rules.d/51-android.rules

3. Open Android Studio and the client project

4. Verify under the android tab that your device is connected

5. Under Run/Debug Configurations, select Target device>USB Device 

6. Run or debug the app in Android Studio and see the result in the tablet

**Note:** it's also possible to debug and run Buendia using other Android devices; see [Faking Tablet Resolution on Non Tablet Devices](https://github.com/projectbuendia/buendia/wiki/Faking-Tablet-Resolution-on-Non-Tablet-Devices) for instructions on how to make the screen resolution and DPI the same.