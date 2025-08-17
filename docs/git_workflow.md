# GitHub Workflow - WIRL

This document defines the GitHub workflow and branching strategy for the **WIRL** project.

---

## 1. Branching Model

- **`main`**
  - Always stable, production-ready.
  - Protected branch: no direct commits, only Pull Requests (PRs).
- **Feature branches**
  - Naming: `feature/<short-description>`
  - Examples:
    - `feature/frontend-auth`
    - `feature/backend-api-v1`
- **Bugfix branches**
  - Naming: `fix/<short-description>`
  - Examples:
    - `fix/login-redirect`
    - `fix/db-migration`
- **Docs / Chores**
  - Naming: `docs/<topic>` or `chore/<task>`
  - Examples:
    - `docs/setup-guide`
    - `chore/update-deps`

---

## 2. Commit Conventions

We use [Conventional Commits](https://www.conventionalcommits.org/) for consistency.

- `feat:` → new feature
- `fix:` → bug fix
- `chore:` → maintenance (deps, configs)
- `docs:` → documentation
- `refactor:` → code change, no feature/bug
- `test:` → adding/fixing tests

**Examples:**
