
This page will walk you through setting up your Android development environment. For details about how the app is designed, see [[Client Application]].

## Prerequisites

* JDK 7
  * If `java -version` does not report a version >= 1.7, install JDK 7 (available from [Oracle](http://www.oracle.com/technetwork/java/javase/downloads/jdk7-downloads-1880260.html))
* Apache Maven
  * Visit https://maven.apache.org/download.cgi and download the latest **Binary zip archive**.
  * Unzip the archive in your home directory, producing e.g. `$HOME/apache-maven-3.3.3`, and add `$HOME/apache-maven-3.3.3/bin` to your PATH.
* IntelliJ IDEA
  * Visit https://www.jetbrains.com/idea/download/, download the Community Edition, and follow the [setup instructions](https://www.jetbrains.com/idea/help/basics-and-installation.html#d1847332e131).

## Setting up the project in IntelliJ IDEA

1. Install the OpenMRS SDK using `mvn org.openmrs.maven.plugins:openmrs-sdk-maven-plugin:setup-sdk`
2. Get the Buendia server source code: `git clone --recursive https://github.com/projectbuendia/buendia`
3. Launch IntelliJ IDEA and click "Open an existing project".
4. Navigate to the root directory of your `buendia` repo and click "Choose".
5. Wait a few minutes while IntelliJ IDEA attempts to build the project for the first time.

## Hardware
