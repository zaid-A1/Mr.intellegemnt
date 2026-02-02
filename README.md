# Mr.Intellegent — Backend

Scaffolded Node.js + TypeScript + Express + Prisma backend with JWT auth.

Quick start:

1. Copy `.env.example` to `.env` and update values.
2. Install deps: `npm install`
3. Start Postgres + API (optional): `docker compose up -d`
4. Run Prisma migrate (local or docker): `npx prisma migrate dev --name init`
5. Start dev server: `npm run dev`

API:
- POST /api/auth/register { email, password, name? }
- POST /api/auth/login { email, password }
- GET /api/auth/me (requires Bearer token)

Notes:
- Edit `prisma/schema.prisma` for models, then run `npx prisma generate` and `npx prisma migrate`.
