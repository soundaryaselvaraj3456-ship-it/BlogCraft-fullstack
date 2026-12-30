# BlogCraft — Detailed Implementation Plan

## 1. Overview & Goals

**BlogCraft** is a full-stack blog editor and content management system where writers can create, save as drafts, publish, edit, and delete blog posts, while readers can browse, search, filter by tags, and read published articles.

- **Frontend:** React 19 with Vite (`client/`)
- **Backend:** Node.js (v26.15.1) with Express 5 (`server/`)
- **Database:** SQLite via built-in `node:sqlite` (`DatabaseSync`)
- **Authentication:** `bcryptjs` password hashing + JWT stored in an `httpOnly` cookie
- **API Style:** REST API returning JSON
- **Project Rules:** Separate frontend and backend, readable beginner-friendly code, strict input validation, never expose passwords/secrets, reusable components, small testable changes (see `../.agent/rules.md`).

---

## 2. Analysis of Existing Documentation & Project Structure

### 2.1 Documentation Reviewed

| File | Summary & Key Observations |
| --- | --- |
| `docs/week2-pages.md` | Referenced as `week2-planning.md`; actual file is `week2-pages.md`. Lists **5 pages**: Dashboard, Explore Blogs, Create Blog, Profile, Settings. |
| `docs/blogcraft-erd/ERD.png` | Defines **4 entities**: `USER`, `POST`, `TAG`, and `POST_TAG`. The drafted SQLite schema extends `users` with `bio`, `avatar_url`, and `created_at`, and extends `posts` with `cover_image` to support Profile, Settings, and Wireframes. *(Note: the diagram labels `USER → POST` as `places` and uses `1+` cardinality on `POST → POST_TAG`, whereas in practice authors write posts and posts may have `0+` tags.)* |
| `docs/Wireframes/Home.png` | **Explore Blogs** layout: top navbar, search bar + sort filter dropdown, Blog Categories bar, Trending Articles (3-column card grid), Latest Articles list rows, footer. |
| `docs/Wireframes/Post.png` | **Filename swapped:** depicts the **Create Blog / Editor** page (Blog Heading, Category Selection, `+ Add Cover Image`, Text Input Area, Save Changes, Submit Blog). |
| `docs/Wireframes/Editor.png` | **Filename swapped:** depicts the **Post Detail** page (Cover Image, Blog Heading, Author Information \| Category, Blog Content, social share buttons for Facebook/Instagram/LinkedIn/Copy Link, and a Comments section). |
| `docs/api-plan.md` | Defines REST APIs for Auth (4 endpoints), Blog Posts (7 endpoints), Tags (4 endpoints), and User Accounts (3 endpoints), plus permissions and 8 core rules. |
| `project-breif.md` | Summarizes project objective, tech stack, main CRUD features, target users, and rules. |
| `.agent/rules.md` | Enforces separation of concerns, REST naming, validation, secret safety, reusable components, small tested changes, and avoiding unnecessary files. |
| `.env.example` | Defines `PORT`, `JWT_SECRET`, `DB_PATH`, `CLIENT_ORIGIN`, and `NODE_ENV`. |

### 2.2 Current Repository State (Audit)

Both `server/` and `client/` already contain **uncommitted in-progress implementation files** from previous work alongside Week 1 setup files:

| Layer | Already Present | Missing / Needs Action |
| --- | --- | --- |
| **Backend (`server/`)** | `src/app.js`, `src/index.js`, `src/db/database.js`, `src/db/seed.js`, `src/middleware/authMiddleware.js`, `src/middleware/errorHandler.js`, `src/routes/authRoutes.js`, `src/routes/postRoutes.js`, `src/routes/tagRoutes.js`, `src/routes/userRoutes.js`, `src/utils/validators.js`, `src/api.test.js`, `.env` | **Missing packages** in `package.json` and `node_modules`: `bcryptjs`, `cookie-parser`, `jsonwebtoken`. Database seeding (`npm run seed`), test execution (`npm test`), and edge-case test additions still need to be run. |
| **Frontend (`client/`)** | `vite.config.js` (`/api` proxy to `http://localhost:5000`), `index.html`, `src/index.css` (full wireframe-matched dark-teal theme), `src/api/client.js`, `src/context/AuthContext.jsx`, `src/utils/formatters.js`, 8 components (`AlertBanner`, `Avatar`, `Footer`, `Layout`, `Navbar`, `PostCard`, `ProtectedRoute`, `TagManager`), 4 pages (`HomePage`, `LoginPage`, `PostDetailPage`, `RegisterPage`) | **Missing package** in `package.json` and `node_modules`: `react-router-dom`. `src/App.jsx` is still the Week 1 `/api/health` stub. **Missing 4 pages:** `DashboardPage.jsx`, `EditorPage.jsx`, `ProfilePage.jsx`, `SettingsPage.jsx`. `npm run lint` and `npm run build` still need to be verified. |

