# Overview

This document describes how to administer our [[Phabricator]] instance.

# Hosting

Phabricator is hosted on Google Compute Engine, alongside an [OpenMRS](http://openmrs.org) instance and our [[Jenkins]] continuous integration server. You can view it if you have access to our Google Cloud project by going to [[its instance page | https://console.developers.google.com/project/buendia-1/compute/instancesDetail/zones/europe-west1-b/instances/bitnami-phabricator-8e21?graph=GCE_CPU]]. It was originally configured using [[ Bitnami | https://bitnami.com ]] because it was easy. You do not need to use Bitnami for any reason anymore.

# Server Configuration

Most configuration tasks can be done through the web UI by visiting [the config page](http://p.projectbuendia.org/config/). When you make a change to the server configuration, you may see a notification asking you to restart the server. To do this, [[ SSH into the VM instance | https://cloudssh.developers.google.com/projects/buendia-1/zones/europe-west1-b/instances/bitnami-phabricator-8e21?authuser=0&hl=en_US ]] and run:
```
  sudo /opt/bitnami/apps/phabricator/htdocs/bin/phd restart
```
## Git Credentials

Phabricator communicates with Git using a dedicated Git account, [[ buendia-phabricator | https://github.com/buendia-phabricator ]]. An SSH key was generated and stored on Phabricator, along with the SSH key password. The GitHub password and the SSH key password are currently only known to project owners; if you need to make any changes, you must either contact an owner or start from scratch and follow [[ these directions | http://dcycleproject.org/blog/80/setting-phabricator-track-git-repo ]].

## Email Delivery

Email delivery is done using [[Mailgun]]; configuration information is found on the tool-specific page.

# Client Configuration

Phabricator provides a command-line tool called [[Arcanist]] that allows you to do some basic tasks. Arcanist is configured via an .arcconfig file in the root of a Git repo. For the [[ Android client | http://p.projectbuendia.org/diffusion/C/ ]] repo, you can find the config file [[ here | http://p.projectbuendia.org/diffusion/C/browse/dev/.arcconfig ]]. You should not need to edit this file, but if you do, please refer to the [[ Phabricator .arcconfig documentation | https://secure.phabricator.com/book/phabricator/article/arcanist_new_project/ ]].

# Backups

We currently do not do scheduled backups of our Phabricator instance. If you want to do a backup, please refer to the [[ Bitnami Phabricator wiki | https://wiki.bitnami.com/Applications/Bitnami_Phabricator#How_to_create_a_full_backup_of_Phabricator.3f ]].