# Multiplayer Excalidraw

A shared whiteboard for sketching diagrams together in the browser. Create a room, share its name and password, and draw on the same canvas in real time.

![Whiteboard showing a flowchart and the drawing toolbar](apps/excalidraw-app/images/product.png)

Draw rectangles, circles, lines, and arrows, or label a sketch with text. Everyone in the session can add, move, or erase shapes. Reopen a room from the dashboard to pick up where you left off.

## Run locally

You’ll need **Node.js 20.19+ (20.x)**, **pnpm 8.15.6**, and a running **PostgreSQL** database.

### 1. Install dependencies and prepare the database

From the repository root, run `pnpm install --frozen-lockfile`. Then create a `.env` file in the root with your database connection and a local signing secret.

```dotenv
DATABASE_URL='postgresql://USERNAME:PASSWORD@HOST:PORT/DATABASE'
JWT_SECRET='replace-with-a-local-secret'
```

Load the variables, generate the Prisma client, and apply the migrations.

```bash
set -a
. ./.env
set +a
pnpm --filter @repo/db db:generate
pnpm --filter @repo/db db:deploy
```

### 2. Start the app

From the repository root, run each command in its own terminal. The backend commands use `tsx` to load shared TypeScript packages directly.

```bash
# Web app · localhost:3000
pnpm --filter excalidraw-app dev

# HTTP API · localhost:3001
pnpm dlx tsx --env-file=.env apps/http-backend/src/index.ts

# WebSocket server · localhost:8081
pnpm dlx tsx --env-file=.env apps/ws-backend/src/index.ts
```

### 3. Try a shared canvas

1. [Create an account](http://localhost:3000/auth/signup) with a password that includes uppercase and lowercase letters, a digit, and a special character.
2. Open the [sign-in page](http://localhost:3000/auth/signin) directly after signing up, then [create a room](http://localhost:3000/room).
3. In a private window or a second browser profile, sign in with a different account and join using the same room name and password. Draw in either window to see the change in the other.

## How it’s built

The [Next.js frontend](apps/excalidraw-app) renders the whiteboard with the browser’s Canvas API. The [Express API](apps/http-backend) handles sign-in, rooms, and loading saved drawings. The [WebSocket server](apps/ws-backend) broadcasts edits as they happen and saves them to [PostgreSQL through Prisma](packages/database).

The TypeScript monorepo uses pnpm workspaces and Turborepo.
