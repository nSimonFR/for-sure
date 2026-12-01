# SPEC — for-sure

This is the authoritative specification for **for-sure** as it must behave on
the wire. It describes the contract: what the service does, what HTTP it
exposes, and what external systems it depends on. The current implementation
language, source layout, and internal architecture are **not** part of the
contract; see the appendix for pointers into the current codebase.

Treat any disagreement between this document and the source as a bug — first
in this document, then in the source. Known implementation deviations from
the contract are surfaced inline and tagged "Known current-implementation
bug".

---

## 1. Purpose

`for-sure` synchronises French neobank-style meal-voucher data sources
(currently **Swile** and **Sumeria**, plus a **DVF** property valuation) into [Sure](https://sure.am/) (a
self-hosted Maybe Finance fork) by exposing the **Lunchflow connector
protocol** over HTTP: accounts, transactions, and balances are fetched by
Sure from for-sure, which fronts the upstream provider APIs.

---

## 2. Surface area — HTTP API

The service exposes a plain HTTP endpoint at `${HOST}:${PORT}` (default
`127.0.0.1:8340`).

### 2.1 Routing rules

- **Method**: only `GET` is accepted. Anything else returns
  `404 {"error":"Not found"}`.
- **Path prefix**: all routes are mounted under `/api/v1`. Any other path
  returns `404 {"error":"Not found"}`.
- The `:accountId` segment is URL-decoded so a colon in the prefix
  (`swile:...`, `sumeria:...`) survives URL encoding by clients.

### 2.2 Endpoints

| Method | Path                                       | Success status | Body shape (success)                  |
| ------ | ------------------------------------------ | -------------- | ------------------------------------- |
| GET    | `/api/v1/accounts`                         | 200            | `{ "accounts": [Account, ...] }`      |
| GET    | `/api/v1/accounts/:accountId/transactions` | 200            | `{ "transactions": [Transaction, ...] }` |
| GET    | `/api/v1/accounts/:accountId/balance`      | 200            | `{ "balance": Balance }`              |
| GET    | `/api/v1/accounts/:accountId/holdings`     | 501            | `{ "error": "Holdings not supported for <provider>" }` |

Holdings always returns `501` for both providers. It is not implemented; Sure
may probe it, and the service must answer with the documented 501 body.

### 2.3 Authentication

- If `FOR_SURE_API_KEY_FILE` resolves to a non-empty (trimmed) key, every
  request must carry header `x-api-key: <key>`. Mismatched or missing key →
  `401 {"error":"Unauthorized"}`.
- If `FOR_SURE_API_KEY_FILE` is empty / unset / resolves to empty after trim,
  authentication is disabled and any caller can hit the API. This is the
  default for local-only `127.0.0.1` binding.
- The key file is read at startup; callers cannot expect runtime edits to
  take effect without a service restart.

### 2.4 Response shapes

All response bodies are JSON. Field names and wrapping objects are stable
contract surface — clients (Sure) parse them by name.

```jsonc
// GET /api/v1/accounts
{
  "accounts": [
    { "id": "swile:<uuid>",        "name": "string", "balance": <number>, "currency": "EUR" },
    { "id": "sumeria:<emitterId>", "name": "string", "balance": <number>, "currency": "EUR" }
  ]
}

// GET /api/v1/accounts/:accountId/transactions
{
  "transactions": [
    {
      "id":        "string",
      "merchant":  "string",
      "date":      "ISO-8601-ish string from upstream",
      "amount":    <number>,   // signed major-unit; negative = debit
      "currency":  "EUR",
      "isPending": <boolean>
    }
  ]
}

// GET /api/v1/accounts/:accountId/balance
{
  "balance": { "amount": <number>, "currency": "EUR" }
}

// GET /api/v1/accounts/:accountId/holdings   (always 501)
{ "error": "Holdings not supported for <provider>" }
```

### 2.5 Error shape

