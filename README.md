# KiteAlerts

> Webhook alerts for on-chain activity: watch addresses and contracts on Kite Mainnet, and POST a signed-style payload to your endpoint when a matching transaction lands.

![License](https://img.shields.io/badge/license-MIT-blue.svg)
![TypeScript](https://img.shields.io/badge/TypeScript-5.6-3178c6.svg)

## Overview

KiteAlerts watches on-chain transaction activity for a set of user-defined rules and delivers a webhook to your URL whenever a transaction matches. It polls the KiteScan block explorer API on an interval, evaluates each active rule against the latest transactions for the watched address, and POSTs a JSON payload to the rule's webhook with at-least-once retry semantics. It is built for developers who want lightweight, self-hosted notifications for treasury inflows, wallet sends, or contract calls without running their own node.

## Features

- Three match types: `address_receives` (incoming tx), `address_sends` (outgoing tx), and `contract_called` (`to == address` with a method present).
- Optional `min_value_wei` threshold to ignore small-value matches.
- Webhook delivery with bounded retries and exponential backoff (`WEBHOOK_MAX_ATTEMPTS`, `WEBHOOK_BACKOFF_BASE_MS`) and a per-request timeout.
- Per-`(rule_id, tx_hash)` deduplication via a `UNIQUE` constraint, so a single match never fires twice.
- SSRF guard on webhook URLs: rejects non-http(s) schemes, credentialed URLs, `localhost`, private/link-local/reserved IPv4 and IPv6 ranges, and cloud metadata hosts, including after DNS resolution. Redirects are not followed.
- Bearer-token auth on all write routes; write routes fail closed (HTTP 503) when no key is configured.
- A persistent delivery log (status, HTTP code, error, attempt count) queryable per rule.
- React dashboard for creating, toggling, deleting rules and inspecting recent deliveries.

## Tech stack

- **API:** TypeScript, Hono, `@hono/node-server`, better-sqlite3, tsx.
- **Web:** TypeScript, React 19, Vite 6, Tailwind CSS v4, lucide-react.
- **Tooling:** pnpm workspaces (monorepo), `tsc --noEmit` for type-checking.

## Architecture

A pnpm monorepo with two packages:

- `packages/api` — Hono HTTP API for CRUD on rules plus a delivery log, backed by better-sqlite3 (WAL mode). Also runs an in-process polling watcher (`src/lib/watcher.ts`) that queries KiteScan (`src/lib/kitescan.ts`), matches transactions against active rules, and delivers webhooks. The SSRF guard lives in `src/lib/webhook-url.ts` and the write-auth middleware in `src/lib/auth.ts`.
- `packages/web` — Vite + React dashboard that talks to the API. In dev it proxies `/api` to the local API; in a deployed build it reads the API base URL from `VITE_API`.

## Getting started

### Prerequisites

- Node.js 20+ (better-sqlite3 native module; Node 22 types are used in dev).
- pnpm 9 (the repo pins `pnpm@9.12.0` via `packageManager`).

### Installation

```bash
pnpm install
```

### Configuration

The API reads the following environment variables (all optional unless noted):

| Variable | Used by | Purpose / default |
| --- | --- | --- |
| `PORT` | api | HTTP listen port. Default `8788`. |
| `KITEALERTS_DB` | api | Path to the SQLite database file. Defaults to `alerts.db` next to the package. |
| `KITEALERTS_WRITE_API_KEY` | api | Bearer token required for write routes (create/delete/toggle). If unset, write routes return HTTP 503 and only read routes work. |
| `WATCHER_DISABLED` | api | Set to `1` to start the API without the polling watcher. |
| `WATCHER_POLL_MS` | api | Watcher poll interval in ms. Default `30000`. |
| `WEBHOOK_TIMEOUT_MS` | api | Per-delivery request timeout in ms. Default `10000`. |
| `WEBHOOK_MAX_ATTEMPTS` | api | Max delivery attempts before a delivery is abandoned. Default `3`. |
| `WEBHOOK_BACKOFF_BASE_MS` | api | Base backoff for exponential retry (capped at 5 min). Default `30000`. |
| `VITE_API` | web | Base URL of the deployed API. When unset, the dashboard runs in an unconfigured/preview state and surfaces an "API not configured" message. |

Write requests must include `Authorization: Bearer $KITEALERTS_WRITE_API_KEY`. Never commit real secret values.

### Running

```bash
pnpm dev:api   # API on http://localhost:8788
pnpm dev:web   # dashboard on http://localhost:3000 (proxies /api → :8788)
```

Build and type-check both packages:

```bash
pnpm build     # pnpm -r build
pnpm lint      # pnpm -r exec tsc --noEmit
```

## Usage

### Endpoints

| Method | Path | Auth | Description |
| --- | --- | --- | --- |
| `GET` | `/` | — | Service info. |
| `GET` | `/rules` | — | List all rules. |
| `POST` | `/rules` | Bearer | Create a rule. Body: `name`, `match_type`, `address`, `webhook_url`, optional `min_value_wei`. |
| `DELETE` | `/rules/:id` | Bearer | Delete a rule and its deliveries. |
| `POST` | `/rules/:id/toggle` | Bearer | Toggle a rule's active flag. |
| `GET` | `/rules/:id/deliveries` | — | Most recent 50 deliveries for a rule. |

Create a rule:

```bash
curl -X POST http://localhost:8788/rules \
  -H "Authorization: Bearer $KITEALERTS_WRITE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Treasury inbound",
    "match_type": "address_receives",
    "address": "0x0000000000000000000000000000000000000000",
    "min_value_wei": "100000000000000000",
    "webhook_url": "https://example.com/hook"
  }'
```

### Webhook payload

When a rule matches, KiteAlerts POSTs JSON like:

```json
{
  "rule_id": "uuid",
  "rule_name": "Treasury inbound",
  "match_type": "address_receives",
  "address": "0x…",
  "tx": {
    "hash": "0x…",
    "block_number": 123,
    "timestamp": "…",
    "from": "0x…",
    "to": "0x…",
    "value_wei": "100000000000000000",
    "method": null
  },
  "delivered_at": "2026-05-21T…Z"
}
```

A delivery counts as successful when the endpoint returns a 2xx status; otherwise it is retried up to `WEBHOOK_MAX_ATTEMPTS` with exponential backoff.

## Status

MVP / single-node. The rules API, KiteScan polling watcher, webhook delivery with retry and dedup, SSRF guard, write-token auth, and the React dashboard are all implemented and functional. Caveats:

- Storage is local SQLite and the watcher runs in-process, so the API is intended to run as a single persistent node (no horizontal scaling or shared queue).
- The dashboard requires `VITE_API` to point at a reachable API; without it the UI renders in a preview/unconfigured state.
- Multiple delivery channels (Discord, Telegram, email) are not implemented; delivery is generic webhook POST only.

## License

MIT. See [LICENSE](LICENSE).