---

## 3. Required Features

1. **Public Blog Discovery:** Browse published posts, view Trending (3 newest) and Latest lists, search by title/content/author, filter by tag/category, sort by newest/oldest.
2. **User Authentication & Sessions:** Register, login, logout, persistent session restore via `GET /api/auth/me`, protected routes on frontend and backend.
3. **Blog Post CRUD:** Create, read, update (author only), and delete (author only) posts with optional cover image URL and tags.
4. **Draft & Publish Workflow:** Create/save drafts, keep drafts strictly private (`403` for guests and non-authors), publish drafts via `PATCH /api/posts/:id/publish`, and track counts (`total`, `published`, `drafts`).
5. **Tag Management:** View all tags with published post counts, create new tags (case-insensitive duplicate prevention), rename tags, delete tags, and attach/detach tags on posts.
6. **Dashboard Overview:** Welcome message, Total/Published/Draft stat cards, status filter tabs, recent activity feed, quick Create Blog action, and inline View/Edit/Publish/Delete controls.
7. **Profile & Account Settings:** View profile info and published articles; update name/bio/avatar URL; change password; manage tags; logout; delete account with password confirmation.
8. **Input Validation & Error Handling:** Both client-side and server-side validation with consistent HTTP status codes and readable error banners.
9. **Testing & Quality Verification:** Automated API tests, frontend lint/build checks, and end-to-end manual test verification.

---

## 4. MVP vs. Stretch Features

| Area | MVP Features (Required) | Stretch Features (Optional / Post-MVP) |
| --- | --- | --- |
| **Authentication & Security** | Register, Login, Logout, `/me` session check, `bcryptjs` hashing, `httpOnly` JWT cookie, protected routes | Email verification, forgot/reset password, token invalidation on password change, rate limiting (`express-rate-limit`), Helmet headers |
| **Blog Posts & Editor** | Title, plain-text content, cover image URL with preview, tag multi-select, create/edit/delete, author ownership checks | Rich-text / Markdown editor with live preview, cover image file upload, auto-save drafts, reading time estimate, pagination |
| **Draft & Publish** | Save as draft, publish via `PATCH /api/posts/:id/publish`, strict draft privacy (`403`), dashboard counts & recent activity | Unpublish (revert published → draft) button, scheduled publishing |
| **Tags** | View tags with counts, create (unique case-insensitive), rename, delete, assign to posts, filter feed by tag | Tag ownership / admin-only edit & delete, inline tag autocomplete in editor, trending tags ranking |
| **Discovery / Home** | Search (title, content, author), tag pills, sort (`newest`/`oldest`), Trending & Latest layout per wireframe | True view-count/like-based Trending algorithm, public author profile pages (`/authors/:id`) |
| **Post Detail** | Cover image, author avatar/name, date, tags, paragraphs, `Copy Link`, author Edit/Publish/Delete controls | **Comments** table/API/UI (shown in `Editor.png`), Facebook/Instagram/LinkedIn share buttons, likes & bookmarks |
| **Settings & Profile** | Update name/bio/avatar URL, change password, `TagManager`, logout, delete account (with password confirmation) | **Notification Preferences** & **Privacy Settings** persisted in DB (listed in `week2-pages.md`) |
| **Extra Pages & Testing** | API tests (`node --test`), ESLint, Vite build, manual E2E verification, API docs sync | Static About / Contact / Privacy Policy pages (from footer wireframe), automated E2E tests (Playwright/Cypress) |

> **Security Note on Tags:** Per `docs/api-plan.md`, any authenticated user can edit or delete any global tag. Deleting a tag removes it from all posts via `ON DELETE CASCADE`. Restricting edit/delete to admins or tag creators is recommended as a Stretch upgrade.

---

## 5. Detailed Plan Across All 9 Development Areas

### 5.1 Frontend Development Using React (`client/`)

