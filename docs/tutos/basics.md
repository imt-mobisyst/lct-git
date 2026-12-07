# Git Basics

## What is Git?

**Git** is a distributed version control system created in 2005 by Linus Torvalds.
Git tracks changes to files over time and does not prioritize one repository over others.
It allows you to revert to previous versions, collaborate with others, and keep a history of your work.

## Install and configure git

!!! note "Documentation"
    <https://git-scm.com/book/en/v2/Getting-Started-Installing-Git>

Install git on your OS (on Ubuntu: `sudo apt install git`) and check that the `git` command is available in your shell:

```console
$ git --version
git version 2.43.0
```

You should then configure git on your machine.
Usually, you should at least configure your email and name, and the name of the default branch of new repositories:

```console
$ git config --global user.email "bob@leponge.fr"
$ git config --global user.name "Bob Leponge"
$ git config --global init.defaultBranch main
```

!!! note
    Until git 3.0, the default branch of a new repository is named `master`.
    The last command makes git use `main` instead, as GitHub does.

Those custom settings are stored in `~/.gitconfig` on Mac and Linux:

```console
$ cat ~/.gitconfig
[user]
	email = bob@leponge.fr
	name = Bob Leponge
[init]
	defaultBranch = main
```

You could have edited this file directly.
Of course, a lot of custom settings can be configured in this file (<https://git-scm.com/book/en/v2/Customizing-Git-Git-Configuration>).

## Create your first local repository

!!! note "Documentation"
    <https://git-scm.com/book/en/v2/Git-Basics-Getting-a-Git-Repository>

```console
$ mkdir MyFirstRepository
$ cd MyFirstRepository
$ git init
Initialized empty Git repository in /home/bob/MyFirstRepository/.git/
$ ls -a
.  ..  .git
```

__git init__ initializes a directory as a local git repository so that we can then track versions of files inside this directory.

## Local repository

From the user perspective, a local git repository is a regular folder that contains at least a __.git__ subfolder.
Nevertheless, git distinguishes 3 logical areas:

- a **Workspace** or **working copy** that contains files on which you are working. Some of them may be tracked by git. Initially empty.
- a **Stage area** or **index** that stores information about what will go into your next commit (we will come to that later on). Initially empty.
- a **Local repository** (__.git__ folder automatically created and managed by git) that contains the history i.e. all the versions of all tracked files.

![Git areas](../imgs/git-areas.svg)

## Your first commit

Add a `README.md` file into this **MyFirstRepository** folder that contains:

```markdown
# My super project

A collection of small games.
```

We added a file named README.md in the workspace.
__git status__ reports README.md as an __untracked file__.

```console
$ git status
On branch main

No commits yet

Untracked files:
  (use "git add <file>..." to include in what will be committed)
	README.md

nothing added to commit but untracked files present (use "git add" to track)
```

A file in your workspace has one of these 4 statuses:

- __untracked__ i.e. this file and its modifications are ignored by git, so no history of the content of this file is stored
- __unmodified__ i.e. it has been tracked and committed but not modified since
- __modified__ i.e. it has been modified since the previous commit
- __staged__ i.e. it is ready for the next commit

!!! note "Documentation"
    <https://git-scm.com/book/en/v2/Git-Basics-Recording-Changes-to-the-Repository>

First, let's stage README.md:

```console
$ git add README.md
$ git status
On branch main

No commits yet

Changes to be committed:
  (use "git rm --cached <file>..." to unstage)
	new file:   README.md

```

git status correctly reports that the file is now in the stage area.
We can add multiple files in the staging area.

Then, you can commit, meaning that the content of all files in the stage area will be stored in the local repository.

```console
$ git commit -m "Starting my games collection project"
[main (root-commit) abc09f9] Starting my games collection project
 1 file changed, 3 insertions(+)
 create mode 100644 README.md

$ git status
On branch main
nothing to commit, working tree clean
```

After the commit, git status reports that the workspace is clean i.e. no modifications since the last commit.

!!! warning "Exercise"
    Add 2 new commits by adding or modifying the README.md

Important: A **Commit** is a snapshot of all the staged files in your workspace at a point in time.

## History

!!! note "Documentation"
    <https://git-scm.com/book/en/v2/Git-Basics-Viewing-the-Commit-History>

git stores all the history of the files at commit time.

```console
$ git log --stat
commit 74615a2dd24f51d7e64bf3070f6e292a4ee90732 (HEAD -> main)
Author: Bob Leponge <bob@leponge.fr>
Date:   Tue Sep 1 14:43:17 2026 +0200

    add Bomberman to the list of candidates

 README.md | 1 +
 1 file changed, 1 insertion(+)

commit d7e2f18a842df8e7ac76cd0208da72d19ab4e98d
Author: Bob Leponge <bob@leponge.fr>
Date:   Tue Sep 1 14:42:59 2026 +0200

    Candidates section

 README.md | 4 ++++
 1 file changed, 4 insertions(+)

commit abc09f9b9c07af6a1a48491759bc45a8dde9f076
Author: Bob Leponge <bob@leponge.fr>
Date:   Tue Sep 1 14:39:26 2026 +0200

    Starting my games collection project

 README.md | 3 +++
 1 file changed, 3 insertions(+)
```

A commit has a unique identifier named its hash.
In the above example, the most recent commit hash is: 74615a2dd24f51d7e64bf3070f6e292a4ee90732.
In practice, the first characters of a hash are enough to identify a commit, as shown by `git log --oneline`:

```console
$ git log --oneline
74615a2 (HEAD -> main) add Bomberman to the list of candidates
d7e2f18 Candidates section
abc09f9 Starting my games collection project
```

You can now go back in time and get all the files in their state of the first commit into your workspace.
Note: your workspace must be clean i.e. no uncommitted modification of a tracked file.

```console
$ cat README.md
# My super project

A collection of small games.

## Candidates

- Tetris
- Bomberman

$ git switch --detach abc09f9
HEAD is now at abc09f9 Starting my games collection project

$ cat README.md
# My super project

A collection of small games.
```

!!! note "Summary"
    You can navigate in the history of your workspace by switching to any commit in the git history given its hash.

!!! tip
    Older tutorials use `git checkout <hash>` to do the same thing.
    Since git 2.23, the overloaded `git checkout` command is split into `git switch` (to move between branches and commits) and `git restore` (to restore files).
    Prefer these two commands, they are less error-prone.

Nevertheless, git status indicates that you are in 'detached HEAD' mode.

```console
$ git status
HEAD detached at abc09f9
nothing to commit, working tree clean
```

Switching to the most recent commit hash does not solve this.
You must understand branches to exit this repository state.

## Branches

In the previous example, the history was linear because we only had one branch.
But, git supports branches and the history is a tree.

!!! warning "Exercise"
    Do all exercises in the "Principal" tab of <https://learngitbranching.js.org/?locale=fr_FR>

- **Branch**: A separate line of development. The default branch is usually called `main` (or `master` in older repositories).
- **Merge**: Combining changes from different branches.

Main commands on branches:

```console
$ git branch              # list local branches
$ git switch -c bugFix    # create a new branch named bugFix and switch to it
$ git switch main         # switch to an existing branch
$ git merge bugFix        # merge bugFix into the current branch
$ git branch -d bugFix    # delete the (merged) branch bugFix
```

What you should know:

- branches
- merge / rebase
- HEAD
- reset / revert

!!! warning "Exercise"
    How to solve the 'detached HEAD' issue on your local repository?

```console
$ git status
HEAD detached at abc09f9
nothing to commit, working tree clean

$ git branch
* (HEAD detached at abc09f9)
  main

$ git switch main
Previous HEAD position was abc09f9 Starting my games collection project
Switched to branch 'main'

$ git status
On branch main
nothing to commit, working tree clean
```

## Bibliography

- <https://git-scm.com/book/en/v2>
