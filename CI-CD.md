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

## Line and branch coverage

- It is triggered whenever a new pull request to `main` is created
- Concurrency is enabled (group name: `pr-<pull_request_number>`) so that in-flight outdated workflow runs from that group are killed
- Runs a singular job called `build-test-coverage`:
    - Checks out code, sets up `.NET 10.0`
    - Restores and builds `.NET` projects
    - Runs tests while collecting code coverage
    - Installs `Report Generator` tool
    - Enforces that the line coverage is greater than or equal to the CI/CD variable `LINE_COVERAGE_THRESHOLD`
    - Enforces that the branch coverage is greater than or equal to the CI/CD variable `BRANCH_COVERAGE_THRESHOLD`
    - Create an artifact with the code coverage information
    - Post a comment on the PR with the code coverage info
    - Add code coverage info in run summary

> [!NOTE]
> `LINE_COVERAGE_THRESHOLD` and `BRANCH_COVERAGE_THRESHOLD` are expected to be CI/CD variables. If they are found to be undefined, they fall back to the following defaults:
> | Variable | Default value |
> |-|-|
> | `LINE_COVERAGE_THRESHOLD` | 80 |
> | `BRANCH_COVERAGE_THRESHOLD` | 80 |