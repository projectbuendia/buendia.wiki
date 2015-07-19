This page will walk you through setting up your Android development environment. For details about how the app is designed, see [[Client Application]].

## Prerequisites

* JDK 7
  * If `java -version` does not report a version >= 1.7, install JDK 7 (available from [Oracle](http://www.oracle.com/technetwork/java/javase/downloads/jdk7-downloads-1880260.html))
* Android Studio
  * Visit https://developer.android.com/sdk/installing/studio.html and follow the steps to install Android Studio. ...
* Android SDK
  * Visit https://developer.android.com/sdk/installing/index.html?pkg=tools and follow the steps to install the Android SDK.
  * Add the Android SDK tools directory to your $PATH.
* Buendia client source code from GitHub
  * Clone the client repository: `git clone --recursive https://github.com/projectbuendia/client`

## Setting up Android Studio

1. Launch Android Studio and click "Open an existing Android Studio project".
2. Navigate to the root directory of your `client` repo and click "Open".
3. If this is your first time using Android Studio, you'll need to specify the path to the Android SDK.  You'll also need to specify the path to JDK 7. On Mac, this might be `/Library/Java/JavaVirtualMachines/jdk1.7.0_<xx>.jdk/Contents/Home`, where `xx` is the minor JDK version number.
4. Use Android SDK Manager to install all the required SDKs:
  1. Go to Tools > Android > SDK Manager.
  2. Under Extras, select:
    * Android Support Repository
    * Android Support Library
    * Google Repository
  3. Click the "Install packages..." button.
  4. Select "Android SDK License" on the left, select "Accept License", and click "Install".
  5. Wait for installation to complete and close any pending dialogs.

## Hardware

In the field, we use [Sony Xperia Z2](http://www.sonymobile.com/gb/products/tablets/xperia-z2-tablet/) tablets. These are a good choice because they are waterproof, have a great screen, and have a reasonably-new version of Android.

For development we recommend you at least use a 10" tablet. The Sony tablet mentioned above would be ideal, but you could try another device or emulator (e.g. a Nexus 9 or Nexus 10) with a sufficient resolution (the app is designed for 1920x1200).