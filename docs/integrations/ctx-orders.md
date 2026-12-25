# Orders API (`ctx.orders`)

The backend runtime exposes `ctx.orders` for project-level Stripe Connect setup, hosted checkout, live order inspection, refunds, subscription portals, and hardware reader onboarding.

> **Paid plans only:** `ctx.orders` isn't included in the Free plan. On a Free project, in every environment including the Working Draft, these calls throw an error whose message starts with `integration_requires_paid_plan:`. Tell the user the feature needs the Basic plan or higher; upgrading takes effect on the next call. `getSession`, `getOrder`, `listOrders`, `getOrderHistory`, `getStatus`, `getSubscription`, `cancelSubscription`, `createBillingPortal`, `refund`, `expireCheckout`, `listPromoCodes` and `deactivatePromoCode` keep working on Free, and order events are still delivered, so a project that moved down to Free can look up, refund and cancel what it already sold.

Read the focused topic page that matches your task before implementing a specific workflow:
- Checkout sessions, taxes, shipping, discounts, custom fields, expiration, and receipt fields: `docs/ctx-orders-checkout.md`
- Promotion codes (`createPromoCode`, `listPromoCodes`, `deactivatePromoCode`): `docs/ctx-orders-promos.md`
- Storefront order lifecycle webhooks (`export const orderWebhooks = { ... }`), race-safe single `fulfilOrder` pattern, and inventory holds: `docs/ctx-orders-order-events.md`
- Recurring billing, free trials, cancellations, and Stripe billing portals: `docs/ctx-orders-subscriptions.md`
- Multi-tenant marketplace / landlord payouts and sub-merchant onboarding: `docs/ctx-orders-marketplace.md`

## Single-Account vs. Multi-Tenant Routing

1. **Single-Account Model (Default)**
   - **When to use**: E-commerce storefronts, SaaS subscriptions, or single-owner booking sites.
   - **How it works**: Connect one Stripe account in SiteMills Dashboard settings (or call `ctx.orders.enablePayments(...)`). All checkout payments route to that account automatically.
2. **Multi-Tenant / Ad-Hoc Model**
   - **When to use**: Marketplaces or multi-vendor platforms where separate sellers receive payouts directly.
   - **How it works**: Onboard each seller with `ctx.orders.createAdHocOnboardingLink(...)`, store their `connectedAccountId`, and pass `connectedAccountId` into `ctx.orders.checkout(...)`. See `docs/ctx-orders-marketplace.md` for full code examples.

## Method Quick Reference

| Area | Methods | Guide |
| :--- | :--- | :--- |
| Merchant Onboarding & Status | `enablePayments`, `createAdHocOnboardingLink` (`createCustomAccountOnboardingLink`), `getStatus` (`status`) | This doc & `docs/ctx-orders-marketplace.md` |
| Hosted Checkout & Session Read | `checkout` (`createCheckoutSession`), `expireCheckout`, `getSession` (`getCheckoutSession`) | `docs/ctx-orders-checkout.md` |
| Promotion Codes | `createPromoCode`, `listPromoCodes`, `deactivatePromoCode` | `docs/ctx-orders-promos.md` |
| Live Order Reads & History | `getOrder`, `getOrderHistory` (`listOrders`, `history`) | This doc & `docs/ctx-orders-checkout.md` |
| Async Order Webhooks | `export const orderWebhooks = { ORDER_PAID, ORDER_PAYMENT_FAILED, CHECKOUT_EXPIRED, SUBSCRIPTION_RENEWED, SUBSCRIPTION_PAYMENT_FAILED, SUBSCRIPTION_CANCELLED, ORDER_REFUNDED, DISPUTE_CREATED }` | `docs/ctx-orders-order-events.md` |
| Subscriptions & Portal | `getSubscription`, `cancelSubscription`, `createBillingPortal` | `docs/ctx-orders-subscriptions.md` |
| Refunds | `refund` (`refundPayment`) | This doc |
| POS Reader Setup | `createTerminalConnectionToken` (`terminalConnectionToken`), `registerTerminalReader` (`registerReader`), `listTerminalReaders` (`listReaders`) | This doc |

