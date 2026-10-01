> Generated from [`README.md`](https://github.com/LegacycyLaFamille/kanban-app/blob/main/README.md). Edit that file in the repository: changes made here are overwritten on the next publish.

# Kanban Project Documentation

This directory is the entry point for the technical documentation of the incremental modernization of the legacy TodoList into the Kanban application.

## Direction

The project is treated as an enterprise legacy modernization rather than a full rewrite:

```text
Legacy audit
     ↓
Baseline and characterization tests
     ↓
Quality / CI / safety nets
     ↓
Progressive JavaScript → TypeScript migration
     ↓
Architectural refactoring
     ↓
Feature-based frontend
     ↓
Modular-monolith backend
     ↓
Prisma + PostgreSQL
     ↓
Todo → Users / Projects / Tasks / Kanban
     ↓
RabbitMQ / Event-driven
     ↓
Docker / delivery
```

Target architecture:

```text
React + TypeScript
        │
        │ REST / JSON
        ▼
Node.js + Express + TypeScript
        │
        ▼
Controllers
        │
        ▼
Services
        │
   ┌────┴────┐
   ▼         ▼
Repositories Events
   │         │
   ▼         ▼
Prisma    RabbitMQ
   │
   ▼
PostgreSQL
```

The application remains a **modular monolith** and is migrated progressively.

## What the application does today

- **Landing page** on `/`: product presentation, sign in / create an account.
- **Authentication**: register, sign in, session with HTTP-only cookies and refresh, profile.
- **Projects**: CRUD, several **boards** per project, team with **EDITOR / VIEWER** roles and **invitations**.
- **Kanban**: one board per page, drag and drop (with a keyboard alternative), priorities, deadlines, assignment, coloured task cards.
- **My Tasks**, **notifications** (event-driven, RabbitMQ), **data export**, **admin dashboard**.
- **Accessibility**: RGAA checklist, automated axe audit of every page, colour-blind palette.
- **Observability**: OpenTelemetry, Prometheus, Loki, Tempo, Grafana.
- The legacy TodoList has been removed ([ADR-011](ADR-011-remove-legacy-todolist)); its data is archived by a one-shot script.

Not done yet: publishing the accessibility statement, frontend tests in CI.

Route by route: [docs/frontend/FEATURES.md](FEATURES).

## Getting Started

- Backend (API, PostgreSQL, RabbitMQ): [docs/backend/Get_started.md](Get_started)
- Frontend: [frontend/README.md](Frontend-README)
- Whole stack with Docker: set `JWT_SECRET` and `RABBITMQ_PASSWORD` in a root `.env`, run `docker compose up -d`, then open <http://localhost:8080>
- New team member: [docs/team/ONBOARDING.md](ONBOARDING)

## Document Organization

### Audit

- [`audit/LEGACY_AUDIT.md`](LEGACY_AUDIT) — technical audit of the legacy repository (also in [French](LEGACY_AUDIT-FR)).
- [`audit/AUTH_AUDIT.md`](AUTH_AUDIT) — authentication audit (S3-07): findings, fixes, evidence
- [`audit/AUTHORIZATION_AUDIT.md`](AUTHORIZATION_AUDIT) — authorization audit (S3-08): owner / member / outsider matrix

### Architecture and decisions

- [`architecture/FRONTEND_MIGRATION.md`](FRONTEND_MIGRATION) — frontend migration strategy and current state
- [`architecture/BACKEND_MIGRATION.md`](BACKEND_MIGRATION) — backend migration strategy, data model, authorization
- [`adr/`](ADR-Index) — Architecture Decision Records (ADR-001 to ADR-011)

### Backend

- [`backend/Get_started.md`](Get_started) — local setup, database updates
- [`backend/PROJECTS_AND_ACCESS.md`](PROJECTS_AND_ACCESS) — roles, invitations, boards, assignment
- [`backend/EVENTS.md`](EVENTS) — domain events and the event bus
- [`backend/RABBITMQ.md`](RABBITMQ) — RabbitMQ configuration and topology
- [`backend/NOTIFICATIONS.md`](NOTIFICATIONS) — who is notified, API, frontend
- [`backend/ADMIN_ROLE.md`](ADMIN_ROLE) — system admin role
- [`backend/DATA_EXPORT.md`](DATA_EXPORT) — user data export
- [`backend/LEGACY_DATA_MIGRATION.md`](LEGACY_DATA_MIGRATION) — archiving legacy todos
- [`backend/OBSERVABILITY.md`](OBSERVABILITY), [`backend/OBSERVABILITY_DEMO.md`](OBSERVABILITY_DEMO) — metrics, logs, traces, dashboards
- [`backend/INTEGRATION_TESTS.md`](INTEGRATION_TESTS) — tests against real PostgreSQL and RabbitMQ
- API reference: `backend/docs/openapi.yaml`, served at `/api-docs`

### Frontend

- [`frontend/FEATURES.md`](FEATURES) — routes, features, landing page, task colours, colour-blind palette
- [`frontend/TESTING.md`](TESTING) — unit and E2E tests

### Standards

Entry point: [`standards/DEVELOPMENT_CONVENTIONS.md`](DEVELOPMENT_CONVENTIONS) (index: [`standards/README.md`](Standards-Index)).

- [`standards/NAMING_CONVENTIONS.md`](NAMING_CONVENTIONS)
- [`standards/GIT_CONVENTIONS.md`](GIT_CONVENTIONS)
- [`standards/CODE_QUALITY.md`](CODE_QUALITY)
- [`standards/TESTING_CONVENTIONS.md`](TESTING_CONVENTIONS)
- [`standards/API_CONVENTIONS.md`](API_CONVENTIONS)
- [`standards/ACCESSIBILITY_RGAA.md`](ACCESSIBILITY_RGAA) — accessibility rules, audit, known gaps
- [`standards/ACCESSIBILITY_STATEMENT.md`](ACCESSIBILITY_STATEMENT) — accessibility statement (draft)

### Quality and team

- [`quality-gate.md`](quality-gate) — CI checks, coverage, SonarQube
- [`team/ONBOARDING.md`](ONBOARDING) — team organization and onboarding
- [`team/WIKI.md`](WIKI) — how `docs/` is published to the [GitHub Wiki](https://github.com/LegacycyLaFamille/kanban-app/wiki)
- [`benchmarks/benchmarks_report.md`](benchmarks_report) — technology benchmarks

Every document under `adr/`, `architecture/`, `standards/` and `team/` has a French version (`.fr.md`).

## Current Key Decisions

- React is retained and progressively migrated to TypeScript.
- Node.js and Express are retained on the backend.
- The application exposes a REST API.
- The target backend uses `Controller → Service → Repository`.
- Prisma is the target ORM.
- PostgreSQL is the target persistence engine.
- Existing `todo_items` records are not migrated into users' projects because reliable ownership cannot be established from the legacy model; they are kept in a read-only `LegacyTodoItem` archive.
- Users are informed before the upgrade so they can preserve relevant information and recreate still-needed tasks after account creation and authentication.
- RabbitMQ provides the event-driven workflow.
- Project access is decided in one place (`ProjectAccessGuard`): owner, EDITOR and VIEWER roles.
- The landing page is served on `/` (ADR-010); the legacy TodoList is removed, its data kept in the `LegacyTodoItem` archive (ADR-011, proposed).
- Docker, GitHub Actions, ESLint, tests, coverage, and static quality analysis are part of the modernization.
