# OblationOS REST API Reference

**v2.3.1** — Last updated by Mikkel, sometime around Easter (don't ask me exactly when)

> ⚠️ v1 endpoints are STILL live because Cornerstone Church refused to migrate. See CR-2291. I'm so tired.

---

## Base URL

```
https://api.oblation.church/v2
```

Staging:
```
https://staging-api.oblation.church/v2
```

Do NOT use the staging key in production. Yes this has happened. Yes it was Fatima's fault. No I won't say more.

---

## Authentication

All requests require a Bearer token in the Authorization header.

```
Authorization: Bearer <your_token>
```

Tokens are scoped per-integration. Contact your OblationOS admin to generate one.

### API Key Types

| Type | Prefix | Scope |
|------|--------|-------|
| Church Admin | `obltn_adm_` | Full read/write |
| Platform Integration | `obltn_int_` | Giving endpoints only |
| Read-only Connector | `obltn_ro_` | GET requests only |

Internal note to self: the token validation middleware still has that weird 847ms timeout that Dmitri configured in Q4. DO NOT TOUCH IT. It's tied to the Stripe webhook retry window somehow. JIRA-8827.

---

## Endpoints

### Giving / Donations

#### `POST /giving/transactions`

Record a new giving transaction from an external platform.

**Request Body:**

```json
{
  "donor_id": "string (UUID)",
  "amount_cents": 50000,
  "currency": "USD",
  "fund_code": "TITHE_GEN",
  "platform": "pushpay|breeze|planning_center|custom",
  "external_ref": "string",
  "given_at": "2026-01-12T14:30:00Z",
  "recurring": false,
  "memo": "string (optional)"
}
```

**Response `201`:**

```json
{
  "transaction_id": "txn_a4b8c2d9e1f3",
  "status": "accepted",
  "envelope_number": 4421,
  "tax_year": 2026
}
```

**Notes:**
- `amount_cents` must be > 0. No, negative giving is not a thing. Yes someone tried. #441
- `fund_code` must match a fund configured in your church's OblationOS account
- We round half-up per IRS Publication 526, don't @ me

---

#### `GET /giving/transactions`

Fetch transaction history. Paginated. Default 50 per page, max 200.

**Query Params:**

| Param | Type | Description |
|-------|------|-------------|
| `from` | ISO8601 | Start date filter |
| `to` | ISO8601 | End date filter |
| `fund_code` | string | Filter by fund |
| `donor_id` | UUID | Filter by donor |
| `page` | int | Page number (1-indexed, ja) |
| `per_page` | int | Results per page |

**Response `200`:**

```json
{
  "data": [ ...transactions ],
  "meta": {
    "total": 1842,
    "page": 1,
    "per_page": 50,
    "pages": 37
  }
}
```

---

#### `GET /giving/transactions/:id`

Fetch a single transaction.

Returns `404` if not found. Returns `403` if the transaction belongs to a different church org. Yes we check. No you cannot see other churches' data. God sees it though. (idk why I wrote that, leaving it)

---

#### `POST /giving/transactions/:id/void`

Void a transaction. This is irreversible. We log the requesting token, timestamp, and IP.

Note: voiding does NOT auto-generate a corrected tax receipt. You have to do that separately via `/statements`. Oui, je sais, c'est chiant.

---

### Donors

#### `GET /donors`

List donors for the authenticated church org.

**Query Params:** `q` (name search), `email`, `page`, `per_page`

#### `GET /donors/:id`

Fetch donor profile including giving summary.

**Response `200`:**

```json
{
  "donor_id": "uuid",
  "display_name": "Johannes van der Berg",
  "email": "j.vandenberg@example.com",
  "household_id": "uuid or null",
  "giving_ytd_cents": 350000,
  "giving_total_cents": 1420000,
  "first_gift_at": "2021-03-14T00:00:00Z",
  "tags": ["tithe", "building_fund_pledge"]
}
```

#### `POST /donors`

Create a donor. If a donor with the same email already exists, returns `409` with the existing `donor_id`. DO NOT create duplicates. Our deduplication is not magic, it's just email matching. Household merging is manual. TODO: ask Dmitri about fuzzy name matching, blocked since March 14.

#### `PATCH /donors/:id`

Update donor fields. Partial updates supported. Cannot update `donor_id` or `first_gift_at` via API.

---

### Funds

#### `GET /funds`

Returns all configured funds for the church org.

```json
{
  "data": [
    {
      "fund_code": "TITHE_GEN",
      "name": "General Tithe",
      "active": true,
      "tax_deductible": true,
      "gl_account": "4000-100"
    }
  ]
}
```

#### `POST /funds`

Create a new fund. Requires `obltn_adm_` scoped token.

`fund_code` must be unique per org, alphanumeric + underscore only, max 32 chars. We enforce this with a regex I wrote at midnight so 보장할 수 없어요, but it's probably fine.

---

### Statements / Tax Receipts

#### `POST /statements/annual`

Generate an annual giving statement for a donor.

```json
{
  "donor_id": "uuid",
  "tax_year": 2025,
  "delivery": "email|pdf_url|both"
}
```

Takes a few seconds. Async. Returns a `job_id`. Poll `/jobs/:id` for status.

We use the 26 CFR § 1.170A-13 format. Kinda. Mostly. There's a known issue with in-kind donations over $500 — see CR-2291. Still open. 세상에.

#### `GET /statements`

List generated statements. Filter by `donor_id`, `tax_year`, `status`.

---

### Webhooks

#### `POST /webhooks`

Register a webhook endpoint to receive real-time giving events.

```json
{
  "url": "https://your-platform.example.com/oblation/hook",
  "events": ["transaction.created", "transaction.voided", "donor.created"],
  "secret": "your_signing_secret"
}
```

We sign payloads with HMAC-SHA256. Verify the `X-Oblation-Signature` header. If you don't verify this you're going to have a bad time and honestly it's on you.

Retry policy: 3 attempts, exponential backoff, 24h window. After that we give up. Like Elijah under the juniper tree. (it's a church app, I'm allowed to do this)

#### `GET /webhooks`

List registered webhooks for your integration.

#### `DELETE /webhooks/:id`

Remove a webhook.

---

### Jobs (Async Operations)

#### `GET /jobs/:id`

Poll for async job status.

```json
{
  "job_id": "job_f9e3a1b2",
  "status": "pending|running|complete|failed",
  "result_url": "https://api.oblation.church/v2/...",
  "error": null
}
```

Jobs expire after 72 hours. Don't store job IDs in your DB forever.

---

## Error Codes

| Code | Meaning |
|------|---------|
| `400` | Bad request — check your JSON |
| `401` | Missing or invalid token |
| `403` | Token doesn't have permission for this action |
| `404` | Resource not found |
| `409` | Conflict (duplicate resource) |
| `422` | Validation error — response body has `errors` array |
| `429` | Rate limited. 300 req/min per token. 그냥 느리게 하세요. |
| `500` | Our fault. Sorry. We get paged. |
| `503` | Maintenance window. Usually Tuesdays 3–4am UTC. |

---

## Rate Limiting

300 requests per minute per API token. Headers:

```
X-RateLimit-Limit: 300
X-RateLimit-Remaining: 247
X-RateLimit-Reset: 1716163200
```

If you're hitting rate limits during a large data import, use the `/giving/transactions/bulk` endpoint instead. It's not documented here yet because I haven't written it yet. It exists though. Email support.

---

## Connector-Specific Notes

### Planning Center Online

Use the `planning_center` platform value. Map PCO person IDs to `external_ref`. Don't map them to `donor_id`, that field is ours. I've seen people do this. Stop.

### Breeze ChMS

Breeze sends amounts in dollars (float), not cents. Multiply by 100 and round. Yes I know. Nehéz élet.

### Pushpay

Pushpay webhooks deliver their own signature scheme. The OblationOS Pushpay connector handles this in middleware — you don't need to re-verify if you're going through our connector layer.

### Custom Integrations

Set `platform: "custom"` and use `external_ref` to track your source system's IDs. We don't validate `external_ref` format — it's your problem.

---

## Changelog

### v2.3.1 (2026-04-??)
- Fixed statement generation for donors with no transactions in requested year (returned 500, now returns a proper empty statement, sorry)
- Added `household_id` to donor responses
- `GET /funds` now returns `gl_account` field

### v2.3.0 (2026-02-18)
- Bulk transaction import endpoint (undocumented, ask us)
- Webhook retry window extended to 24h

### v2.2.x (2025)
- Bunch of stuff. Check the internal changelog. I don't maintain both.

### v1 (deprecated, still running, don't use)
- Don't use v1. Please. CR-2291.

---

*Questions: api-support@oblation.church. Response time: best effort, usually same day, never on Sundays (obviously).*