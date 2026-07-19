# ContactLy — Architecture & Developer Guide

A top-to-bottom explanation of how ContactLy works: the stack, the file layout, the
backend and frontend architecture, the end-to-end data flows, how to run it, and a list
of known issues. File references use `path:line` so they're clickable in most editors.

---

## 1. What ContactLy is

A full-stack **personal contacts manager** — a classic CRUD app. Each user signs up, logs
in, and manages their own private list of contacts (name / email / phone). Contacts are
scoped per user; nobody can list another user's contacts.

It's a **MERN**-style app built entirely with ES modules:

| Layer | Tech | Role |
|---|---|---|
| **M**ongoDB | Mongoose 8 | data store (users + contacts) |
| **E**xpress 5 | Node.js | REST API + serves the built frontend in production |
| **R**eact 19 | Vite 6 | single-page UI |
| **N**ode.js | — | runtime |

---

## 2. Repository layout

A monorepo with two sub-projects wired by a root `package.json` using `npm --prefix`
(not npm workspaces).

```
ContactLy/
├── package.json                # root: build + start scripts orchestrating both sides
├── Backend/                    # Express + Mongoose REST API
│   └── src/
│       ├── index.js                    # app wiring, middleware, routes, static SPA serve
│       ├── lib/dbConnection.js         # mongoose.connect(CONNECTION_STRING)
│       ├── lib/utils.js                # generateToken() → signs JWT, sets httpOnly cookie
│       ├── models/userModel.js         # User schema
│       ├── models/contactsModel.js     # Contact schema
│       ├── middleware/validateToken.js # auth guard (reads JwtToken cookie)
│       ├── controllers/userController.js    # signup / login / logout / checkuser
│       ├── controllers/contactController.js # contacts CRUD
│       └── routes/{userRoutes,contactRoutes}.js
└── Frontend/                   # React + Vite SPA
    └── src/
        ├── main.jsx / App.jsx          # BrowserRouter + routes + auth gate
        ├── lib/axios.js                # axios instance (baseURL by MODE, withCredentials)
        ├── lib/themes.js               # 32 DaisyUI theme names
        ├── store/                      # Zustand state
        │   ├── useAuthStore.js
        │   ├── useContactStore.js
        │   └── useThemeStore.js
        ├── pages/                      # HomePage, LoginPage, SignupPage, SettingsPage, UserInfo
        └── components/                 # Navbar, ContactModel, skeleton/ContactSkeleton
```

---

## 3. Backend architecture

Classic layered Express: **route → middleware → controller → model → database**.

### App wiring (`Backend/src/index.js`)

1. `express.json()` — parses JSON request bodies.
2. `cookieParser()` — populates `req.cookies` (needed to read the auth cookie).
3. **CORS** — `origin: "http://localhost:5173"`, `credentials: true` (`index.js:16`). The
   `credentials: true` is essential so the browser sends/receives the auth cookie cross-origin.
4. Mounts routers: `/api/users` (`index.js:21`) and `/api/contacts` (`index.js:22`).
5. **In production** (`NODE_ENV === "production"`), serves the built React app from
   `../../Frontend/dist` plus a regex SPA catch-all `app.get(/(.*)/, …)` that returns
   `index.html` for any non-API path so client-side routing works. `__dirname` is derived
   from the module location via `fileURLToPath(import.meta.url)`, so the path resolves
   correctly regardless of the process's working directory. (The regex catch-all form is
   required by Express 5, which removed the old `"*"` string wildcard.)
6. `app.listen(PORT)` then calls `connectDB()` in the callback (`index.js:30`).

### Authentication — cookie-based JWT

This is the concept that ties the whole app together. Auth is a **JWT stored in an
httpOnly cookie** — not a token in localStorage, not an `Authorization` header.

- **Issuing:** `generateToken(userId, res)` (`Backend/src/lib/utils.js:3`) signs a JWT with
  payload `{ userId }` using `JWT_KEY` (3-day expiry) and sets it as an httpOnly cookie
  named `JwtToken`. `httpOnly` means JavaScript can't read it (XSS protection); the browser
  attaches it to every request automatically.
