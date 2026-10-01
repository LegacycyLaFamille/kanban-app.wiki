> Page générée depuis [`docs/standards/README.fr.md`](https://github.com/LegacycyLaFamille/kanban-app/blob/feat/S3-board-scoped-kanban/docs/standards/README.fr.md). Modifiez ce fichier dans le dépôt : les modifications faites ici seront écrasées à la prochaine publication.

# Standards du projet

Ce dossier contient les standards d’ingénierie utilisés par le projet de refonte Kanban.

## Point d’entrée

- [Conventions de développement](DEVELOPMENT_CONVENTIONS-FR)

## Standards détaillés

- [Conventions de nommage](NAMING_CONVENTIONS-FR)
- [Conventions Git](GIT_CONVENTIONS-FR)
- [Standards de qualité du code](CODE_QUALITY-FR)
- [Conventions de tests](TESTING_CONVENTIONS-FR)
- [Conventions API et backend](API_CONVENTIONS-FR)
- [Norme d'accessibilité (RGAA)](ACCESSIBILITY_RGAA-FR)
- [Déclaration d'accessibilité (brouillon)](ACCESSIBILITY_STATEMENT-FR)

## Architecture et migration

- [Migration frontend](FRONTEND_MIGRATION-FR)
- [Migration backend](BACKEND_MIGRATION-FR)

Les versions anglaises utilisent les fichiers sans suffixe `.fr.md`.

Le projet suit une stratégie de modernisation incrémentale : conserver l’application existante, mettre en place les garde-fous, migrer progressivement vers TypeScript et l’architecture modulaire cible, puis introduire le domaine Kanban et les infrastructures nécessaires.


## Persistence cible actuelle

L’application legacy auditée utilise une persistence SQLite / MySQL. L’architecture cible migre volontairement la nouvelle couche de données vers **Prisma + PostgreSQL**. Les anciens tickets legacy ne sont pas importés automatiquement car leur propriétaire ne peut pas être déterminé de manière fiable.
