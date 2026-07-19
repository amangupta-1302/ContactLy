# ContactLy — Known Issues & Bugs

A catalog of the real, verified issues in the current codebase. For each one: **where** it
lives, **what** is wrong, **how it hits us** (the concrete scenario where it bites), and the
**fix**. See [`ARCHITECTURE.md`](./ARCHITECTURE.md) for the overall system design.

The through-line: **almost every issue below fails *silently*** — no crash, no red error in
the UI — the code just quietly does the wrong thing. That's what makes them easy to miss: the
app *looks* like it works.

**Priority order to fix:** #4 → #7 → #3 → #6 → #5 → #1 → #8 → #2 → #9.

---

## 🔴 Security / data integrity — these hit *users*, silently

### #4 — IDOR: no ownership check on read & update
- **Where:** `Backend/src/controllers/contactController.js` — `getContactById` (line 20) and `updateContact` (line 35).
- **What's wrong:** both do `Contact.findById(id)` with no check that the contact belongs to `req.user`. Only `deleteContact` (line 73) verifies ownership.
- **How it hits us:** any logged-in user can read or overwrite *anyone's* contact if they know/guess the `_id`. The UI never triggers this (it only sends your own IDs), but the API is public:
  ```bash
  curl -X PUT https://app/api/contacts/<other_users_id> \
       --cookie "JwtToken=<my_token>" \
       -H "Content-Type: application/json" \
       -d '{"name":"hacked","email":"x@x.com","phone":"000"}'
  ```
  → another user's contact is silently overwritten. This is broken access control (OWASP #1).
- **Fix:** copy the ownership guard from `deleteContact` into both handlers:
  ```js
  if (contact.userId.toString() !== req.user.id) {
      return res.status(403).json({ message: "Unauthorized" })
  }
  ```

### #7 — No unique index on `email`
- **Where:** `Backend/src/models/userModel.js` (email field, lines 9-12).
- **What's wrong:** `email` has no `unique: true`. Uniqueness is enforced only in app code (the `signUp` check), which is itself fragile — see #3.
- **How it hits us:** the database will store two users with the same email. When it does, `loginUser` runs `User.findOne({ email })` and returns **whichever record Mongo finds first** — so the second person to register with that email can never log into their own account. Right now we're only protected by luck (the accidental throw in #3).
- **Fix:** add `unique: true` to the email field (and add a DB index), so the database itself rejects duplicates.

### #1 — `samesite` typo → CSRF setting is a no-op
- **Where:** `Backend/src/lib/utils.js:11`.
- **What's wrong:**
  ```js
  res.cookie("JwtToken", token, {
      httpOnly: true,
      samesite: "strict"   // ⛔ wrong key — should be sameSite
  })
  ```
  `res.cookie` ignores unknown keys, so `SameSite=Strict` is never applied; the cookie falls back to the browser default (`Lax`).
- **How it hits us:** (1) false confidence — we *think* Strict CSRF protection is on, but it isn't. (2) `Lax` is weaker than `Strict`: it still sends the auth cookie on top-level cross-site navigations, widening the CSRF surface. Also `secure: false` (line 9) means nothing forces the cookie onto HTTPS in production.
- **Fix:** rename to `sameSite: "strict"`; set `secure: true` when `NODE_ENV === "production"`.

---

## 🟠 Robustness — these hit *us* (crashes, log noise, broken deploys)

### #3 — `signUp` duplicate check has no `return`
- **Where:** `Backend/src/controllers/userController.js:16-27`.
- **What's wrong:**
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
- **How it hits us:** on a duplicate email, the 404 *is* sent (UI shows "User already exists" and looks fine), but execution continues: it wastes CPU hashing, then `generateToken` calls `res.cookie()` **after the response was already sent** → Node throws *"Cannot set headers after they are sent to the client"* on every duplicate signup, filling the logs with stack traces and crashing the handler mid-flight. We avoid creating a duplicate user *only by accident* — the throw happens one line before `.save()`. Reorder those lines and we'd silently create duplicate accounts (which #7 fails to catch).
- **Fix:** `return res.status(409).json({ message: "User already exists" })` (add `return`, use `409 Conflict`).

### #6 — Error toasts crash on network failure
- **Where:** `Frontend/src/store/useAuthStore.js` — signup (line 37) and login (line 66).
- **What's wrong:**
  ```js
  catch (error) {
      if (formData.email && formData.password) {
          toast.error(error.response.data.message)   // ⛔ assumes error.response exists
      }
  }
  ```
