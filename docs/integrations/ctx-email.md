# Email API — Outbound Transactional Email

The backend runtime exposes `ctx.email` so handlers can send outbound emails.

> **Paid plans only:** `ctx.email` isn't included in the Free plan. On a Free project, in every environment including the Working Draft, every call throws an error whose message starts with `integration_requires_paid_plan:`. Tell the user the feature needs the Basic plan or higher; upgrading takes effect on the next call.

Delivery routing:
- `ctx.email.send(...)` in a server handler
- Dispatches transactional emails via configured platform OAuth credentials

## Methods

### 1) Send Email (object form)

```typescript
await ctx.email.send({
    to: 'customer@example.com',
    subject: 'Welcome to SiteMills',
    body: '<p>Your account is ready.</p>'
});
```

Required fields:
- `to` — recipient email string, comma-delimited string, or string array
- `subject` — non-empty string
- One of: `body`, `html`, or `text`

### 2) Send Email (positional form)

```typescript
await ctx.email.send(
    'customer@example.com',
    'Welcome to SiteMills',
    '<p>Your account is ready.</p>'
);
```

Positional args map to `{ to, subject, body }`.

## Return Shape

Typical success response:

```typescript
{
    sent: true,
    provider: 'email',
    to: 'customer@example.com',
    subject: 'Welcome to SiteMills',
    response: { status: 'Sent' }
}
```

## Example Handler

```typescript
export async function sendContactReceipt(ctx, { email }) {
    if (!email) {
        throw new Error('email is required');
    }

    // Anyone can type anyone's address into a public form. So this email holds nothing the visitor wrote, not even
    // their name: otherwise the form can be used to send spam.
    await ctx.email.send({
        to: email,
        subject: 'Thanks for contacting us',
        body: '<p>We received your message and will reply soon.</p>'
    });

    return { sent: true };
}
```

## Additional Examples

### Multi-recipient notify + audit record

```typescript
export async function notifyOps(ctx, { subject, htmlBody }) {
    const recipients = ['ops@example.com', 'alerts@example.com'];

    const result = await ctx.email.send({
        to: recipients,
        subject,
        html: htmlBody
    });

    await ctx.db.collection('email_audit').insertOne({
        type: 'ops_notification',
        to: recipients,
        subject,
        sent: !!result?.sent,
        sentAt: new Date().toISOString()
    });

    return { sent: !!result?.sent };
}
```

### Plain-text fallback content

```typescript
await ctx.email.send({
    to: 'user@example.com',
    subject: 'Password reset requested',
    text: 'Use this link to reset your password: https://example.com/reset?token=...'
});
```

## Constraints and Notes

- Attachment support is not currently exposed via `ctx.email`.
- Content is sent as HTML-compatible body text to the SiteMills email service.
- Recipient emails are validated at runtime; invalid emails throw before the request is sent.

## Recommended Usage

- Use for transactional flows: receipts, confirmations, invitations, resets, notifications.
- Keep email side effects in backend handlers, not frontend code.
- For scheduled or batched campaigns, trigger from jobs (`docs/ctx-jobs.md`) instead of request handlers.
- Avoid hardcoding sensitive recipient lists; use project configuration or data records.

## Failure Modes

- Missing required fields (`to`, `subject`, content) → handler throws validation error.
- Invalid recipient format → handler throws validation error.
- Email service authentication or configuration problem → request fails and the error propagates.
- Email delivery failure → request fails with the delivery error details.