## Core Methods

### 1) Enable Payments

```typescript
const result = await ctx.orders.enablePayments({
    ownerEmail: ctx.user.email,      // signed-in site owner or billing contact
    ownerName: 'Project Owner',      // optional
    country: 'US',                   // optional, default US
    refreshUrl: '/billing?retry=1',  // relative path or same-origin HTTPS URL
    returnUrl: '/billing?connected=1'
});
```

Returns `{ onboardingUrl, connectedAccountId, status, keyMode }`.

### 2) Get Payment Status

```typescript
const status = await ctx.orders.getStatus({
    connectedAccountId: 'acct_123...' // optional: check one of this site's seller accounts
});

// Alias:
const sameStatus = await ctx.orders.status({ connectedAccountId: 'acct_123...' });
```

Returns `{ accountConfigured, connectedAccountId, status: { paymentsEnabled, chargesEnabled, payoutsEnabled, detailsSubmitted } }`.

### 3) Create Hosted Checkout Session

```typescript
const checkout = await ctx.orders.checkout({
    successUrl: '/checkout/success?session_id={CHECKOUT_SESSION_ID}',
    cancelUrl: '/checkout/cancel',
    customerEmail: ctx.user?.email,
    expiresInMinutes: 60, // optional: 30..1440 minutes (defaults to 1440)
    lineItems: [
        { name: 'Starter Plan', unitAmount: 19.99, currency: 'usd', quantity: 1 }
    ]
});
```

See `docs/ctx-orders-checkout.md` for the optional features (shipping, custom fields, discounts, automatic tax and what each needs), dynamic wallets, `expireCheckout(sessionId)`, `getSession(sessionId)`, and fulfilling paid orders.

### 4) Read an Order (`getOrder`)

Look up one order within the current project and runtime environment (`DEV`, `STAGING`, or `PROD`). While the order is still unpaid, `getOrder` checks its checkout session with Stripe first, so it reports `paid` once the buyer has paid:

```typescript
const order = await ctx.orders.getOrder('ord_abc123');
// Or with options object:
const order2 = await ctx.orders.getOrder({ orderId: 'ord_abc123' });
```

Returns the order:
- `orderId`, `orderType`, `status`, `stripeCheckoutSessionId`, `stripePaymentIntentId`, `stripeSubscriptionId`
- Monetary breakdown in major units: `amountSubtotal`, `amountTax`, `amountShipping`, `amountDiscount`, `amountTotal`, `amountRefunded`, `currency`, `promoCode`
- Line items (`items[]`), buyer details (`customerEmail`, `customerName`, `customerPhone`, `shippingDetails`), `customFields` (key-value map `Record<string, string> | null`), `marketingConsent` (`'opt_in' | 'opt_out' | null`), `recoveryUrl` (set once an expired session with abandoned-cart recovery has a recovery link), `createdAt`, and `updatedAt`
- Never pass `projectId` to `getOrder`; project and scope are derived automatically from the active runtime context.

### 5) Customer Order History (`getOrderHistory`)

```typescript
const history = await ctx.orders.getOrderHistory({
    customerEmail: ctx.user.email, // inferred from ctx.user.email when omitted
    limit: 25
});

// Aliases:
const ordersList = await ctx.orders.listOrders({ customerEmail: ctx.user.email });
const sameHistory = await ctx.orders.history({ customerEmail: ctx.user.email });
```

### 6) Refund a Payment (Merchant-Controlled Approval Required)

Every merchant site built with `ctx.orders` — both single-merchant stores and multi-seller marketplaces — must place **refund approval and denial authority strictly with the merchant or seller** (the site owner, authorized admin/billing contact, or owning marketplace seller). Buyers may **only initiate a refund request**; the merchant or seller must explicitly review and acknowledge (approve or deny) the request in their dashboard before `ctx.orders.refund` executes.

