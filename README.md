# Issue Tracking Dashboard

A full-stack issue tracker: create, browse, and edit issues written in Markdown, with a typed API and a PostgreSQL database behind it.

![Issues list](docs/screenshots/issues-list.png)

|                    Issue detail                    |        Edit with live Markdown preview         |
| :------------------------------------------------: | :--------------------------------------------: |
| ![Issue detail](docs/screenshots/issue-detail.png) | ![Edit issue](docs/screenshots/issue-edit.png) |

> **Live demo:** _not deployed yet_ — run it locally in about two minutes (see [Getting started](#getting-started)).

## What it does

- Create issues with a title and a Markdown description (live split-pane editor)
- List all issues with status badges and creation dates; responsive layout that collapses columns on small screens
- View an issue with rendered Markdown, and edit it in place
- Validated JSON API (`/api/issues`, `/api/issues/:id`) that returns field-level errors

## Tech stack

| Area       | Choice                                                                  |
| ---------- | ----------------------------------------------------------------------- |
| Framework  | Next.js 16 (App Router, Server Components, route handlers), React 19    |
| Language   | TypeScript (strict)                                                     |
| Database   | PostgreSQL via Prisma 7 (`@prisma/adapter-pg` driver adapter)           |
| Validation | Zod, shared between the form and the API                                |
| Forms      | react-hook-form + `@hookform/resolvers`                                 |
| UI         | Radix UI Themes, Tailwind CSS 4, react-markdown, `@uiw/react-md-editor` |
| Tooling    | ESLint 9 (flat config), Prettier, Docker Compose for local Postgres     |

## Getting started

Requirements: Node.js 20.19+ and a PostgreSQL database (Docker Compose file included).

```bash
git clone <this-repo> && cd issue-tracker
npm install

cp .env.example .env          # DATABASE_URL points at the Compose database
docker compose up -d          # or point DATABASE_URL at any Postgres you have
npx prisma migrate deploy     # create the schema
npm run dev                   # http://localhost:3000
```

Other scripts: `npm run build`, `npm run lint`, `npm run typecheck`, `npm run format`.

## Project structure

```
app/
  api/issues/          REST route handlers (GET, POST, PATCH)
  issues/              list, detail, new and edit pages (+ loading skeletons)
  issues/_components/  IssueForm, shared by "new" and "edit"
  components/          small reusable UI pieces (Link, Spinner, StatusBadge, ErrorMessage)
  validationSchema.ts  Zod schema: single source of truth for issue input
lib/prisma.ts          Prisma client singleton
prisma/                schema and migrations
docs/screenshots/      images used in this README
```

## Key technical decisions

- **One validation schema, two enforcement points.** `validationSchema.ts` drives the client form (instant feedback) and the API handlers (the actual trust boundary). The client can never be more permissive than the server, and the form's TypeScript type is inferred from the same schema.
- **The API writes only validated data.** Handlers persist `validation.data` rather than the raw request body, so extra fields (`id`, `status`, `createdAt`) in a request are ignored instead of being written to the database.
- **Server Components for reads, API routes for writes.** List and detail pages query Prisma directly on the server (no client-side fetching or loading state to manage); mutations go through the API from the form.
- **Prisma 7 with the `pg` driver adapter and a dev-safe singleton**, so hot reloading doesn't exhaust database connections.
- **Loading UI per route** (`loading.tsx` skeletons) so navigation never shows a blank page.

## My role

Solo project: I designed and built everything — data model, API, UI, and tooling — and the commit history (~30 incremental commits) reflects how it was built.

## Roadmap

Status changes from the UI, delete, filtering/sorting/pagination, authentication and assignees, automated tests, and a hosted demo.

## License

[MIT](LICENSE)
