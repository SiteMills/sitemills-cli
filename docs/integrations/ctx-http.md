# ctx.httpClient - External HTTP API (Sandbox Safe)

`ctx.httpClient` is the only supported way to make outbound HTTP calls from backend handlers.

Security guarantees:
- Local/internal destinations are blocked (localhost, loopback, private RFC1918 ranges, link-local, etc.)
- Non-http(s) protocols are rejected
- Redirects are not auto-followed (`redirect: manual`)
- Direct imports of Node network modules (`http`, `https`, `net`, `dns`, `http2`, `tls`, `dgram`, `undici`) are blocked

## Methods

```typescript
await ctx.httpClient.request({
    method: 'POST',
    url: 'https://api.example.com/v1/items',
    headers: { Authorization: 'Bearer ...' },
    body: { name: 'Sample' },
    timeoutMs: 10000,
    query: { preview: true }
});

await ctx.httpClient.get('https://api.example.com/v1/items');
await ctx.httpClient.post('https://api.example.com/v1/items', {
    headers: { Authorization: 'Bearer ...' },
    body: { name: 'Sample' }
});
await ctx.httpClient.put('https://api.example.com/v1/items/123', { body: { enabled: false } });
await ctx.httpClient.patch('https://api.example.com/v1/items/123', { body: { enabled: true } });
await ctx.httpClient.delete('https://api.example.com/v1/items/123');
```

## Response Shape

All methods return:

```typescript
{
  status: number,
  ok: boolean,
  url: string,
  redirected: boolean,
  headers: Record<string, string>,
  body: any,
  bodyEncoding?: 'base64' // set when the request asked for responseType: 'base64'
}
```

Notes:
- If response `content-type` is JSON, `body` is parsed JSON.
- Otherwise, `body` is returned as text.
- Keep a text or JSON response under 16 MiB; a larger one may be refused with an error. Ask for less at a time: one page of results, or a part of the file with a `Range` header.
- Send and read large files a few at a time. While a site's requests (its visitors' and jobs' together, its rooms' on their own) hold more than 64 MiB, the next large ones may wait for the others to finish, and a request body that doesn't fit may be refused before anything is sent.
- A site can look up 32 different host names at once (its visitors' and jobs' requests together, its rooms' on their own). Requests to more host names wait, at most their `timeoutMs`, and then fail before anything is sent. Requests to one host count once, so this matters only to code that reads many different sites at the same time.
- Don't send an `Accept-Encoding` header with `zstd`: such a response may be refused. Without the header, compressed responses are unpacked for you.
- With `responseType: 'base64'`, `body` is the response's bytes as a base64 string, for binary files (an image, a model file). At most 16 MiB; a larger response is an error. Send a `Range` header (`'bytes=0-1023'`) to read part of a file: the response is `206` with just those bytes.

### A binary file, or part of one

```typescript
const head = await ctx.httpClient.get('https://example.com/files/model.glb', {
  headers: { Range: 'bytes=0-19' },
  responseType: 'base64'
});
// head.status === 206, head.bodyEncoding === 'base64', head.body is the first 20 bytes as base64
```

## Additional Examples

### Authenticated GET with query params

```typescript
const token = await ctx.env.get('CRM_API_TOKEN');

const contacts = await ctx.httpClient.get('https://api.example.com/v2/contacts', {
  headers: { Authorization: `Bearer ${token}` },
  query: { page: 1, pageSize: 50 },
  timeoutMs: 8000
});

if (!contacts.ok) {
  throw new Error(`Contacts fetch failed: status=${contacts.status}`);
}
```

### Upstream error passthrough with safe logging

```typescript
export async function syncPartnerStatus(ctx, { partnerId }) {
  const apiKey = await ctx.env.get('PARTNER_API_KEY');
  const result = await ctx.httpClient.request({
    method: 'PATCH',
    url: `https://partner.example.com/v1/partners/${partnerId}`,
    headers: {
      Authorization: `Bearer ${apiKey}`,
      'Content-Type': 'application/json'
    },
    body: { status: 'ACTIVE' },
    timeoutMs: 10000
  });

  if (!result.ok) {
    await ctx.logs.warn('partner_sync_failed', {
      partnerId,
      status: result.status,
      responseType: typeof result.body
    });
    throw new Error(`Partner sync failed with status ${result.status}`);
  }

  return { synced: true, partnerId };
}
```

## Best Practices

- Keep outbound calls in backend handlers only.
- Keep timeouts explicit for slow/critical integrations.
- Read API tokens from `ctx.env` (never hardcode secrets).
- Check `result.ok` and throw explicit errors on non-2xx responses.
- Let `ctx.httpClient` compute `Content-Length` and `Host` automatically; do not pass hop-by-hop headers manually.
- Use regex or string manipulation for URL parsing (global `new URL()` is not polyfilled in the sandbox).

## Do Not Do This

- `import http from 'http'`
- `import https from 'https'`
- `require('net')`, `require('dns')`, `require('undici')`
- Passing hop-by-hop headers: `headers: { 'Content-Length': '...', 'Host': '...', 'Connection': '...' }` (rejected by sandbox policy).
- Calling `new URL(...)` in backend handlers.

