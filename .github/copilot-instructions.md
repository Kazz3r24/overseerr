# Copilot Instructions for Overseerr

## Project Overview
- **Overseerr** is a TypeScript/Node.js web application for managing media requests, tightly integrated with Plex, Sonarr, and Radarr.
- The backend (in `server/`) is an Express app with TypeORM, job scheduling, and a modular notification system (see `server/lib/notifications/agents/`).
- The frontend (in `src/`) is a Next.js React app.
- Configuration, migrations, and settings are managed in `server/lib/settings.ts` and `server/datasource.ts`.

## Key Workflows
- **Development:**
  - Start dev server: `yarn dev` (runs backend and Next.js frontend together)
  - Build: `yarn build` (see `package.json` for details)
  - Lint: `yarn lint` (ESLint, Prettier, Stylelint)
  - Type-check: `yarn typecheck`
  - Run tests: `yarn cypress:open` (Cypress E2E)
- **Database:**
  - Migrations: `yarn migration:generate`, `yarn migration:run` (TypeORM, see `package.json`)
- **Notifications:**
  - Add/modify notification agents in `server/lib/notifications/agents/` and register in `server/index.ts`.

## Conventions & Patterns
- **Imports:** Use `@server/` and `@src/` aliases (see `tsconfig.json`).
- **Settings:** All persistent settings are managed via `server/lib/settings.ts`.
- **Notifications:** Each agent extends `BaseAgent` and implements `NotificationAgent`.
- **Routes:** API endpoints are organized under `server/routes/`.
- **Frontend:** Use functional React components, hooks, and context from `src/`.
- **Testing:** E2E tests live in `cypress/e2e/`.

## Integration Points
- **Plex:** User authentication, library scan, and user import (see `server/api/plexapi.ts`).
- **Sonarr/Radarr:** Media request fulfillment (see `server/api/sonarr.ts`, `server/api/radarr.ts`).
- **Notifications:** Discord, Email, Gotify, LunaSea, Pushbullet, Pushover, Slack, Telegram, Webhook, WebPush (see `server/lib/notifications/agents/`).

## Tips for AI Agents
- Always check `package.json` for scripts and workflow details.
- Reference `docs/` for user-facing and developer documentation.
- Follow the modular pattern for new notification agents and API routes.
- Use TypeScript types from `server/types/` and `src/types/` for consistency.
- For settings or config changes, update both backend and frontend as needed.

## Key Files & Directories
- `server/index.ts` — Backend entry point, agent registration
- `server/lib/settings.ts` — Settings schema and logic
- `server/lib/notifications/agents/` — Notification agent implementations
- `src/` — Next.js frontend
- `cypress/` — E2E tests
- `docs/` — Documentation

For more, see [README.md](../README.md) and [CONTRIBUTING.md](../CONTRIBUTING.md).
