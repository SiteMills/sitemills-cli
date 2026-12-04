# Promotion Codes (`ctx.orders`)

Part of `docs/ctx-orders.md`. Covers `ctx.orders.createPromoCode`, `ctx.orders.listPromoCodes`, and `ctx.orders.deactivatePromoCode`.

## Promotion Codes (`createPromoCode`, `listPromoCodes`, `deactivatePromoCode`)

Promotion code operations manage coupons and customer-facing promo codes on the **project owner's connected Stripe account** only. Passing a third-party marketplace seller `connectedAccountId` returns `403 Forbidden`.

**Security & Storefront Admin Authorization:** Because `createPromoCode`, `listPromoCodes`, and `deactivatePromoCode` mutate or read store-wide promotion codes on the project owner's Stripe account, **never** expose them in an unauthenticated or customer-callable handler (and never call them from `orderWebhooks`). Every admin backend handler calling these methods MUST verify `ctx.user` and enforce `ctx.permissions.require(...)` before invoking `ctx.orders.*`. Use a permission action outside `manage:*`, such as `'promo-codes:manage'`, because the built-in `MANAGER` starter role grants `manage:*` — using `'manage:promo-codes'` would permit a site manager to create or deactivate LIVE promo codes, whereas `'promo-codes:manage'` limits access to `OWNER` (`*`) or an explicit custom grant. In promo audit logs, **"actor" records the signed-in `ctx.user.id` associated with the active request context** (not whoever authorized the operation in your app's permission check); calls without request context are logged as `unbound`, and caller email addresses are never recorded.

### Creating, Listing & Deactivating Promo Codes

Provide `code` containing **only ASCII letters and numbers** (`A-Z`, `a-z`, `0-9`, up to `500` characters — hyphens, underscores, spaces, and symbols are rejected) and **either** `percentOff` (`> 0` and `<= 100`) **or** `amountOff` (`> 0` with a 3-letter ISO `currency`). Optional `name` may be at most `40` characters (when omitted, it defaults to the uppercased `code` truncated to `40` characters). `listPromoCodes` returns `{ promoCodes, hasMore }` (`activeOnly: true` filters to active codes only; `false` or omitted returns all active and inactive codes). All `promotionCodeId` and `startingAfter` values must be valid Stripe promotion code IDs (`^promo_[A-Za-z0-9_]+$`, max `128` characters).

**Retrying after a timeout:** If `createPromoCode` returns a `504` timeout, the coupon is preserved and the promotion code may already exist in Stripe — call `ctx.orders.listPromoCodes(...)` before retrying with the same code so a blind retry does not fail with "code already exists".

```typescript
export async function createFooPromo(ctx, params) {
    if (!ctx.user) {
        throw new Error('Authentication required.');
    }
    await ctx.permissions.require({
        subjectId: ctx.user.id,
        action: 'promo-codes:manage',
        resource: 'orders:promo-codes',
        message: 'Store owner permission required.'
    });

    const promo = await ctx.orders.createPromoCode({
        code: params.code || 'FOO20',
        name: 'Foo Promotion',    // optional, max 40 chars (defaults to uppercased code)
        percentOff: 20,           // or amountOff: 15, currency: 'usd' (mutually exclusive)
        duration: 'once',         // 'once' | 'repeating' | 'forever'
        // durationInMonths: 3,   // required when duration === 'repeating'
        maxRedemptions: 200,      // optional positive integer (<= 2147483647)
        minimumAmount: 50,        // optional; requires currency
        currency: 'usd',          // required when amountOff or minimumAmount is set
        firstTimeTransaction: true, // optional boolean
        expiresAt: '2027-01-01T00:00:00Z' // optional future ISO timestamp, Date, or epoch seconds
    });
    // Returns: { id, code, couponId, name, active, percentOff, amountOff, currency, duration, timesRedeemed, maxRedemptions, minimumAmount, expiresAt }
    return promo;
}

export async function listAndDeactivateFooPromo(ctx, promotionCodeId) {
    if (!ctx.user) {
        throw new Error('Authentication required.');
    }
    await ctx.permissions.require({
        subjectId: ctx.user.id,
        action: 'promo-codes:manage',
        resource: 'orders:promo-codes',
        message: 'Store owner permission required.'
    });

    const { promoCodes, hasMore } = await ctx.orders.listPromoCodes({
        activeOnly: true, // true = active only; false or omitted = all active and inactive codes
        limit: 25,        // optional: 1..100 (default 50)
        // startingAfter: 'promo_foo' // optional promo_... pagination cursor
    });

    const deactivated = await ctx.orders.deactivatePromoCode(promotionCodeId);
    // Or with options object:
    // const deactivated = await ctx.orders.deactivatePromoCode({ promotionCodeId });
    return { promoCodes, hasMore, deactivated };
}
```

