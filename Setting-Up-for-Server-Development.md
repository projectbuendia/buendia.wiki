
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
  * Mac OS: Go to http://dev.mysql.com/downloads/mysql/, download the **DMG Archive** for your Mac OS version, open the downloaded file, and open the .pkg file within to install it.  Open System Preferences > MySQL and click Start MySQL server to bring the server up.
  * Debian Linux: `sudo apt-get install mysql-server`

##### IntelliJ IDEA
  * Visit https://www.jetbrains.com/idea/download/, download the Community Edition, and follow the [setup instructions](https://www.jetbrains.com/idea/help/basics-and-installation.html#d1847332e131).

## OpenMRS development setup

1.  Install the OpenMRS SDK:

        mvn org.openmrs.maven.plugins:openmrs-sdk-maven-plugin:setup-sdk

1.  Set up the OpenMRS server platform:

        mvn openmrs-sdk:setup-platform -DserverId=server -Dversion=1.10.2

    This will install OpenMRS at `$HOME/openmrs/server`.

## First build

1.  Get the Buendia server source code:

        git clone https://github.com/projectbuendia/buendia

1.  Install the XForms modules needed to build the server:

        cd buendia
        git submodule update --init buendia-libs
        modules/install-modules

1.  Build and install the Buendia OpenMRS module:

        cd projectbuendia.openmrs
        mvn install

## MySQL database initialization

1.  Get the current database snapshot:

        git submodule update --init db-snapshot

2.  Configure OpenMRS to use MySQL (instead of the default database, H2) and load initial data into MySQL:

        tools/openmrs_setup

## Running the server

To start the server, run `tools/openmrs_run`.

    This will prompt you for a serverId.  Again, hit Enter to accept the default ID, "server".

## ---

1.  Go to http://localhost:9000/openmrs/ in a browser and log in as user "buendia" with password "buendia".

1.  Wait while OpenMRS sets up its database.

1.  Log in with the username "admin" and the password "Admin123".

1.  Click Admin > Manage Modules > Add or Upgrade Modules.

2.  In the search box type "xforms".  Click "Install" and wait until the page reloads.

2.  In the search box type "rest web services".  Click "Install" for the one with the highest version number and wait until the page reloads.

    MAVEN_OPTS=-agentlib:jdwp=transport=dt_socket,server=y,suspend=n,address=5005 mvn openmrs-sdk:run

## Setting up the project in IntelliJ IDEA

1. Launch IntelliJ IDEA and click "Open an existing project".

1. Navigate to the root directory of your `buendia` repo and click "Choose".

1. Wait a few minutes while IntelliJ IDEA attempts to build the project for the first time.


## Hardware