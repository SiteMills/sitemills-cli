# SiteMills User Dashboard Guide

This guide explains what users can access in the User Dashboard, what each tab does,
and how core concepts (like data scopes and environments) work in SiteMills.

## User Dashboard at a Glance

User Dashboard is the operational workspace for a single project. It combines:

- AI-assisted build and code editing
- Data management and inspection
- Deployment and environment control
- Billing, payments, logs, jobs, and workflow observability

Main navigation tabs:

- Build
- Data Management
- Settings
- Analytics
- Deployment
- Billing
- Payments
- Scheduled Jobs
- Logging
- AI Workflows

## Core Concepts

### Project

A project is the top-level container for your app, code, data, deployments,
and billing policy.

### Branch & Deployment Paradigm (Not Git)

SiteMills is **not Git**. There are no feature branches, branch trees, or user branch creation flows.
There is a single **Working Draft** where active development happens. Deployments promote the Working Draft (or a checkpoint saved from it) to target environments:

- `DEV`: Development testing environment
- `STAGING`: Pre-production release verification environment
- `PROD`: Live production website visible to real users and customers

### Credits

SiteMills tracks two credit pools:

- Build credits: consumed by AI/code generation workflows.
- Runtime credits: consumed by runtime/backend activity.

### Branch Links & Preview Tokens

Branch subdomains (`https://<site-address>--<branch>.sitemills.com/`, for the Working Draft and checkpoints) and non-production environments (`DEV`, `STAGING`) are private and developer-gated by default. 

To allow testing with unauthenticated users, different test accounts, or external reviewers who do not have SiteMills accounts, branch links automatically include a `preview_token` query parameter. This token grants scoped access and establishes a temporary bypass cookie for seamless navigation. See [preview-branch-tokens.md](docs/platform/preview-branch-tokens.md).

### What is a data scope?

A data scope is the partition key SiteMills uses to separate project data.

In practice, a data scope can be:

- An environment scope (`DEV`, `STAGING`, `PROD`)
- A branch scope (branch identifier)

This lets you keep development/staging/production data isolated and avoid
cross-environment contamination.

Data Management lets users inspect data by scope, and backend/runtime writes
can target specific scopes. Users can view, edit, and remove data by scope,
and new data appears in the scope where it was written.

## Global Controls in User Dashboard

Across tabs, users can access:

- Topbar dock navigation with recent-view tabs and a searchable **More** menu (`Ctrl/Cmd+K`) to jump to any dashboard section, Settings sub-section, or data collection
- Profile menu with **Support** (`/support`, showing unread support reply counts and an avatar notification dot) and **Contact support** (`/support/new`)
- Branch/version selector
- Build/runtime credit meters
- Mobile/desktop responsive controls
- Back to Dashboard action

## Tab-by-Tab Reference

### Build

Purpose:

- Build and modify the app with AI chat, file explorer, code editor, and live preview.

What users can see:

- AI chat panel with thread switching/forking
- Model selector and prompt strategy controls
- File explorer sections (`PUBLIC`, `SERVER`, `ASSETS`, `DOCUMENTATION`)
- File history panel for selected file
- Editor tabs and preview frame
- Compile/build status indicator and details modal

What users can do:

- Ask AI to generate or modify project files
- Open/edit files (tier-dependent), including code and assets
- Use undo/redo and file history restoration
- Switch between code and live preview modes
- Refresh preview or open preview in a new tab
- Trigger build/deploy action from compile controls

Access note:

- Free-tier projects may keep preview access while code editing is locked.
- Preview links opened in a new tab or copied include `preview_token` to permit testing with unauthenticated sessions, incognito windows, or external collaborators without SiteMills accounts.

### Data Management

Purpose:

- Inspect and manage project data records by scope and collection.

What users can see:

- Data Scope selector (`All Scopes` + specific scopes)
- Collection list and quick stats
- Paginated table: key/path, scope, collections, actions

What users can do:

- Filter data by scope
- Filter by collection
- Search keys/data
- View record details
- Add new records in the selected scope
- Edit JSON payloads for existing records
- Delete individual records in non-production scopes (`Delete Document`; refused on `PROD`, saved versions, and `_media`)
- Replace a non-production scope's data with a copy of another scope using **Clone & Sync** (`PROD` can be the source, never the target)
- Export scoped data

Data-scope behavior:

- Selecting `All Scopes` aggregates records across scopes (deleting a record removes it from its own scope only).
- Selecting one scope narrows browsing/editing/deletion actions to that scope.
- Direct edits, deletions, and **Clone & Sync** targets are restricted to non-production scopes; `PROD` changes go through a production Lua proposal, which the project's owner or a developer reviews unless one of them sets `skipReview: true` (it then runs at once and is recorded).
- New records are written into the active non-production scope.