- **Install dependency:** `react-router-dom`.
- **Routing (`src/App.jsx`):** Replace the Week 1 health-check stub with `BrowserRouter`, `AuthProvider`, `Layout`, public routes (`/`, `/login`, `/register`, `/posts/:id`), protected routes (`/dashboard`, `/editor`, `/editor/:id`, `/profile`, `/settings`) wrapped in `ProtectedRoute`, and a catch-all redirect to `/`.
- **Styling:** Reuse existing wireframe-matched dark-teal CSS tokens and layout classes in `src/index.css` (`.trending-grid`, `.latest-list`, `.stats-grid`, `.dashboard-layout`, `.editor-shell`, `.cover-preview-box`, `.profile-header-card`, `.settings-grid`, `.tag-manager-list`, mobile/tablet media queries).
- **Pages to build (missing):**
  1. **`DashboardPage.jsx` (`/dashboard`)** — Welcome message, Total/Published/Draft count cards, All/Published/Draft filter tabs, post management rows (View, Edit, Publish for drafts, Delete with confirmation), Recent Activities sidebar, Quick Create Blog CTA.
  2. **`EditorPage.jsx` (`/editor`, `/editor/:id`)** — Dual create/edit mode. Fields: Blog Heading (`title`), Category/Tag multi-select + inline quick-add tag form, Cover Image URL with live preview & fallback, Content textarea. Actions: Save Draft / Save Changes, Submit Blog / Publish, Cancel. Includes ownership check in edit mode.
  3. **`ProfilePage.jsx` (`/profile`)** — Avatar (photo or initials fallback), User Name, Email, About Me (`bio`), Edit Profile button linking to `/settings`, My Published Blogs grid using `PostCard`.
  4. **`SettingsPage.jsx` (`/settings`)** — Update Account Details form, Change Password form, embedded `TagManager` component, Logout button, Danger Zone Delete Account form with password confirmation.
- **Pages to verify (already drafted):**
  - `HomePage.jsx` (`/`) — Search, sort (`newest`/`oldest`), tag filter pills, Trending Articles grid, Latest Articles list.
  - `PostDetailPage.jsx` (`/posts/:id`) — Article display, `Copy Link`, draft badge, author-only Edit/Publish/Delete toolbar.
  - `LoginPage.jsx` (`/login`) & `RegisterPage.jsx` (`/register`) — Client validation, error display, redirect after auth.

### 5.2 Backend Development Using Node.js & Express (`server/`)

- **Install dependencies:** `bcryptjs`, `cookie-parser`, `jsonwebtoken`.
- **Middleware (`src/middleware/`):**
  - `cors` configured for `CLIENT_ORIGIN` with `credentials: true`
  - `express.json({ limit: "1mb" })` and `cookieParser()`
  - `authMiddleware.js`: `requireAuth` (returns `401` if invalid/missing JWT cookie) and `optionalAuth` (attaches `req.user` if valid, otherwise `null` for `GET /api/posts/:id`)
  - `errorHandler.js`: `notFoundHandler` (`404`), malformed JSON (`400`), SQLite unique constraint (`409`), safe `500` responses without leaking stack traces
- **Validation (`src/utils/validators.js`):**
  - Enforce name length (2–80), email format, password length (6–100), title length (3–150), non-empty content, tag name length (2–30), bio length (≤500), and `http:`/`https:`-only URLs for `coverImage` and `avatarUrl`.
- **Route modules (`src/routes/`):**
  - `authRoutes.js`, `postRoutes.js`, `tagRoutes.js`, `userRoutes.js`, plus `GET /api/health` in `src/app.js`.
- **Environment (`server/.env`):** Verify `PORT`, `JWT_SECRET` (at least 16 characters), `DB_PATH`, `CLIENT_ORIGIN`, `NODE_ENV`.

### 5.3 Database Design & Implementation (`server/src/db/`)

- **Engine:** Built-in `node:sqlite` (`DatabaseSync`) — works natively in Node v26 without C++ native builds on Windows.
- **Schema (`database.js`):**
  - `PRAGMA foreign_keys = ON` enabled on connection.
  - **`users`:** `id` (PK), `name`, `email` (`UNIQUE COLLATE NOCASE`), `password` (bcrypt hash), `bio`, `avatar_url`, `created_at`
  - **`posts`:** `id` (PK), `user_id` (FK → `users.id ON DELETE CASCADE`), `title`, `content`, `cover_image`, `status` (`CHECK (status IN ('draft', 'published'))`), `created_at`, `updated_at`
  - **`tags`:** `id` (PK), `name` (`UNIQUE COLLATE NOCASE`)
  - **`post_tags`:** composite PK `(post_id, tag_id)`, foreign keys to `posts(id)` and `tags(id)` both `ON DELETE CASCADE`
  - **Indexes:** `idx_posts_user_id`, `idx_posts_status_created`
