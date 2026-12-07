# Remote Repositories

## Remotes

A git repository can have remotes i.e. distant git repositories to exchange with.

Obviously, a locally created repository (using git init for example) doesn't have any remote.

List remotes of a local git repository:

```console
$ git remote -v
```

To simplify the management of remote git repositories, let's use GitHub.

## GitHub

!!! note "Documentation"
    <https://docs.github.com/>

**GitHub** is a web-based platform that hosts git repositories and gives access to them.
It allows you to store your repositories online and collaborate with others.

## Creating and cloning your first GitHub repository

1. Create an account on <https://github.com>
2. Create a repository named MyFirstRepository
3. Copy the HTTPS URL of this new repository
4. Clone this repository on your machine using this HTTPS URL

```console
$ git clone https://github.com/bobleponge/MyFirstRepository.git
$ cd MyFirstRepository
$ git remote -v
origin	https://github.com/bobleponge/MyFirstRepository.git (fetch)
origin	https://github.com/bobleponge/MyFirstRepository.git (push)
```

Contrary to a locally created repository (using git init), a cloned repository has a remote repository named __origin__ automatically configured.
This allows you to **fetch**, **push** or **pull** from this remote repository.

!!! note "Documentation"
    <https://www.atlassian.com/git/tutorials/syncing>

![Git operations](../imgs/git-operations.webp)

*Git operations (credit: [glasskube.dev](https://web.archive.org/web/20250120163206/https://glasskube.dev/guides/git/))*

Specific GitHub operations:

- **Fork**: A personal copy of someone else's repository.
- **Pull Request**: A request to merge changes from one branch to another, often used for code review.

## Authentication

Accessing a GitHub remote repository requires either an HTTPS or SSH remote URL (cf. [doc](https://docs.github.com/en/get-started/getting-started-with-git/about-remote-repositories)).
In both cases, you need to deal with authentication.

!!! warning
    GitHub does not accept your account password for git operations.
    You must use a token (HTTPS) or a SSH key.

### HTTPS

With HTTPS URLs, you authenticate with a [Personal Access Token](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens) instead of your password.
The simplest way to create and store such a token is to use the [GitHub CLI](https://cli.github.com/) (`gh`):

```console
$ gh auth login
```

Choose `GitHub.com`, then `HTTPS`, and accept to authenticate git with your GitHub credentials.
`gh` then acts as a git credential helper: git commands on GitHub HTTPS URLs no longer ask for a password.

### SSH

!!! note "Documentation"
    <https://docs.github.com/en/authentication/connecting-to-github-with-ssh>

The SSH method in a nutshell:

```console
$ ssh-keygen -t ed25519 -f ~/.ssh/id_github -C "bob@leponge.fr"

$ ls ~/.ssh/id_github*
id_github           # <- private key, never ever share it
id_github.pub       # <- public key
```

`ssh-keygen` asks for a passphrase that protects your private key (recommended, an empty passphrase is possible).

Since the key does not have a default name, tell SSH to use it for GitHub by adding these lines to `~/.ssh/config`:

```
Host github.com
    IdentityFile ~/.ssh/id_github
```

Then, add the content of the public key (`~/.ssh/id_github.pub`) in your GitHub Settings under the *SSH and GPG keys* section, and check the connection:

```console
$ ssh -T git@github.com
Hi bobleponge! You've successfully authenticated, but GitHub does not provide shell access.
```

You can then use SSH URLs to access remote git repositories on GitHub such as:

```console
$ git remote -v
origin	git@github.com:xxx/yyy.git (fetch)
origin	git@github.com:xxx/yyy.git (push)
```

An existing local repository can switch from an HTTPS to an SSH URL with:

```console
$ git remote set-url origin git@github.com:xxx/yyy.git
```

## Operations involving remote repositories

### Clone and Fork

Create a local copy of a remote repository.

```console
$ git clone https://github.com/mivinci/pacman.git
```

You can commit your own modifications to this game locally.
However, you cannot push your commits directly to this repository nor propose them.

To contribute to a repository on which you do not have rights, you should:

1. Through GitHub, __fork__ this repository on your GitHub account
2. Clone your own repository locally
3. Push your commits to your repository
4. Through GitHub, you can then issue a pull request from one of your branches to the originally forked repository

### Push

!!! note "Documentation"
    <https://github.com/git-guides/git-push>

You must have rights on the remote repository to push your local commits into it.

Send local commits on the current branch to a remote repository:

```console
$ git status
On branch bugFix
nothing to commit, working tree clean

$ git branch -a
* bugFix
  main
  remotes/origin/HEAD -> origin/main
  remotes/origin/main
```

We worked on the bugFix branch and committed everything locally (our workspace is clean).
By default, git push sends commits to the remote named origin.
But, we cannot push directly since origin does not contain any bugFix branch.

```console
$ git push
fatal: The current branch bugFix has no upstream branch.
To push the current branch and set the remote as upstream, use

    git push --set-upstream origin bugFix

To have this happen automatically for branches without a tracking
upstream, see 'push.autoSetupRemote' in 'git help config'.
```

If the current branch does not exist on origin, you should specify it:

```console
$ git push --set-upstream origin bugFix
```

If the branch already exists on the remote, git push is enough.

!!! tip
    With the following setting, a simple `git push` automatically creates the branch on origin when needed:

    ```console
    $ git config --global push.autoSetupRemote true
    ```

### Pull

!!! note "Documentation"
    <https://github.com/git-guides/git-pull>

Get remote commits into a local repository and update the corresponding workspace.

Example:

```console
$ git pull
remote: Enumerating objects: 17, done.
remote: Counting objects: 100% (17/17), done.
remote: Compressing objects: 100% (6/6), done.
remote: Total 15 (delta 1), reused 15 (delta 1), pack-reused 0
Unpacking objects: 100% (15/15), 1.97 KiB | 503.00 KiB/s, done.
From github.com:bobleponge/MyFirstRepository
   5647bb3..26292da  main       -> origin/main
hint: You have divergent branches and need to specify how to reconcile them.
hint: You can do so by running one of the following commands sometime before
hint: your next pull:
hint:
hint:   git config pull.rebase false  # merge
hint:   git config pull.rebase true   # rebase
hint:   git config pull.ff only       # fast-forward only
hint:
hint: You can replace "git config" with "git config --global" to set a default
hint: preference for all repositories. You can also pass --rebase, --no-rebase,
hint: or --ff-only on the command line to override the configured default per
hint: invocation.
fatal: Need to specify how to reconcile divergent branches.
```

When your local branch and the remote branch both have new commits (divergent branches), git asks you to choose a default policy to reconcile them: merge, rebase or fast-forward only.
I usually rebase my local commits on top of the remote commits (simpler history, see [Merging](merge.md)):

```console
$ git config --global pull.rebase true
```

## Take away

Typical work session involving one branch only:

1. `git pull`, resync your local repository and workspace with origin (get commits from others)
2. work
3. `git add` and `git commit` (go back to 2 if more work is needed)
4. `git pull` resync and resolve conflicts if needed
5. `git push` send all your new commits to origin
6. you can stop working here since your workspace is clean and all your commits have been pushed remotely
