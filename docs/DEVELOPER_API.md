# SiteMills Developer API — Agent & CLI Reference

> **Audience:** AI coding agents (Antigravity, Claude Code, Cursor, etc.) and CLI tooling that need to create, read, modify, compile, and deploy SiteMills project code programmatically.

---

## Overview

This API enables a **create → pull → edit → push delta → compile/deploy** workflow:

1. **Create** a new project via the import endpoint.
2. **Pull** the full project source into a local working directory.
3. **Edit** files locally using any agent or editor.
4. **Push only the changed files** back to SiteMills.
5. Receive **compilation results, test outcomes, and deployment status** in the response so the agent can iterate.
6. If local state drifts, **refresh** by pulling the full project again.

```
┌─────────────┐   import (create)   ┌──────────────────┐
│  Local Agent │──────────────────►│  SiteMills API    │
│  (tmp dir)   │◄── project info ──│   (API Gateway)   │
│              │                   │                   │
│              │◄─── pull ─────────│                   │
│              │─── push delta ──►│                   │
│              │◄── build result ──│  compile ► deploy │
└─────────────┘                   └──────────────────┘
```

> **Access:** You can read and push to any project you have access to. Pushing requires the Owner or Developer role on the project.

---

## Base URL

| Environment | Base URL |
|------------|---------|
| Production | `https://sitemills.com` |

All endpoints are served via the SiteMills Developer API.

---

## Authentication

Every request must include your SiteMills login token as a Bearer token:

```
Authorization: Bearer <your_token>
```

Run `sitemills-cli login` to sign in through the browser. The sign-in page is on `https://auth.sitemills.com`; API requests still go to the base URL above. The CLI saves your token in `~/.sitemills/token-https%3A%2F%2Fsitemills.com` and sends it automatically on every command. When you call the API directly, send the same token. If a request returns `401`, the token has expired; run `sitemills-cli login` again. `sitemills-cli logout` revokes the token on the server, so every copy of it stops working, and deletes the saved file.

---

## Core Concepts

| Concept | Description |
|---------|-------------|
| **projectId** | Permanent, opaque identifier for a SiteMills project (a UUID for new projects; older projects keep IDs like `my-portfolio-site`). Don't build URLs from it. |
| **name** | The project's display name, shown in the dashboard and the marketplace: 3 to 50 letters, numbers, spaces, hyphens or underscores, and it doesn't have to be unique. Renaming (`sitemills-cli set-name` or `PUT /api/v1/dashboard/projects/{projectId}/name`) never changes the projectId, site address, deployments or media links. |
| **slug** | The project's site address: the site is served at `https://<slug>.sitemills.com`. Derived from the project name on import; the owner can change it later, so read it from the API instead of storing your own copy. |
| **branchId** | UUID of a branch within a project. The editable one is the **Working Draft**; export, manifest, check and push always work on it, so you never pass a branchId to them. Responses include it for reference. |
| **files** | A `Map<String, String>` where keys are relative file paths (e.g. `app.tsx`, `styles.css`, `server/handlers.ts`) and values are file contents. |
| **snapshot** | An immutable point-in-time capture of all project files. Every code mutation creates a new snapshot. |
| **codeVersion** | A versioned entry in the code history chain, linked to a snapshot. Supports undo/redo. |

---

## Endpoints

### 1. Create Project (Import)

Create a new SiteMills project with the given files.

```
POST /api/v1/agent/projects/import
```

**Headers:**
```
Authorization: Bearer <your_token>
Content-Type: application/json
```

**Request Body (Custom Files):**
```json
{
  "projectName": "My Portfolio Site",
  "files": {
    "app.tsx": "export default function App() {\n...",
    "styles.css": "@tailwind base;\n...",
    "index.html": "<!DOCTYPE html>\n..."
  }
}
```

**Request Body (Seed from Canonical Platform Template):**
```json
{
  "projectName": "My Portfolio Site",
  "seed": true,
  "projectStructureType": "DIRECT"
}
```

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `projectName` | string | **Yes** | Human-readable project name. Names don't have to be unique. The site address (`slug`) is derived from it and must be free. |
| `seed` | boolean | No | When `true`, automatically scaffolds the project using the canonical SiteMills project template (app shell, backend handlers, contracts, PWA manifest, and service worker push notification handlers). |
| `projectStructureType` | string | No | Project layout structure, defaults to `DIRECT`. |
| `files` | `Map<String, String>` | Yes (unless `seed: true`) | Initial file paths → contents. Optional when `seed: true`. |