### Owner Bootstrap & Delegating Promo Access (`bootstrapPromoOwner`, `grantPromoManagerRole`)

On a fresh project, `ctx.permissions.require({ subjectId: ctx.user.id, action: 'promo-codes:manage', ... })` fails closed until the owner runs a one-time bootstrap (`bootstrapStarterRoles()` plus assigning `OWNER` to `ctx.user.id`). Because permission and role names are unique per project and starter `MANAGER` grants `manage:*` while intentionally excluding `'promo-codes:manage'`, `grantPromoManagerRole` looks up existing definitions before creating them so repeated grants are idempotent:

```typescript
export async function bootstrapPromoOwner(ctx) {
    if (!ctx.user?.id) {
        throw new Error('Authentication required.');
    }
    // Platform-enforced owner/admin mutation check: initializes starter OWNER/MANAGER/VIEWER roles.
    await ctx.permissions.bootstrapStarterRoles();
    const existing = await ctx.permissions.listAssignments({
        subjectId: ctx.user.id,
        roleId: 'OWNER'
    });
    if (!existing.length) {
        await ctx.permissions.assignRole({
            subjectId: ctx.user.id,
            roleId: 'OWNER',
            scopeResource: '*'
        });
    }
    return { bootstrapped: true, ownerSubjectId: ctx.user.id };
}

export async function grantPromoManagerRole(ctx, { targetUserId }) {
    if (!ctx.user?.id) {
        throw new Error('Authentication required.');
    }
    const normalizedTarget = typeof targetUserId === 'string' ? targetUserId.trim() : '';
    if (!normalizedTarget) {
        throw new Error('targetUserId is required.');
    }
    await ctx.permissions.require({
        subjectId: ctx.user.id,
        action: 'promo-codes:manage',
        resource: 'orders:promo-codes',
        message: 'Store owner permission required.'
    });

    // Permission and role names are unique per project: create once, then reuse on subsequent grants.
    const permissions = await ctx.permissions.listPermissions();
    let permission = permissions.find((p) => p.name === 'Promo Code Manager');
    if (!permission) {
        permission = await ctx.permissions.createPermission({
            name: 'Promo Code Manager',
            actionPattern: 'promo-codes:manage',
            resourcePattern: 'orders:promo-codes',
            description: 'Create, list, and deactivate store promotion codes.'
        });
    }

    const roles = await ctx.permissions.listRoles();
    let role = roles.find((r) => r.name === 'PROMO_MANAGER');
    if (!role) {
        role = await ctx.permissions.createRole({
            name: 'PROMO_MANAGER',
            permissionIds: [permission.id],
            description: 'Storefront promo code operator'
        });
    }

    const existingAssignments = await ctx.permissions.listAssignments({
        subjectId: normalizedTarget,
        roleId: role.id
    });
    if (existingAssignments.length > 0) {
        return existingAssignments[0];
    }

    return await ctx.permissions.assignRole({
        subjectId: normalizedTarget,
        roleId: role.id,
        scopeResource: 'orders:promo-codes'
    });
}
```

### Shared Welcome Coupon Recipe ("Sign up and get 10% off")

