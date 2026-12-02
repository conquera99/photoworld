# Photoworld

An open-source photography portfolio and built-in back-office CMS powered by **Next.js 16 (App Router)**, **React 19**, **TypeScript**, **Prisma**, **NextAuth v5**, and **Ant Design 6**.

## Preview

![Portfolio Preview](https://github.com/conquera99/photoworld/blob/master/screenshot/ss1.gif)
![Admin CMS Preview](https://github.com/conquera99/photoworld/blob/master/screenshot/ss2.gif)

## Features

- **Public Portfolio**
  - Home showcase, filterable category gallery (`/category/[catId]`), picture detail view (`/pictures/[id]`), modal lightbox, and About page (`/about`).
- **Back-Office CMS (`/admin`)**
  - Authentication via NextAuth v5
  - Dashboard (`/admin/dashboard`)
  - Categories management (create, edit, activate/deactivate, delete)
  - Pictures management (create, edit, publish/unpublish, delete)
  - Site configuration module
- **Built-in API & Database Layer**
  - Next.js Route Handlers under `src/app/api/` backed by Prisma ORM (`prisma/schema.prisma`).

## Tech Stack

- **Framework**: Next.js 16 (App Router, Turbopack), React 19, TypeScript
- **Database & ORM**: Prisma (`mysql` default; easily switchable to PostgreSQL)
- **Authentication**: NextAuth v5 (`next-auth`)
- **Admin UI**: Ant Design 6

---

## Local Development

### 1. Clone and install dependencies

```bash
git clone https://github.com/conquera99/photoworld.git
cd photoworld
npm install
```

### 2. Configure environment variables

Copy `.env.template` to `.env` and fill in your values:

```bash
cp .env.template .env
```

```env
# Database connection string (MySQL by default)
DATABASE_URL="mysql://USER:PASSWORD@HOST:3306/photoworld"

# NextAuth v5 secret (generate with: npx auth secret)
AUTH_SECRET="replace-with-a-random-32-byte-secret"

# Public base URL for API & media assets
NEXT_PUBLIC_API_URL="http://localhost:3000/api/"
```

### 3. Push schema and seed initial data

```bash
npx prisma generate
npm run db:push
npm run db:seed
```

> Use `npm run db:studio` at any time to inspect or edit records visually with Prisma Studio.

### 4. Run the development server

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) for the portfolio and [http://localhost:3000/admin](http://localhost:3000/admin) for the back-office CMS.

---

## Database Provider Integration

`prisma/schema.prisma` is configured for **MySQL** by default (`provider = "mysql"`), making it compatible out of the box with PlanetScale, TiDB Cloud, Aiven, Railway, and self-hosted MySQL. You can also switch to PostgreSQL providers (Neon, Supabase, RDS) in one line.

### Option 1: PlanetScale (MySQL / Vitess)

1. Create a database (e.g., `photoworld`) in the [PlanetScale dashboard](https://planetscale.com/) and create a production branch password with **Prisma** format selected.
2. Set `DATABASE_URL` in your `.env` (or hosting provider secrets) using the Prisma connection string with TLS enabled:

   ```env
   DATABASE_URL="mysql://<USERNAME>:<PASSWORD>@<HOST>.connect.psdb.cloud/photoworld?sslaccept=strict"
   ```

3. **Foreign key configuration (important for PlanetScale)**:
   - **Recommended (native FKs)**: Enable **Foreign Key Constraints** in your PlanetScale database settings (*Settings → Beta features / Foreign key constraints*). No schema change is required.
   - **Alternative (Prisma-emulated relations)**: If foreign key constraints are disabled on your PlanetScale database, add `relationMode = "prisma"` to `datasource db` in `prisma/schema.prisma` and add `@@index([picCategoryName])` inside `model Picture`:

     ```prisma
     datasource db {
         provider     = "mysql"
         url          = env("DATABASE_URL")
         relationMode = "prisma"
     }
     ```

4. Push the schema and seed initial categories (PlanetScale uses `db push` rather than `migrate dev`):

   ```bash
   npx prisma generate
   npm run db:push
   npm run db:seed
   ```

### Option 2: TiDB Cloud / Aiven / Railway / Self-Hosted MySQL

Any standard MySQL 8+ provider works with the default `prisma/schema.prisma`:

- **TiDB Cloud (Serverless MySQL)**:
  ```env
  DATABASE_URL="mysql://<USER>:<PASSWORD>@gateway01.<region>.prod.aws.tidbcloud.com:4000/photoworld?sslaccept=strict"
  ```
- **Aiven / DigitalOcean Managed MySQL**:
  ```env
  DATABASE_URL="mysql://<USER>:<PASSWORD>@<HOST>:<PORT>/photoworld?ssl-mode=REQUIRED"
  ```
- **Railway MySQL**:
  Copy the `MYSQL_URL` variable provided by the Railway MySQL service directly into `DATABASE_URL`.
- **Self-Hosted MySQL (Docker)**:
  ```bash
  docker run -d --name photoworld-mysql \
    -e MYSQL_ROOT_PASSWORD=secret \
    -e MYSQL_DATABASE=photoworld \
    -p 3306:3306 mysql:8
  ```
  ```env
  DATABASE_URL="mysql://root:secret@127.0.0.1:3306/photoworld"
  ```

Then apply the schema:

```bash
npx prisma generate
npm run db:push
npm run db:seed
```

### Option 3: PostgreSQL Providers (Neon, Supabase, Railway Postgres, AWS RDS)

To use PostgreSQL instead of MySQL:

1. Update `datasource db` in `prisma/schema.prisma`:

   ```prisma
   datasource db {
       provider = "postgresql"
       url      = env("DATABASE_URL")
   }
   ```

2. Set `DATABASE_URL` for your provider:
   - **Neon**:
     ```env
     DATABASE_URL="postgresql://<USER>:<PASSWORD>@<ENDPOINT>.neon.tech/photoworld?sslmode=require"
     ```
   - **Supabase** (use the session/direct connection string for schema push, or add `directUrl` for PgBouncer transaction pooling):
     ```env
     DATABASE_URL="postgresql://postgres:<PASSWORD>@db.<PROJECT_REF>.supabase.co:5432/postgres?sslmode=require"
     ```
   - **Railway / Render / RDS PostgreSQL**:
     ```env
     DATABASE_URL="postgresql://<USER>:<PASSWORD>@<HOST>:5432/photoworld?sslmode=require"
     ```

3. Regenerate the client and push the schema:

   ```bash
   npx prisma generate
   npm run db:push
   npm run db:seed
   ```

> If you maintain migrations across providers, remove existing MySQL migrations in `prisma/migrations/` before running `npm run db:migrate` against PostgreSQL.

---

## Deploying to Production

### Deploy on Vercel (Recommended with PlanetScale / TiDB / Neon)

1. Push your fork to GitHub and import the repository in [Vercel](https://vercel.com/).
2. Configure **Environment Variables** in Project Settings:
   - `DATABASE_URL` — your PlanetScale, TiDB Cloud, Neon, or Supabase connection string
   - `AUTH_SECRET` — strong random secret (`npx auth secret`)
   - `NEXT_PUBLIC_API_URL` — your production API/media base URL (e.g., `https://your-domain.com/api/`)
3. Set the **Build Command** so Prisma Client is generated during deployment:

   ```bash
   npx prisma generate && npm run build
   ```

4. Push your schema to the production database once from your local machine (or CI) pointing `DATABASE_URL` at production:

   ```bash
   npm run db:push
   npm run db:seed
   ```

> **Note on media storage on serverless hosts**: Vercel's filesystem is read-only/ephemeral at runtime. Host portfolio image assets on object storage (e.g., Cloudflare R2, AWS S3, or an external media host) and point `NEXT_PUBLIC_API_URL` accordingly.

### Deploy on Railway / Render / VPS (Node.js)

1. Provision a Node.js 20+ runtime and attach a MySQL or PostgreSQL database.
2. Set `DATABASE_URL`, `AUTH_SECRET`, and `NEXT_PUBLIC_API_URL`.
3. Run the production build and start commands:

   ```bash
   npm ci
   npx prisma generate
   npm run db:push
   npm run build
   npm run start
   ```

---

## Environment Variables Reference

| Variable | Required | Description |
| --- | --- | --- |
| `DATABASE_URL` | Yes | Prisma database connection string (MySQL by default, or PostgreSQL if switched in `prisma/schema.prisma`) |
| `AUTH_SECRET` | Yes | Secret used by NextAuth v5 to sign session JWTs (`npx auth secret`) |
| `NEXT_PUBLIC_API_URL` | Yes | Base URL used by frontend API/media requests (trailing slash, e.g. `https://example.com/api/`) |

## Available Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start Next.js development server on port 3000 |
| `npm run build` | Build production bundle (runs TypeScript checks) |
| `npm run start` | Start production server |
| `npm run lint` | Run ESLint across `src/` |
| `npm run prettier` | Format JS/JSX/TS/TSX files with Prettier |
| `npm run db:migrate` | Run `prisma migrate dev` |
| `npm run db:push` | Push Prisma schema to database without migration files (recommended for PlanetScale) |
| `npm run db:seed` | Seed default categories via `prisma/seed.ts` |
| `npm run db:studio` | Launch Prisma Studio database UI |
| `ANALYZE=true npm run build` | Build with `@next/bundle-analyzer` |

---

## MIT License

Copyright (c) 2020 Benny

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
