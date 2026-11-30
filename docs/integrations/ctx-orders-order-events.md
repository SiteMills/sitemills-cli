# Storefront Order Lifecycle Webhooks (`orderWebhooks`)

Part of `docs/ctx-orders.md`. Covers server-side asynchronous event handling for storefront checkouts, recurring subscriptions, refunds, disputes, race-safe order fulfillment, and inventory holds.

## Registering Webhooks

Export a single `orderWebhooks` object from a backend TypeScript file (for example `server/webhooks/orders.ts`) keyed strictly by canonical lifecycle event names:

```typescript
// server/webhooks/orders.ts
import type { OrderWebhooks } from '@sitemills/orders';
import { fulfilOrder, releaseOrderHold } from '../lib/fulfillment';

export const orderWebhooks: OrderWebhooks = {
    ORDER_PAID: async (ctx, event) => {
        await fulfilOrder(ctx, event.orderId);
    },

    CHECKOUT_EXPIRED: async (ctx, event) => {
        await releaseOrderHold(ctx, event.orderId, 'expired');
    },

    ORDER_PAYMENT_FAILED: async (ctx, event) => {
        await releaseOrderHold(ctx, event.orderId, 'failed');
    },

    SUBSCRIPTION_RENEWED: async (ctx, event) => {
        const order = await ctx.orders.getOrder(event.orderId);
        if (!order || !order.stripeSubscriptionId) {
            return;
        }
        // Recurring renewal orders use empty stripeCheckoutSessionId (""); resolve stored checkoutSessionId from local state.
        const existing = await ctx.db.collection('subscriptions').findOne({
            stripeSubscriptionId: order.stripeSubscriptionId,
        });
        const sessionId = order.stripeCheckoutSessionId || existing?.checkoutSessionId;
        if (!sessionId) {
            return;
        }
        const liveSub = await ctx.orders.getSubscription({ sessionId });
        if (!liveSub) {
            return;
        }
        await ctx.db.collection('subscriptions').updateOne(
            {
                stripeSubscriptionId: order.stripeSubscriptionId,
                $or: [
                    { lastEventAt: { $exists: false } },
                    { lastEventAt: { $lte: event.occurredAt } },
                ],
            },
            {
                $set: {
                    checkoutSessionId: sessionId,
                    lastPaidOrderId: order.orderId,
                    lastPaidAt: event.occurredAt,
                    lastEventAt: event.occurredAt,
                    status: liveSub.status,
                },
            }
        );
    },

    SUBSCRIPTION_PAYMENT_FAILED: async (ctx, event) => {
        const order = await ctx.orders.getOrder(event.orderId);
        if (!order?.stripeSubscriptionId) {
            return;
        }
        const existing = await ctx.db.collection('subscriptions').findOne({
            stripeSubscriptionId: order.stripeSubscriptionId,
        });
        const sessionId = order.stripeCheckoutSessionId || existing?.checkoutSessionId;
        const liveSub = sessionId ? await ctx.orders.getSubscription({ sessionId }) : null;
        await ctx.db.collection('subscriptions').updateOne(
            {
                stripeSubscriptionId: order.stripeSubscriptionId,
                $or: [
                    { lastEventAt: { $exists: false } },
                    { lastEventAt: { $lte: event.occurredAt } },
                ],
            },
            {
                $set: {
                    status: liveSub?.status ?? 'past_due',
                    lastEventAt: event.occurredAt,
                    updatedAt: event.occurredAt,
                },
            }
        );
    },

    SUBSCRIPTION_CANCELLED: async (ctx, event) => {
        const order = await ctx.orders.getOrder(event.orderId);
        if (!order?.stripeSubscriptionId) {
            return;
        }
        const existing = await ctx.db.collection('subscriptions').findOne({
            stripeSubscriptionId: order.stripeSubscriptionId,
        });
        const sessionId = order.stripeCheckoutSessionId || existing?.checkoutSessionId;
        const liveSub = sessionId ? await ctx.orders.getSubscription({ sessionId }) : null;
        await ctx.db.collection('subscriptions').updateOne(
            {
                stripeSubscriptionId: order.stripeSubscriptionId,
                $or: [
                    { lastEventAt: { $exists: false } },
                    { lastEventAt: { $lte: event.occurredAt } },
                ],
            },
            {
                $set: {
                    status: liveSub?.status ?? 'canceled',
                    lastEventAt: event.occurredAt,
                    canceledAt: event.occurredAt,
                },
            }
        );
    },

    ORDER_REFUNDED: async (ctx, event) => {
        const order = await ctx.orders.getOrder(event.orderId);
        if (!order) {
            return;
        }
        await ctx.db.collection('orders').updateOne(
            { orderId: event.orderId },
            {
                $set: {
                    status: order.status,
                    amountRefunded: order.amountRefunded,
                    updatedAt: event.occurredAt,
                },
            }
        );
    },

    DISPUTE_CREATED: async (ctx, event) => {
        const order = await ctx.orders.getOrder(event.orderId);
        if (!order) {
            return;
        }
        await ctx.db.collection('orders').updateOne(
            { orderId: event.orderId },
            { $set: { status: 'disputed', disputedAt: event.occurredAt } }
        );
    },
};
```

