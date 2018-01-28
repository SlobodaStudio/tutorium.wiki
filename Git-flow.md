# Tutorium Git flow

## Start working on a new issue

When starting work on a new issue, one must create a new feature branch from `master`:

```bash
$ git checkout -b tut-1-initial-setup origin/master # for an issue with ID "TUT-1" and title "Initial setup"
```

That is, the branch name consists of the mandatory prefix equal to the issue ID and followed by first 2-3 words of the issue title. Spaces are replaced with dashes.

## Commit messages

* Use [semantic commit messages convention](https://seesparkbox.com/foundry/semantic_commit_messages).
* Honor the _Single Responsibility Principle_: single commit should bring a single "atomic" change. All the files changes should have only one reason to be changed in common.
* Honor [these guidelines](https://github.com/erlang/otp/wiki/writing-good-commit-messages) for good commit messages.

## Pull requests

To make your work accessible to the team for review:

1. push your feature branch to the Github:

    ```bash
    git push -u origin tut-1-your-feature-branch-name
    ```

2. open a [pull request](https://help.github.com/articles/creating-a-pull-request/) from your feature branch to the master.

A pull request must have a title starting with a prefix of an issue ID in square brackets followed by a single space and the issue title from the issue tracker (e.g. "[TUT-1] Initial setup"). It may also have an optional description.

## Update feature branch to the recent master

### Avoid merge commits locally

Avoid merge commits when updating master or any other branch from the remote. You can achieve this by using

```bash
$ git checkout master
$ git pull --ff-only
```

Even better solution is enabling FF pulls for the project. Open the local Git config for editing:

```bash
$ git config --local -e # open the local (per-repository) Git config file
```

And place the following setting there:

```dosini
[pull]
    ff = only
```

### Rebase your feature when updating

```bash
$ git checkout tut-1-your-feature-branch
$ git pull --rebase origin master
```

You must resolve any merge conflicts during rebase locally and not be using Github.
Update (and rebase) often :smile:

## Integrate feature branch changes to the master

When you're finished working on your issue, you must:

1. Update feature branch to the recent master for the last time
2. Force update _your feature branch_ at Github.

As a sequence, it can be done in this way:

```bash
$ git checkout tut-1-your-feature-branch
$ git pull --rebase origin master
$ git push -f origin tut-1-your-feature-branch
``` 

To make the last command shorter (just `git push -f`) one can add the following setting to the local Git config file:

```dosini
[push]
    default = upstream
```

## After merge

The merged branch must be deleted from GitHub.

## Make a hotfix for the same issue after you have merged your pull request

You must create a new feature branch for every new unit of work related to the same issue. For instance, you have merged a PR with your initial implementation (branch `tut-1-initial-impl`). But someone on the team has found some bugs. You must not revive your branch `tut-1-initial-impl` but create a new branch:

```bash
$ git checkout -b tut-1-fix-for-this-feature origin/master
```

and work with it as usual.

## Resolving conflicts

As it has been already mentioned, you must resolve any merge conflicts during rebase locally and not be using Github.