- **Verifying:** `validateToken` middleware (`Backend/src/middleware/validateToken.js`) reads
  `req.cookies.JwtToken`, verifies it with `JWT_KEY`, loads the user (minus password) via
  `User.findById(...).select("-password")`, attaches it to `req.user`, and calls `next()`.
- **Passwords:** hashed with **argon2** — `argon2.hash` on signup, `argon2.verify` on login.

### Data models

- **User** (`models/userModel.js`): `username`, `email`, `password` (all required strings).
- **Contact** (`models/contactsModel.js`): `userId` (ObjectId, links to owner), `name`,
  `email`, `phone` (all required). Queries are scoped by `userId` so each user only sees
  their own contacts.

### CRUD endpoint map

| Method | Path | Handler | Auth | Notes |
|---|---|---|---|---|
| POST | `/api/users/signup` | `signUp` | public | `{username,email,password}` → sets cookie, 201 |
| POST | `/api/users/login` | `loginUser` | public | `{email,password}` → sets cookie, 200 |
| POST | `/api/users/logout` | `logoutUser` | public | clears the cookie |
| GET | `/api/users/checkuser` | `checkUser` | 🔒 | returns the current `req.user` |
| GET | `/api/users/health` | inline | public | uptime probe → `{status, message, timestamp}` |
| GET | `/api/contacts/` | `getContacts` | 🔒 | lists only `userId == req.user._id` |
| POST | `/api/contacts/` | `createContact` | 🔒 | `{name,email,phone}`, stamps `userId` |
| GET | `/api/contacts/:id` | `getContactById` | 🔒 | ✅ ownership-checked |
| PUT | `/api/contacts/:id` | `updateContact` | 🔒 | ✅ ownership-checked |
| DELETE | `/api/contacts/:id` | `deleteContact` | 🔒 | ✅ ownership-checked |

`🔒` = protected by `validateToken`.

---

## 4. Frontend architecture

### Routing & auth gate (`Frontend/src/App.jsx`)

`BrowserRouter` lives in `main.jsx`. On mount, `App` calls `checkAuth()` to restore the
session from the cookie, showing a full-screen spinner until it resolves (prevents a flash
of the login page). Guards are inline ternaries with `<Navigate>`:

| Path | Element | Guard |
|---|---|---|
| `/` | `HomePage` | protected — redirect to `/login` if logged out |
| `/login` | `LoginPage` | guest-only — redirect to `/` if logged in |
| `/signup` | `SignupPage` | guest-only |
| `/userinfo` | `UserInfo` | protected |
| `/settings` | `SettingsPage` | protected — redirect to `/login` if logged out |

### State — Zustand (three small stores)

- **`useAuthStore`** — `authUser` plus `signup` / `login` / `logout` / `checkAuth`. Calls
  `POST /users/signup`, `POST /users/login`, `POST /users/logout`, `GET /users/checkuser`.
- **`useContactStore`** — `contactsArray` plus `getContacts` / `createContact` /
  `editContact` / `deleteContact` (optimistic updates + toast notifications). Calls the
  `/contacts` endpoints. Backend returns Mongo docs, so items are matched by `_id`.
- **`useThemeStore`** — `theme` persisted to `localStorage` (`app-theme`), applied via the
  `data-theme` attribute on the root element.

### HTTP layer (`Frontend/src/lib/axios.js`)

A single axios instance is the one place the dev/prod switch lives:

```js
baseURL: import.meta.env.MODE === "development" ? "http://localhost:3001/api" : "/api",
withCredentials: true
```

`withCredentials: true` ensures the auth cookie rides along on every request.

### UI

Tailwind CSS v4 + DaisyUI (all 32 themes enabled via `src/index.css`). Contacts render in a
DaisyUI table on `HomePage`; **create, edit, and delete all reuse one `ContactModal`**,
driven by a `modalType` of `"create" | "edit" | "delete"`. A skeleton component shows
placeholder rows while loading.

