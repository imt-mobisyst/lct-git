# Workflows

## Branching models

!!! note "Documentation"
    <https://www.atlassian.com/git/tutorials/comparing-workflows>

Git does not enforce a specific way of working.
Developers of a team must define a common way of managing branches, ... to minimize conflicts and standardize development.

Most well-known workflows:

- The [feature branch workflow](https://www.atlassian.com/git/tutorials/comparing-workflows/feature-branch-workflow): each feature is developed in a dedicated branch and integrated into `main` (usually through a pull request).
Long-lived feature branches lead to integration challenges when they are finally merged.
- The [gitflow workflow](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow): dedicated long-lived branches (`main`, `develop`) plus feature, release and hotfix branches.
It brings complexity and overhead and is now considered a legacy model, mostly suited to software with scheduled releases.
- The [trunk-based development](https://www.atlassian.com/continuous-delivery/continuous-integration/trunk-based-development): developers integrate small changes into `main` (the trunk) very frequently, using short-lived branches at most.
It should solve the [merge hell problem](https://connect2grp.medium.com/branching-strategies-for-the-development-teams-95cafd7806c4) of models with long-lived feature branches.

## Code Review

Whatever the workflow, GitHub eases code review through __pull requests__.

Scenario: Julia develops in a branch named `feature/persistence`.
At some point, Julia will [create a pull request](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request) from her branch `feature/persistence` to `main` for example.

Then, Lisa will review the pull request code, she can ask for modifications (Julia will add more commits), and she may integrate it into `main`.
