# Dev Exchange

Dev Exchange is a full-stack community platform for developers. It provides a retro terminal-inspired interface for publishing Markdown posts, discussing solutions, voting on content, reviewing community members, maintaining profiles, and tracking account activity.

The repository contains a React/Vite frontend and an Express/Prisma backend. The app can run as two local processes or be deployed to Vercel using the included serverless API configuration.

## Features

- JWT-based registration, login, and logout
- Markdown post creation and editing with live preview
- Published posts and private drafts
- Searchable, paginated public feed
- Likes, dislikes, view counts, and reputation scores
- Nested-comment data and comment creation
- Editable user profiles with bio, specialization, image, location, and social links
- Peer reviews and reputation history
- Personal dashboard with posts, views, likes, sessions, and reputation logs
- RSS feeds for individual authors
- System statistics and top contributor lists
- Retro Windows/terminal-style responsive interface
- Local browser session persistence and bearer-token API authentication

## Technology Stack

### Frontend

- React 19
- React Router 7
- Vite 6
- Tailwind CSS 4
- Radix UI and Lucide React
- React Markdown with GFM and raw HTML support
- Recharts, Motion, and React Hook Form

### Backend

- Node.js and Express 5
- TypeScript and `tsx`
- Prisma 7
- PostgreSQL with `@prisma/adapter-pg` and `pg`
- Zod request validation
- bcrypt password hashing
- JSON Web Tokens
- `useragent` session parsing

## Prerequisites

- Node.js 18 or newer
- npm
- A PostgreSQL database
- Git, if cloning the repository

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/rakibul23n28/Commune.git
cd Commune
```

### 2. Install dependencies

```bash
npm install
```

The `postinstall` script generates the Prisma client automatically.

### 3. Configure PostgreSQL

Create a PostgreSQL database and add a connection string to `.env` at the repository root:

```dotenv
DATABASE_URL="postgresql://USER:PASSWORD@HOST:5432/DATABASE?schema=public"
JWT_SECRET="replace-with-a-long-random-secret"
PORT=5000
NODE_ENV=development
```

For a frontend served by Vite on port 5173, optionally create `.env.local`:

```dotenv
VITE_API_BASE_URL="http://localhost:5000/api"
```

| Variable | Required | Purpose |
| --- | --- | --- |
| `DATABASE_URL` | Yes | PostgreSQL connection used by Prisma and the server. |
| `JWT_SECRET` | Yes in production | Signs and verifies login JWTs. Keep it private. |
| `PORT` | No | Express port; defaults to `5000`. |
| `NODE_ENV` | No | Controls CORS, secure cookies, and Prisma logging. |
| `VITE_API_BASE_URL` | No | Frontend API prefix; defaults to `/api`. |

### 4. Generate and migrate the database

```bash
npm run prisma:generate
npm run prisma:migrate
```

Existing SQL migrations are in `prisma/migrations`.

### 5. Start the backend

For local development with automatic restarts:

```bash
npm run server
```

The API listens on `http://localhost:5000` by default.

To run it once without nodemon:

```bash
npm start
```

### 6. Start the frontend

In a second terminal:

```bash
npm run dev
```

Open `http://localhost:5173`.

## Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start the Vite development server. |
| `npm run server` | Start Express with nodemon and `tsx`. |
| `npm start` | Start Express once with `tsx`. |
| `npm run build` | Generate Prisma and build the frontend. |
| `npm run prisma:generate` | Generate the Prisma client. |
| `npm run prisma:migrate` | Create or apply a development migration. |
| `npm run prisma:studio` | Open Prisma Studio. |

## Application Routes

| Route | Description | Access |
| --- | --- | --- |
| `/` | Searchable, paginated public archive | Public |
| `/post/:id` | Post content, voting, and comments | Public |
| `/new` | Markdown post editor | Requires login |
| `/edit/:id` | Edit an existing post | Editor checks the active user |
| `/profile/:id` | Public profile, posts, and reviews | Public |
| `/profile/rss/:id` | RSS feed for a profile | Public |
| `/dashboard` | Personal posts and account activity | Requires login |
| `/login` | Login | Public-only route |
| `/signup` | Registration | Public-only route |

Unknown application paths render a terminal-style 404 page.

