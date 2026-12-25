# Website-scoped Web Push

Backend handlers, scheduled jobs, and queue consumers use `ctx.push` to send notifications to the browsers and installed web apps of a project's verified users and guests. It is separate from the notifications SiteMills itself sends, and both VAPID keys and subscriptions are isolated per project and environment (`DEV`, `STAGING`, `PROD`).

Deploy handlers through the normal SiteMills project, MCP, or CLI workflow; no custom CLI command, SDK installation, manual VAPID setup, or support request is needed. Web Push is self-serve out of the box: on a project's first `ctx.push.status()` (or `subscribe`/`send`) call in an environment, SiteMills automatically generates and encrypts a dedicated VAPID key pair for that project and environment, and `ctx.push.status()` returns `{ enabled: true, publicKey }`. (If push is disabled for a project, `ctx.push.status()` returns `{ enabled: false, publicKey: null }` and `ctx.push.send()` returns `{ delivered: 0, enabled: false }`.) Realtime WebSocket updates work independently of push permission; use `ctx.realtime.notify` for private invalidations and push for optional background notifications.

```ts
const status = await ctx.push.status(); // { enabled: boolean, publicKey: string | null }
await ctx.push.subscribe({ endpoint, keys: { p256dh, auth }, categories: ['messages'] }); // { subscribed: true }
await ctx.push.unsubscribe(endpoint); // { subscribed: false }
const result = await ctx.push.send({ recipient: 'user:' + verifiedUserId, category: 'messages', path: '/#workspace' }); // { delivered, failed, enabled }
```

## Identity, authorization, and categories

- Recipients must be `user:<verified runtime id>` or `guest:<verified visitor id>`.
- Subscription ownership comes from verified runtime identity (`ctx.user.id` or `ctx.visitor.id`), never request payload fields. `ctx.push.subscribe` and `ctx.push.unsubscribe` throw if the caller has no verified identity.
- Application handlers must authorize who can send a notification; never expose unrestricted `ctx.push.send` forwarding to browser payloads.
- Account switching requires calling `ctx.push.unsubscribe(endpoint)` before subscribing the same browser endpoint under a different identity (otherwise `subscribe` throws `'Unsubscribe this device before changing accounts.'`).
- Supported categories: `messages`, `stages`, `proposals`, `payments`. Subscriptions opt in to one or more categories; the application must wire each advertised event type to delivery.

## Limits, delivery behavior, and errors

- **Device limit:** Up to 10 active devices per identity (`user:<id>` or `guest:<id>`) per project and data scope.
- **Send rate limit:** Up to 60 `ctx.push.send` calls per minute per project and environment. Exceeding the limit throws `'Push notification rate limit exceeded. Try again shortly.'`.
- **Allowed endpoints:** HTTPS endpoints on `fcm.googleapis.com` (Chrome), `web.push.apple.com` (Safari), `updates.push.services.mozilla.com` (Firefox), and `*.notify.windows.com` (Edge on Windows) only (default port, no credentials or fragment); all other URLs throw `'Unsupported push provider.'`.
- **Encryption keys:** `keys.p256dh` (87–88 base64url chars) and `keys.auth` (22–24 base64url chars) from `PushSubscription.toJSON().keys`.
- **Destinations & lock-screen privacy:** `path` must be a relative same-origin path starting with `/` (not `//`, max 1000 chars, defaults to `'/#workspace'`). Notifications send a generic lock-screen message (`title` and `body`), never customer chat text or PII.
- **Delivery:** 5-second timeout and 5-minute TTL. Expired (`404`/`410`) subscriptions are pruned automatically. Delivery results return `{ delivered, failed, enabled }`; provider errors never log endpoint credentials.
- **Project tests:** During `runTests()`, `ctx.push.*` is mocked by default with argument validation and no outbound network delivery (override with `integrations.mock('push.<method>', ...)`).

## Frontend requirements

Ask browser notification permission only in response to an explicit user action, register a service worker (`/sw.js`), subscribe with `applicationServerKey` decoded from `status.publicKey`, submit the subscription to an authorized backend handler, offer device unsubscribe (and clean up on sign-out), and open only same-origin paths on `notificationclick`. On iOS/iPadOS, users must add the site to their Home Screen and open it as a standalone web app. Background delivery depends on browser/OS support and permissions and is not guaranteed.
