# Changelog

All notable changes to this project are documented in this file. Format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project adheres
to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Security

- Upgrade busybox in the container image to 1.38.0-r13 or later (`apk upgrade --no-cache busybox busybox-binsh` in the runtime stage). This clears CVE-2026-124747 (high), CVE-2026-38753 and CVE-2026-38755 (medium), and CVE-2025-60876 (low), which the `node:26-alpine` base still ships as busybox 1.38.0-r9.
- Bump vite to 8.4.3 (via lockfile refresh) to fix CVE-2026-140097 / GHSA-p4f5-76q4-ffq7 in the dev server (WYREAI-2194).

### Changed

- **Docker image now runs on Node.js 26 (`node:26-alpine`); Node.js 22 is the minimum.** Node.js 20 reached end of life on 2026-04-30. This releases the Node 26 base image bump merged in #67.

### Added

- **Conduit gateway S2S verification (gateway#377 parity).** When `CONDUIT_S2S_SECRET` is
  set, every `/mcp` request must carry a valid `X-Gateway-S2S` header
  (`t=<unixSeconds>,v1=<HMAC-SHA256 hex over "t=<unixSeconds>">`, 5-minute skew window,
  timing-safe compare) or it is rejected with 401 before credential extraction, so a forged
  request from a sibling sidecar never triggers an Avanan auth handshake. `src/s2s-verify.ts`
  is a verbatim port of conduit's verifier.
  `startHttp` / `startStdio` are now exported and the entry point only auto-starts when run
  directly, so tests can boot the real HTTP handler.

### Fixed

- **HTTP transport fails closed without a real S2S secret (CWE-306).** Startup exits when
  `CONDUIT_S2S_SECRET` is empty or a known placeholder. `MCP_ALLOW_INSECURE_DEV=1` is
  local-only and listens on `127.0.0.1`. A configured secret still honors `MCP_HTTP_HOST`.
  Gateway mode returns 401 when `X-Avanan-Client-Id` or `X-Avanan-Client-Secret` is missing
  and does not fall back to `AVANAN_*`.

## [2.2.2] - 2026-09-09

### Changed

- The `avanan_test_connection` remedy and the README no longer say to "generate an MSP API
  key from the MSP portal". MSP keys are issued by Check Point/Avanan Support on request,
  through the distributor for channel customers, one per region.

## [2.2.1] - 2026-09-09

### Fixed

- `server.json` description shortened to the MCP Registry's 100-character limit. The 2.2.0
  registry publish failed validation on it, so 2.2.0 is on GitHub and GHCR but not in the
  registry; this release supersedes it.

## [2.2.0] - 2026-09-09

### Added

- **Per-tenant security tools** from the Avanan SmartAPI Reference Guide (Feb 2024), the
  same host and key as the MSP endpoints: `avanan_query_events`, `avanan_get_event`,
  `avanan_search_emails`, `avanan_get_email`, `avanan_list_exceptions`,
  `avanan_get_exception`, `avanan_add_exception`, `avanan_update_exception`,
  `avanan_delete_exception`, `avanan_quarantine_events`, `avanan_restore_events`,
  `avanan_quarantine_emails`, `avanan_restore_emails`, `avanan_get_task_status`, and
  `avanan_list_scopes`. They work with a customer-tenant key as well as an MSP key; MSP keys
  target one customer with `scopes` / `scope`. Quarantine and delete tools carry
  `destructiveHint`. The read-only tools were verified live against a US tenant key
  (events, event detail, entity search, email detail, exception lists).

## [2.1.0] - 2026-09-09

### Added

- `avanan_test_connection`: runs the auth handshake, lists the key's scopes, and probes
  `/msp/licenses`, so a customer-tenant key is reported as `MSP access: DENIED` with the
  remedy instead of failing every MSP tool with a bare 403.
- Parent-MSP filters from Check Point's reference client: optional `MSPId` on
  `avanan_list_tenants`, `avanan_list_msp_users`, `avanan_create_tenant` and
  `avanan_create_msp_user`; optional `msp_ids` and `scrollId` on both usage tools. Array
  query params repeat the key (`msp_ids=1&msp_ids=2`), matching `urlencode(doseq=True)`.

### Changed

- `avanan_create_msp_partner` now calls `/msp/msppartners-extended` with `name`,
  `website`, `country`, `state` (US only) and `zip`, per the July 2026 guide. The old
  single-field endpoint was slated for deprecation on 15 June 2025.

## [2.0.0] - 2026-09-09

### Fixed

- **Authentication now works against the live SmartAPI.** The 1.x releases shipped a
  best-guess HMAC signature and expected a pre-obtained token, so every request failed.
  The server now performs the documented handshake itself (`GET /v1.0/auth` → one-hour
  JWT, cached per client ID and refreshed a minute before expiry) and signs every request
  with `sha256(base64(reqId + clientId + date + path?query + secret))`, matching Check
  Point's reference `client.py`. Verified live: `GET /v1.0/scopes` and
  `POST /v1.0/event/query` return 200; MSP endpoints reach the backend (a non-MSP key gets
  the backend's `403 MSP endpoint, access denied` rather than the gateway's `Forbidden`).
- `x-av-date` no longer carries a trailing `Z`. The reference guide documents
  `2021-04-10T00:00:00.000Z`, but the API answers HTTP 500 to that form and accepts the
  Z-less ISO timestamp the reference client sends.
- Pagination and `MSPId` filters on list endpoints are sent as a JSON body on `GET`, as the
  API requires. The previous `fetch`-based client would have thrown on a GET with a body.
- API error messages surface the SmartAPI envelope text (or the gateway `message`) instead
  of a bare HTTP status.

### Changed

- **BREAKING:** credentials are now the Client ID / Client Secret pair issued by Avanan
  Support: `AVANAN_CLIENT_ID` + `AVANAN_CLIENT_SECRET` (gateway headers
  `X-Avanan-Client-Id` / `X-Avanan-Client-Secret`). `AVANAN_APP_ID`, `AVANAN_TOKEN`,
  `AVANAN_SECRET` and the matching `X-Avanan-*` headers are gone; the token is obtained by
  the server, not supplied by the operator.
- Region comes from `AVANAN_REGION` / `X-Avanan-Region` only (default `us`). JWT
  region-claim auto-detection was removed: the token has no such claim, and Avanan issues
  one key per region anyway.

### Added

- UK (`euw2`) and India (`aps1`) regions from the July 2026 guide.
- `tests/client.test.ts`: 20 contract tests pinning the live-verified auth handshake,
  signature (including the guide's worked example), date format, token cache and refresh,
  401 invalidation, regional routing, GET-with-body, and error surfacing.

## [1.1.2] - 2026-09-09

### Fixed

- CI pins and checksums the `mcp-publisher` install.

## [1.1.1] - 2026-08-25

### Changed

- Migrated to the WYRE-AI org: npm scope `@wyre-ai`, GHCR namespace `wyre-ai`, registry
  name `io.github.WYRE-AI/avanan-legacy-mcp`.

## [1.1.0] - 2026-07-17

### Added

- **Interactive tenant card via MCP Apps (SEP-1865).** `avanan_get_tenant` results now render as an interactive card in MCP Apps hosts (Claude Desktop/web, and other hosts advertising the `io.modelcontextprotocol/ui` extension) instead of a wall of JSON. The card shows the tenant domain, status, deployment mode, license package, protected-user counts, PoC dates, and add-ons. Non-App hosts are unaffected: the tool's JSON payload is unchanged apart from a new `_card` field.
  - The card is **brand-neutral by default** (system fonts, neutral palette, no baked-in identity — this is a published server) and brandable without rebuilding: `MCP_BRAND_NAME`, `MCP_BRAND_LOGO_URL`, `MCP_BRAND_PRIMARY_COLOR`, `MCP_BRAND_ACCENT_COLOR`, `MCP_BRAND_BG`, and `MCP_BRAND_TEXT` env vars are injected as `window.__BRAND__` at serve time (a gateway can inject the same object per-org). A test pins the default bundle to zero brand identity and zero external font fetches.
  - The renderable tool advertises the UI via `_meta` (`ui/resourceUri`, plus the nested `ui.resourceUri` form) pointing at a new `ui://avanan-legacy/tenant-card.html` resource served as `text/html;profile=mcp-app` — the server now declares the `resources` capability. The card HTML is a self-contained vite single-file bundle embedded at build time (`src/generated/tenant-card-html.ts`, committed), so plain `npm run build` and CI don't need vite.
  - The card is **read-only**: the MSP SmartAPI's only per-tenant writes are create/delete and license assignment, none of which are safe as an in-card action.
  - The card payload builder is best-effort: malformed payloads drop the card without affecting the tool result. 17 new contract tests in `tests/mcp-apps.test.ts` pin the `_meta` advertisement, the `ui://` resource wire shape, brand injection (incl. `<`-escaping and empty-brand byte-identity), and the card normalization.
  - New `npm run build:ui` regenerates the embedded HTML after editing `ui/` (requires the new `vite`, `vite-plugin-singlefile`, and `@modelcontextprotocol/ext-apps` devDependencies).

## [1.0.0] - 2026-05-21

### Added
- Initial MCP server for the Avanan MSP SmartAPI (Jan 2024 reference guide).
- 17 tools across 5 groups:
  - **Child MSPs**: `avanan_list_msp_partners`, `avanan_create_msp_partner`, `avanan_delete_msp_partner`.
  - **MSP users**: `avanan_list_msp_users`, `avanan_get_msp_user`, `avanan_create_msp_user`, `avanan_update_msp_user`, `avanan_delete_msp_user`.
  - **Customer tenants**: `avanan_list_tenants`, `avanan_get_tenant`, `avanan_create_tenant`, `avanan_delete_tenant`.
  - **Licenses**: `avanan_list_licenses`, `avanan_list_addons`, `avanan_assign_license`.
  - **Usage**: `avanan_get_monthly_usage`, `avanan_get_daily_usage`.
- Region auto-detection (env > JWT region claim > `us` default) across US, EU, CA, AP.
- Stdio (local) and HTTP (gateway) transports.
- AsyncLocalStorage credential isolation for concurrent gateway requests.

### Known issues
- The `x-av-sig` signing algorithm is a best-guess (HMAC-SHA256 over a canonical
  string of method, path, date, req-id, app-id, body-hash) because the Avanan
  MSP SmartAPI guide refers to the parent Avanan API Reference Guide for the
  exact algorithm. Replace `signRequest()` in `src/utils/client.ts` once that
  spec is in hand.