## Canonical Event Types

| Event Key | Trigger |
| :--- | :--- |
| `ORDER_PAID` | Checkout settled (`paymentStatus === 'paid'`, or `'no_payment_required'` for free trials and 100%-off checkouts where `order.status === 'paid'`), including delayed bank/async settlements and abandoned-cart recovery completions |
| `ORDER_PAYMENT_FAILED` | Delayed/async checkout payment failed (for example a bank transfer that failed to settle) |
| `CHECKOUT_EXPIRED` | Unpaid checkout session expired automatically or via `ctx.orders.expireCheckout` |
| `SUBSCRIPTION_RENEWED` | Subsequent subscription invoice paid after the initial billing cycle |
| `SUBSCRIPTION_PAYMENT_FAILED` | Recurring subscription renewal invoice payment failed |
| `SUBSCRIPTION_CANCELLED` | Storefront subscription ended/cancelled in Stripe |
| `ORDER_REFUNDED` | Partial or full refund recorded via dashboard/admin refund or Stripe refund notification |
| `DISPUTE_CREATED` | Cardholder dispute opened against a storefront charge |

Only subscribe to the event types your app handles; unregistered event types are skipped automatically without consuming runtime execution credits.

## Slim Event Payload (`v1`)

Every webhook handler receives `(ctx, event)` where `event` contains strictly non-PII routing and deduplication metadata:

```typescript
interface OrderWebhookEventV1 {
    version: 1;
    eventId: string;
    eventType:
        | 'ORDER_PAID'
        | 'ORDER_PAYMENT_FAILED'
        | 'CHECKOUT_EXPIRED'
        | 'SUBSCRIPTION_RENEWED'
        | 'SUBSCRIPTION_PAYMENT_FAILED'
        | 'SUBSCRIPTION_CANCELLED'
        | 'ORDER_REFUNDED'
        | 'DISPUTE_CREATED';
    orderId: string;
    environment: 'DEV' | 'STAGING' | 'PROD';
    occurredAt: string; // ISO-8601 UTC timestamp
}
```

Always call `await ctx.orders.getOrder(event.orderId)` inside the handler to read authoritative payment status, line items, receipt amounts, shipping details, custom fields, and customer email.

## Delivery Guarantees & Route Security

- **System-Only Delivery & Retries**: Events are dispatched asynchronously by SiteMills with exponential retry backoff across ~27.85 hours. Return normally to acknowledge delivery, or throw an error on transient downstream failures to trigger retry.
- **Unique Event Keys**: Each event key may appear in at most one `orderWebhooks` export across the project backend.
- **Public Route Lock-Down**:
  - Functions stored in `orderWebhooks` can never be invoked from public HTTP routes. When exposing wrapper handlers inside explicit `routes`, wrap separate public functions rather than reusing internal webhook functions.
  - When any compiled backend module in a project exports `orderWebhooks`, the project opts into explicit routing: **every** backend file with value exports (other than `jobs`, `orderWebhooks`, or type-only files) MUST declare one `export const routes = { ... };` (for public HTTP endpoints) or `export const routes = {};` (for private modules like `server/lib/fulfillment.ts`) — the compiler rejects backend files that export runtime values without declaring `routes`. Only handlers listed in explicit `export const routes = { ... }` (or `Object.freeze({ ... })` / re-exported `routes`) become public HTTP endpoints. This requirement also applies to helper modules, constants-only modules, wildcard `export *` barrels (even when re-exporting from type-only modules), `export default { ... }`, classes, regular `enum`s, and non-route backend game entry files such as `server/game/game.ts`, whereas pure `export type`/`export interface` files, `export const enum`, `export namespace`, and `server/jobs.ts` do not need `routes`.
  - You can import `OrderWebhooks` and `OrderWebhookEvent` types from `@sitemills/orders` (`import type { OrderWebhooks, OrderWebhookEvent } from '@sitemills/orders';`).
  - Keep `orderWebhooks` keys aligned strictly to the canonical 8 event types above.