Build this two-step workflow into every merchant site that accepts payments:

1. **Buyer initiates a refund request (`ctx.db`, no money moves):** Expose an authenticated buyer action that verifies `ctx.user` owns the paid order, confirms no open request already exists, and stores a `pending` record in `ctx.db.collection('refund_requests')`.
2. **Merchant/seller reviews and approves or denies (`ctx.orders.refund`):** Provide a refund inbox in the merchant/seller dashboard listing `pending` requests with explicit **Approve** and **Deny** actions. Verify the signed-in caller (`ctx.user`) is the merchant/site admin (or the owning seller on a marketplace):
   - **Approve:** Atomically claim the `pending` request (`status: 'pending'` -> `'processing'`) so repeated clicks cannot double-refund, call `ctx.orders.refund({ paymentIntentId, amount })`, and mark the request `'approved'` with the returned refund ID.
   - **Deny:** Update the request to `status: 'denied'` with `reviewedBy`, `reviewedAt`, and a reason (without calling `ctx.orders.refund`).

```typescript
// 1. Buyer-facing route: initiate a pending refund request only (never calls ctx.orders.refund)
export async function requestRefund(
    ctx: any,
    { orderId, reason }: { orderId?: string; reason?: string } = {}
) {
    if (!ctx.user?.id || !ctx.user?.email) throw new Error('Authentication required.');
    const normalizedOrderId = typeof orderId === 'string' ? orderId.trim() : '';
    if (!normalizedOrderId) throw new Error('orderId is required.');

    const order = await ctx.orders.getOrder(normalizedOrderId);
    if (!order || order.customerEmail?.toLowerCase() !== ctx.user.email.toLowerCase()) {
        throw new Error('Order not found.');
    }
    if (order.status !== 'paid' && order.status !== 'partially_refunded') {
        throw new Error('Order is not eligible for a refund request.');
    }
    const remainingAmount = Math.round(((order.amountTotal || 0) - (order.amountRefunded || 0)) * 1000) / 1000;
    if (remainingAmount <= 0 || !order.stripePaymentIntentId) {
        throw new Error('No refundable balance remains on this order.');
    }

    const existing = await ctx.db.collection('refund_requests').findOne({
        orderId: order.orderId,
        status: { $in: ['pending', 'processing'] }
    });
    if (existing) {
        return { requestId: existing._id, status: existing.status };
    }

    // On marketplaces, copy sellerUserId from your server-side order record (never from client params)
    const siteOrder = await ctx.db.collection('orders').findOne({ orderId: order.orderId });
    const inserted = await ctx.db.collection('refund_requests').insertOne({
        orderId: order.orderId,
        paymentIntentId: order.stripePaymentIntentId,
        sellerUserId: siteOrder?.sellerUserId ?? null,
        buyerEmail: ctx.user.email,
        amount: remainingAmount,
        reason: String(reason || '').trim().slice(0, 500),
        status: 'pending',
        createdAt: new Date().toISOString()
    });
    return { requestId: inserted.insertedId, status: 'pending' };
}

// 2. Merchant/seller dashboard route: explicitly approve or deny a pending request
export async function reviewRefundRequest(
    ctx: any,
    { requestId, decision, note }: { requestId?: string; decision?: 'approve' | 'deny'; note?: string } = {}
) {
    if (!ctx.user?.id || !ctx.user?.email) throw new Error('Authentication required.');
    const normalizedRequestId = typeof requestId === 'string' ? requestId.trim() : '';
    if (!normalizedRequestId) throw new Error('requestId is required.');
    if (decision !== 'approve' && decision !== 'deny') {
        throw new Error("decision must be 'approve' or 'deny'.");
    }

    // Authorize site merchant/admin via RBAC (use an action outside manage:* such as 'orders:refund';
    // single-merchant-only sites may call ctx.permissions.require({ subjectId: ctx.user.id, action: 'orders:refund', resource: 'orders:*', message: 'Merchant refund permission required.' }))
    // or, on marketplaces, the owning seller recorded on the refund request (never grant sellers site-wide orders:* RBAC).
    const { allowed: isStoreAdmin } = await ctx.permissions.check({
        subjectId: ctx.user.id,
        action: 'orders:refund',
        resource: 'orders:*'
    });
    const req = await ctx.db.collection('refund_requests').findOne({ _id: normalizedRequestId });
    const isOwningSeller = Boolean(req?.sellerUserId && req.sellerUserId === ctx.user.id);
    if (!isStoreAdmin && !isOwningSeller) {
        throw new Error('Merchant or owning seller permission required.');
    }
    if (!req || req.status !== 'pending') {
        throw new Error('Refund request is no longer pending.');
    }

    const now = new Date().toISOString();
    const decisionNote = typeof note === 'string' ? note.trim().slice(0, 500) : '';
    if (decision === 'deny') {
        const res = await ctx.db.collection('refund_requests').updateOne(
            { _id: normalizedRequestId, status: 'pending' },
            { $set: { status: 'denied', reviewedBy: ctx.user.email, reviewedAt: now, decisionNote } }
        );
        if (res.modifiedCount !== 1) throw new Error('Refund request is no longer pending.');
        return { status: 'denied' };
    }

    const claim = await ctx.db.collection('refund_requests').updateOne(
        { _id: normalizedRequestId, status: 'pending' },
        { $set: { status: 'processing', reviewedBy: ctx.user.email, reviewedAt: now, decisionNote } }
    );
    if (claim.modifiedCount !== 1) throw new Error('Refund request is no longer pending.');

    try {
        const refund = await ctx.orders.refund({
            paymentIntentId: req.paymentIntentId,
            amount: req.amount, // decimal amount in major units; alias: ctx.orders.refundPayment(...)
            idempotencyKey: 'refund-' + normalizedRequestId // optional stable key per persisted refund request
        });
        await ctx.db.collection('refund_requests').updateOne(
            { _id: normalizedRequestId },
            { $set: { status: 'approved', refundId: refund.refundId, completedAt: new Date().toISOString() } }
        );
        return { status: 'approved', refund };
    } catch (err) {
        await ctx.db.collection('refund_requests').updateOne(
            { _id: normalizedRequestId, status: 'processing' },
            { $set: { status: 'needs_review', updatedAt: new Date().toISOString() } }
        );
        throw err;
    }
}

export const routes = { requestRefund, reviewRefundRequest };
```