- **Transactions:** Wrap post creation/update + `post_tags` replacement in `BEGIN` / `COMMIT` / `ROLLBACK` so partial writes cannot happen.
- **Seeding (`seed.js`):** Run `npm run seed` in `server/` to insert idempotent demo data:
  - Demo user: `alex@blogcraft.dev` / `demo1234`
  - 6 tags: `Technology`, `Web Dev`, `React`, `Node.js`, `Design`, `Tutorials`
  - 3 published posts + 1 draft post

### 5.4 User Registration & Login

- **Register (`POST /api/auth/register`):** Validate inputs → reject duplicate email case-insensitively (`409`) → hash password with `bcryptjs` (salt rounds: 10) → insert user → issue 7-day JWT in `httpOnly`, `sameSite: "lax"`, `secure` (in prod) cookie → return sanitized user object (`201`, no password).
- **Login (`POST /api/auth/login`):** Validate inputs → find user by lowercased email → verify hash with `bcrypt.compare` → return generic `401` on mismatch → set auth cookie → return sanitized user (`200`).
- **Logout (`POST /api/auth/logout`):** Clear `token` cookie → return `{ ok: true }`.
- **Session Restore (`GET /api/auth/me`):** Protected by `requireAuth` → returns current user so refreshing the browser keeps users logged in.
- **Frontend State (`AuthContext.jsx`):** Loads `/api/auth/me` on mount, exposes `user`, `loading`, `setUser`, `login`, `register`, `logout`, and drives `ProtectedRoute.jsx` redirects (preserving intended destination path).

### 5.5 Blog Post CRUD Operations

| Method & Endpoint | Auth / Permission | Purpose |
| --- | --- | --- |
| `GET /api/posts` | Public | List published posts (`?search=...&tag=...&sort=newest\|oldest`) |
| `GET /api/posts/mine` | Logged-in user | List own posts (`?status=draft\|published`) + `{ total, published, drafts }` counts *(must be registered before `GET /:id`)* |
| `GET /api/posts/:id` | Public (published) / Author only (draft) | Fetch single post with author info and attached tags |
| `POST /api/posts` | Logged-in user | Create new post with validated `tagIds` (`201`) |
| `PUT /api/posts/:id` | Post author only | Update title, content, cover image, status, and/or tags (`403` for non-author) |
| `DELETE /api/posts/:id` | Post author only | Delete post and cascade its `post_tags` (`403` for non-author) |

### 5.6 Draft & Publish Functionality

- New posts default to `status: "draft"` if omitted.
- **Privacy enforcement:**
  - `GET /api/posts` filters strictly with `WHERE p.status = 'published'`.
  - `GET /api/posts/:id` uses `optionalAuth`; if `post.status === 'draft'` and `req.user?.id !== post.author.id`, returns `403`.
- **Publishing (`PATCH /api/posts/:id/publish`):** Author-only check (`403`), ensures title and content are non-empty (`400`), sets `status = 'published'` and refreshes `updated_at`.
- **UI Workflows:**
  - `EditorPage.jsx`: Separate buttons for **Save Draft / Save Changes** and **Submit Blog / Publish**.
  - `DashboardPage.jsx`: Shows status badges, filter tabs (`All` / `Published` / `Drafts`), accurate counts, and one-click **Publish** on drafts.
  - `PostDetailPage.jsx`: Displays `"Draft — Author Only"` badge and a **Publish** button for the author.

### 5.7 Tag Management

- **Public read (`GET /api/tags`):** Returns tags sorted alphabetically with count of *published* posts referencing each tag.
- **Create (`POST /api/tags`):** Auth required; normalizes whitespace; checks case-insensitive uniqueness (`409` on duplicate).
- **Update (`PUT /api/tags/:id`):** Auth required; checks tag exists (`404`) and new name isn't taken by another tag (`409`).
- **Delete (`DELETE /api/tags/:id`):** Auth required; removes tag and cascades `post_tags` rows (`404` if missing).
- **Frontend integration:**
  - `HomePage.jsx`: Tag pills with post counts filter the explore feed.
  - `EditorPage.jsx`: Multi-select tag toggles + quick inline tag creation.
  - `SettingsPage.jsx`: Embeds existing `TagManager.jsx` component for full CRUD.

