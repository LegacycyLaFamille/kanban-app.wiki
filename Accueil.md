> Page générée depuis [`README.fr.md`](https://github.com/LegacycyLaFamille/kanban-app/blob/main/README.fr.md). Modifiez ce fichier dans le dépôt : les modifications faites ici seront écrasées à la prochaine publication.

# Documentation du projet Kanban

Ce dossier constitue le point d’entrée de la documentation technique du projet de modernisation de la TodoList legacy vers l’application Kanban.

## Ligne directrice

Le projet est traité comme la modernisation incrémentale d’une application legacy d’entreprise :

```text
Audit du legacy
      ↓
Baseline et tests de caractérisation
      ↓
Qualité / CI / garde-fous
      ↓
Migration progressive JavaScript → TypeScript
      ↓
Refactor architectural
      ↓
Frontend feature-based
      ↓
Backend monolithe modulaire
      ↓
Prisma + PostgreSQL
      ↓
Todo → Users / Projects / Tasks / Kanban
      ↓
RabbitMQ / Event-driven
      ↓
Docker / livraison
```

La cible technique principale est :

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

L’application reste un **monolithe modulaire**. La migration est progressive et non une réécriture complète.

## Ce que fait l'application aujourd'hui

- **Landing page** sur `/` : présentation du produit, connexion / création de compte.
- **Authentification** : inscription, connexion, session par cookies HTTP-only avec rafraîchissement, profil.
- **Projets** : CRUD, plusieurs **boards** par projet, équipe avec rôles **EDITOR / VIEWER** et **invitations**.
- **Kanban** : un board par page, glisser-déposer (avec alternative clavier), priorités, échéances, assignation, cartes colorées.
- **My Tasks**, **notifications** (événementielles, RabbitMQ), **export de données**, **tableau de bord admin**.
- **Accessibilité** : checklist RGAA, audit axe automatisé de toutes les pages, palette daltonienne.
- **Observabilité** : OpenTelemetry, Prometheus, Loki, Tempo, Grafana.
- La TodoList legacy a été retirée ([ADR-011](ADR-011-remove-legacy-todolist-FR)) ; ses données sont archivées par un script ponctuel.

Pas encore fait : publication de la déclaration d'accessibilité, tests frontend en CI.

Route par route : [docs/frontend/FEATURES.md](FEATURES).

## Démarrer

- Backend (API, PostgreSQL, RabbitMQ) : [docs/backend/Get_started.md](Get_started)
- Frontend : [frontend/README.md](Frontend-README)
- Toute la stack avec Docker : renseigner `JWT_SECRET` et `RABBITMQ_PASSWORD` dans un `.env` à la racine, lancer `docker compose up -d`, puis ouvrir <http://localhost:8080>
- Nouveau membre de l'équipe : [docs/team/ONBOARDING.fr.md](ONBOARDING-FR)

## Organisation des documents

### Audit

- [`audit/LEGACY_AUDIT.fr.md`](LEGACY_AUDIT-FR) — état des lieux technique complet du repository legacy : stack, versions, architecture, dette technique, sécurité, tests, CI/CD, Docker, persistence et recommandations.
- [`audit/AUTH_AUDIT.fr.md`](AUTH_AUDIT-FR) — audit de l'authentification (S3-07) : constats, corrections, preuves
- [`audit/AUTHORIZATION_AUDIT.fr.md`](AUTHORIZATION_AUDIT-FR) — audit des autorisations (S3-08) : matrice propriétaire / membre / extérieur

### Architecture et décisions

- [`architecture/FRONTEND_MIGRATION.fr.md`](FRONTEND_MIGRATION-FR) — stratégie de migration du frontend et état actuel
- [`architecture/BACKEND_MIGRATION.fr.md`](BACKEND_MIGRATION-FR) — stratégie de migration du backend, modèle de données, autorisations
- [`adr/`](ADR-Index-FR) — décisions d'architecture (ADR-001 à ADR-011)

### Backend (en anglais)

- [`backend/Get_started.md`](Get_started) — installation locale, mise à jour de la base
- [`backend/PROJECTS_AND_ACCESS.md`](PROJECTS_AND_ACCESS) — rôles, invitations, boards, assignation
- [`backend/EVENTS.md`](EVENTS) — événements métier et bus d'événements
- [`backend/RABBITMQ.md`](RABBITMQ) — configuration et topologie RabbitMQ
- [`backend/NOTIFICATIONS.md`](NOTIFICATIONS) — qui est notifié, API, frontend
- [`backend/ADMIN_ROLE.md`](ADMIN_ROLE) — rôle administrateur
- [`backend/DATA_EXPORT.md`](DATA_EXPORT) — export des données utilisateur
- [`backend/LEGACY_DATA_MIGRATION.md`](LEGACY_DATA_MIGRATION) — archivage des todos legacy
- [`backend/OBSERVABILITY.md`](OBSERVABILITY), [`backend/OBSERVABILITY_DEMO.md`](OBSERVABILITY_DEMO) — métriques, logs, traces, dashboards
- [`backend/INTEGRATION_TESTS.md`](INTEGRATION_TESTS) — tests contre un vrai PostgreSQL et RabbitMQ
- Référence de l'API : `backend/docs/openapi.yaml`, servie sur `/api-docs`

### Frontend (en anglais)

- [`frontend/FEATURES.md`](FEATURES) — routes, fonctionnalités, landing page, couleurs des tâches, palette daltonienne
- [`frontend/TESTING.md`](TESTING) — tests unitaires et E2E

### Standards de développement

Point d'entrée : [`standards/DEVELOPMENT_CONVENTIONS.fr.md`](DEVELOPMENT_CONVENTIONS-FR) (index : [`standards/README.fr.md`](Standards-Index-FR)).

- [`standards/NAMING_CONVENTIONS.fr.md`](NAMING_CONVENTIONS-FR)
- [`standards/GIT_CONVENTIONS.fr.md`](GIT_CONVENTIONS-FR)
- [`standards/CODE_QUALITY.fr.md`](CODE_QUALITY-FR)
- [`standards/TESTING_CONVENTIONS.fr.md`](TESTING_CONVENTIONS-FR)
- [`standards/API_CONVENTIONS.fr.md`](API_CONVENTIONS-FR)
- [`standards/ACCESSIBILITY_RGAA.fr.md`](ACCESSIBILITY_RGAA-FR) — règles d'accessibilité, audit, manques connus
- [`standards/ACCESSIBILITY_STATEMENT.fr.md`](ACCESSIBILITY_STATEMENT-FR) — déclaration d'accessibilité (brouillon)

### Qualité et équipe

- [`quality-gate.md`](quality-gate) — contrôles de CI, couverture, SonarQube (en anglais)
- [`team/ONBOARDING.fr.md`](ONBOARDING-FR) — organisation de l'équipe et intégration
- [`team/WIKI.fr.md`](WIKI-FR) — publication de `docs/` sur le [wiki GitHub](https://github.com/LegacycyLaFamille/kanban-app/wiki)
- [`benchmarks/benchmarks_report.md`](benchmarks_report) — benchmarks technologiques

Les documents de `adr/`, `architecture/`, `standards/` et `team/` existent en français (`.fr.md`) et en anglais.

## Décisions importantes actuellement retenues

- React est conservé et migre progressivement vers TypeScript.
- Node.js et Express sont conservés côté backend.
- L’API reste une API REST.
- Le backend cible suit `Controller → Service → Repository`.
- Prisma est utilisé comme ORM.
- La nouvelle persistence utilise PostgreSQL.
- Les anciennes données `todo_items` ne sont pas migrées dans les projets des utilisateurs, car le legacy ne permet pas d’en déterminer le propriétaire ; elles sont conservées dans une archive en lecture seule (`LegacyTodoItem`).
- Les utilisateurs doivent être prévenus avant la mise à niveau afin de pouvoir conserver les informations nécessaires et recréer les tâches encore pertinentes après authentification.
- RabbitMQ est utilisé pour le workflow event-driven.
- Les droits sur un projet sont décidés à un seul endroit (`ProjectAccessGuard`) : propriétaire, rôles EDITOR et VIEWER.
- La landing page est servie sur `/` (ADR-010) ; la TodoList legacy est retirée, ses données conservées dans l'archive `LegacyTodoItem` (ADR-011, proposé).
- Docker, GitHub Actions, ESLint, tests, couverture et analyse de qualité font partie de la modernisation.
