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