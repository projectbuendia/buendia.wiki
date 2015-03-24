Jenkins is our continuous integration server.  It automatically builds both the client and server, runs unit tests and functional tests on an Android tablet in the office, takes snapshots of the development database, and publishes Debian packages on our package server.

Our Jenkins instance is available [[here|http://jenkins.projectbuendia.org]]. To log in, click `log in` and log in using your GitHub account. Only members of the 'projectbuendia' organization will be able to run or configure jobs, but anyone can view jobs.

If you need to make changes to Jenkins, set up SSH access to the Jenkins server by [[ opening an in-browser SSH terminal | https://console.developers.google.com/project/buendia-1/compute/instancesDetail/zones/europe-west1-b/instances/jenkins ]] and adding your SSH public key to the .ssh/authorized_keys file in your home directory.
