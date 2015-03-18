# Overview

Arcanist is the command-line interface to [[Phabricator]]. Its primary purpose is to facilitate a [[developer workflow|Developer Workflow]] that integrates with Phabricator's web interface.

This page provides a quick run-through of some of the ways in which we use Arcanist. For more detailed information about Arcanist, please refer to [[the official documentation|https://secure.phabricator.com/book/phabricator/article/arcanist/]].

# Commands

## arc diff

`arc diff` creates a new diff or updates an existing diff. For more information on how it's used, see our [[Developer Workflow]]. The diffs you create are viewable and editable in Phabricator's Differential application.

This command will prompt you to enter some information about your diff: if you're creating a new diff, it will ask you for a summary and reviewers; if you're updating an existing diff, it will ask you for a description of the update.

This command will automatically run the linter against your diff, which may take a while. If you want to skip linting (for a good reason, of course), you may run:
```
    arc diff --nolint
```
## arc lint

`arc lint` runs a lint engine against any files changed in your current diff. It is currently configured to only perform style-based linting ([[Checkstyle|http://checkstyle.sourceforge.net]]). It will by default only report issues on lines that you have modified; if you want it to report issues on all lines in any all files you've modified, run:
```
    arc lint --lintall
```
For the Android Client, the linter enforces the [[Android Style Guide]] as best as possible.

The linter runs automatically when you create or update a diff with `arc diff`.

# Configuration

## .arcconfig

`.arcconfig` files are how Arcanist is configured to behave within a specific Git repo. They are checked into source control at the root directory of each repo.

You should not need to edit this file, but if you do, please refer to the [[Phabricator .arcconfig documentation | https://secure.phabricator.com/book/phabricator/article/arcanist_new_project/]].

## .arclint

`.arclint` files are how Arcanist's linters are configured. They specify which linters to run and which files should be linted.

Our `.arclint` file is configured to run several small linters to check things such as filenames and one big linter that runs [[Checkstyle|http://checkstyle.sourceforge.net]] against Java code files.

In general, you should not need to modify this file. If you do, please read [[Phabricator's lint documentation|https://secure.phabricator.com/book/phabricator/article/arcanist_lint/]] first.

## Extensions

Arcanist supports extensions through custom PHP classes. We have created several such extensions, which are located in the [[tools repo | https://github.com/ProjectBuendia/tools]]. Currently, the most important of these extensions is the the custom lint engine (and linter), which link together Arcanist and the Checkstyle linter.

Since the tools repo is tracked separately from the other repos, we have created a submodule in the client repo (and will do so for the server repo as well) from which the tools can be accessed. The corresponding `.arcconfig` files point to this submodule.

If you plan on creating your own extensions or modifying the existing ones, please be sure to read through the [[ Arcanist customization guide | https://secure.phabricator.com/book/phabricator/article/arcanist_lint_unit/ ]].