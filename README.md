# Issue Tracking Dashboard

A full-stack issue tracker: create, browse, and edit issues written in Markdown, with a typed API and a PostgreSQL database behind it.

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


## My role

Solo project: I designed and built everything — data model, API, UI, and tooling — and the commit history (~30 incremental commits) reflects how it was built.

## Roadmap

Status changes from the UI, delete, filtering/sorting/pagination, authentication and assignees, automated tests, and a hosted demo.

## License

[MIT](LICENSE)
