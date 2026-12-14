# 05 · Webhooks & HMAC-SHA256 Signature Verification

> **Prerequisite:** Read `00-auth-and-core.md` first.
> **Setup:** Webhook endpoints are registered and rotated in the **Developer Console** (Enterprise `api*` + 2FA required; max `20` endpoints per account). Signing secrets start with `whsec_` (`48` hex chars) and are shown **once** on creation/rotation. Destination URLs pass strict SSRF validation (public HTTPS only; private/loopback/link-local IPs are blocked).

## 1. Sandbox Test Trigger Endpoint

`POST /api/public/v1/sandbox/webhooks/trigger` · Required scope: `webhooks:manage` · **Requires `ndl_test_*` key** (`ndl_live_` returns `403 SANDBOX_ONLY`).

```json
// Request
{ "endpointId": "1873311642018807999", "event": "link.clicked" }

// 200 OK Response (synchronous single delivery attempt, no retries, does not affect live counters)
{
  "ok": true,
  "data": {
    "id": "1873311642018808123",
    "endpointId": "1873311642018807999",
    "environment": "sandbox",
    "eventType": "link.clicked",
    "status": "delivered",
    "httpStatus": 200,
    "attemptCount": 1,
    "errorSummary": null,
    "createdAt": 1767225600
  }
}
```
- Daily limit: `100` sandbox triggers/day (`429 SANDBOX_LIMIT_EXCEEDED`).

## 2. Event Types & Payload Envelopes

Every delivery POSTs UTF-8 JSON: `{ "id": "<snowflake>", "type": "<event>", "environment": "live|sandbox", "createdAt": <unix>, "data": { ... } }`.

| Event Type | `data` Fields |
| :--- | :--- |
| `link.created` | `linkId`, `slug`, `scope`, `shortUrl`, `destinationUrl`, `createdVia`, `createdAt` |
| `link.clicked` | `linkId`, `slug`, `clickedAt`, `countryCode`, `deviceType`, `osFamily`, `browserFamily`, `referrerHost`, `targetBranch` |
| `link.expired` | `linkId`, `slug`, `expiresAt` |
| `bio.updated` | `handle`, `revision`, `change`, `updatedAt` |

## 3. Incoming Request Headers & Delivery Retries

- `X-Nodly-Event`: Event type (`link.created`, etc.)
- `X-Nodly-Environment`: `live` | `sandbox`
- `X-Nodly-Delivery-Id`: Unique Snowflake ID (use for receiver-side deduplication)
- `X-Nodly-Timestamp`: UTC Unix epoch seconds (reject if `abs(now - ts) > 300` for replay protection)
- `X-Nodly-Signature`: `sha256=` + lowercase hex HMAC-SHA256 of `"{X-Nodly-Timestamp}.{rawRequestBody}"` using `whsec_...`

**Retry & Auto-Disable Policy:** Failed deliveries retry at `+60s`, `+300s`, `+1800s` (`MAX_ATTEMPTS = 4`), then stop as `failed`. Reaching `10` consecutive failures auto-disables the endpoint (`isActive = 0`). Delivery logs retain for `30` days. Return any `2xx` within timeout; verify signature **before** parsing JSON.

## 4. Production Verifiers (PHP · Node.js · Python)

### PHP (`>= 8.2`)
```php
function nodlyVerifyWebhook(string $rawBody, string $timestamp, string $signature, string $secret): bool
{
    if (!ctype_digit($timestamp) || abs(time() - (int) $timestamp) > 300) {
        return false;
    }
    $expected = 'sha256=' . hash_hmac('sha256', $timestamp . '.' . $rawBody, $secret);
    return hash_equals($expected, $signature);
}
```

### Node.js (`node:crypto`)
```js
import { createHmac, timingSafeEqual } from "node:crypto";

export function nodlyVerifyWebhook(rawBody, timestamp, signature, secret) {
  if (!/^\d+$/.test(timestamp) || Math.abs(Date.now() / 1000 - Number(timestamp)) > 300) return false;
  const expected = "sha256=" + createHmac("sha256", secret).update(`${timestamp}.`).update(rawBody).digest("hex");
  const a = Buffer.from(expected), b = Buffer.from(signature ?? "");
  return a.length === b.length && timingSafeEqual(a, b);
}
```

### Python (`>= 3.10`)
```python
import hashlib, hmac, time

def nodly_verify_webhook(raw_body: bytes, timestamp: str, signature: str, secret: str) -> bool:
    if not timestamp.isdigit() or abs(time.time() - int(timestamp)) > 300:
        return False
    digest = hmac.new(secret.encode(), timestamp.encode() + b"." + raw_body, hashlib.sha256).hexdigest()
    return hmac.compare_digest("sha256=" + digest, signature)
```