### Settings

Purpose:

- Configure project-level behavior, integrations, team access, and safety actions.

Sections and capabilities:

- `General`: project name (owners and developers can rename the project; the name is display text only and does not change the project ID or site address), site address (owners and developers can change `<site-address>.sitemills.com`; old addresses stay reserved for the project and keep serving the site, up to 3 old addresses), project visibility, and search-engine indexing toggles.
- `Branding`: upload/remove project banner (center-cropped and optimized).
- `Payments`: Stripe Connect setup, mode selection (`Sandbox` or `Production`), onboarding status.
- `API Keys`: enter the project's Stripe, GoDaddy, Plaid and Dwolla keys for DEV, STAGING and PROD. For any other key, use the secrets form in the AI chat or `sitemills-cli env-set`. `sitemills-cli env-delete` deletes one.
- `Team Members`: invite users as Developer, Reader or Billing Owner, and remove members (permission-gated). To change someone's role, remove them and invite them again with the new one.
- `Share Project`: copy share link.
- `Notifications`: browser push alert toggle.
- `AI Assistants`: the owner or a Developer lets people use the live site from their AI assistants (the actions in `site-actions.json`, approved exactly as listed; a deploy that changes them waits for the owner's or a Developer's review) and sets the daily call limit (100 to start; the owner or a Developer, here, with `sitemills-cli ai-assistants` in CLI releases that have it, or through the SiteMills connector; shown for every project while SiteMills has AI assistants' use of sites on, and wherever the setting is on so it can be turned off). See `docs/sitemills-platform/ui-guides/project-settings-and-danger-zone.md` section 9 and `docs/platform/site-actions.md`.
- `Mobile App`: package your live production site as a signed Android app (TWA) with a resumable goal-based wizard (3 steps for **Test on my Android phone** `.apk` or 4 steps for **Publish to Google Play** `.aab`: `1. Goal & Site`, `2. App Style` / `2. App & Features`, `3. Build & Install` / `3. Build Bundle`, `4. Play Launch Kit`), including Step 1 preflight checks, automatic `versionCode` increments, isolated encrypted signing keystores, link-preview-safe QR and copyable APK test install links (opening a Tap-to-Download page; **Share link**: up to 10 downloads in 24 hours by default, or **Quick QR**: up to 3 downloads in 10 minutes), a one-click Play Store Graphics Pack ZIP (generated `512×512` monogram badge, `1024×500` feature graphic, and `450×800` screenshots on `*.sitemills.com` hosts), Step 4 live Digital Asset Links (`/.well-known/assetlinks.json`) verification & SHA-256 fingerprint sync, optional Direct Google Play Upload (after manually uploading the first `.aab` in Play Console, `PROD` `.aab` builds up to `150 MiB`), and build limits (1 active build per project, 5 builds/hour per project, 10 builds/hour per user, bounded queue, 5-minute build timeout). See `docs/sitemills-platform/ui-guides/project-settings-and-danger-zone.md` section 11 and `docs/platform/mobile-apps.md`.
- `Danger Zone`: delete project permanently.

API key concept:

- Keys are managed by name + environment scope (`GLOBAL`, `DEV`, `STAGING`, `PROD`, etc.).
- Preview resolution shows which scoped value is active for the selected environment.

### Analytics

Purpose:

- Visualize project metrics over time with configurable charts.

What users can see and do:

- KPI cards (page views, latency, errors)
- Adjustable lookback, end time, and aggregation
- Live mode toggle and live-head jump
- Time-window navigation (previous/next)
- Zoom/pan charts and reset zoom
- Add/remove charts
- Configure chart event types and grouping (`eventType` or `eventName`)
- Save dashboard chart configuration per project

### Deployment

Purpose:

- Manage branches and deploy them to environments.

What users can see:

- Environment cards (`DEV`, `STAGING`, `PROD`) with deployment status and open-site links
- Branch list with metadata and deployment badges
- Deployment history

What users can do:

- Open branch details and inspect the branch's link
- Open selected branch in Build editor
- Deploy the validated Working Draft (or a checkpoint) to a target environment (`DEV`, `STAGING`, `PROD`)

### Billing

Purpose:

- Manage subscription tier, credits, and usage.

What users can see and do:

- Plan comparison (Free, Basic, Advanced, Ultra)
- Current tier and entitlement summary
- Build/runtime/storage usage meters
- Buy extra build/runtime credits
- Upgrade the subscription via checkout; it starts right away
- Downgrade or cancel. The project keeps its plan until the end of the period that's been paid for, and Billing shows the date with a **Keep {plan}** button to undo the change. With no paid period left (for example, the last payment failed), the plan changes right away
- When someone else buys a plan for the project, such as a client taking over from the builder, the earlier payer's subscription isn't renewed: it ends with the period already paid for (right away if its last payment failed), and they get an email with the date. The project moves to the new plan as soon as it's paid for
- View billing-side payment history for subscriptions and credit purchases

#### Client Billing Handoff (`/portal/:projectId`)

Builders and agencies can hand off subscription billing and storefront payment setup to a client without exposing developer workspace tools:

1. Open **Billing** in the User Dashboard and click **Share Client Billing Link** (or **Send Upgrade Link** in the client-managed banner) to open the **Share Direct Billing Link** modal.
2. **Select the agreed subscription plan** (defaults to the project's current paid plan, or **Ultra** when the project is on **Free**) and **authorize the client's email** with the `BILLING` role before sharing the link. Pre-authorizing the client's email ensures they land on the pending-invitation prompt and can proceed directly to checkout instead of hitting **Access Restricted**.
3. Copy and send the direct checkout URL (`/portal/<projectId>?view=subscribe&tier=ultra`). After signing in and accepting the pending invite, the client stays on the preselected plan checkout seamlessly.

**What `BILLING` contacts can do in `/portal/:projectId`:**
- Subscribe, upgrade, downgrade, or cancel the project's hosting plan.
- Purchase one-time credit top-ups, configure credit auto-topup with a monthly spend limit, and review payment history.
- Review the project's **Credit History** under **Billing & Subscription**: purchases, renewals, plan changes, credits SiteMills added or set, and each day's use, with the balance after each change. SiteMills' notes on balances it set are for the project's owners and aren't shown to `BILLING` contacts.
- Connect their own Stripe Express merchant account under **Store Payments** and inspect storefront revenue and orders.
- Check live site URL and custom domain status under **Domain & Brand**.

**What is strictly hidden from `BILLING` contacts:**
- The project developer dashboard (`/dashboard` header links, error/invite gate links, and profile menu links), source code, file editor, terminals, CLI/API docs links, logs, and AI builder prompts or terminology. The portal account menu exposes only profile info, theme toggle, and Log Out.

### Payments

Purpose:

- Monitor project storefront order and revenue performance.

What users can see and do:

- Revenue and order summary cards
- Top products table
- Recent orders table
- Refresh insights
- Jump to `Settings > Payments` for Stripe setup actions

### Scheduled Jobs

Purpose:

- Inspect and control runtime execution of scheduled jobs declared in `contracts/jobs.json` (and implemented in `server/jobs.ts`).

Capabilities (environment-scoped):

- Choose active environment (`DEV`, `STAGING`, `PROD`)
- View runtime-registered job list and metrics (to add, edit, or remove jobs, update `contracts/jobs.json` and `server/jobs.ts` and deploy)
- Run now, pause, resume (scheduled jobs and Run Now require the Advanced or Ultra plan; DEV never auto-fires on schedule)
- View recent run history (status, trigger, duration, reason)

### Logging

Purpose:

- Inspect recent runtime logs for debugging.

What users can see and do:

- Log stream limited to the last hour
- Filter by branch
- Filter by level (`DEBUG`, `INFO`, `WARN`, `ERROR`)
- Filter by log group (application logs, test logs, all)
- Regex search across log message/context fields
- Expand/collapse long structured logs
- Copy full log messages
- Auto-refresh at a short interval

### AI Workflows

Purpose:

- Observe asynchronous AI workflow processing for the project/branch.

What users can see and do:

- Workflow list with status chips and timestamps, for the last 14 days
- Filters (`All`, `Active`, `Failed/Timed Out`)
- Summary totals (active/completed/failed, credits)
- Prompt/response previews (expandable)
- Attempt counters, token usage, callback route, workflow ID
- Copy prompt/response text

## Permissions and Visibility Notes

- Some actions are tier-gated (for example, code editing).
- Some actions are role/permission-gated (for example, member role updates/removals).
- Environment-sensitive features (deployments, jobs, keys, payments mode) are intentionally scoped.

## Recommended User Workflow

1. Build and test changes in `Build` on a branch.
2. Validate data behavior in `Data Management` with the correct scope.
3. Configure required keys and integrations in `Settings`.
4. Check metrics/logs/workflows in `Analytics`, `Logging`, and `AI Workflows`.
5. Deploy branch via `Deployment` to target environment.
6. Monitor costs and credits in `Billing` and commercial performance in `Payments`.