## API Overview

Express routes are mounted beneath `/api`.

| Area | Endpoints |
| --- | --- |
| Authentication | `POST /api/auth/register`, `POST /api/auth/login`, `POST /api/auth/logout` |
| Posts | `GET /api/posts`, `GET /api/posts/:id`, `GET /api/posts/user/:id`, `POST /api/posts`, `PATCH /api/posts/:id`, `DELETE /api/posts/:id` |
| Post engagement | `POST /api/posts/:id/vote`, `GET /api/posts/:id/vote-status`, `PATCH /api/posts/:id/view` |
| Comments | `GET /api/posts/:postId/comments`, `POST /api/posts/:postId/comments` |
| Profiles | `GET /api/profile/:id`, `GET /api/profile/me`, `GET /api/profile/info/:id`, `PUT /api/profile/info/:id`, `PATCH /api/profile/:id`, `GET /api/profile/:id/reviews`, `POST /api/profile/:id/reviews` |
| Dashboard data | `GET /api/sessions/:userId`, `GET /api/reputation/:userId` |
| System | `GET /api/system/stats`, `GET /api/system/contributors`, `GET /api/stats` |
| RSS | `GET /api/rss/:userId` |

Protected API routes expect a bearer JWT:

```http
Authorization: Bearer <jwt-token>
```

Login also sets an HttpOnly cookie. The current authentication middleware reads the bearer token from the Authorization header.

## Database Models

The Prisma schema includes:

- `User` — credentials, profile fields, reputation, and relationships
- `ProfileInfo` — location and social/profile links
- `Post` — title, Markdown content, tags, status, views, and author
- `Comment` — post comments and nested replies
- `PostVote` — one like/dislike vote per user and post
- `ReputationLog` — score changes and reasons
- `Review` — ratings and comments from one user to another
- `Session` — recent IP, browser, and operating system details
- `SystemStats` — cached system totals

Enums:

- `PostStatus`: `PUBLISHED`, `DRAFT`
- `VoteType`: `LIKE`, `DISLIKE`

Open the database browser with:

```bash
npm run prisma:studio
```

## Production Build

Generate Prisma and create the frontend bundle:

```bash
npm run build
```

Vite writes the production files to `dist`.

## Vercel Deployment

The repository includes `vercel.json` and `api/index.ts` for serverless deployment.

Configure these environment variables:

```dotenv
DATABASE_URL="your-production-postgresql-connection-string"
JWT_SECRET="your-production-random-secret"
NODE_ENV="production"
VITE_API_BASE_URL="/api"
```

The Vercel rewrites:

- `/api/*` to the Express serverless handler
- Other paths to `index.html`, allowing React Router browser routes to work

## Project Structure

```text
api/
  index.ts                 Vercel serverless Express entry point
server/
  server.ts                Express application and local listener
  routes/                  API route definitions
  controllers/             Endpoint request handlers
  middleware/              JWT authentication
  lib/                     Prisma and PostgreSQL setup
prisma/
  schema.prisma            Database models and enums
  migrations/              Migration history
src/
  main.tsx                 React entry point
  app/                     Router, app shell, auth context, application pages
  components/              Layout and reusable UI components
  lib/                     Frontend API helper
  pages/                   Public and profile pages
  styles/                  Tailwind and application styles
share-types/               Shared TypeScript types
public/                    Static images and assets
```

## Development Notes

- The frontend defaults to relative API calls at `/api`, which works with the Vercel rewrite.
- For split local development, set `VITE_API_BASE_URL=http://localhost:5000/api`.
- In development, CORS permits `http://localhost:5173`.
- The server retains at most five recent session records per user.
- A unique user/post vote record prevents multiple votes per user on a post.
- The RSS endpoint returns published posts only.
- Set `JWT_SECRET` explicitly in production; local development fallbacks exist in source.

## Testing

This repository does not currently include an automated test suite or test script. Validate changes with:

```bash
npm run build
npm run prisma:generate
```

When API behavior changes, also test affected routes through the running app or an HTTP client such as curl or Postman.

## Acknowledgments

- UI components are derived from shadcn/ui and used under the MIT license.
- Static imagery attribution is documented in [ATTRIBUTIONS.md](ATTRIBUTIONS.md).