### 5.8 Frontend & Backend API Integration

- **Dev Proxy (`client/vite.config.js`):** Proxies `/api/*` from `http://localhost:5173` to `http://localhost:5000`, keeping cookies same-origin during development.
- **Centralized API Client (`client/src/api/client.js`):** Wraps `fetch` with `credentials: "include"`, JSON serialization, and typed `ApiError` carrying HTTP status and validation details. Exports `authApi`, `postsApi`, `tagsApi`, and `usersApi`.
- **UI State Consistency:**
  - Updating profile in `SettingsPage.jsx` updates `AuthContext` via `setUser(data.user)` so `ProfilePage`, `Navbar`, and post views stay in sync.
  - Creating/editing/deleting/publishing posts triggers immediate reload or navigation with clear success/error `AlertBanner` messages.
  - Deleting an account clears user state and navigates to `/`.
- **Documentation Sync:** Update `docs/api-plan.md` to reflect `GET /api/health`, `?status=` on `/api/posts/mine`, HTTP status codes, and cookie-based JWT auth.

### 5.9 Testing & Validation

- **Automated Backend Tests (`server/src/api.test.js` via `npm test`):**
  - Uses in-memory SQLite (`:memory:`) so tests never mutate dev data.
  - Already tests: `/api/health`, registration & duplicate email, login/invalid login/`/me`/logout, tag CRUD & case-insensitive duplicates, draft privacy & ownership enforcement, dashboard counts, publish flow, search/tag filtering, profile update, password change, account deletion.
  - **Edge cases to add:**
    - `GET /api/posts/:id` returns `404` for nonexistent ID
    - `GET /api/posts?sort=oldest` returns ascending order
    - `GET /api/posts/mine?status=draft` filters correctly
    - `POST /api/posts` rejects `javascript:` cover image URLs and nonexistent `tagIds` (`400`)
    - `PUT /api/posts/:id` rejects empty/invalid payloads (`400`)
    - `PUT /api/users/me/password` rejects wrong current password (`401`)
    - `DELETE /api/users/me` rejects wrong password (`401`)
- **Frontend Static Checks (`client/`):**
  - `npm run lint` (ESLint rules, React hooks, unused variables, react-refresh)
  - `npm run build` (clean Vite production bundle)
- **Manual End-to-End Verification:**
  1. Explore page as guest (trending grid, latest list, search, tag filter, sort; verify drafts are hidden).
  2. Register → refresh (cookie persists) → logout → redirect guard → login with demo account.
  3. Draft privacy check (open draft URL in Incognito or another account → `403`).
  4. Create draft with cover image & tags → check Dashboard counts → edit → publish → confirm visible on Home & Profile → delete post.
  5. Settings: edit profile, rename/delete tag, change password, delete throwaway account and confirm cascade deletion of posts.
  6. Responsive check at mobile (~390px) and tablet (~768px) widths.

---

## 6. Architecture & Dependency Flow

```mermaid
flowchart LR
    Browser["Browser<br/>(localhost:5173)"] --> Client["React 19 + Vite<br/>(react-router-dom, AuthContext)"]
    Client -->|"Vite /api proxy<br/>(httpOnly cookie)"| Server["Express 5 API<br/>(localhost:5000)"]
    Server --> MW["Middleware<br/>(CORS, JSON, cookie-parser,<br/>requireAuth / optionalAuth, errorHandler)"]
    MW --> Routes["Routes<br/>(/auth, /posts, /tags, /users)"]
    Routes --> DB["SQLite (node:sqlite)<br/>users, posts, tags, post_tags"]
```

### Task Dependency Graph & Execution Order

```mermaid
flowchart TD
    P1["Phase 1: Install deps & env check"]
    P2["Phase 2: Verify DB schema & run seed"]
    P3["Phase 3: Verify backend APIs & expand tests"]
    P4["Phase 4: Wire App.jsx routing & verify 4 existing pages"]
    P5["Phase 5: Build DashboardPage (/dashboard)"]
    P6["Phase 6: Build EditorPage (/editor, /editor/:id)"]
    P7["Phase 7: Build ProfilePage (/profile)"]
    P8["Phase 8: Build SettingsPage (/settings)"]
    P9["Phase 9: Lint, build, E2E check & docs sync"]

    P1 --> P2
    P2 --> P3
    P1 --> P4
    P3 --> P5
    P3 --> P6
    P4 --> P5
    P4 --> P6
    P4 --> P7
    P4 --> P8
    P5 --> P9
    P6 --> P9
    P7 --> P9
    P8 --> P9
```

