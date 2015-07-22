
This page will walk you through setting up your OpenMRS development environment.

## Prerequisites

##### JDK 7
  * If `java -version` does not report a version >= 1.7, install JDK 7 (available from [Oracle](http://www.oracle.com/technetwork/java/javase/downloads/jdk7-downloads-1880260.html))'

##### Apache Maven 3.3
  * Visit https://maven.apache.org/download.cgi and download the **Binary zip archive**.
  * Unzip the archive in your home directory.
  * Add the `bin` subdirectory of the unpacked archive (e.g. `$HOME/apache-maven-3.3.3/bin`) to your shell's `PATH`.

##### IntelliJ IDEA 14
  * Visit https://www.jetbrains.com/idea/download/, download the Community Edition, and follow the [setup instructions](https://www.jetbrains.com/idea/help/basics-and-installation.html#d1847332e131).

## Setting up the OpenMRS development kit

1.  Install the OpenMRS SDK:

        mvn org.openmrs.maven.plugins:openmrs-sdk-maven-plugin:setup-sdk

1. Set up the OpenMRS server platform:

        mvn openmrs-sdk:setup-platform

1. Get the Buendia server source code:

        git clone --recursive https://github.com/projectbuendia/buendia

1. Launch IntelliJ IDEA and click "Open an existing project".

1. Navigate to the root directory of your `buendia` repo and click "Choose".

1. Wait a few minutes while IntelliJ IDEA attempts to build the project for the first time.

## Setting up the project in IntelliJ IDEA


## Hardware
