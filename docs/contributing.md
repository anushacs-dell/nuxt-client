# Contributing to nuxt-client

Thank you for your interest in contributing to the ZOO-Project nuxt-client.

This document describes the development workflow and release procedure followed by the project.

## Development Workflow

All development work must be based on the `develop` branch. The `main` branch is reserved for stable releases.

1. **Create a branch** – Start from the latest `develop` branch and create a feature or fix branch.
2. **Make changes** – Implement your changes and test them locally.
3. **Submit a Pull Request** – Open a PR targeting `develop`.
4. **Review and merge** – After review and approval, merge the changes into `develop`.
5. **Create a release** – Once the changes are ready, create the release from `develop`.
6. **Update main** – After the release, merge `develop` into `main`.

## Branches

| Branch | Purpose |
|---|---|
| `develop` | Development, features, bug fixes and integration. |
| `main` | Stable, released versions. |

## Before Submitting a Pull Request

- Ensure the application builds successfully.
- Run the available tests.
- Keep commits focused and messages clear.
- Target the `develop` branch for all development PRs.

**Note:** Do not merge development changes directly into `main`. All changes must go through `develop` and the release process.