---

## 7. Ordered Implementation Task Checklist

| Order | Task ID | Area | Task Description | Status | Depends On |
| --- | --- | --- | --- | --- | --- |
| 1 | **T1.1** | Backend Setup | Install `bcryptjs`, `cookie-parser`, `jsonwebtoken` in `server/` | Pending | — |
| 2 | **T1.2** | Frontend Setup | Install `react-router-dom` in `client/` | Pending | — |
| 3 | **T1.3** | Config | Verify `server/.env` keys (`PORT`, `JWT_SECRET` ≥16 chars, `DB_PATH`, `CLIENT_ORIGIN`, `NODE_ENV`) | Drafted — verify | — |
| 4 | **T2.1** | Database | Verify SQLite schema, foreign keys, `COLLATE NOCASE` constraints, and indexes | Drafted — verify | T1.1 |
| 5 | **T2.2** | Database | Run `npm run seed` in `server/` and confirm demo user, tags, and posts | Drafted — run | T2.1 |
| 6 | **T3.1** | Auth API | Verify `/api/auth/*` endpoints, password hashing, and cookie behavior | Drafted — verify | T2.1 |
| 7 | **T3.2** | Posts API | Verify CRUD, search/tag/sort, `/mine` route order, and ownership checks | Drafted — verify | T3.1 |
| 8 | **T3.3** | Draft/Publish API | Verify `PATCH /api/posts/:id/publish`, draft privacy (`403`), and transactions | Drafted — verify | T3.2 |
| 9 | **T3.4** | Tags API | Verify `/api/tags/*` CRUD, duplicate prevention (`409`), and post counts | Drafted — verify | T3.1 |
| 10 | **T3.5** | Users API | Verify profile update, password change, and cascade account deletion | Drafted — verify | T3.1 |
| 11 | **T3.6** | Backend Tests | Run `npm test` and add edge-case tests to `server/src/api.test.js` | Drafted — expand | T3.1–T3.5 |
| 12 | **T4.1** | Frontend Core | Verify `api/client.js`, `AuthContext.jsx`, `ProtectedRoute.jsx`, Vite proxy | Drafted — verify | T1.2 |
| 13 | **T4.2** | Frontend Routing | Update `client/src/App.jsx` with `BrowserRouter`, `AuthProvider`, `Layout`, and routes | Pending | T1.2, T4.1 |
| 14 | **T4.3** | Existing Pages | Smoke-test `HomePage`, `PostDetailPage`, `LoginPage`, and `RegisterPage` | Drafted — verify | T4.2 |
| 15 | **T5.1** | Dashboard UI | Create `client/src/pages/DashboardPage.jsx` | Pending | T3.2, T3.3, T4.2 |
| 16 | **T6.1** | Editor UI | Create `client/src/pages/EditorPage.jsx` (create & edit modes) | Pending | T3.2, T3.3, T3.4, T4.2 |
| 17 | **T7.1** | Profile UI | Create `client/src/pages/ProfilePage.jsx` | Pending | T3.2, T4.2 |
| 18 | **T8.1** | Settings UI | Create `client/src/pages/SettingsPage.jsx` (with `TagManager`) | Pending | T3.4, T3.5, T4.2 |
| 19 | **T9.1** | Validation | Run `npm run lint`, `npm run build`, `npm test`, and full manual E2E checks | Pending | T5–T8 |
| 20 | **T9.2** | Docs & Cleanup | Update `docs/api-plan.md` with status codes & `/api/health`; remove unused `client/src/App.css` if confirmed | Pending | T9.1 |

---

## 8. Open Decisions Before Coding Starts

1. **Wireframe filenames:** Leave `Post.png` and `Editor.png` as-is or swap filenames to match their actual contents?
2. **Notification Preferences & Privacy Settings** (from `week2-pages.md`): Keep deferred to Stretch, or add placeholder UI / database fields?
3. **Comments & Social Share Buttons** (from `Editor.png`): Keep `Copy Link` only for MVP and defer Comments + Facebook/Instagram/LinkedIn buttons to Stretch?
4. **Cover Image Input:** Confirm URL input (`http`/`https`) for MVP and file uploads as Stretch.
5. **Unused Week 1 files:** Confirm whether to delete unused `client/src/App.css` (and unused template SVGs if unreferenced).