- **Dedicated Webhook Runtime & No Shared Memory**: Order webhooks execute in a dedicated server runtime separate from visitor HTTP requests (sharing host memory and cache capacity with visitor runtimes). Module-level code runs in both runtimes, and in-memory state (module-level caches, Maps, or variables) is **not** shared between webhook handlers and HTTP handlers — persist shared state in `ctx.db`.
- **Direct Helper Imports & `ctx.logs.*`**: Call shared backend helper modules directly with `ctx` (for example `await fulfilOrder(ctx, event.orderId)`) and log through `ctx.logs.*` rather than global `fetch('/api/...')` or `console.log`, ensuring every database, integration, and log call stays cryptographically bound to the webhook's system context.

## Race-Safe Single Fulfillment Pattern (`fulfilOrder`)

Because a buyer can land back on your `/checkout/success` page at the exact moment the asynchronous `ORDER_PAID` webhook arrives (or during retries, delayed async settlements, abandoned-cart recovery completions, or rapid partial refunds), both paths must converge on **one** shared `fulfilOrder(ctx, orderId)` function backed by a conditional compare-and-set transition. Always persist `checkoutSessionId: liveOrder.stripeCheckoutSessionId` when fulfilling or creating subscription records, because subsequent recurring invoice events provide the renewal `orderId` with an empty `stripeCheckoutSessionId`.

```typescript
// server/lib/fulfillment.ts
export const routes = {}; // Keep internal fulfillment helpers off public HTTP routes

export async function fulfilOrder(ctx: any, orderId: string) {
    if (!orderId) {
        return { fulfilled: false, reason: 'missing_order_id' };
    }

    // 1. Read authoritative live payment state from SiteMills (accept both 'paid' and 'partially_refunded')
    const liveOrder = await ctx.orders.getOrder(orderId);
    if (!liveOrder || (liveOrder.status !== 'paid' && liveOrder.status !== 'partially_refunded')) {
        return {
            fulfilled: false,
            reason: 'not_paid',
            status: liveOrder?.status ?? 'missing',
        };
    }

    // 2. Claim fulfillment atomically via conditional updateOne from 'pending'
    const nowIso = new Date().toISOString();
    let recoveredFromExpired = false;
    let claim = await ctx.db.collection('orders').updateOne(
        { orderId, status: 'pending' },
        {
            $set: {
                status: 'paid',
                fulfilledAt: nowIso,
                amountTotal: liveOrder.amountTotal,
                currency: liveOrder.currency,
                customerEmail: liveOrder.customerEmail,
                checkoutSessionId: liveOrder.stripeCheckoutSessionId,
            },
        }
    );

    // 3. Handle recovered purchases whose earlier checkout expired and restocked inventory.
    // Acquire an exclusive 'expired' -> 'recovering' claim BEFORE decrementing inventory so
    // concurrent return redirect + ORDER_PAID webhook can never double-decrement stock.
    if (claim.matchedCount !== 1) {
        const existing = await ctx.db.collection('orders').findOne({ orderId });
        if (existing?.status === 'recovering') {
            const stale = existing.recoveringAt && Date.now() - Date.parse(existing.recoveringAt) > 2 * 60 * 1000;
            if (stale) {
                await ctx.db.collection('orders').updateOne(
                    { orderId, status: 'recovering' },
                    { $set: { status: 'recovery_needs_review', requiresManualReview: true, updatedAt: nowIso } }
                );
                return { fulfilled: false, reason: 'recovery_needs_review', orderId };
            }
            throw new Error(`Order ${orderId} recovery already in progress; retrying`);
        }
        if (existing?.status !== 'expired') {
            return { fulfilled: true, alreadyProcessed: true, orderId };
        }

        const recoveryClaim = await ctx.db.collection('orders').updateOne(
            { orderId, status: 'expired' },
            { $set: { status: 'recovering', recoveringAt: nowIso } }
        );
        if (recoveryClaim.matchedCount !== 1) {
            const latest = await ctx.db.collection('orders').findOne({ orderId });
            if (latest?.status === 'recovering') {
                throw new Error(`Order ${orderId} recovery already in progress; retrying`);
            }
            return { fulfilled: true, alreadyProcessed: true, orderId };
        }

        if (existing.sku && existing.quantity > 0) {
            const stockClaim = await ctx.db.collection('inventory').updateOne(
                { sku: existing.sku, available: { $gte: existing.quantity } },
                { $inc: { available: -existing.quantity } }
            );
            if (stockClaim.matchedCount !== 1) {
                await ctx.db.collection('orders').updateOne(
                    { orderId, status: 'recovering' },
                    {
                        $set: {
                            status: 'paid_backordered',
                            requiresManualReview: true,
                            paidAt: nowIso,
                            amountTotal: liveOrder.amountTotal,
                            currency: liveOrder.currency,
                            customerEmail: liveOrder.customerEmail,
                            checkoutSessionId: liveOrder.stripeCheckoutSessionId,
                        },
                    }
                );
                return { fulfilled: false, reason: 'recovered_expired_out_of_stock', orderId };
            }
        }

        claim = await ctx.db.collection('orders').updateOne(
            { orderId, status: 'recovering' },
            {
                $set: {
                    status: 'paid',
                    recoveredFromExpired: true,
                    fulfilledAt: nowIso,
                    amountTotal: liveOrder.amountTotal,
                    currency: liveOrder.currency,
                    customerEmail: liveOrder.customerEmail,
                    checkoutSessionId: liveOrder.stripeCheckoutSessionId,
                },
            }
        );
        if (claim.matchedCount !== 1) {
            return { fulfilled: true, alreadyProcessed: true, orderId };
        }
        recoveredFromExpired = true;
    }

    // 4. Finalize inventory holds or entitlements once a claim wins
    await ctx.db.collection('inventory_holds').updateMany(
        { orderId, status: 'held' },
        { $set: { status: 'sold', soldAt: nowIso } }
    );

    // 5. Send receipt / grant access only for the single winning claim
    if (liveOrder.customerEmail) {
        await ctx.email.send({
            to: liveOrder.customerEmail,
            subject: `Order confirmed (${orderId})`,
            html: `<p>Thank you for your purchase. Total: ${liveOrder.amountTotal} ${liveOrder.currency?.toUpperCase()}.</p>`,
        });
    }

    return { fulfilled: true, alreadyProcessed: false, recoveredFromExpired, orderId };
}
```