- **How it hits us:** if the request fails with **no response** (backend down, wrong URL, DNS/CORS/timeout), `error.response` is `undefined`, so `error.response.data` throws a `TypeError` *inside the catch*. No toast shows, the error is swallowed, and the user gets **zero feedback** when logging in against a dead server. Note: `useContactStore` already does this correctly with `error?.response?.data?.message`.
- **Fix:** use optional chaining + fallback: `toast.error(error?.response?.data?.message || "Something went wrong")`.

### #8 — Static path assumes the working directory
- **Where:** `Backend/src/index.js` (`const __dirname = path.resolve()` + `express.static`).
- **What's wrong:** `path.resolve()` returns the *current working directory*, not the folder of `index.js`. `../Frontend/dist` is resolved relative to cwd.
- **How it hits us:** it works only because `npm start` uses `--prefix Backend`, making cwd `Backend/`. Start the server any other way — repo root (`node Backend/src/index.js`), Docker `WORKDIR`, pm2, systemd — and `../Frontend/dist` points to the **wrong folder**, so every asset 404s and users get a **blank white page** in production. Also, static serving runs unconditionally (no `NODE_ENV` guard), so the SPA catch-all is live in dev too.
- **Fix:** derive the path from the module location:
  ```js
  import { fileURLToPath } from "url"
  const __dirname = path.dirname(fileURLToPath(import.meta.url))
  // then path.join(__dirname, "../../Frontend/dist")
  ```

---

## 🟡 UX & cosmetic — annoying, not dangerous

### #5 — Signup spinner never appears → double-submits
- **Where:** `Frontend/src/store/useAuthStore.js` (sets `isSigninUp` line 28, resets `isSigningUp` line 41) vs `Frontend/src/pages/SignupPage.jsx:13,120` (reads `isSigningUp`).
- **What's wrong:** the store sets `isSigninUp: true` but the `finally` resets a **different key**, `isSigningUp`. The page reads `isSigningUp`, which is never set true → always `undefined` (falsy).
- **How it hits us:** the "Create Account" button never disables and never shows its spinner. On a slow connection the user sees nothing happen and clicks again → **multiple signup POSTs**, which then trip the duplicate path (#3). Side effect: `isSigninUp` gets stuck `true` forever (never reset).
- **Fix:** use one consistent name — `isSigningUp` — in the initial state, the setter, the `finally`, and the page.

### #2 — `timeStamps` typo → no `createdAt`/`updatedAt`
- **Where:** `Backend/src/models/userModel.js:19` and `Backend/src/models/contactsModel.js` (schema options).
- **What's wrong:** the option is `{ timeStamps: true }`; Mongoose expects `timestamps` (lowercase s), so the key is ignored.
- **How it hits us:** documents have **no `createdAt`/`updatedAt`**. We can't sort contacts by "recently added," show "member since," or debug "when was this created" — the data was never recorded. Silent: no error, the fields just never appear.
- **Fix:** `{ timestamps: true }` in both schemas.

### #9 — Small frontend nits
- **`/settings` unguarded** (`Frontend/src/App.jsx`): a logged-out visitor can open the theme picker. Harmless (no data there), just inconsistent with the other route guards. *Fix:* wrap it in the same `authUser ? … : <Navigate to="/login"/>` guard.
- **Rows keyed by array index** (`Frontend/src/pages/HomePage.jsx:86`): React uses the list index as `key`. With optimistic add/delete, React can mis-match rows on re-render — flicker or the "wrong" row appearing to update/delete. *Fix:* `key={contact._id}`.
- **`text-{11px}`** (`Frontend/src/pages/SettingsPage.jsx:36`): not a valid Tailwind class, so no CSS is generated — the intended tiny font silently doesn't apply. *Fix:* use a real class like `text-xs` or `text-[11px]`.

---

## Summary table

| # | Issue | Severity | Silent? | How it hits us |
|---|---|---|---|---|
| 4 | IDOR on get/update contact | 🔴 Critical | Yes | Any user can read/overwrite others' contacts via API |
| 7 | No unique email index | 🔴 High | Yes | Duplicate accounts → second user can't log in |
| 1 | `samesite` typo | 🔴 High | Yes | CSRF setting ignored; false security confidence |
| 3 | signUp missing `return` | 🟠 Med | Partly | Log spam + handler crash on duplicate signup |
| 6 | Toast reads `error.response.data` | 🟠 Med | Yes | No feedback (throws) when server is unreachable |
| 8 | Static path uses cwd | 🟠 Med | Yes | Blank page in prod if started from a different cwd |
| 5 | Signup spinner key mismatch | 🟡 Low | Yes | No loading state → double-submits |
| 2 | `timeStamps` typo | 🟡 Low | Yes | No `createdAt`/`updatedAt` recorded |
| 9 | FE nits (guard/key/class) | 🟡 Low | Yes | Minor UX inconsistencies & flicker |
