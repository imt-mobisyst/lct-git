# Merging

## Merge and Conflicts

When merging 2 branches, we want to merge the history of one branch (its commits) into another one. It is __mandatory__ that those branches have a common commit ancestor.

## Fast-forward

The simplest case of merging is a fast-forward.
It happens when the latest commit in the target branch belongs to the history of the merged branch.

![Simplest merge case: fast-forward](../imgs/git-merge-fastforward.svg)

## Merge

![Typical merge case](../imgs/git-merge.svg)

A regular merge creates a new commit usually called the merge commit.

## Rebase

![Rebase](../imgs/git-rebase.svg)

You are working on bugFix but main evolves (1 commit not in the bugFix branch).
You can rebase the bugFix branch on the latest commit in the main branch.
It means that all commits in the bugFix branch will be re-applied.
After the rebase, we could merge bugFix into main and it would always be a fast-forward.

## Conflicts

When doing a merge or a rebase, you may encounter conflicts i.e. git cannot automatically compute the merged history because at least one file has been modified at the same place (line) by commits in different branches.

Example of conflict while merging bugFix into main:

```console
$ git switch main
$ git merge bugFix
Auto-merging README.md
CONFLICT (content): Merge conflict in README.md
Automatic merge failed; fix conflicts and then commit the result.

$ git status
On branch main
You have unmerged paths.
  (fix conflicts and run "git commit")
  (use "git merge --abort" to abort the merge)

Unmerged paths:
  (use "git add <file>..." to mark resolution)
	both modified:   README.md

no changes added to commit (use "git add" and/or "git commit -a")

$ cat README.md
# My super project

A collection of small games.

<<<<<<< HEAD
## Super list of games
=======
## List of games
>>>>>>> bugFix

- Tetris
- Bomberman
```

Conflicting lines are marked using `<<<<<<<`, `=======` and `>>>>>>>` with both versions: the one from the current branch (`HEAD`) and the other one from the incoming merged branch (`bugFix`).

To solve a conflict, you must edit the file, remove those markers, keep one of these two versions or completely replace them with the text you want.
Then, you can proceed with a regular commit:

```console
$ git add README.md
$ git commit -m "resolve conflicts while merging bugFix"
```

If you prefer to give up, `git merge --abort` restores the state before the merge.

!!! note "Documentation"
    <https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/addressing-merge-conflicts/resolving-a-merge-conflict-using-the-command-line>

## Take away

- Fast-forward is the simplest merging case
- Prefer rebase over merge on local branches (simpler history)
- Always merge (never rebase) remote (already pushed) branches (see later)

## Going further

- Merging vs rebasing: <https://www.atlassian.com/git/tutorials/merging-vs-rebasing>