Notes:
- Refund approval handlers must verify `ctx.user` and merchant/seller authorization before calling `ctx.orders.refund`. Keep buyer routes strictly limited to creating a pending refund request; never auto-approve buyer refund requests in an HTTP handler or via `ctx.queue`.
- Only payments captured through this project's `ctx.orders.checkout` can be refunded, and funds automatically return through the charged connected account.
- If `connectedAccountId` is passed, it must match the account that originally processed the payment.
- `amount`: positive finite number (`<= 1,000,000,000`, at most `3` decimal places) matching the order currency's exact minor units (no sub-minor rounding — e.g., up to 2 decimals for USD/EUR, 0 for JPY/KRW, 3 for KWD/BHD/OMR/JOD/TND; must resolve to at least 1 minor currency unit).
- Optional `reason`: Stripe refund reason — strictly one of `'requested_by_customer' | 'duplicate' | 'fraudulent'` (defaults to `'requested_by_customer'` when omitted; blank strings or free-text values like `'Item damaged'` are rejected — store free-text notes in `ctx.db`).
- Optional `idempotencyKey`: non-empty printable ASCII string (`<= 255` chars, no CR/LF or control characters; case/underscore variants like `idempotency_key` or `IdempotencyKey` are rejected). Pass a stable key per persisted refund request (for example, `idempotencyKey: 'refund-' + normalizedRequestId`) so retries across requests cannot double-refund. When omitted, the runtime assigns a unique key per call so multiple equal-amount refunds within one handler do not collide.
- For payments taken on a marketplace seller's connected account (`createAdHocOnboardingLink`), the runtime automatically forwards verified caller context (`ctx.user.email` for signed-in users, or verified system context for `orderWebhooks`, scheduled jobs, and queue consumers). Authorized callers are strictly the seller who owns that account (`OwnerEmail`), a project owner/admin/billing contact, or verified system handlers (`orderWebhooks`, scheduled jobs, and queue consumers); buyers, anonymous callers, and unrelated users receive HTTP 403. Reserve `ctx.queue` and scheduled jobs strictly for non-buyer operational workflows (such as an inbound third-party HTTP webhook that has no signed-in caller context) — see `docs/ctx-orders-marketplace.md`. On older seller accounts, refunds require sufficient net Stripe balance (available + pending) in the order's currency (HTTP 409 when insufficient). Never pass `callerEmail`, `callerKind`, or `isSystem` — caller identity is always derived from runtime context.

