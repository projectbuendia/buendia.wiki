# Overview

This page describes how to manage an Android Client release. If you're managing a release, you must be a GitHub owner. You should also be very familiar with our development environment; if not, you might want to start [[here|Getting Started]].

# Preparation

First make sure you have the [[git flow extension installed|http://danielkummer.github.io/git-flow-cheatsheet/]]. The mac command is below
```
  brew install git-flow 
```
Then make sure git flow is initialized in your directory. You must have master and dev pulled from origin
```
  git checkout -b master origin/master
  git checkout -b dev origin/dev
  git flow init
  Which branch should be used for bringing forth production releases?
  ...
  Branch name for production releases: [master] master
  Which branch should be used for integration of the "next release"?
  ...
  Branch name for "next release" development: [master] dev
```
Choose the default for everything else.

# Starting a Release

To start a release, first update the version number by changing `versionMajor`, `versionMinor`, or `versionPatch` in [[app/build.gradle|https://github.com/projectbuendia/client/blob/dev/app/build.gradle]], and commit this change to dev.  Then open a branch using `git flow release`:
```
  git checkout dev  # Switch to the dev branch
  git pull  # Sync local dev with origin/dev
  git flow release start N.N.N  # Start a release
  git flow release publish N.N.N  # Make the release available to others
```
Replace N.N.N with the release number. Release numbers generally consist of two or three numbers, joined with periods (digits only, no letters).  **Ensure that the release number you use here matches the release number in app/build.gradle, or the APK update will break.**

**Release branches should only be opened when we are feature complete.** Managing a separate release branch is tiring, so we want to make those branches as small as possible.

# Declaring the release

Once the release branch has reached sufficient quality and stability to be ready to release, declare the release complete by running:
```
  git flow release finish N.N.N
  git push --tags origin master
```
This closes the branch and merges changes to `master` and `dev`.

If `dev` has not diverged, this step will be trivial.  However if dev has changed significantly, you may have a lot of merge conflicts to resolve. You can do this as part of the git flow process or you can do this by manually merging first:
```
  git checkout dev
  git merge --no-ff release/version
  # Resolve the merge
  git commit -a -m 'Merge'
  git push
  git flow release finish N.N.N
  git push --tags origin master
```
Note that this should not happen if developers follow the [[Developer Workflow]] recommendations on working during a release. If it does, point them to that page.

Once the git flow release command finishes, both master and dev will be updated and a new tag named v//version// (e.g., v0.2.1) will be created. You can [[view this release on GitHub|https://github.com/projectbuendia/client/releases]].

If you manually performed a merge, you may have a release branch left over that you need to clean up. You can do this by running:
```
  git branch -D release/N.N.N
  git push origin --delete release/N.N.N
```
# Building the release APK

Your push to master (the `git push` command above) will be automatically detected by Jenkins.  Jenkins will build the `client-master` job and put the build result at http://jenkins.projectbuendia.org:1337/client-master, named according to the version number you tagged.  (This APK will not be signed.)

# Creating a signed release APK

To create a //signed// release APK, you'll first need access to our signing key. Clone the [[release repository|https://github.com/projectbuendia/release]] into a sibling directory of your `client` repository:
```
  cd ..
  git clone git@github.com:projectbuendia/release.git
```
You'll then need to build the release binary from command line:
```
  cd client
  git checkout vN.N.N
  ./gradlew clean
  ./gradlew :app:assembleRelease
```
You will be prompted `Please enter key passphrase:`.  Only project owners have access to this passphrase.

When the build finishes, it will create a release binary at app/build/outputs/apk/app-release.apk.

# Creating a GitHub Release

Navigate to https://github.com/projectbuendia/client/tags and find the tag corresponding to the latest release. Click {nav Edit Release}, write some release notes, upload the APK that you built earlier (you may have to zip it first if GitHub's being grumpy), and click {nav Save}.

# Notifying the Team

There's no official notification process for when a release is complete.