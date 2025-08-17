# Technical Specification — WIRL (MVP)

This document outlines the **technical architecture and standards** for the WIRL project.
It serves as a reference for developers, contributors, and maintainers.

---

## 1. Architecture Overview

- **Frontend**: Nuxt 3 (Vue 3) with Tailwind CSS and Flowbite
- **Backend**: FastAPI with Pydantic, SQLAlchemy, Alembic, Dramatiq
- **Database Layer**: PostgreSQL (primary), Redis (caching & queues), Meilisearch (search)
- **Authentication**: Authlib OAuth (login/signup), MFS & Yagmail (multi-factor + email integration)
- **Observability**: Prometheus, Grafana, OpenTelemetry, Structlog, Sentry
- **LLM Integration**: Hugging Face models for intelligent matching
- **Testing**: Cypress (end-to-end)
- **Deployment**: Docker + Render
- **CI/CD**: GitHub Actions

---

## 2. Repository Structure

![alt text](image.png)

**Rationale**:

- Clear separation between frontend, backend, and infra code.
- `.vscode/` and `.github/` for team consistency and automation.
- `docs/` for living technical documentation.
- `.secrets/` inside `infra/` ensures secrets are isolated but excluded from version control.

---

## 3. Development Environment

### IDE & Extensions

- **Core**: VS Code
- **Frontend Productivity**: Vue 3/Nuxt 3, Tailwind IntelliSense, i18n Ally, ESLint, Prettier
- **Backend Productivity**: Python, Pylance, Black Formatter
- **Infrastructure**: Docker, YAML
- **Collaboration & Debugging**: GitLens, Thunder Client, Error Lens, Auto Import

### Editor Settings

- Format on Save:
  - Prettier for JS/TS/Vue
  - Black for Python
- ESLint integrated into Vue/TS
- Tailwind class autocomplete & sorting
- i18n Ally for inline translations

---

## 4. Git & Code Standards

### Git Hygiene

- `.gitignore`: ignores `node_modules`, virtualenvs, caches, IDE clutter, Docker artifacts, and local secrets.
- `.editorconfig`: standardizes coding styles (UTF-8, LF, trim whitespace, newline at EOF).
- Protected branches (planned): `main` (stable), `dev` (integration).
- CI will enforce linting + tests before merge.

### Code Style

- **Frontend**: ESLint + Prettier for Vue/TS/JS
- **Backend**: Black + Pylance + mypy for Python
- **Naming**:
  - snake_case for Python
  - camelCase for JS/TS
  - kebab-case for file/folder names (except Python modules)

---

## 5. Documentation System

Documentation lives in `docs/`, modularized by topics:
