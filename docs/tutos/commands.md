# Useful Commands

## Stage all modifications in the workspace

```console
$ git add -A
```

## Restore, Reset, Revert

!!! note "Documentation"
    <https://www.atlassian.com/git/tutorials/resetting-checking-out-and-reverting>

### Discarding changes in your workspace

Discard the modifications of a file (not staged yet) and go back to its state in the latest commit:

```console
$ git restore README.md
```

Unstage a file (the modifications are kept in the workspace):

```console
$ git restore --staged README.md
```

Discard all changes (staged or not) in your workspace and go back to the latest commit state of the current branch:

```console
$ git reset --hard
```

!!! danger
    Discarded modifications were never committed: git cannot recover them.

### Remove the last unpushed (or local only) commit

If you did not push it yet, you can remove the last commit and discard its content using:

```console
$ git reset --hard HEAD~1
```

`HEAD~1` designates the parent of the current commit.
Use `git reset --soft HEAD~1` instead to remove the commit but keep its modifications staged.

### Undo an already pushed (or public) commit

Never rewrite a public history.
Instead, create a new commit that undoes the changes of the last commit:

```console
$ git revert HEAD
```

`git revert <hash>` does the same for any commit of the history.

## Re-sync a fork or using multiple remotes

When you fork a repository R1 on GitHub, you get your own copy R2.
You can then clone R2, work locally, commit, push to R2 and then issue pull requests from R2 to R1.

However, if R1 gets new commits, they are not automatically propagated to your fork R2.
Through the web interface of GitHub, you can re-sync a fork by clicking the *Sync fork* button (or with `gh repo sync`).

It is also possible to do it on the command line on your local clone of R2 by adding the original repository as a new remote usually named `upstream`:

```console
$ git clone https://github.com/me/R2
$ cd R2
$ git remote -v
origin	https://github.com/me/R2 (fetch)
origin	https://github.com/me/R2 (push)

$ git remote add upstream https://github.com/other/R1
```

You can then fetch and pull from upstream (R1) and merge upstream branches into your branches to then push them on origin (R2):

```console
$ git fetch upstream
$ git switch main
$ git merge upstream/main
$ git push
```

!!! note "Documentation"
    <https://github.com/git-guides/git-remote>

## GitHub CLI `gh`

!!! note "Documentation"
    <https://cli.github.com/>

The `gh` CLI uses the GitHub API to achieve GitHub operations from the command line.
This is useful to issue pull requests, review issues, ... directly from the command line.

```console
$ gh auth login                # authenticate (once)
$ gh repo fork other/R1 --clone  # fork a repository and clone your fork
$ gh pr create                 # create a pull request from the current branch
$ gh pr list                   # list pull requests
$ gh issue list                # list issues
```
