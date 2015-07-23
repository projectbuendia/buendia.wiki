
Follow these instructions to get your system set up to do Buendia server development.

## Prerequisites

##### JDK 7
  * If `java -version` does not report a version >= 1.7, install JDK 7 (available from [Oracle](http://www.oracle.com/technetwork/java/javase/downloads/jdk7-downloads-1880260.html)).

##### Apache Maven
  * Visit https://maven.apache.org/download.cgi and download the **Binary zip archive**.
  * Unzip the archive in your home directory.
  * Add the `bin` subdirectory of the unpacked archive (e.g. `$HOME/apache-maven-3.3.3/bin`) to your shell's `PATH`.
  * Confirm that the `mvn` command works by running `mvn -v`.

##### MySQL Server 5.6
  * Mac OS: Go to http://dev.mysql.com/downloads/mysql/, download the **DMG Archive** for your Mac OS version, open the downloaded file, and open the .pkg file within to install it.  Open System Preferences > MySQL and click **Start MySQL Server** to bring the server up.
  * Debian Linux: `sudo apt-get install mysql-server`

##### IntelliJ IDEA
  * Visit https://www.jetbrains.com/idea/download/, download the Community Edition, and follow the [setup instructions](https://www.jetbrains.com/idea/help/basics-and-installation.html#d1847332e131).

## OpenMRS development setup

1.  Install the OpenMRS SDK:

        mvn org.openmrs.maven.plugins:openmrs-sdk-maven-plugin:setup-sdk

1.  Set up the OpenMRS server platform:

        mvn openmrs-sdk:setup-platform -DserverId=server -Dversion=1.10.2

    This will install OpenMRS at `$HOME/openmrs/server` with platform version 1.10.2 (our database snapshots are only compatible with 1.10.x).

## First build

1.  Get the Buendia server source code:

        git clone https://github.com/projectbuendia/buendia

1.  Install the XForms modules needed to build the server:

        cd buendia
        git submodule update --init buendia-libs
        modules/install-modules

1.  Build and install the Buendia OpenMRS module:

        mvn -f openmrs install openmrs-sdk:install-module

## MySQL database setup

1.  Configure OpenMRS to use MySQL (instead of the default database, H2), load the current database snapshot into MySQL, and apply the "dev" site configuration:

        tools/openmrs_setup dev

## Running the server

1.  To start the server:

        tools/openmrs_run

2.  You can access the server at http://localhost:9000/openmrs/ using username "buendia" and password "buendia".


## Setting up the project in IntelliJ IDEA

1. Launch IntelliJ IDEA and click "Open an existing project".

1. Navigate to the root directory of your `buendia` repo and click "Choose".

1. Wait a few minutes while IntelliJ IDEA attempts to build the project for the first time.


## Hardware