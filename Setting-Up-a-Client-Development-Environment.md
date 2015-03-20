This page will walk you through setting up your Android development environment. For details about how the app is designed, see [[Client]].

# Prerequisites

* Android SDK GC
  * Visit https://developer.android.com/sdk/installing/index.html?pkg=tools and follow the steps to install the Android SDK.
  * Add the Android SDK tools directory to your $PATH.
* Android Studio
  * Visit https://developer.android.com/sdk/installing/studio.html and follow the steps to install Android Studio.
* JDK 7 
* Git - Clone the Android Client git repository at https://github.com/ProjectBuendia/client.

# Setting up Android Studio

1. Launch Android Studio and click "Open existing Android Project".
2. Navigate to the root directory of your git repo and click "Open". If this is your first time using Android Studio, you'll need to specify the path to the Android SDK. 
3. Choose your Android SDK folder. If this is your first time using Android Studio, you'll need to specify the path to JDK 7. On Mac, this might be `/Library/Java/JavaVirtualMachines/jdk1.7.0_<xx>.jdk/Contents/Home`, where `xx` is the minor JDK version number.
4. Use Android SDK Manager to install all required SDKs:
  1. Open Android SDK Manager by navigating to the “Help” menu, typing “SDK Manager” into the search box and launching the SDK Manager from the search results.
  2. Select the following from under the Extras node:
    * Android Support Repository
    * Android Support Library
    * Google Play services
    * Google Repository
  3. Click "Install x packages…"
  4. Select "Android SDK License" on the left, select "Accept License", and click "Install".
  5. Wait for installation to complete and close any pending dialogs.

# Hardware

In the field, we use [Sony Xperia Z2](http://www.sonymobile.com/gb/products/tablets/xperia-z2-tablet/) tablets. These are a good choice because they are waterproof, have a great screen, and have a reasonably-new version of Android.

For development we recommend you at least use a 10" tablet. The Sony tablet mentioned above would be ideal, but you could try another device or emulator (e.g. a Nexus 9 or Nexus 10) with a sufficient resolution (the app is designed for 1920x1200).