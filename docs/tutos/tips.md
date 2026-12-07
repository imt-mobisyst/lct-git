# Tips

## Ignore files

Some files should never be committed: build results, temporary files, local configurations, ...
List them (or patterns) in a `.gitignore` file at the root of your repository, and commit this file:

```
build/
*.o
.vscode/
```

!!! note "Documentation"
    <https://git-scm.com/docs/gitignore> and templates for many languages: <https://github.com/github/gitignore>

## Sensitive infos in public git repositories

git stores the history of your workspace and you usually push those commits publicly on GitHub for example.

If you stored, committed and publicly pushed a sensitive info (SSH private key, token, password, ...), you should change it. Removing the commit from GitHub is __not__ a solution since the repository might already have been cloned or forked.

!!! danger
    - Never store passwords, tokens or credentials in a git repository
    - Change it immediately if it happens

GitHub scans public repositories and may block a push containing a known type of secret ([push protection](https://docs.github.com/en/code-security/secret-scanning/introduction/about-push-protection)), but do not rely on it.

## Sensitive infos in private git repositories

Using a private git repository is not enough to ensure security.
You should ensure that the `.git` folder is not publicly accessible.
For example, cloning a git repository directly in the `DOCUMENT_ROOT` of a Web server to deploy a web app may make the `.git` folder publicly accessible.

## Using a GUI

Once you understand the basics of git using the git CLI, you can use one of the many [git GUI clients](https://git-scm.com/downloads/guis). You can even use the built-in [VS Code git support](https://code.visualstudio.com/docs/sourcecontrol/overview) (cf. [video tutorial](https://www.youtube.com/watch?v=i_23KUAEtUM)).
