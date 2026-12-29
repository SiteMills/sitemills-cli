# AI Workflows API — ctx.ai

Use `ctx.ai` to enqueue asynchronous AI jobs from backend handlers.

> **Paid plans only:** `ctx.ai` isn't included in the Free plan. On a Free project, in every environment including the Working Draft, every call throws an error whose message starts with `integration_requires_paid_plan:`. Tell the user the feature needs the Basic plan or higher; upgrading takes effect on the next call.

Platform behavior:
- Requests are queued asynchronously, not executed inline in the handler.
- Completed AI work invokes your callback handler route in the SiteMills Sandbox.
- Retries are queue-driven and visible in the dashboard AI Workflows tab.
- Runtime credits are charged at 3× the model's token cost plus a fixed 0.05 credit infra surcharge.
- `ctx.ai` requires a positive runtime credit balance (runtime grace overdraft does not cover AI calls).

## Methods

### 1) Generic enqueue

```typescript
const result = await ctx.ai.enqueue({
        workflowType: 'CHAT',           // required: CHAT | ONE_SHOT
        prompt: 'Draft a concise status update for this incident',
        previousInteractionId: 'interactions/abc_123', // optional: continue previous conversation / cached context
        fileIds: ['mid_abc123'],        // optional: attach uploaded files by id
        callbackRoute: 'handlers/ai_callbacks.onStatusDraftReady',
        callbackPayload: { incidentId: 'inc_123' },
        callbackContext: { attemptId: 'att_001' }, // optional: echoed back on callback
        model: 'gemini-3-flash-lite',   // optional, default (lowest cost; recommended for most tasks)
        enableGoogleSearch: true,       // optional, default false
        temperature: 0.7,               // optional, 0.0..2.0, default 0.5
        topP: 0.95,                     // optional, 0.0..1.0, default 0.95
        maxRetries: 2,                  // optional, 0..5
        timeoutMs: 45000                // optional, 1000..120000
});
```

### 2) Chat shorthand

```typescript
const result = await ctx.ai.chat({
        prompt: 'Act as a support assistant and answer politely.',
        previousInteractionId: 'interactions/abc_123', // optional (aliases: convoId, cacheId)
    fileIds: ['mid_abc123'],        // optional
        callbackRoute: 'handlers/ai_callbacks.onSupportReplyReady',
        callbackPayload: { ticketId: 't_42' },
    callbackContext: { convoId: 'convo_42' }, // optional
        model: 'gemini-3-flash-lite', // optional; this is already the default
        enableGoogleSearch: true       // optional, default false
});
```

### 3) One-shot shorthand

```typescript
const result = await ctx.ai.oneShot({
        prompt: 'Classify sentiment: positive, neutral, or negative. Text: ...',
    fileIds: ['mid_abc123'], // optional
        callbackRoute: 'handlers/ai_callbacks.onSentimentReady',
        callbackPayload: { reviewId: 'r_77' },
    callbackContext: { reviewAttemptId: 'ra_77' }, // optional
        enableGoogleSearch: true // optional, default false
});

// Alias:
const same = await ctx.ai.analyze({
        prompt: 'Extract top 3 themes from this feedback... ',
        callbackRoute: 'handlers/ai_callbacks.onThemesReady'
});
```

### 4) Callback chaining example (multi-step workflow)

```typescript
export async function summarizeIncidentAndNotify(ctx, { incidentId, notes }) {
    // Step 1: queue a summary workflow
    await ctx.ai.chat({
        prompt: `Summarize this incident in 3 bullet points:\n\n${notes}`,
        callbackRoute: 'handlers/ai_callbacks.onIncidentSummaryReady',
        callbackPayload: { incidentId },
        callbackContext: { stage: 'summary' },
        maxRetries: 2
    });

    return { queued: true, incidentId };
}

export async function onIncidentSummaryReady(ctx, params) {
    const summary = params?.response;
    const incidentId = params?.callbackPayload?.incidentId;  // what you passed as callbackPayload arrives nested

    if (!summary || !incidentId) {
        throw new Error('Missing callback fields for summary stage');
    }

    await ctx.db.collection('incidents').updateOne(
        { id: incidentId },
        { $set: { aiSummary: summary, summaryUpdatedAt: new Date().toISOString() } },
        { upsert: false }
    );

    // Step 2: queue a follow-up rewrite for customer-safe language
    await ctx.ai.oneShot({
        prompt: `Rewrite this incident summary for customers:\n\n${summary}`,
        callbackRoute: 'handlers/ai_callbacks.onCustomerSummaryReady',
        callbackPayload: { incidentId },
        callbackContext: { stage: 'customer_rewrite' }
    });
}
```

