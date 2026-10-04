# CI/CD Wiki

This page houses documentation for things related to our CI/CD pipeline.

# Workflows

## Push checks

- It runs on every push (to every branch)
- Concurrency is enabled (group name: `ci-<github.ref>`) so that in-flight outdated workflow runs from that group are killed
- The workflow has a single job `build-and-test`, which:
    - Checks out code
    - Sets up `.NET 10.0`
    - Restores the projects
    - Builds the projects
    - Runs all tests