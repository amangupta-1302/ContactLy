# ContactLy

A full-stack **personal contacts manager** — a MERN CRUD app where each user signs up, logs
in, and manages their own private list of contacts (name / email / phone). Contacts are
scoped per user, so nobody can see anyone else's.

> 📚 **Docs:** [Architecture & Developer Guide](./docs/ARCHITECTURE.md) · [Known Issues & Bugs](./docs/KNOWN_ISSUES.md)

---

## Tech stack

| Layer | Tech |
|---|---|
| Frontend | React 19, Vite 6, React Router 7, Zustand, Axios, Tailwind CSS 4 + DaisyUI, react-hot-toast |
| Backend | Node.js (ES modules), Express 5, Mongoose 8 |
| Database | MongoDB |
| Auth | JWT in an httpOnly cookie + argon2 password hashing |

---

## Features

- 🔐 Signup / login / logout with cookie-based JWT sessions
- 👤 Per-user, private contact lists (owner-scoped queries)
- 📇 Full CRUD on contacts (create / read / update / delete) via a reusable modal
- 🎨 32 selectable DaisyUI themes, persisted to `localStorage`
- 🛡️ Route protection on both the server (middleware) and client (route guards)
- 🚀 Single-process production deploy — Express serves the API **and** the built React app

---

## Project structure

```
ContactLy/
├── package.json        # root build + start scripts orchestrating both sides
├── docs/               # ARCHITECTURE.md, KNOWN_ISSUES.md
├── Backend/            # Express + Mongoose REST API
│   └── src/{index.js, lib, models, middleware, controllers, routes}
└── Frontend/           # React + Vite SPA
    └── src/{main.jsx, App.jsx, lib, store, pages, components}
```

See [`docs/ARCHITECTURE.md`](./docs/ARCHITECTURE.md) for a full file-by-file breakdown.

---

## Getting started

### Prerequisites
- Node.js 18+
- A MongoDB connection string (local `mongod` or MongoDB Atlas)

### 1. Configure environment
Create `Backend/.env` (gitignored — not committed):

```env
PORT=3001
CONNECTION_STRING=<your MongoDB URI>
JWT_KEY=<a long random secret>
```

### 2. Development (two processes)

```bash
# Terminal 1 — API (auto-reload)
cd Backend && npm install && npm run dev      # http://localhost:3001

# Terminal 2 — UI (Vite dev server)
cd Frontend && npm install && npm run dev     # http://localhost:5173
```

In dev, the frontend calls `http://localhost:3001/api`; CORS on the backend allows origin
`http://localhost:5173` with credentials so the auth cookie flows.

### 3. Production (one process)

```bash
# From the repo root
npm run build   # installs both sides + builds the frontend into Frontend/dist
npm start       # node Backend/src/index.js — serves API + the static React app
```

The single Express process serves both `/api/*` and the SPA; the frontend then uses the
relative path `/api`.

---

## API reference

Base path: `/api`. All `/contacts` routes and `/users/checkuser` require the auth cookie.

| Method | Path | Auth | Description |
|---|---|:---:|---|
| POST | `/api/users/signup` | — | Register `{username, email, password}`, sets the auth cookie |
| POST | `/api/users/login` | — | Log in `{email, password}`, sets the auth cookie |
| POST | `/api/users/logout` | — | Clear the auth cookie |
| GET | `/api/users/checkuser` | ✅ | Return the current user (session check) |
| GET | `/api/users/health` | — | Health probe → `{status, message, timestamp}` |
| GET | `/api/contacts/` | ✅ | List the current user's contacts |
| POST | `/api/contacts/` | ✅ | Create a contact `{name, email, phone}` |
| GET | `/api/contacts/:id` | ✅ | Get one contact |
| PUT | `/api/contacts/:id` | ✅ | Update a contact `{name, email, phone}` |
| DELETE | `/api/contacts/:id` | ✅ | Delete a contact |

---

## Environment variables

| Variable | Used by | Purpose |
|---|---|---|
| `PORT` | Backend | Port the Express server listens on |
| `CONNECTION_STRING` | Backend | MongoDB connection URI |
| `JWT_KEY` | Backend | Secret for signing/verifying the auth JWT |

The frontend needs no custom env vars — it switches API base URL via Vite's built-in
`import.meta.env.MODE`.

---

## Known issues

✅ **All previously documented issues have been resolved** (2026-07-19) — including the
IDOR on contact read/update (#4) and the missing unique email index (#7). See
[`docs/KNOWN_ISSUES.md`](./docs/KNOWN_ISSUES.md) for the full record of what each bug was,
how it hit us, and how it was fixed.
