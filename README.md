# e-commerce

Next.js (App Router) + TypeScript + Tailwind CSS + Better Auth + Drizzle ORM + Neon Postgres.

## Setup

```bash
npm install
cp .env.example .env.local   # fill in DATABASE_URL and BETTER_AUTH_SECRET
npm run dev
```

## Scripts

| Script                  | Purpose                                              |
| ----------------------- | ---------------------------------------------------- |
| `npm run dev`           | Start the dev server                                 |
| `npm run build`         | Production build                                     |
| `npm run lint`          | ESLint                                               |
| `npm run typecheck`     | TypeScript check                                     |
| `npm run auth:generate` | Generate Better Auth tables into `src/db/schema/`    |
| `npm run db:generate`   | Generate SQL migrations from the schema              |
| `npm run db:migrate`    | Apply migrations                                     |
| `npm run db:push`       | Push the schema straight to the database (dev only)  |
| `npm run db:studio`     | Open Drizzle Studio                                  |

## Structure

```
src/
  app/
    api/auth/[...all]/route.ts   Better Auth route handler
  db/
    index.ts                     Drizzle client (Neon HTTP driver)
    schema/index.ts              Schema barrel (empty)
  lib/
    auth.ts                      Better Auth server instance
    auth-client.ts               Better Auth React client
drizzle.config.ts                drizzle-kit config
```
