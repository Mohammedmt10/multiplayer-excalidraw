# Multiplayer Excalidraw

Multiplayer Excalidraw is a browser-based collaborative whiteboard inspired by Excalidraw. Create a room, share its name and password, and sketch diagrams together. The canvas sends drawing changes over WebSockets and loads recent saved drawings from PostgreSQL when you open a room.

## What you can do

- Sign up, sign in, and revisit rooms from the dashboard.
- Create a room with a password or join one using its name and password.
- Draw rectangles, circles, lines, and arrows, and add text labels.
- Move shapes with the cursor tool and remove shapes with the eraser.
- Receive drawing additions, moves, and deletions as collaborators make them.

## Project stats

| Metric | Count |
| --- | ---: |
| Runnable apps | 3 |
| Shared workspace packages | 6 |
| Canvas toolbar tools | 7 |
| HTTP routes | 6 |
| Incoming WebSocket message types | 5 |
| Prisma models | 3 |
| Committed database migrations | 5 |

The canvas history request returns up to **50** saved drawing records per room load.

## How it works

| Workspace | Local address | Role |
| --- | --- | --- |
| [`apps/excalidraw-app`](apps/excalidraw-app) | `http://localhost:3000` | Next.js, React, Tailwind CSS, and the browser's Canvas API |
| [`apps/http-backend`](apps/http-backend) | `http://localhost:3001` | Express API for accounts, room management, and drawing history |
| [`apps/ws-backend`](apps/ws-backend) | `ws://localhost:8081` | WebSocket server that handles live drawing events and writes them to the database |
| [`packages/database`](packages/database) | Configured via `DATABASE_URL` | Prisma schema, migrations, and PostgreSQL client shared by both backends |

The remaining [shared packages](packages) provide Zod validation, backend configuration, React UI components, and TypeScript and ESLint presets. The TypeScript monorepo uses pnpm workspaces and Turborepo.

## Run locally

### Prerequisites

- Node.js 20.19 or later in the 20.x series, as required by the workspace and locked Prisma version
- pnpm 8.15.6
- A running PostgreSQL instance and a database for local development

### Install and set up the database

From the repository root, install dependencies:

```bash
pnpm install --frozen-lockfile
```

Create a `.env` file in the repository root using your PostgreSQL connection string and a secret of your choice:

```dotenv
DATABASE_URL='postgresql://USERNAME:PASSWORD@HOST:PORT/DATABASE'
JWT_SECRET='replace-with-a-local-secret'
```

Both backends need the same `JWT_SECRET`. Export the values from the root `.env` in your shell, then generate the Prisma client and apply the existing migrations:

```bash
set -a
. ./.env
set +a
pnpm --filter @repo/db db:generate
pnpm --filter @repo/db db:deploy
```

### Start the three apps

Run each command from the repository root in its own terminal. The backends use [`tsx`](https://tsx.hirok.io/) here because their shared workspace packages export TypeScript source files.

```bash
pnpm --filter excalidraw-app dev
```

```bash
pnpm dlx tsx --env-file=.env apps/http-backend/src/index.ts
```

```bash
pnpm dlx tsx --env-file=.env apps/ws-backend/src/index.ts
```

Open [`http://localhost:3000`](http://localhost:3000). The frontend uses fixed localhost URLs in [`app/config.ts`](apps/excalidraw-app/app/config.ts) and in its sign-in and room redirects.

### Try a shared session

1. Create an account at [`/auth/signup`](http://localhost:3000/auth/signup). Use a password with uppercase and lowercase letters, a digit, and a special character.
2. Open [`/auth/signin`](http://localhost:3000/auth/signin) directly after signing up. The current signup redirect points to `/SignIn`, while the sign-in page lives at `/auth/signin`.
3. Open the [room dashboard](http://localhost:3000/room) and create a room.
4. In a private window or separate browser profile, create and sign in to a second account. Join the room from the dashboard using the same room name and password.
5. Draw a shape, move it, or erase it in one window and watch for the change in the other. Refresh the canvas to check that saved drawings reload.
