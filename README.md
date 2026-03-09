# Props Menu Medusa Backend

Standalone Medusa v2 backend repository for Props Menu.

## Requirements

- Node.js 20+
- npm 10+
- PostgreSQL
- Redis

## Local development

1. Install dependencies:
   ```bash
   npm install
   ```
2. Create env file:
   ```bash
   cp .env.template .env
   ```
3. Update `.env` values.
4. Start development server:
   ```bash
   npm run dev
   ```
5. (Optional) seed data:
   ```bash
   npm run seed
   ```

## Scripts

- `npm run dev` - run Medusa in development mode.
- `npm run build` - build production artifacts to `.medusa/server`.
- `npm run start` - run built Medusa server.
- `npm run seed` - seed store data from `src/scripts/seed.ts`.

## Required environment variables

- `DATABASE_URL` - PostgreSQL connection string.
- `REDIS_URL` - Redis connection string.
- `JWT_SECRET` - secret for JWT signing.
- `COOKIE_SECRET` - secret for cookies.
- `STORE_CORS` - allowed storefront origins.
- `ADMIN_CORS` - allowed admin origins.
- `AUTH_CORS` - allowed auth origins.

Use `.env.template` for complete examples and defaults.