**Response: `200 OK`**
```json
{
  "projectId": "9b1deb4d-3b7d-4bad-9bdd-2b0d7b3dcb6d",
  "slug": "my-portfolio-site",
  "siteUrl": "https://my-portfolio-site.sitemills.com",
  "branchId": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
  "success": true,
  "message": "Project imported successfully"
}
```

> **Save the `projectId`**: you'll need it for export and push. Use `siteUrl` (or `slug`) for the site's address, never the `projectId`.

**Errors:**

| Code | Reason |
|------|--------|
| `400` | Missing project name or empty files |
| `401` | Missing, invalid, or expired token |
| `409` | The site address derived from the project name is already taken; choose a different name |

---

### 2. Pull Project Code (Full Export)

Download the complete source code of the project's Working Draft.

```
GET /api/v1/agent/projects/{projectId}/export
```

**Headers:**
```
Authorization: Bearer <your_token>
```

**Response: `200 OK`**
```json
{
  "projectId": "my-portfolio-site",
  "projectName": "My Portfolio Site",
  "branchId": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
  "exportedAt": "2026-06-04T15:00:00Z",
  "files": {
    "app.tsx": "export default function App() {\n...",
    "styles.css": "@tailwind base;\n...",
    "index.html": "<!DOCTYPE html>\n...",
    "server/handlers.ts": "export default {\n...",
    "tailwind.config.json": "{ \"theme\": { ... } }"
  }
}
```

**Notes:**
- Internal/framework files (`api/*`, `backend-store.js`, `*.js.map`, `*.d.ts`) are automatically excluded.
- The `files` map is keyed by **relative path** from the project root.
- Asset files (images, fonts) under `assets/` are returned as data URIs.
- The `branchId` in the response identifies the Working Draft. Push doesn't need it.

**Errors:**

| Code | Reason |
|------|--------|
| `401` | Missing, invalid, or expired token |
| `404` | No files found, or project does not exist |

---

### 3. Push Changed Files (Partial Update)

Send **only the files that changed** back to SiteMills. This persists the changes, creates a new snapshot and code version, then automatically triggers compilation and deployment.

```
POST /api/v1/agent/projects/{projectId}/push
```

**Headers:**
```
Authorization: Bearer <your_token>
Content-Type: application/json
```

**Request Body:**
```json
{
  "files": {
    "app.tsx": "export default function App() {\n// updated component\n...",
    "styles.css": "/* updated styles */\n..."
  },
  "deletedFiles": [
    "old-component.tsx"
  ],
  "message": "Refactored navigation component"
}
```

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `files` | `Map<String, String>` | **Yes**, unless `deletedFiles` is non-empty | Changed/new file paths → contents. Only include files that were modified or added. |
| `deletedFiles` | `string[]` | No | File paths to remove from the project. A request may contain only deletions. |
| `message` | string | No | Description of the change (stored in version history). |

**Response: `200 OK`**
```json
{
  "success": true,
  "filesPersisted": 2,
  "filesDeleted": 1,
  "snapshotId": "snap-uuid-...",
  "compilation": {
    "success": true,
    "compilationSuccess": true,
    "testsPassed": true,
    "message": "✅ Compiled 5 frontend files.\n✅ Backend TypeScript compiled and deployed successfully (2 files).\n🧪 Tests: 3 passed, 0 failed"
  }
}
```

**When compilation fails:**
```json
{
  "success": false,
  "filesPersisted": 2,
  "filesDeleted": 0,
  "snapshotId": "snap-uuid-...",
  "compilation": {
    "success": false,
    "compilationSuccess": false,
    "testsPassed": false,
    "message": "❌ Frontend compilation failed:\n  app.tsx:42:5: Property 'onClick' does not exist on type ...",
    "structuredErrors": [
      {
        "domain": "FRONTEND",
        "file": "app.tsx",
        "line": 42,
        "column": 5,
        "message": "Property 'onClick' does not exist on type 'IntrinsicAttributes'"
      }
    ]
  }
}
```

**Errors:**

