# Overview

This page contains advanced tips and tricks for [[Arcanist]].

# Diffbasing

Sometimes, you want to create a diff based off of another diff (for example, if the original diff has yet to be accepted but you want to add a feature to it). This is called __diffbasing__ and the original diff is called the __diffbase__. You can do this with Arcanist by running `arc feature` from a branch that contains the diffbase. If you were the author of the diffbase, you can simply run this from the diffbase feature branch:
```
  git checkout my-diffbase
  arc feature my-new-feature
```
If someone else authored the diffbase, you'll have to patch it and run from that branch:
```
  arc patch D100
  arc feature my-new-feature
```
You can then continue working on the diff as normal and submit it for review when ready:
```
  arc diff # Suppose this returns D101
```
Once a diffbase has been committed, you'll need to rebase your diff:
```
  git checkout my-new-feature
  git branch --unset-upstream
  git rebase dev
```
When you rebase, Phabricator will get confused about which diff you're working on, so you'll need to tell it that you're still working on the same diff:
```
  arc diff --update D101
```
Diffbases are useful for splitting up bigger changes or for making incremental improvements to a feature but be careful: too many diffbases can lead to complex merge situations.