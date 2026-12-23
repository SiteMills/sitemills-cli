# Multi-Tenant Marketplace & Sub-Merchant Payouts (`ctx.orders`)

Part of `docs/ctx-orders.md`. Covers seller onboarding (`createAdHocOnboardingLink`), dynamic payout routing (`connectedAccountId`), local mock testing, and post-checkout deduplication.

## Ownership & Payout Rules

- Any signed-in user (`ctx.user.email`) can onboard as a seller or landlord via `ctx.orders.createAdHocOnboardingLink`. The resulting connected account belongs to your site **and** strictly to that signed-in user.
- Only the seller who owns an account can resume its onboarding by passing their existing `connectedAccountId`. Passing another seller's account ID rejects the request even for the site owner.
- New seller onboarding is capped per Stripe mode (`TEST` and `LIVE`) at up to 10 new seller accounts per user per 24 hours, 50 new seller accounts per site per 24 hours, and 200 total seller accounts per site; resuming an existing account does not count toward these limits.
- Each seller's payout schedule is shown in their Stripe Express dashboard.
- Any visitor can check out against any seller account belonging to the current site. Passing a `connectedAccountId` from another site or wrong key mode is rejected.

## 1. Sub-Merchant / Landlord Onboarding

Track seller accounts in a collection such as `bank_accounts`:

```typescript
interface BankAccount {
    userId: string;
    label: string;
    accountId: string;
    pendingOnboardingUrl: string | null;
    status: 'active' | 'pending';
}
```

Generate or resume an onboarding link for the signed-in user:

```typescript
const result = await ctx.orders.createAdHocOnboardingLink({
    email: ctx.user.email,               // must match ctx.user.email
    businessName: 'Northside Rentals',   // optional
    country: 'US',                       // optional, default US
    connectedAccountId: 'acct_123...',   // optional: pass to resume existing onboarding
    refreshUrl: '/payouts?onboarding=refresh',
    returnUrl: '/payouts?onboarding=success'
});

// Alias:
const same = await ctx.orders.createCustomAccountOnboardingLink({ ...samePayload });
```

Store `result.connectedAccountId` in your database; ad-hoc accounts are not stored as the site owner's default payout account. Check readiness later using `ctx.orders.getStatus({ connectedAccountId })`.

## 2. Offline & Local Development Mock Prefix Pattern

To support local tests without live Stripe credentials, check for an explicit mock prefix such as `acct_mock_` before calling `ctx.orders.getStatus` or passing `connectedAccountId` to `ctx.orders.checkout`:

```typescript
// server/lib/payouts.ts
export const routes = {}; // Private helper — never expose caller-supplied seller account IDs over HTTP

export async function getSellerPayoutStatus(ctx: any, acc: { id: string; userId: string; accountId: string; pendingOnboardingUrl: string | null }) {
    if (!acc.accountId || acc.accountId.startsWith('acct_mock_')) {
        return { paymentsEnabled: true, onboardingUrl: null };
    }

    const statusRes = await ctx.orders.getStatus({ connectedAccountId: acc.accountId });
    const paymentsEnabled = statusRes?.status?.paymentsEnabled ?? false;

    if (paymentsEnabled && acc.pendingOnboardingUrl) {
        await ctx.db.collection('bank_accounts').updateOne(
            { id: acc.id, userId: acc.userId },
            { $set: { pendingOnboardingUrl: null } }
        );
        return { paymentsEnabled: true, onboardingUrl: null };
    }

    if (!paymentsEnabled && !acc.pendingOnboardingUrl) {
        const linkRes = await ctx.orders.createAdHocOnboardingLink({
            email: ctx.user.email,
            connectedAccountId: acc.accountId,
            refreshUrl: '/payouts?onboarding=refresh',
            returnUrl: '/payouts?onboarding=success'
        });
        const onboardingUrl = linkRes?.onboardingUrl ?? null;
        if (onboardingUrl) {
            await ctx.db.collection('bank_accounts').updateOne(
                { id: acc.id, userId: acc.userId },
                { $set: { pendingOnboardingUrl: onboardingUrl } }
            );
        }
        return { paymentsEnabled: false, onboardingUrl };
    }

    return { paymentsEnabled, onboardingUrl: acc.pendingOnboardingUrl };
}
```

Expose payout status checks to signed-in sellers via an authenticated public route that looks up only the caller's own `bank_accounts` record (`ctx.user.id`):

```typescript
// server/handlers/payouts.ts
import { getSellerPayoutStatus } from '../lib/payouts';

export async function getMyPayoutStatus(ctx: any) {
    if (!ctx.user?.id) {
        throw new Error('Authentication required');
    }
    const acc = await ctx.db.collection('bank_accounts').findOne({ userId: ctx.user.id });
    if (!acc) {
        return { paymentsEnabled: false, onboardingUrl: null };
    }
    return await getSellerPayoutStatus(ctx, acc);
}

export const routes = { getMyPayoutStatus };
```

## 3. Routing Checkout to a Seller Account

