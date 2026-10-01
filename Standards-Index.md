> Generated from [`docs/standards/README.md`](https://github.com/LegacycyLaFamille/kanban-app/blob/feat/S3-board-scoped-kanban/docs/standards/README.md). Edit that file in the repository: changes made here are overwritten on the next publish.

# Project Standards

This directory contains the engineering standards used by the Kanban rework project.

## Entry Point

- [Development Conventions](DEVELOPMENT_CONVENTIONS)

## Detailed Standards

- [Naming Conventions](NAMING_CONVENTIONS)
- [Git Conventions](GIT_CONVENTIONS)
- [Code Quality Standards](CODE_QUALITY)
- [Testing Conventions](TESTING_CONVENTIONS)
- [API and Backend Conventions](API_CONVENTIONS)
- [Accessibility (RGAA) Standard](ACCESSIBILITY_RGAA)
- [Accessibility statement (draft)](ACCESSIBILITY_STATEMENT)

## Architecture and Migration

- [Frontend Migration](FRONTEND_MIGRATION)
- [Backend Migration](BACKEND_MIGRATION)

French versions use the `.fr.md` suffix.

The project follows an incremental modernization strategy: preserve the existing application, establish safety nets, migrate progressively to TypeScript and the target modular architecture, then add the Kanban domain and required infrastructure.


## Current Target Persistence

The audited legacy application uses SQLite / MySQL persistence. The target architecture deliberately migrates the rebuilt persistence layer to **Prisma + PostgreSQL**. Historical legacy tickets are not automatically imported because their ownership cannot be determined reliably.
