# Overview

This page describes how to manage an Android Client release. If you're managing a release, you must be a GitHub owner. You should also be very _familiar_ with our development environment; if not, you might want to start [[here|Getting Started]].

# Preparation

First make sure you have the [[git flow extension|http://danielkummer.github.io/git-flow-cheatsheet/]] installed.  On a Mac, `brew install git-flow`, or on Linux, `apt-get install git-flow`.

Then make sure git flow is initialized in your working directory, with the `master` and `dev` branches pulled from the origin repository:
```
  git checkout -b master origin/master
  git checkout -b dev origin/dev
  git flow init
```
You'll be asked a few questions.  You only need to type "dev" for next release development and "v" for the version tag prefix.  Hit Enter to get the default for everything else:
```
  Branch name for production releases: [master]
  Branch name for "next release" development: [master] dev   # <-- type "dev"
  How to name your supporting branch prefixes?
  Feature branches? [feature/]
  Release branches? [release/]
  Hotfix branches? [hotfix/]
  Support branches? [support/]
  Version tag prefix? [] v  # <-- type "v"
```

# Starting a release branch

When it's time to freeze new feature development, start a release branch for work focused on stability and bugfixes:
```
  git checkout dev  # Switch to the dev branch
  git pull  # Sync local dev with origin/dev
  git flow release start N.N.N  # Start a release
  git flow release publish N.N.N  # Make the release available to others
```
Replace N.N.N with the release number. Release numbers generally consist of two or three numbers, joined with periods (digits only, no letters).

At this point, new feature development can continue on the `dev` branch, and the release branch can have a "bugfixes only" policy.  Try to wait until the codebase is feature-complete before opening a release branch; doing lots of development on a release branch results in lots of work to merge those changes back into `dev` later.

# Declaring the release

When you are sufficiently satisfied with the stability and quality of the tip of the release branch, it's time to declare the release, which consists of merging to both master and dev and tagging a commit.  This command does all of that:
```
  git flow release finish N.N.N
```
If there have been no changes on `dev` since the last release, `git flow` will put the tag on the wrong commit (it tags `dev` rather than `master`).  In that case, you must do `git tag -f vN.N.N master` to move the tag to the correct place.  

Finally, use this command to publish the new release on GitHub:
```
  git push --tags origin master
```
The new release will appear in [[the list of releases on GitHub|https://github.com/projectbuendia/client/releases]].

The Jenkins job "client-master" will then detect that a new commit has been pushed to the master branch, perform a build, and publish the resulting new .apk file at http://packages.projectbuendia.org:9001/ and http://packages.projectbuendia.org:1337/, all using the version number you specified in the tag.  (http://packages.projectbuendia.org:9001/ is a machine-friendly package repository that the app checks in order to automatically download updates; http://packages.projectbuendia.org:1337/ is a human-friendly download page for developers.)

# Building the release APK

Your push to master (the `git push` command above) will be automatically detected by Jenkins.  Jenkins will then build the `client-master` job and publish the resulting .apk file at http://packages.projectbuendia.org:9001/ and http://packages.projectbuendia.org:1337/, all using the version number you specified in the tag.  http://packages.projectbuendia.org:9001/ is a machine-friendly package repository that the app checks in order to automatically download updates, whereas http://packages.projectbuendia.org:1337/ is a human-friendly download page for the app.  This APK will _not_ be signed.

# Creating a signed release APK

To create a signed release APK, you'll first need access to our signing key. Clone the [[release repository|https://github.com/projectbuendia/release]] into a sibling directory of your `client` repository:
```
  cd ..
  git clone git@github.com:projectbuendia/release.git
```
Then build the release binary from command line:
```
  cd client
  git checkout vN.N.N
  ./gradlew clean
  ./gradlew :app:assembleRelease
```
You will be prompted `Please enter key passphrase:`.  Only project owners have access to this passphrase.

When the build finishes, it will create a release binary at app/build/outputs/apk/app-release.apk.

# Notifying the team

There's no official notification process for when a release is complete.