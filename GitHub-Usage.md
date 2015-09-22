#Contributing to Project Buendia

Are you ready to contribute to Project Buendia? That's great !!! Here are the guidelines we'd like you to follow so that your help will be much more efficient:

###1. Create a github account if you don't have it already
https://github.com

###2. Fork buendia repositories into your account
* For the server repository, fork https://github.com/projectbuendia/buendia

* For the client repository, fork https://github.com/projectbuendia/client

###3. Clone your newly forked copy onto your local workspace
* For the server repository
```
git clone https://github.com/YOU_RESPOSITORY/buendia
cd buendia
```

* For the client repository
```
git clone --recursive https://github.com/YOU_RESPOSITORY/client.git
cd client
```

###4. Add a remote reference to upstream, for pulling future updates
* For the server repository
```
git remote add upstream git://github.com/projectbuendia/buendia.git
```

* For the client repository
```
git remote add upstream git://github.com/projectbuendia/client.git
```

###5. As a precaution, disable merge commits to your *master*
```
git config branch.master.mergeoptions --ff-only
```

###6. Work on your code locally

###7. Pulling later updates from upstream
```
git pull --rebase upstream dev
```

PS: `--rebase` will automatically move your local commits, if you have any, on top of the latest branch you pull from, you can leave it off if you do not.

###8. Pushing pulled updates (or local commits if you aren't using topic branches) to your private github repository (*origin*)
```
git push
```

###9. Discuss your planned changes (if you want feedback)

###10. Make sure there is a JIRA somewhere for the enhancement/fix

###11. Create a simple topic branch to isolate that work
```
git checkout -b my_feature
```

###12. Make the changes and commit one or more times (Don't forget to *push*)
```
git commit -m 'Comments Here'
git push origin my_feature
```

###13. Rebase your branch against the latest *dev* repository (applies your patches on top of *dev*)
```
git fetch upstream
git rebase -i upstream/dev
```
PS: If you have conflicts fix them and rerun rebase.

The `-f`, forces the push, alters history
```
git push -f origin my_feature
```

###14. Get your changes merged into upstream
* 1.Read the documentation to ensure that you follow a good Pull Request Standards

* 2.Make sure your repository is in sync with other unrelated changes in upstream before requesting your changes be merged into upstream by repeating  step 13.

* 3.Send a github pull request, by clicking the pull request link while in your repository's fork

* 4.After review a maintainer will merge your patch, update/resolve issues by request, and reply when complete

* 5.Don't forget to switch back to *dev* and pull the updates
```
git checkout dev
git pull --ff-only upstream dev
```
* 6.To update the *dev* branch of your github repository (otherwise you will see a message like _'Your branch is ahead of 'origin/dev' by XXX commits.'_. If you are use `git status` on your local *dev* branch.
```
git push origin dev
```