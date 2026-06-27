# AgroVoice Backend

Central API for AgroVoice, a voice-first agricultural marketplace. Field agents register farmers, capture produce details by voice, and the backend handles transcription, listing extraction, image analysis, and a buyer marketplace. The React frontend never calls the Snwolley AI APIs directly; all AI requests pass through this backend.

## Tech stack

- Node.js + Express + TypeScript
- PostgreSQL + Prisma ORM
- JWT auth + bcrypt
- Zod validation
- Helmet, CORS, express-rate-limit
- Multer (uploads), Axios (Snwolley client)

## Getting started

```bash
cd server
npm install
cp .env.example .env   # then fill in DATABASE_URL and JWT_SECRET
npm run prisma:migrate -- --name init
npm run seed
npm run dev
```

Server runs on `http://localhost:5000`. Health check: `GET /api/health`.

## Scripts

| Script | Description |
| --- | --- |
| `npm run dev` | Start dev server with hot reload (tsx watch) |
| `npm run build` | Generate Prisma client + compile TypeScript |
| `npm start` | Run compiled server from `dist/` |
| `npm run prisma:migrate` | Create/apply a migration |
| `npm run prisma:studio` | Open Prisma Studio |
| `npm run seed` | Seed admin + test users |

## Status

- Phase 1 (foundation) and Phase 2 (auth + roles) implemented.
- Full Prisma schema defined for all phases.
- Phases 3-11 are scaffolded as placeholders.

## Auth endpoints

| Method | Path | Access |
| --- | --- | --- |
| POST | `/api/auth/register` | Public (BUYER only) |
| POST | `/api/auth/login` | Public |
| GET | `/api/auth/me` | Authenticated |
| POST | `/api/auth/logout` | Authenticated |
| POST | `/api/admin/agents` | ADMIN only |

## Seeded accounts

After `npm run seed`:

- Admin: `admin@agrovoice.test` / `Admin123!`
- Field agent: `agent@agrovoice.test` / `Agent123!`
- Buyer: `buyer@agrovoice.test` / `Buyer123!`

## Environment

See `.env.example`. Never commit `.env`. Never expose Snwolley keys to the frontend.

## Deploy to Heroku (monorepo — uses `server/` folder)

The repo root contains `.buildpacks` so Heroku deploys only the **`server/`** subfolder.

### 1. Create the app (Heroku Dashboard)

1. [dashboard.heroku.com](https://dashboard.heroku.com) → **New** → **Create new app**.
2. **Deploy** tab → **Deployment method** → **GitHub** → connect `nabbi007/project-name-`.
3. Enable **Automatic deploys** from `main` (optional).

### 2. Buildpacks (Settings → Buildpacks)

Should auto-detect from `.buildpacks` in the repo. If not, add **in this order**:

1. `https://github.com/timanovsky/subdir-heroku-buildpack`
2. `heroku/nodejs`

### 3. Config Vars (Settings → Config Vars)

| Key | Value |
| --- | --- |
| `PROJECT_PATH` | `server` |
| `NODE_ENV` | `production` |
| `JWT_SECRET` | long random string (16+ chars) |
| `JWT_EXPIRES_IN` | `1d` |
| `DATABASE_URL` | Neon **pooled** URL |
| `DIRECT_URL` | Neon **direct** URL (no `-pooler` host) |
| `CLIENT_URL` | your frontend URL (CORS), e.g. `https://your-app.vercel.app` |
| `SNWOLLEY_BASE_URL` | `https://v1.snwolley.ai` |
| `SNWOLLEY_HACKATHON_API_KEY` | team key |
| `SNWOLLEY_AGENT_API_KEY` | platform key |
| `SNWOLLEY_AGENT_ID` | e.g. `230` |
| `SNWOLLEY_TIMEOUT` | `60000` |
| `CLOUDINARY_CLOUD_NAME` | your cloud name |
| `CLOUDINARY_API_KEY` | your key |
| `CLOUDINARY_API_SECRET` | your secret |
| `CLOUDINARY_FOLDER` | `agrovoice` |

Heroku sets `PORT` automatically — do not override it.

### 4. Deploy

Click **Deploy Branch** (or push to `main` if auto-deploy is on).

Build runs: `npm install` → `npm run build` (TypeScript + Prisma) → release runs `prisma migrate deploy` → web dyno starts `npm start`.

### 5. Verify

```text
GET https://<your-app>.herokuapp.com/api/health
```

### 6. Seed test users (once)

From your machine (with repo cloned):

```bash
cd server
DATABASE_URL="<heroku DATABASE_URL>" DIRECT_URL="<heroku DIRECT_URL>" npm run seed
```

Or copy vars from Heroku **Settings → Config Vars**.

### 7. Point the frontend

```env
VITE_API_URL=https://<your-app>.herokuapp.com/api
```

Set `CLIENT_URL` on Heroku to match wherever the React app is hosted.
