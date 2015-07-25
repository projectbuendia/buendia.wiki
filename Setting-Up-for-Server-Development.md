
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

## OpenMRS platform setup

1.  Install the OpenMRS SDK:

        mvn org.openmrs.maven.plugins:openmrs-sdk-maven-plugin:setup-sdk

1.  Set up the OpenMRS server platform:

        mvn openmrs-sdk:setup-platform -DserverId=server -Dversion=1.10.2

    This will install OpenMRS at `$HOME/openmrs/server` with platform version 1.10.2 (our database snapshots are only compatible with 1.10.x).

## MySQL database setup

1.  Get the Buendia server source code:

        git clone https://github.com/projectbuendia/buendia
        cd buendia

1.  Configure OpenMRS to use MySQL (instead of the default database, H2), load the current database snapshot into MySQL, and apply the "dev" site configuration:

        tools/openmrs_setup dev

## Building and running the server

1.  Build and install the Buendia module in your OpenMRS server:

        tools/openmrs_build

1.  Start the server:

        tools/openmrs_run

1.  When you see the line:

        [INFO] Started Jetty Server

    the server is ready, and you can log in at [[http://localhost:9000/openmrs/]] using username "buendia" and password "buendia".


## Setting up the project in IntelliJ IDEA

1. Launch IntelliJ IDEA.

1. In the "Welcome" dialog, click **Import Project**.

1. Select the `openmrs/pom.xml` file inside your `buendia` repo and click **OK**.

1. Turn on **Search for projects recursively** and **Import Maven projects automatically**.  Click **Next**.

1. On the "Select profiles" page, just click **Next**.

1. On the "Select Maven projects to import" page, you only need the project named `org.projectbuendia:projectbuendia.openmrs`.  You can turn off the `openmrs-api` checkboxes if you like (they are harmless, but this reduces clutter).

1. Keep clicking **Next** until you get to **Finish**.

1. Wait for IntelliJ IDEA to import the project.  In a few moments, the projectbuendia.openmrs module should appear in the Project pane on the left, with projectbuendia.openmrs-api and projectbuendia.openmrs-omod underneath.

You're all set!  Most of the interesting code is in [openmrs/omod/src/main/java/org/openmrs/projectbuendia/webservices.rest](http://github.com/projectbuendia/buendia/openmrs/omod/src/main/java/org/openmrs/projectbuendia/webservices.rest),
You can make changes in IntelliJ IDEA, and use the **Build** command to confirm that the module builds correctly.

When you want to test your module, use `tools/openmrs_build` and `tools/openmrs_run` from a Terminal within IntelliJ IDEA or any command shell.

## Debugging a running OpenMRS server

If you start the OpenMRS server from the shell with `tools/openmrs_run`, it will run with remote debugging enabled, so you can debug the running server from within IntelliJ IDEA.  To set this up:

1. Click Run > Edit Configurations...

1. Click the little + button in the top-left corner of the window, and under Add New Configuration select **Remote**.

1. Change "Unnamed" to something recognizable, then click **OK**.

Now when you click **Debug** and use this configuration, IntelliJ IDEA will connect to the currently running OpenMRS server.
