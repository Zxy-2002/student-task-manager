# student-task-manager

DevSecOps final project — Student Task Management Website.

Course project for **DevSecOps – Assignment 10 (HDD + Feature Toggles)**.
A small task list for students, with two features behind server-side feature flags:

| Flag | OFF | ON |
|------|-----|----|
| `dark_mode` | light theme | dark theme |
| `priority_labels` | no priority field (API strips it, writes return **403**) | High / Medium / Low on each task, set when creating it or changed later from the list |

## Stack
Node.js 22+ · Express 5 · Passport + GitHub OAuth 2.0 · express-session (server-side sessions) · helmet · express-rate-limit · node:test + supertest.

## Quick start (local)

```bash
npm ci
cp .env.example .env          # then fill in the values (never commit .env)
npm run dev                   # http://localhost:3000
npm test                      # 37 tests: flags, RBAC, priority edits, 403 for hidden feature, CSRF, ownership, validation
npm audit --audit-level=high
```

No OAuth app yet? Put `DEV_LOGIN=1` in `.env` and open `http://localhost:3000/?dev`.
That demo login is **hard-disabled when `NODE_ENV=production`**.
To try the admin panel, put the numeric id you type there into `ADMIN_GITHUB_IDS`.

### Register the GitHub OAuth app
1. GitHub → Settings → Developer settings → OAuth Apps → *New OAuth App*.
2. Homepage URL `http://localhost:3000`, callback URL `http://localhost:3000/auth/github/callback`.
3. Copy the Client ID and generate a Client Secret into `.env`.
4. Find your numeric GitHub id at `https://api.github.com/users/<username>` and add it to `ADMIN_GITHUB_IDS`.