## Default model + supported models

- If `model` is omitted (or blank), runtime defaults to `gemini-3-flash-lite`.
- **Start with `gemini-3-flash-lite` by default.** It is fast and costs a small fraction of the thinking/flagship models — ideal for extraction, classification, summarization, drafting, and routine chat.
- Allowed explicit values:
    - `gemini-3-flash-lite` *(default, lowest cost)*
    - `gemini-helium` *(thinking model, defaults to `thinkingLevel: 'LOW'`)*
    - `gemini-4-carbon` *(deeper reasoning model, defaults to `thinkingLevel: 'LOW'`)*
    - `gemini-4-neon` *(frontier reasoning model, defaults to `thinkingLevel: 'LOW'`)*
    - `gemini-3-pro` *(deep reasoning model)*
    - `gemini-3.8-flash` *(still accepted, prefer `gemini-3-flash-lite` or `gemini-helium` in new code)*
    - `gemini-4-hydrogen` *(legacy alias routed to `gemini-helium` at Helium's rates; use `gemini-helium` in new code)*
    - `gemini-4-argon` *(legacy alias routed to `gemini-4-neon` at Neon's rates; use `gemini-4-neon` in new code)*

## Optional Thinking Level (`thinkingLevel`)

- For thinking models (`gemini-helium`, `gemini-4-carbon`, `gemini-4-neon`, `gemini-3-pro`, `gemini-3.8-flash`), pass optional `thinkingLevel: 'LOW' | 'MEDIUM' | 'HIGH'` (case-insensitive).
- **Gemini Helium and Gemini 4 models default to `'LOW'`** when `thinkingLevel` is omitted so routine workflows do not burn large amounts of hidden thinking tokens. Only raise to `'MEDIUM'` or `'HIGH'` for complex multi-step reasoning where the extra latency and credit spend are justified.
- Passing `thinkingLevel` on `gemini-3-flash-lite` is rejected with a validation error (400) because Flash-Lite is not a thinking model.

```typescript
await ctx.ai.oneShot({
    model: 'gemini-helium',
    thinkingLevel: 'MEDIUM', // optional: 'LOW' (default for Gemini 4) | 'MEDIUM' | 'HIGH'
    prompt: 'Analyze these financial statements and flag inconsistencies...',
    callbackRoute: 'handlers/ai_callbacks.onAnalysisReady'
});
```

## Billing, plans, and runtime credits

- **Credit rate**: Each completed `ctx.ai` call charges **3× the model's token cost** in runtime credits plus a fixed **0.05 credit** infra surcharge (`$0.0005`).
- **No grace overdraft**: `ctx.ai` requires a positive runtime credit balance (`> 0` and at least the estimated minimum cost of the prompt). Runtime grace overdraft does not cover `ctx.ai` — enqueues fail with HTTP `402` (`FAILED_INSUFFICIENT_CREDITS`) when credits are exhausted, and queued workflows also stop before invoking the model if the balance runs out.
- **Free plan**: `ctx.ai` isn't available, with any model. A workflow still queued when a project moves to Free isn't run: it's marked `FAILED` with reason `integration_requires_paid_plan`, and its callback isn't called.

## Optional Google Search Grounding

- Set `enableGoogleSearch: true` to allow Gemini to use Google Search as a tool while generating the response.
- If omitted, `enableGoogleSearch` defaults to `false`.
- This option is available on `ctx.ai.enqueue`, `ctx.ai.chat`, `ctx.ai.oneShot`, and `ctx.ai.analyze`.

## Optional File Attachments

- Set `fileIds: string[]` to attach uploaded files to the Gemini prompt.
- Each `fileId` must belong to the same project as the workflow.
- Supported attachment types are text files, JSON, XML, images, and PDF.
- `fileIds` entries may be plain strings or objects containing one of:
  `fileId`, `id`, `uploadId`, or `assetId`.
- This option is available on `ctx.ai.enqueue`, `ctx.ai.chat`, `ctx.ai.oneShot`, and `ctx.ai.analyze`.

## Optional Generation Parameters (temperature, topP)

- `temperature`: number (`0.0`–`2.0`, default `0.5`) and `topP`: number (`0.0`–`1.0`, default `0.95`).
- `topK`: deprecated and ignored by the underlying model API (still accepted as an integer `1`–`100` for backwards compatibility with existing sites; omit in new code).
- These options are available on `ctx.ai.enqueue`, `ctx.ai.chat`, `ctx.ai.oneShot`, and `ctx.ai.analyze`.

## Cross-integration recipe (uploads + RBAC + metrics)

```typescript
export async function summarizeUploadedSpec(ctx, { fileId, specId }) {
    if (!fileId || !specId) {
        throw new Error('fileId and specId are required');
    }

    const resource = `specs:${specId}`;

    await ctx.permissions.require({
        subjectId: ctx.user.id,
        action: 'read:spec',
        resource,
        message: 'You do not have access to this spec.'
    });

    const staged = await ctx.storage.getUploadMetadata(fileId);
    if (staged.sizeBytes > 5_000_000) {
        throw new Error('Spec upload exceeds 5 MB limit for summary workflow');
    }

    const queued = await ctx.ai.oneShot({
        prompt:
            'Summarize this specification in 6 bullet points. Include risks and open questions.',
        fileIds: [fileId],
        callbackRoute: 'handlers/ai_callbacks.onSpecSummaryReady',
        callbackPayload: { specId, fileId },
        callbackContext: { source: 'spec_summary' }
    });

    await ctx.metrics.track('ai_spec_summary_enqueued', {
        specId,
        fileId,
        contentType: staged.contentType,
        workflowId: queued.workflowId
    });

    return {
        queued: true,
        workflowId: queued.workflowId,
        fileId
    };
}

export async function onSpecSummaryReady(ctx, params) {
    const { response, usage } = params;
    const { specId, fileId } = params?.callbackPayload ?? {};  // callbackPayload arrives nested, not merged
    if (!specId || !response) {
        throw new Error('Missing specId/response in AI callback');
    }

    await ctx.db.collection('spec_summaries').updateOne(
        { specId },
        {
            $set: {
                summary: response,
                sourceFileId: fileId,
                updatedAt: new Date().toISOString()
            }
        },
        { upsert: true }
    );

    await ctx.metrics.track('ai_spec_summary_completed', {
        specId,
        fileId,
        totalTokenCount: String(usage?.totalTokenCount ?? 0)
    });
}
```

If you need a durable media reference before enqueueing AI work, claim the staged
upload first via `ctx.storage.claimUpload(fileId)` and pass `claimed.id` in
`fileIds`.

## Enqueue response

All methods return quickly after queueing:

```json
{
    "workflowId": "2ecf8d26-...",
    "status": "QUEUED",
    "queuedAt": "2026-04-30T16:03:11.512Z"
}
```

## Callback behavior

When the model call succeeds, runtime invokes your callback route with payload:

```typescript
{
    workflowId: string,
    status: 'COMPLETED',
    type: 'CHAT' | 'ONE_SHOT',
    prompt: string,
    response: string,
    model: string,
    interactionId?: string,     // Stateful interaction ID for multi-turn continuations
    convoId?: string,           // Alias for interactionId
    conversationId?: string,    // Alias for interactionId
    cacheId?: string,           // Alias for interactionId
    previousInteractionId?: string, // Populated if this turn continued a previous interaction
    usage: {
        promptTokenCount?: number,
        cachedTokenCount?: number,
        candidateTokenCount?: number,
        thoughtsTokenCount?: number,
        totalTokenCount?: number
    },
    cost: {
        modelCostUsd: number,
        infraCostUsd: number,
        totalCostUsd: number,
        creditsSpent: number
    },
    callbackPayload?: any,
    callbackContext?: any
}
```

The canonical AI text field is `response`.
Runtime also includes `result` as a compatibility alias with the same value.

### Multi-Turn Conversations & Prompt Caching

To continue a conversation across multiple turns, take the `interactionId` (or `convoId` / `cacheId`) from the callback payload and pass it as `previousInteractionId` (or `convoId` / `cacheId`) in the next `ctx.ai.chat` or `ctx.ai.enqueue` call:

```typescript
export async function onCustomerSupportReply(ctx, params) {
    const { response, interactionId, customerId } = params;

    // Save interactionId to DB to maintain conversation thread
    await ctx.db.collection('conversations').updateOne(
        { customerId },
        {
            $set: { lastInteractionId: interactionId },
            $push: { messages: { role: 'model', text: response } }
        },
        { upsert: true }
    );
}

// Next user message continuation:
export async function handleCustomerFollowUp(ctx, { customerId, followUpMessage }) {
    const convo = await ctx.db.collection('conversations').findOne({ customerId });

    await ctx.ai.chat({
        prompt: followUpMessage,
        previousInteractionId: convo?.lastInteractionId, // Reuses cached context on the server
        callbackRoute: 'handlers/ai_callbacks.onCustomerSupportReply',
        callbackPayload: { customerId }
    });
}
```

`callbackContext` (when provided at enqueue time) is echoed back verbatim for
callback bookkeeping.

**Both `callbackPayload` and `callbackContext` object fields are surfaced to the
top level of `params`.** You can destructure directly —
`const { taskId, attemptId } = params` works. The nested forms
(`params.callbackPayload.taskId`, `params.callbackContext.attemptId`) also work.
Platform-owned keys
(`workflowId`, `status`, `response`, `model`, `usage`, `cost`, etc.) always
take precedence and cannot be overwritten by callback metadata.

**Example Callback handler pattern:**

```typescript
// server/handlers/ai_callbacks.ts (not a real file, just an example)
export async function onStatusDraftReady(ctx: any, params: any) {
    // ✅ AI text is at top-level params.response
    const aiText =
        typeof params?.response === 'string'
            ? params.response
            : (typeof params?.result === 'string' ? params.result : '');

    if (!aiText) {
        throw new Error('AI callback missing response text');
    }

    // ✅ callback metadata fields are spread to top level — both forms work
    const { incidentId } = params;              // ✅ top-level destructure
    // const incidentId = params.callbackPayload?.incidentId;  // also works

    await ctx.db.collection('incidents').updateOne(
        { id: incidentId },
        { $set: { statusDraft: aiText, updatedAt: new Date().toISOString() } },
        { upsert: false }
    );
}
```

This enables chaining. A callback handler can enqueue a follow-up `ctx.ai.*` workflow.

**ctx.user in callback handlers is the platform system identity, not a browser user.**
AI workflow callbacks are invoked by the platform runtime — `ctx.user.isSystem === true`
and `ctx.user.id === 'system'`. Do NOT use `ctx.user.email` to identify the original
user; pass user-specific data in `callbackPayload` or `callbackContext` instead. Do NOT add authentication
guards like `if (!ctx.user) return` — the system identity is always present.

## Retry and failure lifecycle

Workflow statuses:
- `QUEUED`
- `PROCESSING`
- `RETRYING`
- `COMPLETED`
- `FAILED`
- `TIMED_OUT`

A project runs at most 5 workflows at once. The others stay `QUEUED` and start, oldest first, as those end.
Retry attempts are controlled by `maxRetries` (default 2).
Retry scheduling is queue-based with backoff and appears in the dashboard.
A callback that couldn't be reached is retried with the same answer: the model isn't called, and credits aren't charged, again.
A call cut off by a platform restart is retried like a failed attempt, counting toward `maxRetries`; one found more than a day later is marked `FAILED` with reason `interrupted`.

## Validation rules

- `prompt` is required and max 50,000 chars.
- `callbackRoute` is required.
- `workflowType` is required for `ctx.ai.enqueue`; `chat/oneShot/analyze` set it for you.
- `enableGoogleSearch` must be a boolean when provided.
- `thinkingLevel` must be `'LOW'`, `'MEDIUM'`, or `'HIGH'` when provided, and is only allowed on thinking models (rejected on `gemini-3-flash-lite`).
- `temperature` must be between 0.0 and 2.0 when provided (default 0.5).
- `topK` (deprecated, ignored by model) must be an integer between 1 and 100 when provided.
- `topP` must be between 0.0 and 1.0 when provided (default 0.95).
- `fileIds` must be an array of non-empty strings when provided.
- `maxRetries` must be 0..5 when provided.
- `timeoutMs` must be 1000..120000 when provided.

## Dashboard visibility

The dashboard AI Workflows tab surfaces per-project workflow state including:
- queue/processing/retry/failure status
- attempts and failure reason
- token usage and total costs
- callback route and timestamps
- run logs (prompts and answers) are kept for 14 days, then deleted; cost totals remain in the project's credit history

## Anti-patterns

- ❌ Picking `gemini-helium`, `gemini-4-carbon`, or `gemini-4-neon` (or `thinkingLevel: 'HIGH'`) for routine extraction, classification, or batch processing — start with `gemini-3-flash-lite` (the default) unless deep reasoning is genuinely needed.
- ❌ Treating `ctx.ai.*` as synchronous request/response.
- ❌ Returning AI completion data immediately from the enqueue handler.
- ❌ Omitting callback route and expecting polling by default.
- ❌ Adding test-only parser branches that look for deterministic mock text (for example `Mock AI response`) in service handlers.
    Keep handler logic production-oriented; tests should invoke callbacks with explicit payloads when specific content is needed.
- ❌ Hardcoding secrets in prompts (use `ctx.env` and sanitize before prompt construction).
- ❌ Treating `ctx.user` in callback handlers as a real browser user — AI callbacks are invoked by
                            the platform system; `ctx.user.isSystem === true`. Pass user context via `callbackPayload` or `callbackContext`.
