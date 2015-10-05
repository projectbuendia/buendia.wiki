This is the procedure to follow when managing a Buendia server release.

## Prerequisites

First make sure you have the [[git flow extension|http://danielkummer.github.io/git-flow-cheatsheet/]] installed. On a Mac, `brew install git-flow`, or on Linux, `apt-get install git-flow`.

In a new, empty working directory, do a fresh recursive checkout of the repository, and then make sure git flow is initialised, with master and dev pulled from origin:
```
  git clone --recursive http://github.com/projectbuendia/buendia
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

## Starting a release branch

When it's time to freeze new feature development, start a release branch for work focused on stability and bugfixes:
```
  git checkout dev  # Switch to the dev branch
  git pull  # Sync local dev with origin/dev
  git flow release start N.N.N  # Start a release
  git flow release publish N.N.N  # Make the release available to others
```
Replace N.N.N with the release number.  Release numbers generally consist of two or three numbers, joined with periods (digits only, no letters).

At this point, new feature development can continue on the `dev` branch, and the release branch can have a "bugfixes only" policy.

## Declaring the release

When you are sufficiently satisfied with the stability and quality of the tip of the release branch, it's time to declare the release, which consists of merging to both master and dev and tagging a commit.  This command does all of that:
```
  git flow release finish N.N.N
```
If there have been no changes on `dev` since the last release, `git flow` will put the tag on the wrong commit (it tags `dev` rather than `master`).  In that case, you must move the tag like this:
```
  git tag -f vN.N.N master
```
Finally, use this command to publish the new release on GitHub:
```
  git push --tags origin master
```
The Jenkins job "server-master" will then detect that a new commit has been pushed to the master branch, perform a build, and publish the resulting packages at packages.projectbuendia.org:9001, all using the version number you specified.  You can see the list of published release packages at http://packages.projectbuendia.org:9001/.

If you left out the `--tags` option when pushing to master, the Jenkins job will fail.  No need to worry; just do the proper `git push --tags origin master` and then manually kick off the `server-master` job in the Jenkins web UI (click "Build Now").
