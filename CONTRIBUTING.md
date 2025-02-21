# Contributing to the Project 📝

welcome to the web-wizards GitHub repo!

This document provides guidelines to help maintain a clear and efficient workflow for all contributors. Please read and follow these guidelines when contributing to the repository. 🚀

***
## Branch Naming Conventions

| Branch Type | Format | Branch Origin | Description |
|-------------|--------|---------------|-------------|
| **Main** | `main` | default | Primary branch with stable and tested code containing production ready code |
| **Development** | `dev` | `main` | Active branch for Ongoing Development |
| **Feature** | `feature/<project-directory>-<short-description>` | `dev` | For developing new features or enhancements specific to a project directory|
| **Bugfix**   | `bugfix/<project-directory>-<short-description>` | `dev` | Fixing a bug found in development | Fixes identified before release |
| **Hotfix**   | `hotfix/<user>/<project-directory>-<short-description>` | `main` | Urgent bug fixes in production | Used for critical fixes, merged back to `dev` |
| **Release**  | `release/<version>` | `dev` | Preparing a new release version | Final testing before merging to `main` |
| **Experimental** | `experimental/<user>/<short-description>` | `dev` | Testing new ideas or experimental features | May never be merged, used for trials |
| **Chore**  | `chore/<short-description>` | `dev` | Small maintenance tasks | Code refactoring, minor fixes, CI/CD updates |

***
## Commit Messages
Follow the [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/#specification) specification for writing commit messages:

### Format 
```
<type>(<scope>): <subject>
<body>
<footer>
```
### Types
- feat: A new feature.
- fix: A bug fix.
- docs: Documentation updates.
- style: Code style changes (formatting, no code logic changes).
- refactor: Code refactoring (neither a fix nor a feature).
- test: Adding or updating tests.
- chore: Maintenance tasks (build processes, dependency updates).

### Scopes
- api
### Examples
- feat(api)!: send an email to the customer when a product is shipped
- docs: correct spelling of CHANGELOG
- style: remove empty line

***
## Pull Request Guidelines