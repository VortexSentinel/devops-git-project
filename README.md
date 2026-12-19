# DevOps Git Project

## Project Overview

This project is part of my DevOps internship assignment.

The goal is to learn Git version control and GitHub workflows through hands-on practice.

## Tools Used

- Git
- GitHub
- Linux Mint XFCE
- Nano Text Editor

## Learning Objectives

- Initialize a Git repository
- Track changes using Git commits
- Work with Git branches
- Create and merge pull requests
- Use .gitignore
- Create Git tags
- Document the project using Markdown

## Git Branching Strategy

This project uses three Git branches to practice version control and collaboration workflows.

### Main Branch

The `main` branch represents the stable version of the project.

### Development Branch

The `dev` branch is used to integrate and review changes before merging them into `main`.

### Feature Branch

The `feature` branch is used to develop new improvements without directly modifying the stable branch.

## Branching Workflow

Changes follow this workflow:

1. Create or update files in the `feature` branch.
2. Commit the changes locally.
3. Push the feature branch to GitHub.
4. Create a pull request from `feature` to `dev`.
5. Review and merge the pull request.
6. Create another pull request from `dev` to `main`.
7. Merge the approved changes into `main`.

## Gitignore Configuration

This project includes a `.gitignore` file to prevent unnecessary files from being tracked by Git.

The configuration includes rules for:

- Environment files
- Python cache files
- Log files
- Temporary files
- Editor configuration files
- Operating system files

### Testing Gitignore

To verify the configuration, I created a temporary log file:

```bash
touch test.log
```

I then checked the repository status:

```bash
git status
```

Git did not display `test.log` as an untracked file because it matched the `*.log` rule.

After testing, I removed the temporary file.

## Git Version Tagging

I created an annotated Git tag to mark a project milestone.

### Tag Information

- Tag name: `v1.0.0`
- Tag type: Annotated
- Tag message: First version of DevOps Git project
- Tagged commit: `95011b4`

### Commands Used

Create the annotated tag:

```bash
git tag -a v1.0.0 -m "First version of DevOps Git project"
```

Verify the tag:

```bash
git show v1.0.0
```

Push the tag to GitHub:

```bash
git push origin v1.0.0
```

### Purpose of Git Tags

Git tags identify specific commits in a repository's history.

Unlike branches, tags normally remain attached to the same commit even when new commits are added.

In this project, `v1.0.0` identifies the version containing the Git branching documentation and `.gitignore` configuration.

## What I Learned

Through this hands-on DevOps Git project, I practiced the following skills:

### Git Fundamentals

- Initializing and configuring a local Git repository.
- Understanding the working directory, staging area, and commits.
- Tracking file changes using Git.
- Reviewing modifications with `git diff`.
- Viewing commit history using `git log`.

### Git Branching and Collaboration

- Creating and switching between Git branches.
- Working with `main`, `dev`, and `feature` branches.
- Understanding how branches maintain separate development histories.
- Creating, reviewing, and merging GitHub pull requests.
- Practicing the `feature` to `dev` to `main` workflow.

### Remote Repository Management

- Connecting a local Git repository to GitHub.
- Uploading commits using `git push`.
- Synchronizing local branches using `git pull`.
- Understanding local and remote-tracking branches.

### Git Configuration and Versioning

- Creating and configuring a `.gitignore` file.
- Testing ignore rules using temporary files.
- Creating annotated Git tags.
- Verifying and pushing tags to GitHub.
- Understanding how tags identify specific commits.

### Project Documentation

- Writing and organizing documentation using Markdown.
- Documenting Git commands and branching workflows.
- Maintaining a README file for a GitHub repository.

## Conclusion

This project helped me build a practical understanding of Git version control and GitHub workflows.

By completing the exercises, I gained hands-on experience with commits, branches, pull requests, merge operations, repository synchronization, Git ignore rules, and version tagging.

These foundational skills will support my continued learning in Cloud Computing and DevOps.