To offer a welcome discount without minting per-user Stripe objects or exposing `createPromoCode` / `listPromoCodes` to storefront buyers:
- Have the store owner run `setupWelcomeCoupon` **once** (guarded by `'promo-codes:manage'`): it creates one shared coupon tagged `name: 'WELCOME10'` using a random 16-hex-character `code`, passes `maxRedemptions: 1` (and **never** `expiresAt`, because `expiresAt` also sets `redeem_by` on the underlying shared coupon), stores `couponId` in `ctx.db`, and immediately calls `deactivatePromoCode(promo.id)` so no guessable or plaintext code string can be typed at checkout or collide on re-run.
- **Never trust client prices or `lineItems`:** `createWelcomeCheckout` accepts only `{ productId, quantity }` from the browser and looks up the product name, currency, and `unitAmount` on the server from `ctx.db.collection('products')`.
- **First-paid-order check:** query `ctx.orders.getOrderHistory({ customerEmail: ctx.user.email, limit: 50 })` so **any** prior paid order in this store disqualifies the buyer (not only prior welcome orders).
- **Atomic single-session reservation:** reserve `_id: 'welcome:' + ctx.user.id` atomically (`status: 'reserving'` → `'reserved'` with `{ orderId, sessionId, checkoutUrl }`) before returning `checkoutUrl`, so a buyer cannot open multiple 24h checkout sessions and pay all of them with the welcome coupon. If an open reservation already exists, return that session (or call `ctx.orders.expireCheckout(existing.sessionId)` first if replacing the cart); release on `orderWebhooks.CHECKOUT_EXPIRED`; mark `'redeemed'` on `orderWebhooks.ORDER_PAID`. No separate post-checkout `orders` row is required.
- **Warning:** This pattern enforces a limit of **1 welcome redemption per account**, and **accounts are free to create** — pair it with a **verified email** check and a **first-paid-order** check so repeat buyers cannot simply create fresh accounts on every purchase. Never expose `createPromoCode` or `listPromoCodes` in unauthenticated/customer handlers or call them from `orderWebhooks` (in promo audit logs, **"actor" records the signed-in `ctx.user.id` associated with the active request context** (not whoever authorized the operation in your app's permission check); calls without request context are logged as `unbound`, and caller email addresses are never recorded).
- **Per-user `promotionCodeId` alternative:** If a store specifically needs individual per-user promotion codes rather than a shared coupon, never return the plaintext code to the browser (return `{ claimed: true, expiresAt }` and apply `promotionCodeId` server-side in the claimant's checkout after looking up their row by `ctx.user.id`), tag `name: 'WELCOME10'`, generate at least `16` random hex characters without relying on codes being secret, and on stale-claim takeover accept an existing code from the narrow internal `listPromoCodes` check only when `maxRedemptions === 1`, `timesRedeemed === 0`, and `expiresAt` falls within the claim's expiry window.

```typescript
export async function setupWelcomeCoupon(ctx) {
    if (!ctx.user?.id) {
        throw new Error('Authentication required.');
    }
    await ctx.permissions.require({
        subjectId: ctx.user.id,
        action: 'promo-codes:manage',
        resource: 'orders:promo-codes',
        message: 'Store owner permission required.'
    });

    const suffix = crypto.randomUUID().replace(/-/g, '').slice(0, 16).toUpperCase();
    const promo = await ctx.orders.createPromoCode({
        code: 'INTERNALWELCOME' + suffix,
        name: 'WELCOME10',
        percentOff: 10,
        duration: 'once',
        // Cap the throwaway promotion code in case deactivatePromoCode fails;
        // do NOT set expiresAt, which also sets redeem_by on the shared coupon.
        maxRedemptions: 1
    });
    // Deactivate the customer-typeable code so only server-side couponId checkout can apply it.
    await ctx.orders.deactivatePromoCode(promo.id);

    await ctx.db.collection('store_config').updateOne(
        { _id: 'welcome_offer' },
        {
            $set: {
                couponId: promo.couponId,
                percentOff: 10,
                updatedAt: new Date().toISOString()
            }
        },
        { upsert: true }
    );
    return { couponId: promo.couponId };
}

export async function createWelcomeCheckout(ctx, params) {
    if (!ctx.user?.id || !ctx.user?.email) {
        throw new Error('Authentication required.');
    }

    // Never trust client prices or lineItems: accept only { productId, quantity }
    // and look up the product name, currency, and unitAmount on the server.
    const productId = typeof params?.productId === 'string' ? params.productId.trim() : '';
    if (!productId) {
        throw new Error('productId is required.');
    }
    const quantity = params?.quantity === undefined ? 1 : params.quantity;
    if (typeof quantity !== 'number' || !Number.isInteger(quantity) || quantity < 1 || quantity > 99) {
        throw new Error('quantity must be an integer between 1 and 99.');
    }

    const product = await ctx.db.collection('products').findOne({ _id: productId, active: true });
    if (!product || typeof product.unitAmount !== 'number' || product.unitAmount <= 0) {
        throw new Error('Product not found or unavailable.');
    }

    const config = await ctx.db.collection('store_config').findOne({ _id: 'welcome_offer' });
    if (!config?.couponId) {
        throw new Error('Welcome offer is not currently active.');
    }

    // Check platform order history so any prior paid order in this store disqualifies the buyer.
    const history = await ctx.orders.getOrderHistory({
        customerEmail: ctx.user.email,
        limit: 50
    });
    const hasPriorPaidOrder = (history?.paidOrders ?? 0) > 0
        || (history?.orders || []).some((o) => o.status === 'paid' || o.status === 'partially_refunded');
    if (hasPriorPaidOrder) {
        throw new Error('Welcome discount is only available on a first paid order.');
    }

    const claims = ctx.db.collection('welcome_claims');
    const claimId = 'welcome:' + ctx.user.id;
    const reservationToken = crypto.randomUUID();
    const nowIso = new Date().toISOString();

    // Reserve _id: 'welcome:' + userId atomically before calling checkout so a buyer
    // cannot open multiple 24h sessions and pay all of them with the welcome coupon.
    let wonReservation = false;
    try {
        const insertRes = await claims.updateOne(
            { _id: claimId },
            {
                $setOnInsert: {
                    _id: claimId,
                    userId: ctx.user.id,
                    status: 'reserving',
                    reservationToken,
                    reservedAt: nowIso
                }
            },
            { upsert: true }
        );
        wonReservation = insertRes.upsertedCount === 1;
    } catch (err) {
        const existingCheck = await claims.findOne({ _id: claimId });
        if (!existingCheck) {
            throw err;
        }
    }

    if (!wonReservation) {
        const existing = await claims.findOne({ _id: claimId });
        if (existing?.status === 'redeemed') {
            throw new Error('Welcome discount has already been redeemed for this account.');
        }
        if (existing?.status === 'reserved' && existing.sessionId) {
            const liveSession = await ctx.orders.getSession(existing.sessionId);
            if (liveSession.orderStatus === 'paid') {
                await claims.updateOne(
                    { _id: claimId, sessionId: existing.sessionId },
                    { $set: { status: 'redeemed', orderId: liveSession.orderId, redeemedAt: nowIso } }
                );
                throw new Error('Welcome discount has already been redeemed for this account.');
            }
            if (liveSession.sessionStatus === 'open') {
                // Return the open session directly (or call ctx.orders.expireCheckout(existing.sessionId)
                // first and reclaim the reservation if your store lets buyers replace an open cart).
                return {
                    checkoutUrl: existing.checkoutUrl,
                    sessionId: existing.sessionId
                };
            }
            if (liveSession.sessionStatus === 'expired' || liveSession.orderStatus === 'expired') {
                const reclaimed = await claims.updateOne(
                    { _id: claimId, status: 'reserved', sessionId: existing.sessionId },
                    {
                        $set: {
                            status: 'reserving',
                            reservationToken,
                            reservedAt: nowIso,
                            sessionId: null,
                            orderId: null,
                            checkoutUrl: null
                        }
                    }
                );
                if (reclaimed.matchedCount !== 1) {
                    throw new Error('Welcome checkout state changed; please retry.');
                }
            } else {
                throw new Error('Your welcome checkout payment is already processing.');
            }
        } else if (existing?.status === 'reserving') {
            const isStale = existing.reservedAt && (Date.now() - Date.parse(existing.reservedAt) > 60 * 1000);
            if (!isStale) {
                throw new Error('A welcome checkout is already in progress; please retry in a moment.');
            }
            const takenOver = await claims.updateOne(
                { _id: claimId, status: 'reserving', reservationToken: existing.reservationToken },
                { $set: { reservationToken, reservedAt: nowIso } }
            );
            if (takenOver.matchedCount !== 1) {
                throw new Error('A welcome checkout is already in progress; please retry in a moment.');
            }
        } else {
            throw new Error('Unable to reserve welcome discount; please retry.');
        }
    }

    let session;
    try {
        session = await ctx.orders.checkout({
            mode: 'payment',
            successUrl: params?.successUrl || '/checkout/success?session_id={CHECKOUT_SESSION_ID}',
            cancelUrl: params?.cancelUrl || '/checkout/cancel',
            customerEmail: ctx.user.email,
            couponId: config.couponId,
            lineItems: [
                {
                    name: product.name,
                    unitAmount: product.unitAmount,
                    currency: product.currency || 'usd',
                    quantity
                }
            ]
        });
    } catch (err) {
        await claims.deleteOne({ _id: claimId, status: 'reserving', reservationToken });
        throw err;
    }

    // Store sessionId and orderId on the reservation before returning checkoutUrl.
    // No separate post-checkout orders row is required; webhooks update welcome_claims directly.
    const saved = await claims.updateOne(
        { _id: claimId, status: 'reserving', reservationToken },
        {
            $set: {
                status: 'reserved',
                orderId: session.orderId,
                sessionId: session.checkoutSessionId,
                checkoutUrl: session.checkoutUrl,
                updatedAt: new Date().toISOString()
            }
        }
    );
    if (saved.matchedCount !== 1) {
        await ctx.orders.expireCheckout(session.checkoutSessionId).catch(() => undefined);
        throw new Error('Welcome reservation could not be finalized; please retry.');
    }

    return {
        checkoutUrl: session.checkoutUrl,
        sessionId: session.checkoutSessionId
    };
}

// One `routes` export per backend file:
export const routes = {
    createFooPromo,
    listAndDeactivateFooPromo,
    bootstrapPromoOwner,
    grantPromoManagerRole,
    setupWelcomeCoupon,
    createWelcomeCheckout
};
```

In a separate webhooks file (see `docs/ctx-orders-order-events.md`), verify authoritative payment status via `ctx.orders.getOrder`, mark the reserved claim `'redeemed'` on `ORDER_PAID`, and release the reservation on `CHECKOUT_EXPIRED`:

```typescript
export const orderWebhooks = {
    ORDER_PAID: async (ctx, event) => {
        const order = await ctx.orders.getOrder(event.orderId);
        if (!order || order.status !== 'paid') {
            return;
        }
        const filters = [{ orderId: event.orderId }];
        if (order.stripeCheckoutSessionId) {
            filters.push({ sessionId: order.stripeCheckoutSessionId });
        }
        await ctx.db.collection('welcome_claims').updateOne(
            { $or: filters },
            {
                $set: {
                    status: 'redeemed',
                    orderId: event.orderId,
                    redeemedAt: event.occurredAt
                }
            }
        );
    },

    CHECKOUT_EXPIRED: async (ctx, event) => {
        const order = await ctx.orders.getOrder(event.orderId);
        if (!order || order.status !== 'expired') {
            return;
        }
        const filters = [{ orderId: event.orderId }];
        if (order.stripeCheckoutSessionId) {
            filters.push({ sessionId: order.stripeCheckoutSessionId });
        }
        await ctx.db.collection('welcome_claims').deleteOne({
            status: 'reserved',
            $or: filters
        });
    }
};
```

Use the created promotion code in `ctx.orders.checkout(...)`:
- Let buyers type `promo.code` on Stripe Checkout by passing `allowPromotionCodes: true`.
- Or apply it automatically on a checkout session by passing `promotionCodeId: promo.id` (keep `allowPromotionCodes`, `promotionCodeId`, and `couponId` mutually exclusive).

Deactivating a promotion code prevents future checkout redemptions while preserving existing orders and coupons.
