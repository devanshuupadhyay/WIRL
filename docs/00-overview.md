# WIRL Overview

**WIRL (Wellness Information Resource Locator)** is a platform that connects people with wellness resources by intelligently matching user needs to available services. It integrates:

- **SAMHSA Treatment Locator Data**
- **211 API**
- **Crisis Helpline Databases**

The platform supports intelligent filtering by:

- Location (geo search, radius)
- Insurance coverage
- Specialties (mental health, substance use, crisis response, etc.)
- Real-time availability (where supported)
- Multi-language support

---

## High-Level Architecture

```mermaid
flowchart TD
  User --> Frontend[Nuxt 3 + Tailwind]
  Frontend --> Backend[FastAPI + SQLAlchemy]
  Backend --> DB[(PostgreSQL)]
  Backend --> Cache[(Redis)]
  Backend --> Search[Meilisearch]
  Backend --> Worker[Dramatiq Tasks]
  Backend --> Auth[OAuth via Authlib]
```
