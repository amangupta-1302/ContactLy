# ContactLy — Known Issues & Bugs

> ✅ **Status: all resolved (2026-07-19).** Every issue catalogued below has been fixed.
> This file is kept as a record of what was wrong, why it mattered, and how it was fixed —
> each entry ends with a **✅ Fixed** note pointing at the change.

Originally a catalog of the real, verified issues in the codebase. For each one: **where** it
lived, **what** was wrong, **how it hit us** (the concrete scenario where it bit), the
**fix**, and a **✅ Fixed** note recording what actually changed. See
[`ARCHITECTURE.md`](./ARCHITECTURE.md) for the overall system design.

The through-line was that **almost every issue failed *silently*** — no crash, no red error
in the UI — the code just quietly did the wrong thing. That's what made them easy to miss:
the app *looked* like it worked.

**Resolution order (all complete):** #4 → #7 → #3 → #6 → #5 → #1 → #8 → #2 → #9.

---

## 🔴 Security / data integrity — these hit *users*, silently

### #4 — IDOR: no ownership check on read & update
- **Where:** `Backend/src/controllers/contactController.js` — `getContactById` and `updateContact`.
- **What was wrong:** both did `Contact.findById(id)` with no check that the contact belonged to `req.user`. Only `deleteContact` verified ownership.
- **How it hit us:** any logged-in user could read or overwrite *anyone's* contact if they knew/guessed the `_id`. The UI never triggered this (it only sends your own IDs), but the API is public:
  ```bash
  curl -X PUT https://app/api/contacts/<other_users_id> \
       --cookie "JwtToken=<my_token>" \
       -H "Content-Type: application/json" \
       -d '{"name":"hacked","email":"x@x.com","phone":"000"}'
  ```
  → another user's contact was silently overwritten. This is broken access control (OWASP #1).
- **Fix:** copy the ownership guard from `deleteContact` into both handlers.
- **✅ Fixed:** the guard now runs in both handlers — `getContactById` (`contactController.js:24`) and `updateContact` (`contactController.js:42`) return `403` when `contact.userId.toString() !== req.user.id`, matching `deleteContact`.