| Code | Reason |
|------|--------|
| `400` | Both `files` and `deletedFiles` are empty |
| `401` | Missing, invalid, or expired token |
| `403` | You do not have write access to this project |
| `404` | Project not found |
| `409` | A workflow is currently running on this branch (cannot push while agent is active) |

> **Key:** Files are persisted even if compilation fails. The agent can read the structured errors and push a corrected version. To catch errors *before* persisting anything, use the [Check endpoint](#3b-check-compile-only-no-save-no-deploy).

---

### 3a. File Manifest (What Changed?)

Returns a SHA-256 hash for every file on the Working Draft, without the file contents. Compare it with hashes of your local files to find out which files to send to push, and which remote files no longer exist locally, without downloading the whole project.

```
GET /api/v1/agent/projects/{projectId}/manifest
```

**Response: `200 OK`**
```json
{
  "branchId": "a1b2c3d4-...",
  "files": {
    "app.tsx": "9f86d081884c7d659a2feaa0c55ad015a3bf4f1b2b0b822cd15d6c15b0f00a08",
    "public/logo.png": "60303ae22b998861bce3b28f33eec1be758a213c86c93c076dbe9f558c11c752"
  }
}
```

Each hash is the lowercase hex SHA-256 of the file's content string encoded as UTF-8, exactly as it was sent in `files` (binary files are hashed as their `data:` URI string).

---

### 3b. Check (Compile Only, No Save, No Deploy)

Compiles your changes against the current branch state **without saving or deploying anything**. The server applies `files` and `deletedFiles` to the branch in memory and runs the same frontend and backend compilation as push. It creates no snapshot or version, does not touch the live branch, and runs no sandbox tests.

```
POST /api/v1/agent/projects/{projectId}/check
```

**Request Body:** same shape as push (`files`, `deletedFiles`). Both may be empty to check the Working Draft as is.

**Response: `200 OK`**
```json
{
  "success": false,
  "message": "❌ Frontend compilation failed:\n  app.tsx:42:5: ...",
  "structuredErrors": [
    { "domain": "FRONTEND", "file": "app.tsx", "line": 42, "column": 5, "message": "..." }
  ]
}
```

`success` is `true` only when both frontend and backend compile.

---

### 4. Refresh / Re-pull Project Code

If your local state becomes stale or out of sync, simply call the **Pull** endpoint again to get the latest state:

```
GET /api/v1/agent/projects/{projectId}/export
```

This is the same as endpoint #2. The response always reflects the **current HEAD** snapshot for the branch.

**Recommended refresh triggers:**
- Before starting a new editing session
- After receiving a `409 Conflict` (workflow completed since last pull)
- Periodically during long-running agent sessions

---

## Agent Workflow — Recommended Pattern

### 1. Create the Project

```bash
export SM_TOKEN="<your-login-token>"
export SM_BASE="https://sitemills.com"

# Create a new project
IMPORT_RESPONSE=$(curl -s -X POST \
  -H "Authorization: Bearer $SM_TOKEN" \
  -H "Content-Type: application/json" \
  "$SM_BASE/api/v1/agent/projects/import" \
  -d '{
    "projectName": "My Portfolio Site",
    "files": {
      "app.tsx": "export default function App() { return <h1>Hello</h1>; }",
      "styles.css": "body { font-family: sans-serif; }",
      "index.html": "<!DOCTYPE html><html><body><div id=\"app\"></div></body></html>"
    }
  }')

# Extract projectId for later use
export PROJECT_ID=$(echo "$IMPORT_RESPONSE" | jq -r '.projectId')
echo "Created project: $PROJECT_ID"
```

### 2. Pull Full Project (for reference)

```bash
curl -s -H "Authorization: Bearer $SM_TOKEN" \
  "$SM_BASE/api/v1/agent/projects/$PROJECT_ID/export" \
  > /tmp/sitemills-project/project.json

# Extract files to disk
cat /tmp/sitemills-project/project.json | jq -r '.files | to_entries[] | @base64' | \
  while read entry; do
    FILE=$(echo "$entry" | base64 -d | jq -r '.key')
    mkdir -p "/tmp/sitemills-project/$(dirname $FILE)"
    echo "$entry" | base64 -d | jq -r '.value' > "/tmp/sitemills-project/$FILE"
  done
```

### 3. Edit → Push → Iterate Loop

```bash
# Edit files locally with your agent...

# Optional: compile without saving anything first
#   POST $SM_BASE/api/v1/agent/projects/$PROJECT_ID/check  (same body as push)

# Push only changed files
curl -s -X POST \
  -H "Authorization: Bearer $SM_TOKEN" \
  -H "Content-Type: application/json" \
  "$SM_BASE/api/v1/agent/projects/$PROJECT_ID/push" \
  -d "{
    \"files\": {
      \"app.tsx\": \"export default function App() { return <h1>Updated!</h1>; }\"
    },
    \"message\": \"Updated heading text\"
  }"

# Check the response for compilation/test results
# If compilation failed, fix the errors and push again
# If tests failed, fix the code and push again
```

### 4. Refresh When Needed

```bash
# If state is out of sync, pull the full project again
curl -s -H "Authorization: Bearer $SM_TOKEN" \
  "$SM_BASE/api/v1/agent/projects/$PROJECT_ID/export" \
  > /tmp/sitemills-project/project.json
```

---

## File Path Conventions

SiteMills projects use a flat-ish file structure:

| Path Pattern | Domain | Description |
|-------------|--------|-------------|
| `app.tsx` or `public/app-shell.tsx` | Frontend | Main application entry point |
| `*.tsx`, `*.ts`, `*.jsx`, `*.js` | Frontend | Components and modules |
| `styles.css` or `public/styles.css` | Frontend | Global styles (Tailwind processed) |
| `index.html` or `public/index.html` | Frontend | HTML shell |
| `tailwind.config.json` | Frontend | Tailwind CSS configuration |
| `public/sw.js` | Frontend / PWA | Service worker handling offline caching, app lifecycle, and Web Push notifications (`push`, `notificationclick`) |
| `public/manifest.json` | Frontend / PWA | Web App Manifest defining icons, theme colors, and standalone display mode |
| `server/handlers.ts` or `server/handlers/*.ts` | Backend | Server-side request handlers |
| `server/tests.ts` | Backend | Server-side test suite |
| `server/*.ts` | Backend | Any backend TypeScript files |
| `contracts/*.json` | Backend | API contracts defining typed interfaces between frontend and backend |
| `assets/*` | Assets | Images, fonts, etc. (stored as data URIs) |

> **Do NOT include** these in your push (they are platform-managed): `api/*`, `backend-store.js`, `*.js.map`, `*.d.ts`

---

## Progressive Web Apps (PWA) & Push Notifications

SiteMills projects provide built-in Progressive Web App (PWA) capabilities and service worker push notification handling.

### Service Worker (`public/sw.js`)
When a project is created via `sitemills-cli seed` (or imported with `seed: true`), the default service worker provides:
- **Offline Caching**: Caches core shell assets (`index.html`, `styles.css`, `manifest.json`, `app-shell.js`) using a stale-while-revalidate strategy.
- **Web Push Handling**: Listens to browser `push` events and displays notifications using `event.waitUntil(self.registration.showNotification(title, options))`.
- **Notification Clicks**: The `notificationclick` event focuses an existing open tab or navigates a new window to the target URL.

### Install Prompt
The install prompt is the box that offers to install the app on a phone or tablet. On a computer, visitors install from the icon in the browser's address bar (Chrome, Edge). A site can change the box or have none:
- **Projects with `<meta name="sitemills-install-prompt" content="off">` in `index.html`** (new React projects) show their own `src/components/InstallPrompt.tsx`, on phones. Restyle or reword that component, or make it return `null` to have no prompt. Keep the tag.
- **Projects without the tag** show a built-in box, on phones and tablets, that isn't in the project's files. Add the tag to `index.html`'s `<head>` to remove it.
- **A prompt of your own** uses `window.ClientAppPWA`: `installMethod` is `"prompt"` (call `promptInstall()` from a click to open the browser's dialog), `"ios-share"` (iPhone and iPad: show the steps Share, then Add to Home Screen) or `null` (can't be installed now). The window event `sitemills:installchange` fires when it changes.

`pwa-client.js` is served by the platform, so a copy in the project is never used.

### Notification Best Practices
- **Server-Side Dispatch**: Web push notifications must be dispatched from a backend handler, scheduled cron job, or the SiteMills push gateway. Do NOT use `setTimeout` or intervals inside the service worker for delayed reminders, as mobile browsers terminate or freeze service worker threads within 15–30 seconds when the screen turns off or the app is backgrounded.
- **Delivery Urgency**: The platform push gateway sends notifications with RFC 8030 `Urgency: high` and a 24-hour TTL, ensuring notifications wake devices from low-power states (Android Doze mode and iOS low-power mode).

---

## Compilation Pipeline

When you push changes, SiteMills runs the following pipeline automatically:

```
┌────────────────────────────────────────────────────────┐
│  1. Validate   →  Structural + reference error check   │
│  2. Compile FE →  TSX/TS/JS/CSS → bundled JS + CSS    │
│  3. Deploy BE  →  server/*.ts → isolate deployment     │
│  4. Run Tests  →  server/tests.ts on sandbox branch    │
└────────────────────────────────────────────────────────┘
```

- **Step 1** catches structural errors (syntax, missing exports) before compilation.
- **Step 2** compiles all frontend files using the SiteMills compiler service (esbuild-based with Tailwind CSS processing).
- **Step 3** deploys backend TypeScript to an isolated runtime.
- **Step 4** runs backend tests on a forked sandbox branch (so test side-effects don't pollute the main branch).

### Structured Errors

When compilation or tests fail, the response includes `structuredErrors` with:

```json
{
  "domain": "FRONTEND | BACKEND | TEST",
  "file": "app.tsx",
  "line": 42,
  "column": 5,
  "message": "Property 'onClick' does not exist on type..."
}
```

Use these for precise error correction without guessing.

---

## Error Handling

| HTTP Code | Meaning | Agent Action |
|-----------|---------|--------------|
| `200` | Success | Process the response |
| `400` | Bad request (missing fields, invalid data) | Fix the request |
| `401` | Missing, invalid, or expired token | Run `sitemills-cli login` and retry with the new token |
| `403` | Forbidden — no access to this project | Ask the project owner for the Developer role |
| `404` | Project not found | Check projectId |
| `409` | Conflict (workflow running, or project exists) | Wait and retry, or refresh |
| `429` | Too many requests | Wait, then retry with backoff |
| `500` | Server error | Retry with backoff |

---

## Rate Limits & Best Practices

1. **Create once, push many.** Import creates the project; use push for all subsequent changes.
2. **Minimize full pulls.** Only call `/export` at the start of a session or when state is known to be stale.
3. **Push small deltas.** Only include files that actually changed. Use `GET /manifest` to find them by hash instead of re-downloading the project with `/export`.
4. **Check before you push.** `POST /check` returns the same compiler diagnostics as push without creating a version or deploying.
5. **Read structured errors.** Use `structuredErrors` rather than parsing the human-readable `message` string.
6. **Use the `message` field** in push requests to document what changed — this appears in version history.
7. **Handle 409 gracefully.** If you get a conflict, wait for the running workflow to finish, then refresh and retry.

---

## Quick Reference Card

| Action | Method | Endpoint |
|--------|--------|----------|
| Create project | `POST` | `/api/v1/agent/projects/import` |
| Pull full project | `GET` | `/api/v1/agent/projects/{id}/export` |
| File hashes (manifest) | `GET` | `/api/v1/agent/projects/{id}/manifest` |
| Compile-only check | `POST` | `/api/v1/agent/projects/{id}/check` |
| Push changed files | `POST` | `/api/v1/agent/projects/{id}/push` |
| Refresh (re-pull) | `GET` | `/api/v1/agent/projects/{id}/export` |
| Get Env Vars | `GET` | `/api/v1/agent/projects/{id}/env?environment=...` |
| Set Env Var | `PUT` | `/api/v1/agent/projects/{id}/env/{name}` |
| Get Preview Token | `GET` | `/api/v1/agent/projects/{id}/preview-token` |
| Revoke Preview Links | `POST` | `/api/v1/agent/projects/{id}/preview-links/revoke` |
| Deploy Project | `POST` | `/api/v1/agent/projects/{id}/deploy` |
| Create Checkpoint | `POST` | `/api/v1/agent/projects/{id}/checkpoint` |
| Get Logs | `GET` | `/api/v1/agent/projects/{id}/logs` |
| Get AI Workflows | `GET` | `/api/v1/agent/projects/{id}/ai-workflows` |
| Get Metrics | `GET` | `/api/v1/agent/projects/{id}/metrics?eventType=...&from=...&to=...` |
| Get Orders | `GET` | `/api/v1/agent/projects/{id}/orders` |
| Rename project | `PUT` | `/api/v1/dashboard/projects/{id}/name` |

**All requests require:** `Authorization: Bearer <your_token>`

---

## Renaming a Project

**`PUT /api/v1/dashboard/projects/{projectId}/name`** with body `{ "name": "Bannerhold Chronicles" }` changes the project's display name and returns `{ "projectId": "...", "name": "Bannerhold Chronicles" }`. It needs the owner or developer role on the project. The CLI command is `sitemills-cli set-name <projectId> <name>`.

| Status | Meaning |
|--------|---------|
| `400` | The name is blank, shorter than 3 or longer than 50 characters, or uses other characters than letters, numbers, spaces, hyphens and underscores |
| `401` | Not signed in, or the token expired |
| `403` | You can view the project but not change it |

Renaming never changes the site address. Passing `projectName` to the import endpoint only names a newly created project. Only the project owner can change the site address, for example in the project's **Settings > General > Site Address**. CLI tokens can't call the site-address endpoints. `sitemills-cli address <projectId>` prints the current address and that Settings link.

---

## 7. Analytics & Operations

The Developer API exposes robust analytics and operational metrics for managing SiteMills projects programmatically.

### Get Runtime Logs

Fetches application logs across environments.

**Endpoint:** `GET /api/v1/agent/projects/{id}/logs`

**Query Parameters:**
- `branchId` (string, optional): Filter by branch.
- `environment` (string, optional): Filter by environment (`DEV`, `STAGING`, `PROD`).
- `level` (string, optional): Filter by log level (`INFO`, `ERROR`, etc.).
- `limit` (integer, optional): Max results (default 100).

### Get AI Workflows

Fetches the history of AI workflow executions on the project.

**Endpoint:** `GET /api/v1/agent/projects/{id}/ai-workflows`

**Query Parameters:**
- `branchId` (string, optional): Filter by branch.
- `limit` (integer, optional): Max results (default 50).

### Get Metrics

Query analytics metrics for a project (e.g. pageviews, API calls).

**Endpoint:** `GET /api/v1/agent/projects/{id}/metrics`

**Query Parameters:**
- `eventType` (string, required): Type of metric (e.g. `pageview`).
- `from` (string, required): ISO-8601 start date.
- `to` (string, required): ISO-8601 end date.
- `scope` (string, optional): Metric scope.
- `granularity` (string, optional): `hour` or `day`.

### Get Orders

Fetches order and billing history for the project owner.

**Endpoint:** `GET /api/v1/agent/projects/{id}/orders`

**Query Parameters:**
- `limit` (integer, optional): Max results (default 50).

---

## 4. Environment Variables

### Get Environment Variables

Retrieve environment variables for a specific environment (`DEV`, `STAGING`, `PROD`).

**Endpoint:** `GET /api/v1/agent/projects/{id}/env`

**Query Parameters:**
- `environment` (string, required): The environment to fetch (e.g., `DEV`).

**Response:**
```json
{
  "API_URL": {
    "value": "https://api.example.com",
    "environment": "DEV"
  }
}
```

### Upsert Environment Variable

Create or update an environment variable.

**Endpoint:** `PUT /api/v1/agent/projects/{id}/env/{name}`

**Request Body:**
```json
{
  "environment": "DEV",
  "value": "my-secret-value",
  "description": "API Key for third party service"
}
```

---

## 4b. Get Preview Token

Generates a cryptographically signed JWT preview token for unauthenticated access bypass to private non-production environments (`DEV`, `STAGING`, and branch previews).

**Endpoint:** `GET /api/v1/agent/projects/{id}/preview-token`

**Response:**
```json
{
  "previewToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
}
```

**Usage in URLs:**
```text
https://<site-address>-dev.sitemills.com/?preview_token=<previewToken>
https://<site-address>--<branchSlug>.sitemills.com/?preview_token=<previewToken>
```

A token works for 7 days after it was made.

### Revoke preview links

Ends every preview link made so far for the project, within 30 seconds, and returns a token for new links.

**Endpoint:** `POST /api/v1/agent/projects/{id}/preview-links/revoke`

**Response:** `revokedBefore` (the time before which links no longer work) and `previewToken`.

---

## 5. Deploy Project

Deploys the specified branch to an environment (`DEV`, `STAGING`, `PROD`).

**Endpoint:** `POST /api/v1/agent/projects/{id}/deploy`

**Request Body:**
```json
{
  "environment": "STAGING",
  "version": 12,
  "force": false
}
```

Without `version`, the Working Draft is deployed, but only after a full build (frontend and backend) and every backend test pass on exactly that version; this takes tens of seconds. If the build or a test fails, nothing is deployed and the response is `422` with the reason and the build's report (compiler errors or failing tests). If the Working Draft changes while the tests run, the response is `409`: deploy again. A project without tests deploys once it builds. `"force": true` deploys the Working Draft without building or testing it, for when the tests can't run. With `version`, that checkpoint is deployed as it is (for example to roll back).

---

## 6. Create Checkpoint

Creates a frozen checkpoint of the current state of a branch.

**Endpoint:** `POST /api/v1/agent/projects/{id}/checkpoint`

**Request Body:**
```json
{
  "branchId": "uuid-of-branch-to-checkpoint",
  "checkpointName": "v1.0 Release"
}
```

---

## 8. Version History & Time Travel

The Developer API supports navigating code history and recovering from mistakes using the undo/redo stack.

### Get Version History

Fetches the sequence of code versions for a project/branch, including whether each version is the current head, and which environments it is deployed to.

**Endpoint:** `GET /api/v1/agent/projects/{id}/versions`

**Query Parameters:**
- `branchId` (string, optional): Filter by branch. Defaults to main branch.
- `limit` (integer, optional): Max results (default 50).

**Response Highlights:**
- `isHead`: True if the version is the current active code state.
- `deployedEnvironments`: Array of strings (e.g. `["PROD"]`) indicating where this exact code version is currently live.

### Undo Version

Roll back the project to the previous version in the history tree.

**Endpoint:** `POST /api/v1/agent/projects/{id}/undo`

**Query Parameters:**
- `branchId` (string, optional): Target branch.

### Redo Version

Move forward to the next version in the history tree, if one exists (i.e., if no new changes were made after an undo).

**Endpoint:** `POST /api/v1/agent/projects/{id}/redo`

**Query Parameters:**
- `branchId` (string, optional): Target branch.


---

## Tasks, Tickets & Issue Reporting API

SiteMills provides programmatic APIs for reading task boards, creating sprint deliverables, reporting platform bugs, filing support incidents, and submitting user feature requests.

### 1. Get Project Planning Board
Retrieves all tasks and tickets across `pending`, `inProgress`, and `finished` columns.

```bash
GET /api/v1/dashboard/projects/:projectId/planning/board
```

**Headers:**
```http
Authorization: Bearer <JWT_TOKEN>
```

**Response:**
```json
{
  "projectId": "my-app",
  "columns": ["ASSIGNED", "IN_PROGRESS", "FIXED"],
  "pending": [
    {
      "task": {
        "taskId": "TASK-101",
        "title": "Add dark mode toggle",
        "category": "FEATURE_REQUEST",
        "status": "ASSIGNED",
        "priority": 2,
        "assignee": null
      }
    }
  ],
  "inProgress": [],
  "finished": []
}
```

### 2. Create Task or Ticket
Creates a new task or reports an issue.

```bash
POST /api/v1/dashboard/projects/:projectId/planning/tasks
```

**Request Body:**
```json
{
  "title": "Cart drawer drops frames during animation",
  "description": "Observed lag when opening mobile checkout drawer",
  "category": "USER_CODE_BUG",
  "priority": 2,
  "assignee": null
}
```

**Valid Categories:**
- `FEATURE` (default sprint deliverable)
- `FEATURE_REQUEST` (user/client feature proposal)
- `INFRA_DOWN` (infrastructure outage, P0)
- `PLATFORM_BUG` (platform service defect, P1)
- `AGENT_ERROR` (agent runner failure, P1)
- `USER_CODE_BUG` (client runtime error, P2)
- `USER_CONFIG_ERROR` (configuration or contract issue, P2)
- `USER_SUPPORT` (user inquiry or support request, P2)

### 3. Update Task or Ticket
Updates the status, priority, category, or assignment of an existing task.

```bash
POST /api/v1/dashboard/projects/:projectId/planning/tasks/:id
```

**Request Body:**
```json
{
  "status": "FIXED",
  "priority": 2,
  "category": "FEATURE_REQUEST",
  "assignee": "engineer@sitemills.com"
}
```
