
This page will walk you through setting up your Android development environment. For details about how the app is designed, see [[Client Application]].

## Prerequisites

* JDK 7
  * If `java -version` does not report a version >= 1.7, install JDK 7 (available from [Oracle](http://www.oracle.com/technetwork/java/javase/downloads/jdk7-downloads-1880260.html))
* Apache Maven
  * Visit https://maven.apache.org/download.cgi and download the latest **Binary zip archive**.
  * Unzip the archive in your home directory, producing e.g. `$HOME/apache-maven-3.3.3`
  * Add `$HOME/apache-maven-3.3.3/bin` to your PATH.
* IntelliJ IDEA
  * Visit https://www.jetbrains.com/idea/download/ and download the Community Edition.
  * Follow the [setup instructions](https://www.jetbrains.com/idea/help/basics-and-installation.html#d1847332e131).

## Setting up the project in IntelliJ

1. Get the Buendia client source code: `git clone --recursive https://github.com/projectbuendia/client`
2. Launch Android Studio and click "Open an existing Android Studio project".
3. Navigate to the root directory of your `client` repo and click "Choose".
4. Wait a few minutes while Android Studio attempts to build the project for the first time.
5. It's normal to get errors about missing parts of the SDK (e.g. "Error: failed to find target android-21", "Error: failed to find Build Tools revision 19.1.0").  In each case just click the suggested resolution to install the necessary SDK component (e.g. "Install missing platform(s) and sync project", "Install Build Tools 19.1.0 and sync project") until the build finishes without errors.

## Hardware

In the field, we use [Sony Xperia Z2](http://www.sonymobile.com/gb/products/tablets/xperia-z2-tablet/) tablets. These are a good choice because they are waterproof, have a great screen, and have a reasonably-new version of Android.

For development we recommend you at least use a 10" tablet. The Sony tablet mentioned above would be ideal, but you could try another device or emulator (e.g. a Nexus 9 or Nexus 10) with a sufficient resolution (the app is designed for 1920x1200).