- Any unmatched route or method → `404 {"error":"Not found"}`.
- An account-id that doesn't match a known provider prefix → `404
  {"error":"Not found"}` (or similar 404 body). Same for a balance /
  transaction lookup against a known prefix but no matching account at the
  upstream.
- Any unexpected error during request handling → `500 {"error":"Internal
  server error"}`, with the real cause logged to stdout.
- `GET /accounts` drops a provider whose upstream fails and logs why; it
  returns `500` only when every provider fails. Sure keeps a linked account
  that is missing from the list.
- Holdings explicitly returns `501` — this is the only non-200/non-404/non-500
  status the server emits in normal operation.

> **Known current-implementation bug.** The 404 contract is not currently
> honored for account-not-found / unknown-prefix cases — observed behavior is
> `500`. The contract is still `404`; see implementation pointers for the fix
> site.

### 2.6 Logging

The service writes single-line JSON to stdout per request:
```json
{"ts":"2026-05-11T...","level":"info","msg":"request","method":"GET","path":"/api/v1/accounts","status":200,"ms":42}
```
Errors carry `{"level":"error","msg":"request failed",...,"error":"<message>"}`.
There is no separate log file; the supervisor (systemd) captures stdout.

### 2.7 Merchant name normalisation

`merchant` is normalised by the router before it leaves `/transactions`, for
every provider. Each handler decides *which* upstream string is the merchant
(domain knowledge); the router decides what that string *looks like*.

This exists because the downstream consumer derives merchant identity from the
name we send — Sure computes
`provider_merchant_id = "lunchflow_merchant_" + md5(merchant.downcase)` and
looks the merchant up by it. Two payloads differing only by a store number or a
legal-form prefix therefore become two merchants, and history fragments.

Applied, in order (see `packages/lunchflow/src/normalize.ts`):

| Rule | Example |
|---|---|
| trailing quantity marker | `Top 100 US Tech Stocks * 4.94053113` → `Top 100 US Tech Stocks` |
| trailing date | `Uber 17/01` → `Uber` |
| trailing store/branch number | `Franprix 5260` → `Franprix` |
| leading legal form | `Sas Keralan` → `Keralan` |
| whitespace collapse | `  Camion   Qui  Fume ` → `Camion Qui Fume` |

Every rule **fails closed**: if the result would be blank, shorter than three
characters, or left without a word of three or more letters, the previous value
is kept. A wrong normalisation silently merges unrelated merchants, which is
worse than leaving a duplicate — hence `Le 34` and `Le 138` survive intact.

Deliberately **not** normalised:

- **Case.** Sure lowercases before hashing, so case variants already collapse;
  changing case would only churn ids.
- **Payment-processor prefixes** (`Sum Up *`, `Shotgun*`, `Discord*`). Distinct
  businesses share a processor — `Sum Up *Ay Simo` and `Sum Up *Chick N House`
  are two different restaurants.
- **`Cashback ` prefix.** Cashback is a distinct money flow from a purchase at
  the same brand.
- **Abbreviations** (`Crf Mkt` → `Carrefour Market`). Not derivable; it needs a
  hand-maintained dictionary, which is out of scope here.

> **Changing these rules re-keys merchants downstream.** Because the id is a
> hash of the name, altering the output creates a *new* merchant in Sure while
> the old one keeps its history. Any change to this module must be paired with a
> one-off merge on the consumer side.

---

## 3. Account ID conventions

Sure sees one for-sure endpoint but pulls from several upstream providers; the
discriminator visible to Sure is the **prefix on each Lunchflow account id**.

| Prefix     | Source object                                   | Example                                       |
| ---------- | ----------------------------------------------- | --------------------------------------------- |
| `swile:`   | Swile wallet UUID                               | `swile:6f2a8c1e-3b4d-4f5a-9b1c-2e8f7a6c5d3b`  |
| `sumeria:` | Sumeria account `emitter_id` (NOT `account_id`) | `sumeria:em_abc123...`                        |
| `dvf:`     | The configured property (always `property`)     | `dvf:property`                                |

Wire contract:

1. `GET /accounts` returns the union of all upstream accounts, each id
   carrying the provider prefix.
2. `GET /accounts/:accountId/{transactions,balance,holdings}` selects the
   upstream provider from the id prefix; the segment after the prefix is the
   upstream-native account identifier.
3. Unknown prefix → `404` (subject to the "Known current-implementation bug"
   noted in §2.5).

Sure echoes the prefixed id verbatim and does not parse the suffix.

---

## 4. Providers

### 4.1 Swile

**Auth flow.** OAuth 2.0 Resource Owner Password Credentials grant against
`https://directory.swile.co/oauth/token`, with a hardcoded public `client_id`
extracted from the Swile web app. Setup (`--setup swile`) prompts for email
+ password, performs the password grant, and if the response carries
`error: "missing_authentication_code"` it prompts for the email OTP and
retries with `authentication_code`.

**Token storage.** `${SWILE_TOKEN_FILE}` or
`${FOR_SURE_DATA_DIR}/swile-tokens.json` (default
`/var/lib/for-sure/swile-tokens.json`). Mode `0600`. JSON shape:
```jsonc
{
  "access_token":  "string",
  "refresh_token": "string",
  "expires_at":    <unix_seconds>
}
```
Writes are atomic (write to `<file>.tmp`, then `rename`).

**Refresh semantics.**
- Proactive: if `expires_at - now < 60s`, refresh via
  `grant_type=refresh_token` before issuing the upstream call.
- Reactive: on a 401 from the upstream API, refresh once and retry the
  original request a single time.
- Concurrent in-flight requests must not trigger more than one refresh per
  expiry event.

**Upstream API.** `https://neobank-api.swile.co/api`
- `GET /v0/wallets` → `{ wallets: SwileWallet[] }` — used for accounts + balance
- `GET /v3/user/operations?per=999999` → `{ items: SwileOperation[] }` — used for transactions

**Mapping → Lunchflow.**
- **Accounts.** Filter to `type === "meal_voucher" && is_activated &&
  !archived_at`, then emit
  `{ id: wallet.id, name: SWILE_ACCOUNT_NAME ?? wallet.label,
     balance: wallet.balance.value, currency: wallet.balance.currency.iso_3 }`.
  Swile wallet balances are already in major-unit float (no `/100`).
- **Transactions.** Keep operations that have at least one constituent
  transaction whose `wallet.uuid === accountId` and whose `status` is one of
  `CAPTURED`, `VALIDATED`, `REFUNDED`, then emit
  `{ id: op.id, merchant: op.name, date: op.date,
     amount: op.amount.value / 100, currency: op.amount.currency.iso_3,
     isPending: false }`. Swile transaction amounts are in **minor units**
  (cents), so divide by 100. Transactions are always emitted as settled
  (`isPending: false`).
- **Balance.** Look up `wallets.find(w => w.id === accountId)`. Not found →
  404 (see §2.5).
- **Holdings.** Unsupported →
  `{ status: 501, body: { error: "Holdings not supported for Swile" } }`.

### 4.2 Sumeria

**Auth flow.** No OAuth. Sumeria is treated as opaque static session headers
captured **out-of-band** from the iOS app via an mitmproxy service
("sumeria-mitm") that lives outside this repo. Setup (`--setup sumeria`)
prompts for the three header values and writes the token file, but in
production the file is normally written by the external `sumeria-mitm`
service when the user opens the Sumeria iOS app through the RPi5 exit node.

**Token storage.** `${SUMERIA_TOKEN_FILE}` or
`${FOR_SURE_DATA_DIR}/sumeria-tokens.json`. The production deployment points
this at `/var/lib/sumeria-mitm/tokens.json` (written by the external
service). JSON shape:
```jsonc
{
  "auth_token":   "32-hex string, static device credential",
  "public_token": "static device identifier",
  "access_token": "long-lived session token (base64-ish)"
}
```

**Refresh semantics.** **There is none.** Tokens expire (~3h in practice)
and are refreshed externally. On a 401 from the upstream API the service
must:
1. Surface the failure as `500` to the caller.
2. Send a Telegram alert only if the token file was written less than 20 minutes
   ago (a fresh capture, i.e. the sync that follows a token refresh still
   fails), and only once per token file. An older token is just the ~3h expiry
   that scheduled Sure syncs hit all day: no alert.

If the token file is missing entirely, an analogous Telegram alert fires
before the read failure propagates.

**Upstream API.** `https://api.lydia-app.com` (Sumeria is the rebranded
Lydia banking app).
- `GET /accounts` → `{ items: SumeriaAccount[] }` — used for accounts + balance
- `POST /history/_search` with an Elasticsearch-style body filtering by
  `emitter.id` / `receiver.id` and excluding `selfPayment`,
  `aispis_transaction`, and `purpose:"savings:roundings"`. Used for
  transactions.

  The endpoint pages: `size` caps one page, `from` is a true offset, and the
  response carries an exact `total` alongside `items`. The connector **walks
  every page** (`size: 999`) and returns the full history — an account with
  2,160 transactions costs three requests, not one truncated at 999.

  Paging stops at the first of: a short page, a page contributing no new ids,
  reaching `total`, or a 50-page ceiling. Ids are de-duplicated, because a
  transaction arriving mid-walk shifts the `createdAt desc` window and can
  repeat a row across pages. `total` is treated as advisory — a response
  without it still terminates on the short page.

  This matters beyond completeness: the consumer can only correct a stored
  transaction whose id the connector still returns, so anything never paged in
  is not merely missing but permanently uncorrectable.

The service spoofs the iOS LYDIA client by setting all upstream-required
headers on every request: `auth_token`, `public_token`, `access-token`,
`Authorization: Bearer <access_token>`, plus `user-agent`, `app_version`,
`phone_os`, `x-app-source`.

**Mapping → Lunchflow.**
- **Accounts.**
  `{ id: account.emitter_id, name: account.display_name,
     balance: parseFloat(account.balance), currency: account.currency || "EUR" }`.
  Sumeria returns `balance` as a string; convert to number. **`emitter_id`
  is the account identity used everywhere downstream** — never `account_id`.
- **Transactions.**
  `{ id: tx.id, merchant: tx.title, date: tx.created_at,
     amount: tx.amount, currency: "EUR",
     isPending: !(status ∈ {settled, done, completed}) }`.
  Sumeria amounts are already signed major-unit floats; **no `/100`**.
- **Balance.** Look up `accounts.find(a => a.emitter_id === accountId)`.
  Not found → 404 (see §2.5).
- **Holdings.** Unsupported →
  `{ status: 501, body: { error: "Holdings not supported for Sumeria" } }`.

### 4.3 DVF (property valuation)

Values one French apartment from the public DVF sales register, so Sure can
track it like a bank balance. Enabled only when `DVF_PROPERTY_FILE` is set;
otherwise it contributes no account.

**Config file.** JSON, read on every request:
`{ "name"?: string, "address": string, "surface": m², "rooms"?: number, "radius"?: m (default 500), "communes"?: INSEE codes, "adjust"?: number }`.
`adjust` multiplies the value (not the reported €/m²) to calibrate for what DVF
can't see — floor, condition — against an external estimate.
It holds a home address: deploy it as a secret, never in the Nix store.

**Upstream.** No auth.
- `https://data.geopf.fr/geocodage/search` — address → lat/lon + INSEE code.
- `https://data.geopf.fr/geocodage/reverse` — the commune at the 4 compass
  points of twice the radius, so a circle crossing an arrondissement boundary
  reads the neighbouring files too (skipped when `communes` is given).
- `https://files.data.gouv.fr/geo-dvf/latest/csv/{year}/communes/{dep}/{insee}.csv`
  for the current year and the 3 before; `404` = not published, empty.

**Estimate.** A comparable is a `Vente` mutation containing exactly one
`Appartement` (plus only `Dépendance` or untyped parcel rows), with a price,
a built surface and coordinates, and — if `rooms` is set — within ±1 room.
A sale's surface is its Carrez area when the deed gives a plausible one
(within ±40 % of the built surface), else `surface_reelle_bati`; the config's
`surface` is Carrez too. Each comparable's €/m² is indexed to the newest six
months by a quarterly median over every sale fetched (whole communes).
The window ends at the newest sale in the data (DVF lags ~6 months). Tiers,
first with ≥ 15 comparables wins: radius × 12 months, radius × 24 months,
2 × radius × 24 months; none → `500`. Value = median(price / surface) × surface,
rounded to the nearest 1 000 €. Cached 24 h in memory.

- **Accounts.** `[{ id: "property", name, balance: <last estimate or 0>, currency: "EUR" }]`.
  Never calls upstream, and a config error yields `[]`, so DVF can't hide the
  other providers' accounts. Sure reads the balance from `/balance` only.
- **Balance.** `{ amount: <estimate>, currency: "EUR" }`.
- **Transactions.** Always `[]`.
- **Holdings.** `501`.

---

## 5. Boundaries

### 5.1 Upstream dependencies (for-sure calls these)

| System          | Endpoint base                       | Auth mechanism                              | Failure surfacing                              |
| --------------- | ----------------------------------- | ------------------------------------------- | ---------------------------------------------- |
| Swile           | `https://neobank-api.swile.co/api`  | OAuth 2.0 password grant (+ optional OTP)   | 401 → refresh+retry once, else `500`           |
| Swile OAuth     | `https://directory.swile.co/oauth`  | password / refresh_token grants             | Refresh failure → `500`                        |
| Sumeria (Lydia) | `https://api.lydia-app.com`         | Static session headers (no refresh)         | 401 → `500` (+ alert if token < 20 min old)    |
| Telegram Bot    | `https://api.telegram.org`          | Bot token + chat id                         | Alert path is no-op if either config is unset  |
| `sumeria-mitm`  | (file producer, no network call)    | Writes Sumeria token file out-of-band       | Missing file → Telegram alert + `500`          |

### 5.2 Downstream consumer (calls for-sure)

- **Sure (Maybe Finance fork)** consumes the Lunchflow connector protocol
  documented in §2. Sure is configured with one Lunchflow integration
  pointing at `http://${HOST}:${PORT}/api/v1`. All exposed accounts
  (currently 1 Swile + 3–5 Sumeria, depending on user) appear under that
  single source.

### 5.3 Deployment contract — environment variables

| Variable                  | Default                                    | Purpose                                                                          |
| ------------------------- | ------------------------------------------ | -------------------------------------------------------------------------------- |
| `PORT`                    | `8340`                                     | TCP port to bind                                                                 |
| `HOST`                    | `127.0.0.1`                                | Bind address                                                                     |
| `FOR_SURE_DATA_DIR`       | `/var/lib/for-sure`                        | Base directory for default token file paths                                      |
| `FOR_SURE_API_KEY_FILE`   | unset (auth disabled)                      | Path to API key file. If relative, resolved against `$CREDENTIALS_DIRECTORY`     |
| `CREDENTIALS_DIRECTORY`   | unset                                      | systemd credentials base dir (read only for API-key path resolution)             |
| `SWILE_TOKEN_FILE`        | `${FOR_SURE_DATA_DIR}/swile-tokens.json`   | Swile OAuth token file (read/write by service)                                   |
| `SWILE_ACCOUNT_NAME`      | unset                                      | Override Swile wallet label in `name` field of `/accounts` response              |
| `SUMERIA_TOKEN_FILE`      | `${FOR_SURE_DATA_DIR}/sumeria-tokens.json` | Sumeria session-headers file (read-only by service in production)                |
| `DVF_PROPERTY_FILE`       | unset (DVF disabled)                       | Property JSON for the DVF valuation (§4.3)                                       |
| `TELEGRAM_BOT_TOKEN_FILE` | unset (alerts disabled)                    | Path to file containing the Telegram bot token                                   |
| `TELEGRAM_CHAT_ID`        | unset (alerts disabled)                    | Chat ID for token-expiry alerts                                                  |

If `TELEGRAM_BOT_TOKEN_FILE` or `TELEGRAM_CHAT_ID` is unset, the Telegram
alert path is a silent no-op. Both must be present for alerts to fire.

### 5.4 Deployment contract — CLI entrypoints

- `<service-bin>` (no args) — start the HTTP server.
- `<service-bin> --setup swile` — interactive setup writing the Swile token
  file (email + password + optional OTP grant).
- `<service-bin> --setup sumeria` — interactive setup writing the Sumeria
  token file. In production the file is normally provisioned externally
  instead.

### 5.5 Deployment contract — on-disk layout (production)

```
/var/lib/for-sure/                          0700 for-sure:for-sure
  swile-tokens.json                         rw by service (atomic rename)
/var/lib/sumeria-mitm/tokens.json           written by external sumeria-mitm service, read by for-sure
/run/agenix/for-sure-api-key                read by service via FOR_SURE_API_KEY_FILE
/run/agenix/telegram-bot-token              read by service via TELEGRAM_BOT_TOKEN_FILE
```

The specific agenix paths are deployment policy, not enforced by the
service — only that files at the configured paths exist and are readable by
the service user.

### 5.6 NixOS module (`services.for-sure`)

The shipped NixOS module exposes:

- `enable`
- `port` (default `8340`)
- `host` (default `127.0.0.1`)
- `dataDir` (default `/var/lib/for-sure`, tmpfiles-managed at `0700 for-sure:for-sure`)
- `apiKeyFile` (required string; path to API key file)
- `swile.accountName` (nullable string)
- `sumeria.tokenFile` (nullable string; points at the externally-written file)
- `dvf.propertyFile` (nullable string; the §4.3 property JSON)
- `telegram.botTokenFile` (nullable string)
- `telegram.chatId` (nullable string)

The module creates a `for-sure` system user/group, makes `dataDir` writable,
and runs the service with `Restart = on-failure`, `RestartSec = 10`, and the
env variables above. It does **not** declare the API-key or Telegram-token
files as systemd credentials — they are referenced by absolute path.

---

## 6. Failure modes

### 6.1 Server-level

- **Auth header mismatch** (when API key is configured) → `401 Unauthorized`.
- **Unknown route or non-GET method** → `404 Not found`.
- **Unexpected handler error** → `500 Internal server error`, with the cause
  logged as JSON. Callers must not depend on body-level error codes beyond
  the HTTP status.

### 6.2 Swile

- **401 from upstream** → one automatic refresh + retry. If refresh
  succeeds, the request continues transparently. If refresh fails, the
  refresh error propagates as `500`.
- **Refresh failure** (e.g. revoked refresh token) → surfaced as `500`. No
  Telegram alert (only Sumeria has the alert path). Setup must be re-run.
- **Missing token file** → `500`. No alert. Setup must be re-run.

### 6.3 Sumeria

- **Missing token file** → Telegram alert ("token file missing") before the
  underlying file-not-found surfaces as `500`.
- **401 from upstream** → request becomes `500`. Telegram alert only for a token
  file younger than 20 minutes, once per file (see §5). The service does not
  attempt to refresh; the user must re-run the iOS app through the RPi5 exit node so the external
  `sumeria-mitm` service rewrites the token file.
- **Other non-2xx** from upstream → `500`.

### 6.4 Account-not-found

For both providers, a balance/transactions lookup that doesn't find a
matching account at the upstream is contractually `404` (see §2.5 for the
current implementation bug surfacing it as `500`).

---

## 7. Non-goals / out of scope

- **Holdings / investments.** Both providers return 501. Sure may probe the
  endpoint; do not implement it unless an upstream signal exists.
- **POST / PUT / DELETE.** The service is read-only. Any state changes to
  Swile/Sumeria are explicitly out of scope.
- **Sumeria OAuth or self-refresh.** Token capture lives in the external
  `sumeria-mitm` service, not here.
- **Multi-tenant operation.** One deployment = one Swile account + one
  Sumeria account. There is no per-request user / org context.
- **CSV import path.** One-shot historical CSV import helpers may live
  alongside the service but neither call nor are called by it.
- **TLS.** The server is plain HTTP. Reverse proxies (e.g. Tailscale Serve,
  nginx) are expected to provide TLS termination if needed.

---

## 8. Invariants

These must remain true. Changes that violate them are breaking for Sure.

1. **Account-id prefix is the routing key visible on the wire.** Every
   account id returned by `GET /api/v1/accounts` starts with `swile:` or
   `sumeria:`, and the same prefix determines which upstream provider serves
   subsequent `transactions` / `balance` / `holdings` calls. Sure echoes the
   id verbatim.
2. **Prefix segment is opaque to Sure.** The substring after `swile:` is a
   Swile wallet UUID; after `sumeria:` is a Sumeria `emitter_id` (NOT
   `account_id`). Both are upstream-stable identifiers — Sure does not
   parse them.
3. **Only `GET` under `/api/v1/`.** Adding new methods or moving the prefix
   is a breaking change.
4. **JSON wrapping shape is stable.** `{ accounts: [...] }`,
   `{ transactions: [...] }`, `{ balance: {...} }`. Do not flatten to a
   bare array.
5. **Currency precision.** Lunchflow amounts are signed major-unit numbers
   (negative = debit). Swile divides operation amounts by 100; Sumeria does
   not (its API already gives major-unit floats). New providers must
   convert to the same convention.
6. **Token-file writes are atomic.** Use `<file>.tmp` + `rename`. Never
   write the destination path directly.
7. **Swile `client_id` is public, not a secret.** It identifies the Swile
   web app, not the user. Do not move it to a secret store.
8. **API-key auth is opt-in via file presence.** Empty / unset
   `FOR_SURE_API_KEY_FILE` ⇒ no auth. This is intentional for the
   `127.0.0.1`-only default binding.
9. **Logging is single-line JSON to stdout.** Anything else breaks
   journald structured logging.
10. **A configured account whose token file is missing must produce a 5xx
    response and (for Sumeria) a Telegram alert, never silent success.**

---

## Implementation pointers (current)

These are pointers into the current codebase, not part of the contract.
A reimplementation in another language, runtime, or topology can ignore
everything in this section. They exist so an agent reading the source today
knows where each contract clause lives.

- **Language / runtime.** TypeScript on Node.js, ESM output.
- **Topology.** A single combined-connector process binds `${HOST}:${PORT}`
  and serves all routes for all upstreams it knows about. Routing across
  providers is done by inspecting the `swile:` / `sumeria:` account-id
  prefix in a router and forwarding to the matching provider handler. A
  shared `lunchflow` package contains the HTTP server, router, logger, and
  Lunchflow type definitions, reused across providers. Error → HTTP status
  translation happens in a single `catch` clause in the shared server.
- **Monorepo.** npm workspaces; single root `package-lock.json`. Layout:
  - `packages/lunchflow/` — `@for-sure/lunchflow`: shared HTTP server
    (`src/server.ts`), router (`src/router.ts`), JSON logger
    (`src/logger.ts`), Lunchflow type definitions (`src/types.ts`),
    merchant-name normalisation (`src/normalize.ts`, §2.7, covered by
    `src/normalize.test.ts` — `npm test -w @for-sure/lunchflow`).
  - `connectors/for-sure/` — the production combined connector (binary:
    `for-sure`). Entrypoint `src/index.ts` wires handlers and does the
    `swile:` / `sumeria:` prefix dispatch. Per-provider code under
    `src/swile/` and `src/sumeria/` (each with `auth.ts`, `client.ts`,
    `config.ts`, `setup.ts`, `types.ts`, and `handlers/{accounts,
    transactions,balance,holdings,index}.ts`). Shared env + API-key loader
    in `src/config.ts`. Telegram helper in `src/notify.ts`. Setup
    dispatcher in `src/setup.ts`.
  - `connectors/swile/` — legacy, source removed; do not edit.
- **Nix packaging.** `connectors/for-sure/flake.nix` exposes
  `packages.default` and `nixosModules.default`. `package.nix` invokes
  `buildNpmPackage` against the monorepo root with `npmWorkspace =
  "connectors/for-sure"` and a pinned `npmDepsHash`. `module.nix` defines
  `services.for-sure`. The lunchflow `dist/` and `package.json` are
  installed under `$out/lib/for-sure/node_modules/@for-sure/lunchflow/` so
  runtime resolution works without `npm install`.
- **Known bug — handler error → 500 instead of 404.** `packages/lunchflow/
  src/server.ts` `catch`-clause unconditionally returns `500`. Handlers in
  `connectors/for-sure/src/index.ts` (and inside each provider's
  `handlers/balance.ts`) raise errors decorated with `statusCode: 404` for
  "Unknown account" / "Account not found", but `server.ts` does not read
  `err.statusCode`. Fix: in `server.ts`, on caught error, read
  `(err as any).statusCode` and use it if it is a number in `[400, 599]`,
  defaulting to `500`. The contract in §2.5 is `404`; the current behavior
  is `500`.