### #7 — No unique index on `email`
- **Where:** `Backend/src/models/userModel.js` (email field).
- **What was wrong:** `email` had no `unique: true`. Uniqueness was enforced only in app code (the `signUp` check), which was itself fragile — see #3.
- **How it hit us:** the database would store two users with the same email. When it did, `loginUser` ran `User.findOne({ email })` and returned **whichever record Mongo found first** — so the second person to register with that email could never log into their own account. We were only protected by luck (the accidental throw in #3).
- **Fix:** add `unique: true` to the email field (creates a DB unique index) so the database itself rejects duplicates.
- **✅ Fixed:** `email` now has `unique: true` (`userModel.js:12`). ⚠️ Note: the index only builds cleanly on a collection with no pre-existing duplicate emails; on a fresh DB it just works.

### #1 — `samesite` typo → CSRF setting is a no-op
- **Where:** `Backend/src/lib/utils.js`.
- **What was wrong:**
  ```js
  res.cookie("JwtToken", token, {
      httpOnly: true,
      samesite: "strict"   // ⛔ wrong key — should be sameSite
  })
  ```
  `res.cookie` ignores unknown keys, so `SameSite=Strict` was never applied; the cookie fell back to the browser default (`Lax`).
- **How it hit us:** (1) false confidence — we *thought* Strict CSRF protection was on, but it wasn't. (2) `Lax` is weaker than `Strict`. Also `secure: false` meant nothing forced the cookie onto HTTPS in production.
- **Fix:** rename to `sameSite: "strict"`; set `secure: true` when `NODE_ENV === "production"`.
- **✅ Fixed:** renamed to `sameSite: "strict"` and set `secure: process.env.NODE_ENV === "production"` (`utils.js:9,11`).

---

## 🟠 Robustness — these hit *us* (crashes, log noise, broken deploys)

### #3 — `signUp` duplicate check has no `return`
- **Where:** `Backend/src/controllers/userController.js`.
- **What was wrong:**
  ```js
  const userExists = await User.findOne({ email })
  if (userExists) {
      res.status(404).json({ message: "User already exists" })   // ⛔ no return!
  }
  const hashedPassword = await argon2.hash(password)   // runs anyway
  const newUser = new User({ ... })
  generateToken(newUser._id, res)   // 💥 res.cookie() after response sent → throws
  await newUser.save()
  ```
- **How it hit us:** on a duplicate email, the response *was* sent (UI looked fine), but execution continued: it wasted CPU hashing, then `generateToken` called `res.cookie()` **after the response was already sent** → Node threw *"Cannot set headers after they are sent to the client"* on every duplicate signup, filling logs with stack traces and crashing the handler mid-flight.
- **Fix:** add `return`, use `409 Conflict`.
- **✅ Fixed:** `return res.status(409).json({ message: "User already exists" })` — added `return` + switched to `409 Conflict` (`userController.js:18`).

### #6 — Error toasts crash on network failure
- **Where:** `Frontend/src/store/useAuthStore.js` — signup and login.
- **What was wrong:**
  ```js
  catch (error) {
      if (formData.email && formData.password) {
          toast.error(error.response.data.message)   // ⛔ assumes error.response exists
      }
  }
  ```
- **How it hit us:** if the request failed with **no response** (backend down, wrong URL, DNS/CORS/timeout), `error.response` was `undefined`, so `error.response.data` threw a `TypeError` *inside the catch*. No toast showed, the error was swallowed, and the user got **zero feedback** when logging in against a dead server.
- **Fix:** use optional chaining + fallback.
- **✅ Fixed:** both catch blocks now use `toast.error(error?.response?.data?.message || "Something went wrong")` (`useAuthStore.js:36,64`).

### #8 — Static path assumes the working directory
- **Where:** `Backend/src/index.js` (`const __dirname = path.resolve()` + `express.static`).
- **What was wrong:** `path.resolve()` returns the *current working directory*, not the folder of `index.js`. `../Frontend/dist` was resolved relative to cwd, and static serving ran unconditionally (no `NODE_ENV` guard).
- **How it hit us:** it worked only because `npm start` uses `--prefix Backend`, making cwd `Backend/`. Started any other way (repo root, Docker `WORKDIR`, pm2, systemd), `../Frontend/dist` pointed at the **wrong folder**, every asset 404'd, and users got a **blank white page** in production.
- **Fix:** derive the path from the module location and guard static serving with `NODE_ENV`.
- **✅ Fixed:** `__dirname` now derives from `fileURLToPath(import.meta.url)`; static serving + the SPA catch-all use `../../Frontend/dist` and are wrapped in an `if (process.env.NODE_ENV === "production")` guard (`index.js`).

---

## 🟡 UX & cosmetic — annoying, not dangerous

### #5 — Signup spinner never appears → double-submits
- **Where:** `Frontend/src/store/useAuthStore.js` vs `Frontend/src/pages/SignupPage.jsx`.
- **What was wrong:** the store set `isSigninUp: true` but the `finally` reset a **different key**, `isSigningUp`. The page read `isSigningUp`, which was never set true → always `undefined` (falsy).
- **How it hit us:** the "Create Account" button never disabled and never showed its spinner. On a slow connection the user saw nothing happen and clicked again → **multiple signup POSTs**, which then tripped the duplicate path (#3). Side effect: `isSigninUp` got stuck `true` forever.
- **Fix:** use one consistent name — `isSigningUp` — everywhere.
- **✅ Fixed:** the store now uses `isSigningUp` consistently in the initial state, setter, and `finally` (`useAuthStore.js:8,28,40`); the page already read `isSigningUp`.

### #2 — `timeStamps` typo → no `createdAt`/`updatedAt`
- **Where:** `Backend/src/models/userModel.js` and `Backend/src/models/contactsModel.js` (schema options).
- **What was wrong:** the option was `{ timeStamps: true }`; Mongoose expects `timestamps` (lowercase s), so the key was ignored.
- **How it hit us:** documents had **no `createdAt`/`updatedAt`** — we couldn't sort contacts by "recently added," show "member since," or debug "when was this created." Silent: no error, the fields just never appeared.
- **Fix:** `{ timestamps: true }` in both schemas.
- **✅ Fixed:** `{ timestamps: true }` in both schemas (`userModel.js:20`, `contactsModel.js:24`). Applies to documents created from now on — it does not backfill existing rows.

### #9 — Small frontend nits
- **`/settings` unguarded** (`Frontend/src/App.jsx`): a logged-out visitor could open the theme picker — inconsistent with the other route guards.
- **Rows keyed by array index** (`Frontend/src/pages/HomePage.jsx`): with optimistic add/delete, React could mis-match rows on re-render — flicker or the "wrong" row appearing to update/delete.
- **`text-{11px}`** (`Frontend/src/pages/SettingsPage.jsx`): not a valid Tailwind class, so the intended tiny font silently didn't apply.
- **✅ Fixed:** `/settings` is now guarded with `authUser ? <SettingsPage/> : <Navigate to="/login"/>` (`App.jsx:50`), rows are keyed by `contact._id` (`HomePage.jsx:86`), and the class is now the valid `text-[11px]` (`SettingsPage.jsx:36`).

---

## Summary table

| # | Issue | Severity | Silent? | How it hit us | Status |
|---|---|---|---|---|---|
| 4 | IDOR on get/update contact | 🔴 Critical | Yes | Any user could read/overwrite others' contacts via API | ✅ Fixed |
| 7 | No unique email index | 🔴 High | Yes | Duplicate accounts → second user couldn't log in | ✅ Fixed |
| 1 | `samesite` typo | 🔴 High | Yes | CSRF setting ignored; false security confidence | ✅ Fixed |
| 3 | signUp missing `return` | 🟠 Med | Partly | Log spam + handler crash on duplicate signup | ✅ Fixed |
| 6 | Toast reads `error.response.data` | 🟠 Med | Yes | No feedback (throws) when server is unreachable | ✅ Fixed |
| 8 | Static path uses cwd | 🟠 Med | Yes | Blank page in prod if started from a different cwd | ✅ Fixed |
| 5 | Signup spinner key mismatch | 🟡 Low | Yes | No loading state → double-submits | ✅ Fixed |
| 2 | `timeStamps` typo | 🟡 Low | Yes | No `createdAt`/`updatedAt` recorded | ✅ Fixed |
| 9 | FE nits (guard/key/class) | 🟡 Low | Yes | Minor UX inconsistencies & flicker | ✅ Fixed |