### 7) Hardware POS Reader Setup

- `ctx.orders.createTerminalConnectionToken({ connectedAccountId?, locationId? })` (alias: `ctx.orders.terminalConnectionToken`) -> returns `{ secret }` for frontend `@stripe/terminal-js`.
- `ctx.orders.registerTerminalReader({ registrationCode, label, locationId, connectedAccountId? })` (alias: `ctx.orders.registerReader`) -> returns `{ id, deviceType, serialNumber, status }`. Stripe Terminal requires a `tml_...` `locationId` for smart reader registration.
- `ctx.orders.listTerminalReaders({ connectedAccountId?, locationId? })` (alias: `ctx.orders.listReaders`) -> returns registered readers for the project/account.

#### Web App (Browser POS) Hardware Rules

| Scenario | Recommended Reader | Connectivity | Key Notes |
| :--- | :--- | :--- | :--- |
| Countertop / Register POS | **BBPOS WisePOS E** | Wi-Fi / Ethernet | 5" touchscreen, cloud API over web browsers |
| High-Volume Countertop | **Stripe Reader T600** | Wi-Fi / Ethernet | Vibrant countertop smart reader |
| Table-side Handheld | **Stripe Reader S700 / S710** | Wi-Fi / 4G Cellular | Handheld smart readers for floor or mobile POS |
| Built-in Paper Receipts | **Verifone V660p** | Wi-Fi / Cellular | Integrated thermal receipt printer |
| Kiosk / Drive-Thru | **Verifone UX700** | Ethernet / Wi-Fi | Unattended weatherproof smart reader |
| Native Mobile Only | **Stripe Reader M2 / Tap to Pay** | Bluetooth / NFC | Unsupported in browser web apps |

## Scope + Key Selection

`ctx.orders` always runs in the active runtime scope (`DEV`, `STAGING`, or `PROD`, plus preview branch scope). Key mode (`TEST` or `LIVE`) is resolved automatically server-side so test transactions never hit live Stripe accounts.

## Failure Modes & Recommended Flow

- Missing connected account or `paymentsEnabled = false` rejects `checkout` with a setup error.
- Passing a `connectedAccountId` that does not belong to this project in the active mode throws `This project has no Stripe account with that ID in TEST mode.` (or `LIVE`).
- Cross-origin redirect URLs (`successUrl`, `cancelUrl`, `returnUrl`, `refreshUrl`) are rejected; prefer relative paths.
- Recommended flow: `enablePayments` -> redirect owner to `onboardingUrl` -> poll `getStatus` -> `checkout` -> redirect buyer to `checkoutUrl` -> fulfill via `orderWebhooks.ORDER_PAID` + return verification using `getSession` / `getOrder` (`docs/ctx-orders-order-events.md`).
