For Git & GitHub

Git-GitHub/
│
├── Git & GitHub Introduction.md
└── Git & GitHub Commands.md

Git & GitHub Introduction

What is Git?
Git is a distributed version control system used to track changes in files and source code.

It helps developers:
Track changes
Maintain version history
Collaborate with teams
Rollback changes when needed

Why Git?
Without Git:
project-final.zip
project-final-v2.zip
project-final-latest.zip


With Git:
Commit History

All changes are tracked properly.

What is GitHub?
GitHub is a cloud platform used to store and manage Git repositories.
Git = Version Control Tool
GitHub = Remote Repository Hosting Platform

Flow:
Local System
     ↓
Git
     ↓
GitHub

Git Architecture
Working Directory
        ↓
Staging Area
        ↓
Local Repository
        ↓
GitHub Repository

Working Directory

Where files are created and modified.

Staging Area
Temporary area before commit.

Local Repository
Stores commits on local machine.

Remote Repository
Stores code on GitHub.

What is .git Directory?
When Git is initialized:
git init

Git creates:
.git

This folder stores all Git tracking information.
Never delete the .git folder unless you want to remove Git tracking.

What is HEAD?
HEAD points to the latest commit in the current branch.

Example:
Commit1
Commit2
Commit3 ← HEAD

HEAD always refers to the current working commit.

What is .gitignore?
Used to prevent specific files from being tracked by Git.

Example:
.env
credentials.txt
terraform.tfstate

Real-time use:
Environment files may contain:
Passwords
API Keys
Database Endpoints
Secrets

These should not be pushed to GitHub.

Branching
A branch is an independent line of development.

Example:
main
 │
 └── feature-login

All files from the main branch are copied into the new branch when it is created.
Changes made in one branch do not affect another branch until merged.

Merge
Merge is used to combine changes from one branch into another.

Example:
feature-login
       ↓
      merge
       ↓
      main

Stash
Used to temporarily save uncommitted changes.

Example:
git stash

Useful when switching branches without committing code.

Cherry Pick
Used to copy a specific commit from one branch to another.

Example:
git cherry-pick <commit-id>

Reset vs Revert
Reset
Removes commits from history.

git reset
Revert

Creates a new commit that undoes previous changes.
git revert

Revert is safer in shared repositories.

What is Bitbucket?
Bitbucket is another Git repository hosting platform similar to GitHub.

Popular platforms:
GitHub
Bitbucket
GitLab

What is a Personal Access Token (PAT)?
PAT is used instead of passwords while authenticating with GitHub.

Example:
ghp_xxxxxxxxxxxxxxxxx
Use PAT securely and never expose it publicly.

What are Webhooks?
Webhooks allow GitHub to notify external tools automatically when code changes occur.

Example:
Developer Pushes Code
          ↓
GitHub
          ↓
Webhook
          ↓
Jenkins Build Triggered

Used in CI/CD pipelines.
Real-Time Workflow
Developer
     ↓
Git
     ↓
GitHub
     ↓
Webhook
     ↓
Jenkins
     ↓
Build
     ↓
Deploy

Important Interview Questions
What is Git?
Git is a distributed version control system used to track changes in files and source code.

What is GitHub?
GitHub is a cloud-based repository hosting platform that uses Git.

What is the difference between Git and GitHub?
Git is a tool for version control.
GitHub is a platform that hosts Git repositories.

What is HEAD?
HEAD represents the latest commit of the current branch.

What is the use of .gitignore?
It prevents sensitive or unnecessary files from being tracked by Git.

What is Cherry Pick?
Cherry-pick copies a specific commit from one branch to another.

Why do we use Webhooks?
Webhooks automatically trigger actions such as Jenkins builds when code changes are pushed to GitHub.
After this, create a second file:

Git & GitHub Commands.md
which will contain all commands like:

git init
git status
git add
git commit
git push
git pull
git clone
git branch
git checkout
git switch
git merge
git stash
git reset
git revert
git reflog
git cherry-pick


along with short explanations. This will complete the Git & GitHub section.
