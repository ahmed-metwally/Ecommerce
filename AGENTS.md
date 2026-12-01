# Ecommerce — Agent Instructions

## Agent skills

### Issue tracker

Issues live in this repo's GitHub Issues, managed with the `gh` CLI. See `docs/agents/issue-tracker.md`.

### Domain docs

Single-context: `GLOSSARY.md` and `docs/adr/` at the repo root. See `docs/agents/domain.md`.

## Specialized agents

Subagents live in `.claude/agents/`. Pick the one that owns the layer you are changing; for a feature that spans layers, go in order database → backend → frontend / mobile, passing the agreed contract between them.

| Agent | Use it for |
| --- | --- |
| `frontend` | Web storefront and admin UI: pages, components, styling, client state, calling APIs |
| `backend` | API endpoints, business logic (cart, orders, payments, inventory, auth), jobs, integrations |
| `database` | Schema, migrations, indexes, constraints, seed data, query performance |
| `mobile` | iOS/Android app: screens, navigation, push, deep links, secure storage, offline |

## Tech stack

- Frontend: Next.js (React, TypeScript)
- Backend: Python, Django, Django REST Framework
- Database: PostgreSQL (via Django models and migrations)
- Mobile: Flutter (iOS and Android)

Each agent's `## Stack` section has the details for its layer.