Full details for local and production setup: see [OAuth Setup](#oauth-setup).

## OAuth Setup

Login uses a **GitHub OAuth App** (Passport + `passport-github2`, authorization-code flow with `state`, no scopes). The login code is already in `src/app.js`; each environment only needs its own OAuth App and env vars.

### 1. Register an OAuth App (one per environment)
GitHub → **Settings → Developer settings → OAuth Apps → New OAuth App**. A GitHub OAuth App allows only one callback URL, so create one app for local development and a separate one for production.

| | Development | Production |
|---|---|---|
| Application name | `Student Task Manager (dev)` | `Student Task Manager` |
| Homepage URL | `http://localhost:3000` | `https://<host>` |
| Authorization callback URL | `http://localhost:3000/auth/github/callback` | `https://<host>/auth/github/callback` |

`<host>` is the deployment domain (Railway or Render, still to be decided). After creating the app, copy the **Client ID** and click **Generate a new client secret**. The secret is shown only once; share it with teammates through a password manager or direct secure channel, never in the repo, an issue, a PR, or chat.

### 2. Environment variables the app reads

| Variable | Local `.env` | Production host | Notes |
|---|---|---|---|
| `NODE_ENV` | `development` | `production` (**required**) | `production` turns on the startup checks below, `Secure` cookies, and hard-disables dev login. |
| `PORT` | `3000` | usually set by the host | Defaults to `3000`. |
| `GITHUB_CLIENT_ID` | dev app Client ID | prod app Client ID | Both ID and secret must be set, otherwise `/auth/github` returns **503**. |
| `GITHUB_CLIENT_SECRET` | dev app secret | prod app secret | |
| `GITHUB_CALLBACK_URL` | `http://localhost:3000/auth/github/callback` | `https://<host>/auth/github/callback` | Must match the OAuth App exactly. Defaults to the localhost URL when unset. |
| `SESSION_SECRET` | random, 32+ chars | random, 32+ chars | Generate with `node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"`. |
| `ADMIN_GITHUB_IDS` | your numeric id | numeric ids of admins | Comma-separated **numeric** ids from `https://api.github.com/users/<username>` (non-numeric entries are ignored). |
| `TRUST_PROXY` | empty | `1` | Needed behind the host's HTTPS proxy, otherwise the `Secure` session cookie is not set and login fails with `/?login=failed`. Empty, `0` or `false` = off; `true` or a positive integer = on; any other value stops the app at startup. |
| `DEV_LOGIN` | `1` (optional) | leave unset | Enables `POST /auth/dev-login` (open `http://localhost:3000/?dev`). Ignored when `NODE_ENV=production`. |

In production the app **refuses to start** if `SESSION_SECRET`, `GITHUB_CLIENT_ID`, `GITHUB_CLIENT_SECRET` or `GITHUB_CALLBACK_URL` is missing, or if `SESSION_SECRET` is shorter than 32 characters.

### 3. Where each secret lives

* **Local** – `.env` (copied from `.env.example`, git-ignored). `npm run dev` loads it with `node --env-file=.env`.
* **Hosting platform (Railway/Render)** – set the runtime names above (`GITHUB_CLIENT_ID`, `GITHUB_CLIENT_SECRET`, …) as service environment variables.
* **GitHub Actions** – Settings → Environments → **production** → Environment secrets: `SESSION_SECRET`, `OAUTH_GITHUB_CLIENT_ID`, `OAUTH_GITHUB_CLIENT_SECRET`, `DEPLOY_TOKEN`. GitHub does not allow secret names that start with `GITHUB_`, so the OAuth secrets use the `OAUTH_` prefix there. `scripts/check-production-secrets.sh` fails the deploy job if any of them is missing (names only, values never printed).

### 4. Check that login works
1. `npm run dev`, open `http://localhost:3000` and click **Sign in with GitHub**.
2. Approve the app on GitHub; you are redirected back to `/` and `GET /api/me` returns your login and role (`admin` if your id is in `ADMIN_GITHUB_IDS`).
3. If you land on `/?login=failed`, check that the callback URL in the OAuth App, `GITHUB_CALLBACK_URL`, and the URL in your browser use the same host and port (`localhost` vs `127.0.0.1` counts as different), and in production that `TRUST_PROXY=1` is set.

Never commit `.env`, client secrets or session secrets. If a secret leaks, regenerate it in the OAuth App settings and update `.env`, the host, and GitHub Secrets.

## Security design (summary)

![Student Task Manager security architecture: trust boundaries and secret flow](docs/security-diagram.png)

The diagram shows the four zones (untrusted browser, trusted Express app, GitHub OAuth, and GitHub Actions / secrets), the request path through helmet, authentication, RBAC, the flag module, and the task API, and where `SESSION_SECRET`, OAuth credentials, and `DEPLOY_TOKEN` live.

* **Authentication** – GitHub OAuth 2.0 authorization-code flow with `state`; no scopes requested (public profile only); the GitHub access token is not stored.
* **Sessions** – server-side `express-session`; the cookie `stm.sid` only holds a random id and is `HttpOnly`, `SameSite=Lax`, `Secure` in production; session id is regenerated at login (session fixation).
* **Authorization (RBAC)** – `student` (own tasks) and `admin` (+ change flags). Admins = numeric GitHub ids in `ADMIN_GITHUB_IDS`; role is recomputed on every request.
* **Feature flags** – `flags.json` + `src/flags.js`. A feature is active for a user only when **both** are true: `enabled` (`on`) is checked **and** that user falls inside `rollout`. `100%` enables it for every user; `0%` enables it for nobody even when `on` is checked; turning `on` off disables it for everyone regardless of the rollout percentage. The bucket is `sha256(flag:userId) % 100`. Only `PUT /api/admin/flags/:name` (admin) can change them. The admin panel states the same rule next to the toggles.
* **Server-side enforcement** – when `priority_labels` is OFF for the user, the API never returns `priority` and any write containing `priority` (including clearing it) gets **403**. The task-list priority control is just UX. When the flag is ON, `PATCH /api/tasks/:id` with `{ "priority": "High" | "Medium" | "Low" | null }` updates or clears it.
* **CSRF** – SameSite=Lax plus a per-session synchronizer token (`X-CSRF-Token`) on every non-GET API call.
* **Other** – helmet (strict CSP), rate limits on `/auth` and `/api`, 10 kB JSON limit, input validation, ownership check returns 404 for other users' tasks.
* **SCA** – `.github/dependabot.yml` (npm + github-actions, weekly) and `npm audit --audit-level=high` in CI.
* **Secrets** – only in `.env` locally (git-ignored) and in GitHub Secrets / the `production` environment in CI; the app refuses to start in production without `SESSION_SECRET`.

## API

| Method | Path | Who | Notes |
|---|---|---|---|
| GET | `/api/me` | anyone | current user + role |
| GET | `/api/csrf-token` | anyone | token for `X-CSRF-Token` |
| GET | `/api/flags` | anyone | flags evaluated for you; admins also get raw config |
| PUT | `/api/admin/flags/:name` | admin | `{ "enabled": true, "rollout": 20 }` |
| GET/POST | `/api/tasks` | logged in | own tasks only |
| GET/PATCH/DELETE | `/api/tasks/:id` | owner | 404 if not yours. PATCH accepts `done`, `title`, and — only when `priority_labels` is on — `priority` (`High`, `Medium`, `Low`, or `null`) |
| POST | `/api/logout` | logged in | destroys the session |

## Repository settings to turn on (manual, needs repo admin)
* Settings → Code security → **Dependabot alerts** and **Dependabot security updates**: Enable
* Settings → Code security → **Secret scanning** and **Push protection**: Enable
* Settings → Environments → create **production**, add required reviewer, add secrets
  `SESSION_SECRET`, `OAUTH_GITHUB_CLIENT_ID`, `OAUTH_GITHUB_CLIENT_SECRET`, `DEPLOY_TOKEN`
  (secret names cannot start with `GITHUB_`, hence the `OAUTH_` prefix).
  The deploy job checks these exact secret names and lists every one that is missing. It never prints secret values.
  `OAUTH_GITHUB_CLIENT_ID` and `OAUTH_GITHUB_CLIENT_SECRET` are the GitHub Secret names; the running app reads `GITHUB_CLIENT_ID` and `GITHUB_CLIENT_SECRET`.

## Planned (not built yet)
PostgreSQL task storage + `connect-pg-simple` session store, persistent audit log for flag changes, OpenFeature/Unleash instead of the homemade flag file, CodeQL scanning, deployment to a real host.

## Team Pull Request and Review Workflow

To maintain code quality and support team collaboration,
all members follow this workflow:

1. Create and assign a GitHub issue.
2. Create a separate branch from main.
3. Implement changes and commit them.
4. Open a pull request using the PR template.
5. Link the related issue and provide test evidence.
6. Request a review from at least one teammate.
7. Respond to review comments and make necessary fixes.
8. Merge only after approval and passing CI checks.

### Review Requirements

- At least one teammate approval is required.
- All required CI status checks must pass.
- Review comments should be specific and constructive.
- The proposed review response time is one working day.
- Direct commits to main should be avoided.