---

## 5. End-to-end flows

- **Signup / Login:** form → store action → `POST /users/signup|login` → server sets cookie
  and returns the user → `authUser` set → guard redirects to `/`.
- **Read:** `HomePage` mounts → `getContacts()` → `GET /contacts` → table (skeleton while loading).
- **Create:** "Add Contact" → modal → `createContact()` `POST /contacts` → re-fetch list.
- **Update:** row Edit → modal prefilled → `editContact(id)` `PUT /contacts/:id` → replace by `_id`.
- **Delete:** row Delete → confirm modal → `deleteContact()` `DELETE /contacts/:id` → filter out.
- **Logout:** Navbar → `POST /users/logout` clears the cookie → `authUser = null` → redirect to `/login`.

---

## 6. Running & building

### Development (two processes)

```bash
cd Backend  && npm run dev     # nodemon; needs PORT, CONNECTION_STRING, JWT_KEY
cd Frontend && npm run dev     # Vite dev server on http://localhost:5173
```

The frontend calls `http://localhost:3001/api`; CORS on the backend allows origin
`localhost:5173` with credentials.

### Production (one process)

```bash
npm run build   # from repo root: installs both sides + builds Frontend to dist/
npm start       # node Backend/src/index.js — one Express server serves API + SPA
```

The single Express process serves both `/api/*` and the static React build; the frontend
then calls the relative path `/api`.

### Environment variables (Backend only)

Create a `Backend/.env` (gitignored, not committed) with:

| Variable | Used in | Purpose |
|---|---|---|
| `PORT` | `index.js` | port the server listens on (e.g. 3001) |
| `CONNECTION_STRING` | `lib/dbConnection.js` | MongoDB connection URI |
| `JWT_KEY` | `lib/utils.js`, `middleware/validateToken.js` | secret for signing/verifying the JWT |

The frontend uses no custom env vars — only Vite's built-in `import.meta.env.MODE`.

---

## 7. Resolved issues & gotchas

All previously documented issues have been **resolved** (2026-07-19). The full record —
what was wrong, how it hit us, and how each was fixed — lives in
[`KNOWN_ISSUES.md`](./KNOWN_ISSUES.md). Summary of what changed:

1. **`samesite` typo** (`Backend/src/lib/utils.js`) — renamed to `sameSite`, and `secure` is
   now enabled in production, so `SameSite=Strict` CSRF protection actually applies.
2. **`timeStamps` typo** — fixed to `timestamps` in both schemas, so `createdAt` / `updatedAt`
   are now generated on new documents.
3. **`signUp` duplicate-email check** — now `return`s a `409 Conflict`, so execution stops
   instead of continuing into a "headers already sent" error.
4. **IDOR** — `getContactById` and `updateContact` now verify ownership (`403` otherwise),
   matching `deleteContact`.
5. **Signup spinner** — the store uses `isSigningUp` consistently, so the button
   disables/spins and no longer double-submits.
6. **Error toasts** — the auth store now uses optional chaining with a fallback message, so a
   network error no longer throws inside the catch.
7. **Unique email index** — `email` now has a `unique: true` index, so the database rejects
   duplicate accounts.
8. **Static serving** — the `Frontend/dist` path is derived from the module location and
   guarded by `NODE_ENV === "production"`.
9. **Minor frontend** — `/settings` is guarded, table rows are keyed by `_id`, and the
   invalid `text-{11px}` class is now `text-[11px]`.

---

## 8. Concepts this project demonstrates

Cookie-based JWT authentication (httpOnly), argon2 password hashing, layered Express
architecture, Mongoose schemas with owner-scoped queries, route protection on **both** the
server (middleware) and client (route guards), lightweight global state with Zustand,
`withCredentials` + CORS for cookie auth, SPA fallback routing, and a monorepo build that
ships the API and static frontend from a single Node process.
