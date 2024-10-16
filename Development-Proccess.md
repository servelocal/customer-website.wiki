Here’s an example of a GitHub wiki page outlining your development process, using "dev" instead of "develop." You can copy and paste this structure and modify it as needed:

```markdown
# Development Process

## Introduction
This document outlines the development process for our project, detailing the branching strategy, issue management, and code review processes. Adhering to these guidelines ensures a smooth and efficient workflow.

## Branching Strategy

- **Main Branches**
  - `main`: This branch contains production-ready code.
  - `dev`: This branch is for the latest development changes that will eventually be merged into `main`.

- **Feature Branches**
  - Naming convention: `feature/<feature-name>`
  - Create a new branch for each feature from `dev`.
  
  ```bash
  git checkout dev
  git checkout -b feature/new-user-authentication
  ```

- **Hotfix Branches**
  - Naming convention: `hotfix/<issue-name>`
  - Create a new branch for urgent bug fixes from `main`.
  
  ```bash
  git checkout main
  git checkout -b hotfix/fix-login-bug
  ```

## Merging Changes
- Merge feature branches into `dev` using pull requests (PRs).
- Ensure all code is reviewed and passes tests before merging.
- Use the “Squash and merge” strategy for a cleaner commit history.

## Issues Management

- **Creating Issues**:
  - Use issues for bugs, feature requests, and tasks.
  - Follow the template if available, including the title, description, steps to reproduce (for bugs), and labels (bug, enhancement, etc.).

- **Assigning Issues**:
  - Assign issues to team members responsible for resolving them.
  - Set appropriate milestones for larger projects.

- **Closing Issues**:
  - Reference the issue in the PR that resolves it (e.g., “Closes #123”).
  - Close the issue once the PR is merged.

## Code Reviews
- All code changes must go through a code review process.
- Reviewers should check for code quality, adherence to standards, and test coverage.
- Provide constructive feedback and request changes when necessary.

## Documentation
- Update the documentation as needed whenever code changes are made.
- Use comments within the code to explain complex logic.
- Ensure `README.md` is up-to-date with setup instructions and usage guidelines.

## Versioning
- Follow semantic versioning (MAJOR.MINOR.PATCH) for releases.
- Increment version numbers according to the type of changes made.

## Continuous Integration/Continuous Deployment (CI/CD)
- Outline any CI/CD tools in use (e.g., GitHub Actions).
- Describe how to configure and trigger builds or deployments.
```

You can adjust any of the sections or details to better fit your project's needs. Let me know if you’d like to add or change anything!