```typescript
const checkoutParams: any = {
    mode: 'payment',
    successUrl: '/booking/success?session_id={CHECKOUT_SESSION_ID}',
    cancelUrl: '/booking/cancel',
    customerEmail: ctx.user?.email,
    metadata: { bookingId: booking.id, sellerUserId: seller.userId },
    lineItems: [
        { name: `Stay Booking - ${listing.title}`, unitAmount: booking.totalAmount, currency: 'usd', quantity: 1 }
    ]
};

if (seller.accountId && !seller.accountId.startsWith('acct_mock_')) {
    checkoutParams.connectedAccountId = seller.accountId;
}

const checkout = await ctx.orders.checkout(checkoutParams);
return { checkoutUrl: checkout.checkoutUrl, sessionId: checkout.checkoutSessionId };
```

Site code can't set platform fees. Never pass `applicationFeeAmount` or `applicationFeePercent` to `ctx.orders.checkout`: a request containing either is rejected.

## 4. Deduplicated Post-Checkout Settlement Verification

```typescript
export async function finalizeSellerPayment(ctx: any, { sessionId }: { sessionId: string }) {
    if (!sessionId) throw new Error('sessionId is required');

    const existing = await ctx.db.collection('transactions').findOne({ stripeCheckoutSessionId: sessionId });
    if (existing) {
        return { success: true, alreadyProcessed: true, status: existing.status };
    }

    const session = await ctx.orders.getSession(sessionId);
    // 'paid' once Stripe reports the payment. A bank payment stays 'pending' for days: record nothing yet, so a
    // later call (after it settles) records it as paid.
    if (session.orderStatus !== 'paid') {
        return { success: false, reason: 'payment_not_completed', paymentStatus: session.paymentStatus };
    }
    const status = 'paid';

    await ctx.db.collection('transactions').insertOne({
        bookingId: session.metadata?.bookingId,
        sellerUserId: session.metadata?.sellerUserId,
        amount: Number(session.amountTotal),
        stripeCheckoutSessionId: sessionId,
        status,
        createdAt: new Date().toISOString()
    });

    return { success: true, status };
}

export const routes = { finalizeSellerPayment };
```

## 5. Seller Refunds & Caller Authorization

- **Required Seller-Approval Refund Workflow:** Every marketplace site must give the **seller** (or authorized site owner/admin/billing contact) strict authority to approve or deny refunds — buyers may **only initiate a refund request**, and the seller must explicitly acknowledge it before `ctx.orders.refund` runs (see the complete `requestRefund` / `reviewRefundRequest` pattern in `docs/ctx-orders.md`):
  1. **Buyer initiates a request (no money moves):** Verify `ctx.user` owns the order and insert a `pending` record into `ctx.db.collection('refund_requests')` with `orderId`, `paymentIntentId`, `sellerUserId`, `sellerAccountId`, `buyerEmail`, `amount`, and `reason`.
  2. **Seller approves or denies in their dashboard:** Provide a seller refund inbox listing `pending` requests with explicit **Approve** and **Deny** actions. Verify the signed-in caller (`ctx.user`) is the owning seller (or a project owner/admin/billing contact). On **Approve**, atomically claim the `pending` request and call `ctx.orders.refund({ paymentIntentId, amount })`; on **Deny**, mark the request `denied` with a reason and do not call `ctx.orders.refund`.
- Always verify `ctx.user` and seller/admin ownership in refund review handlers before calling `ctx.orders.refund`.
- `ctx.orders.refund` field rules: `amount` must be a positive finite number (`<= 1,000,000,000`, at most `3` decimal places) in exact currency minor units (no sub-minor rounding). Optional `reason` must strictly be `'requested_by_customer' | 'duplicate' | 'fraudulent'` (defaults to `'requested_by_customer'` when omitted; blank strings or free-text reasons like `'Item damaged'` are rejected — store free-text notes in `ctx.db`). Optional `idempotencyKey` must be a non-empty printable ASCII string (`<= 255` chars, no CR/LF or control characters; case/underscore variants like `idempotency_key` or `IdempotencyKey` are rejected). Pass a stable key per persisted refund request ID (e.g., `'refund-' + normalizedRequestId`) so retries across requests cannot double-refund.
- When refunding a payment taken on a seller's connected account, the runtime automatically forwards verified caller context (`ctx.user.email` for signed-in users, or verified system context for `orderWebhooks`, scheduled jobs, and queue consumers). Never pass `callerEmail`, `callerKind`, or `isSystem` in refund options.
- Authorized callers on a seller's connected account are strictly: the seller who owns that account (`OwnerEmail`), a project owner/admin/billing contact, or verified system handlers (`orderWebhooks`, scheduled jobs, and queue consumers). Buyers, anonymous callers, and unrelated users receive HTTP 403.
- Keep buyer-initiated refunds strictly in the seller-approval flow — never enqueue buyer refund requests to `ctx.queue` to bypass seller acknowledgement. Reserve `ctx.queue` and scheduled jobs for non-buyer operational workflows (for example, an inbound third-party HTTP webhook route runs without a signed-in user or verified system caller context, so a non-buyer operational refund triggered by a validated third-party webhook must be handed off to a `ctx.queue` consumer or scheduled job).
- On older seller accounts, refunds require sufficient net Stripe balance (available + pending) in the order's currency and return HTTP 409 when insufficient.
- `paymentMethodTypes` accepts only Stripe's supported Checkout payment method identifiers. On older seller accounts, slow-settling bank debits are restricted and omitted or empty `paymentMethodTypes` defaults to `['card']`.