Use this exact same helper from your checkout return handler:

```typescript
// server/handlers/checkout.ts (one `export const routes` per file — combine routes in the same file)
import { fulfilOrder } from '../lib/fulfillment';

export async function verifyCheckout(ctx, { sessionId }) {
    if (!sessionId) throw new Error('sessionId is required');
    const session = await ctx.orders.getSession(sessionId);
    if (session.paymentStatus !== 'paid' && session.orderStatus !== 'paid') {
        return { fulfilled: false, paymentStatus: session.paymentStatus };
    }
    return await fulfilOrder(ctx, session.orderId);
}

// If verifyCheckout is the only handler in server/handlers/checkout.ts, add:
// export const routes = { verifyCheckout };
// If combined with reserveAndCheckout below, keep one export const routes as shown in the next snippet.
```

## Checkout Inventory-Hold Recipe

When selling limited inventory (tickets, event seats, single-quantity collectibles), pair short checkout expiration (`expiresInMinutes: 30`) with conditional inventory holds and a scheduled job cleanup sweep (`server/jobs.ts` + `contracts/jobs.json`). When `reserveAndCheckout` lives in the same `server/handlers/checkout.ts` file as `verifyCheckout`, list both inside the file's single `export const routes = { verifyCheckout, reserveAndCheckout };` declaration:

```typescript
// Additional handler in server/handlers/checkout.ts (include in the file's single `export const routes`)
export async function reserveAndCheckout(ctx, { sku, quantity }) {
    const qty = Number(quantity);
    if (!sku || !Number.isInteger(qty) || qty <= 0) {
        throw new Error('Valid sku and positive integer quantity are required');
    }

    // 1. Conditional stock deduction prevents overselling under concurrent requests
    const stockClaim = await ctx.db.collection('inventory').updateOne(
        { sku, available: { $gte: qty } },
        { $inc: { available: -qty } }
    );
    if (stockClaim.matchedCount !== 1) {
        throw new Error('Insufficient inventory available');
    }

    try {
        const checkout = await ctx.orders.checkout({
            successUrl: '/checkout/success?session_id={CHECKOUT_SESSION_ID}',
            cancelUrl: '/checkout/cancel',
            customerEmail: ctx.user?.email,
            expiresInMinutes: 30,
            metadata: { sku, quantity: String(qty) },
            lineItems: [{ name: sku, unitAmount: 25.00, currency: 'usd', quantity: qty }],
        });

        const nowIso = new Date().toISOString();
        await ctx.db.collection('orders').insertOne({
            orderId: checkout.orderId,
            checkoutSessionId: checkout.checkoutSessionId,
            status: 'pending',
            sku,
            quantity: qty,
            createdAt: nowIso,
        });

        await ctx.db.collection('inventory_holds').insertOne({
            orderId: checkout.orderId,
            sku,
            quantity: qty,
            status: 'held',
            expiresAt: checkout.expiresAt,
            createdAt: nowIso,
        });

        return { checkoutUrl: checkout.checkoutUrl, orderId: checkout.orderId };
    } catch (err) {
        // Restore inventory immediately if checkout session creation fails
        await ctx.db.collection('inventory').updateOne(
            { sku },
            { $inc: { available: qty } }
        );
        throw err;
    }
}

// Combined single `routes` export for server/handlers/checkout.ts:
export const routes = { verifyCheckout, reserveAndCheckout };
```

Release holds safely inside the same `server/lib/fulfillment.ts` file (using the single `export const routes = {};` already declared at the top of that file — invoked by `CHECKOUT_EXPIRED`, `ORDER_PAYMENT_FAILED`, and a scheduled job sweep in `server/jobs.ts` + `contracts/jobs.json`):

```typescript
// Additional helper in server/lib/fulfillment.ts (uses the single `export const routes = {};` at the top of the file)
export async function releaseOrderHold(ctx: any, orderId: string, nextOrderStatus: 'expired' | 'failed') {
    if (!orderId) {
        return { released: false, reason: 'missing_order_id' };
    }

    // Verify authoritative live order status before mutating local order/hold state
    const liveOrder = await ctx.orders.getOrder(orderId);
    if (!liveOrder || (liveOrder.status !== 'expired' && liveOrder.status !== 'failed')) {
        return {
            released: false,
            reason: 'order_not_releasable',
            status: liveOrder?.status ?? 'missing',
        };
    }

    const nowIso = new Date().toISOString();
    await ctx.db.collection('orders').updateOne(
        { orderId, status: 'pending' },
        { $set: { status: nextOrderStatus, updatedAt: nowIso } }
    );

    const hold = await ctx.db.collection('inventory_holds').findOne({ orderId, status: 'held' });
    if (!hold) {
        return { released: false };
    }

    const released = await ctx.db.collection('inventory_holds').updateOne(
        { orderId, status: 'held' },
        { $set: { status: 'released', releasedAt: nowIso } }
    );
    if (released.matchedCount !== 1) {
        return { released: false };
    }

    await ctx.db.collection('inventory').updateOne(
        { sku: hold.sku },
        { $inc: { available: hold.quantity } }
    );
    return { released: true, orderId };
}
```

Pair that helper with a periodic cleanup job defined in `server/jobs.ts` and scheduled in `contracts/jobs.json`:

```typescript
// server/jobs.ts
import { fulfilOrder, releaseOrderHold } from './lib/fulfillment';

export const jobs = {
    releaseExpiredInventoryHolds: async (ctx) => {
        const expiredHolds = await ctx.db.collection('inventory_holds').find({
            status: 'held',
            expiresAt: { $lte: new Date().toISOString() },
        });
        for (const hold of expiredHolds) {
            const liveOrder = await ctx.orders.getOrder(hold.orderId);
            if (liveOrder?.status === 'paid' || liveOrder?.status === 'partially_refunded') {
                await fulfilOrder(ctx, hold.orderId);
            } else {
                await releaseOrderHold(ctx, hold.orderId, 'expired');
            }
        }
        return { scanned: expiredHolds.length };
    },
};
```

And declare the 5-minute cron schedule in `contracts/jobs.json`:

```json
{
    "jobs": {
        "releaseExpiredInventoryHolds": {
            "trigger": "schedule",
            "schedule": "*/5 * * * *",
            "timezone": "UTC",
            "timeoutMs": 60000,
            "retries": 3
        }
    }
}
```
