# Backend API Contract — Technical

## Status and source of truth

**This document is a frontend-facing contract, not the backend's implementation spec.** The actual source of truth for the data model, scoring rules, and ingestion behavior lives in the backend repository, `prem-league-tracker-be`, specifically:

- `prem-league-tracker-be/docs/data-model-technical.md` — canonical schema: `League`, `Season.leagueId`, `Stage.excluded`/`isFinal`, `AdminUser.role`, `AdminLeagueAccess`, `RefreshToken`, `AuditLog`, `Player.mergedIntoId`.
- `prem-league-tracker-be/docs/league-scoring-technical.md` — scoring formula, `BASE_POINTS` config, overall standings aggregation, top-8 cutoff and tie-break rules.
- `prem-league-tracker-be/docs/tournament-stage-technical.md` — stage/tappa data model and per-stage placement data, including the `Season` dimension and the final-tournament (`isFinal`) flag.
- `prem-league-tracker-be/docs/decklists-technical.md` — decklist data model, Scryfall card data embedding, and the decklist-visibility setting.
- `prem-league-tracker-be/docs/security-technical.md` — the actual auth mechanism (JWT access token + rotating httpOnly refresh cookie, `AdminUser.role`, `AdminLeagueAccess`, lockout/rate-limiting, audit logging) backing every admin endpoint below.
- `prem-league-tracker-be/docs/melee-integration-technical.md` — per-league sync (auto + manual), what a sync ingests.
- The backend's player-profile docs — player entity shape and stage-history aggregation.

This document exists so frontend work can start without waiting on backend implementation details, by defining concrete example payloads. **If this document and the backend docs / actual backend implementation ever disagree, the backend is correct and this document must be updated to match.** Whoever notices a drift should raise it rather than silently coding to whichever version is convenient. This is also true of the JSON shapes below for the league, auth, admin, and final-tournament endpoints — they are illustrative examples in this doc's existing style, not a spec that overrides `security-technical.md`, `data-model-technical.md`, `tournament-stage-technical.md`, or `decklists-technical.md`.

**Status (updated 2026-08-26, second corner-case review)**: the project moved from a single league to a multi-tenant platform (§8c of the project briefing) — every public read endpoint below is now scoped under a `League`, not just a `Season`, and the admin surface grew from three flat actions to a full role-based, per-league management API. **Route paths below follow the pattern documented in `security-technical.md`** (`/leagues/:leagueSlug/...` public, `/admin/leagues/:leagueId/...` admin) — some individual backend module docs (e.g. `tournament-stage-technical.md`'s `POST /admin/stages/:stageId/sync`) have not yet been updated to include the `:leagueId` segment as of this writing; where a specific backend doc's path conflicts with the pattern in `security-technical.md`, treat the pattern as correct and flag the drift rather than picking one silently. This doc will be tightened once every backend module doc is reconciled.

## Base URL

Configured via `VITE_API_BASE_URL` (see `frontend-architecture-technical.md`). In production this points at the Vercel-hosted NestJS API (see `hosting-deployment-fe-technical.md` and the backend's own hosting doc). All paths below are relative to that base URL and assumed to be under an `/api` prefix, e.g. `GET {VITE_API_BASE_URL}/leagues`.

## League scoping — the pattern

Every public read endpoint that used to be season-scoped only is now **league-scoped first, season-scoped second**: `/leagues/:leagueSlug/...`, with a `seasonId` query param (or default-to-active-season behavior) underneath that, exactly as before. `leagueSlug` is the `League.slug` from `data-model-technical.md` (a stable, URL-friendly identifier, e.g. `prem-league`) — the frontend never uses `League.id` in a URL. Every admin write endpoint is similarly scoped: `/admin/leagues/:leagueId/...`, using the numeric/cuid `League.id` (not the slug) since admin routes are guarded by `LeagueAccessGuard` checking `AdminLeagueAccess` rows keyed by id. A small number of admin endpoints have no league to scope to at all (`POST /admin/leagues` itself, `POST /admin/users`) — these are `SUPER_ADMIN`-only and sit directly under `/admin/`.

## Common conventions

### Success responses

Plain JSON objects/arrays, no envelope wrapper (i.e. `GET /standings` returns a JSON array directly, not `{ data: [...] }`), unless pagination is in play (see below).

### Error responses

Any non-2xx response body has this shape:

```json
{
  "statusCode": 404,
  "error": "Not Found",
  "message": "Stage with id 'xyz' not found"
}
```

This matches NestJS's default `HttpException` JSON shape, so the backend gets this for free without custom error-formatting work. The frontend's RTK Query error handling should treat `error.status` (the HTTP status code) and `error.data.message` (the human-readable message) as the fields to read — see "Loading and error state convention" below.

Status codes used:
- `200 OK` — successful `GET`.
- `201 Created` — successful `POST /admin/auth/login`.
- `202 Accepted` — an async admin action was queued (e.g. a manual sync trigger).
- `400 Bad Request` — malformed request body (e.g. admin endpoints called with missing fields).
- `401 Unauthorized` — missing/invalid/expired access token on an admin endpoint, or bad credentials / locked account on `POST /admin/auth/login` (generic — see Auth below).
- `403 Forbidden` — a valid, authenticated admin session that isn't authorized for the specific `League` the request targets (`LeagueAccessGuard`), or an action reserved for `SUPER_ADMIN`.
- `404 Not Found` — requested league/season/stage/player/decklist id (or slug) does not exist.
- `409 Conflict` — a stage's placements were requested before the stage closed (see `tournament-stage-technical.md`/`league-scoring-technical.md`).
- `500 Internal Server Error` — unexpected backend failure.

All the **public read** endpoints (`leagues`, `leagues/:leagueSlug/standings`, `leagues/:leagueSlug/stages/:stageId`, `leagues/:leagueSlug/players/:playerId`, `leagues/:leagueSlug/decklists/:decklistId`, `leagues/:leagueSlug/final-tournament/:seasonId`, `leagues/:leagueSlug/seasons`) remain unauthenticated, per `security-fe-technical.md` — no login is required to browse the site. `401`/`403` only appear on the **admin** endpoints (`/admin/auth/*` and everything under `/admin/*`), which are gated by the full role-based login system in `prem-league-tracker-be/docs/security-technical.md` — this doc only fixes the request/response shape the frontend codes against.

### Pagination

Not used for v1. Each league is small (~a few dozen players, single-digit-to-low-double-digit stages per season), so standings, stage placements, and a player's stage history are all returned in full, unpaginated, in one response, per league+season. The `GET /leagues` list itself is also unpaginated — the platform is expected to host a handful of concurrent leagues, not hundreds. If either assumption stops being true, this doc and the backend docs should be revisited together to add pagination (e.g. `?page=&pageSize=` query params) — not introduced unilaterally by one side.

## Endpoints

### `GET /leagues`

Public list of leagues for the league-picker landing page (see `league-picker-technical.md`) — every active `League`, plus enough identity to link into it.

Response `200`:

```json
[
  { "leagueId": "league_prem", "slug": "prem-league", "name": "Prem League", "activeSeasonId": "season_2026", "activeSeasonName": "Season 2026" }
]
```

`activeSeasonId`/`activeSeasonName` may be `null` for a league with no currently-active season (e.g. between seasons) — the picker still lists the league, just without a "jump straight into the live standings" shortcut. Whether archived/inactive leagues ever appear here (vs. only being reachable if you already know the slug) is a `league-picker-technical.md` product decision, not fixed by this doc — assume **active leagues only** unless that doc says otherwise.

### `GET /leagues/:leagueSlug/standings`

Overall league standings for a season: every player who has attended at least one stage in that season, ranked by total points across all of that season's stages (no stage dropped), per `league-scoring-technical.md`. Standings are scoped to a `League` (via `leagueSlug`, the URL-stable identifier) and, within it, to a `Season` — the backend's `Season`/`League` entities are the source of truth for how a season is identified; `seasonId` below is illustrative.

Query: `GET /leagues/prem-league/standings?seasonId=season_2026`. `seasonId` is optional; if omitted the backend defaults to that league's current/active season (exact default behavior is defined in `data-model-technical.md`'s `Season.isActive`, scoped per league — do not have the frontend guess which season is "current" by date math).

Response `200`:

```json
[
  {
    "playerId": "p_mattia",
    "playerName": "Mattia",
    "seasonId": "season_2026",
    "totalPoints": 284,
    "stagesAttended": 4,
    "rank": 1
  },
  {
    "playerId": "p_luca",
    "playerName": "Luca",
    "seasonId": "season_2026",
    "totalPoints": 271,
    "stagesAttended": 4,
    "rank": 2
  }
]
```

`rank` is pre-computed by the backend (including tie handling per `league-scoring-technical.md`'s tie-break rule) so the frontend never re-derives ranking order itself — it renders rows in the array order given, using `rank` only for display. The final tournament (see `GET /leagues/:leagueSlug/final-tournament/:seasonId` below) is **excluded** from this aggregation — `totalPoints`/`rank` here reflect regular-stage points only, per the display-only final-tournament decision. `excluded: true` stages (see `data-model-technical.md`'s admin safety-net) are also excluded server-side — the frontend never needs to filter a stage out of a standings-derived total itself.

### `GET /leagues/:leagueSlug/seasons`

A league's season archive/history browser (see `season-archive-technical.md`) — every `Season` that belongs to this league, most recent first.

Response `200`:

```json
[
  { "seasonId": "season_2026", "name": "Season 2026", "year": 2026, "isActive": true, "startsAt": "2026-01-01", "endsAt": null },
  { "seasonId": "season_2025", "name": "Season 2025", "year": 2025, "isActive": false, "startsAt": "2025-01-01", "endsAt": "2025-12-01" }
]
```

Used by `season-archive-technical.md` to build the list of past seasons and by every season-scoped page (standings, final tournament) to populate a season selector without a separate round-trip per page.

### `GET /leagues/:leagueSlug/stages/:stageId`

A single stage's (tappa's) placements, scoped to the league and season it belongs to. A stage with `excluded: true` (the admin safety-net from `data-model-technical.md`) still returns `200` with its data intact when fetched directly by id (nothing is deleted), but is never linked to from the public stage list/standings pages — treat a direct hit on an excluded stage as a rare, mostly-admin-only path.

Response `200`:

```json
{
  "stageId": "stage_2026_03",
  "leagueSlug": "prem-league",
  "seasonId": "season_2026",
  "name": "Tappa 3 — March 2026",
  "date": "2026-03-14",
  "fieldSize": 12,
  "isFinal": false,
  "excluded": false,
  "placements": [
    {
      "playerId": "p_mattia",
      "playerName": "Mattia",
      "placement": 1,
      "points": 100,
      "decklistId": "decklist_stage3_mattia"
    },
    {
      "playerId": "p_luca",
      "playerName": "Luca",
      "placement": 2,
      "points": 92,
      "decklistId": "decklist_stage3_luca"
    }
  ]
}
```

`fieldSize` is the `N` used in the scoring formula (see `league-scoring-technical.md`) and is included so the UI can show it for context (e.g. "12 players"), not so the frontend recomputes points. `decklistId` may be `null` if no decklist was submitted/ingested for that player in that stage — the frontend must handle a missing decklist link (e.g. don't render a "view decklist" link). `isFinal` is `true` only for the season-ending Top-8 final tournament (ingested like a stage but excluded from scoring, per briefing §8a #2) — the frontend should treat an `isFinal: true` stage as display-only (e.g. show a "league final" badge, and prefer linking to `GET /final-tournament/:seasonId` for the champion callout) rather than folding its placements into any points narrative. The exact rule for which stages get `isFinal: true` and how they're excluded from scoring lives in `tournament-stage-technical.md` and `league-scoring-technical.md`.

Error case: `404` with the shape above if `stageId` doesn't exist.

### `GET /leagues/:leagueSlug/final-tournament/:seasonId`

The season-ending Top-8 final's results and champion — **display-only**, separate from the points-based `GET /standings` endpoint (briefing §8a #2). This is a distinct read model from `GET /stages/:stageId` even though the final is ingested from melee.gg the same way a regular stage is; it exists so the frontend can render a "league champion" callout without having to infer it from a stage's `isFinal` flag and placement order.

Response `200`:

```json
{
  "seasonId": "season_2026",
  "stageId": "stage_2026_final",
  "name": "Season Final — Top 8",
  "date": "2026-11-21",
  "championPlayerId": "p_mattia",
  "championPlayerName": "Mattia",
  "results": [
    {
      "playerId": "p_mattia",
      "playerName": "Mattia",
      "placement": 1,
      "decklistId": "decklist_final_mattia"
    },
    {
      "playerId": "p_luca",
      "playerName": "Luca",
      "placement": 2,
      "decklistId": "decklist_final_luca"
    }
  ]
}
```

Note there is no `points` field on `results` entries — the final does not award league points, per the display-only decision. `stageId` links back to the underlying `isFinal: true` stage record if the frontend needs the same decklist/placement plumbing it already has for regular stages. Error case: `404` if the season has no final tournament recorded yet (e.g. season still in progress). The actual entity shape and how it's flagged/excluded from `league-scoring-technical.md`'s aggregation is defined in `tournament-stage-technical.md`, not here.

### `GET /leagues/:leagueSlug/players/:playerId`

A player's profile: identity, running total, and per-stage breakdown, scoped to a league (a player identity does not currently span leagues — see `data-model-technical.md`'s `Player` model, which has no `leagueId` of its own but is only ever reached through a league-scoped stage/placement).

Response `200`:

```json
{
  "playerId": "p_mattia",
  "playerName": "Mattia",
  "totalPoints": 284,
  "stagesAttended": 4,
  "overallRank": 1,
  "stageHistory": [
    {
      "stageId": "stage_2026_01",
      "stageName": "Tappa 1 — January 2026",
      "date": "2026-01-10",
      "placement": 3,
      "points": 78,
      "decklistId": "decklist_stage1_mattia"
    },
    {
      "stageId": "stage_2026_03",
      "stageName": "Tappa 3 — March 2026",
      "date": "2026-03-14",
      "placement": 1,
      "points": 100,
      "decklistId": "decklist_stage3_mattia"
    }
  ]
}
```

`stageHistory` is ordered by date ascending. `overallRank` mirrors the same rank a `GET /standings` call would show for this player (computed the same way, same tie-break rule).

### `GET /leagues/:leagueSlug/decklists/:decklistId`

A single decklist. **The backend embeds resolved Scryfall card data inline in this response** — the frontend never calls Scryfall directly. This is a deliberate decision: per the backend's data-model decision, the backend owns and maintains a long-TTL Scryfall cache (see `prem-league-tracker-be/docs/decklists-technical.md` and the data-model doc), so it is the natural place to resolve card name → card image/text once and serve it embedded, rather than making every frontend page load fan out to a third-party API. This also means the frontend needs no Scryfall API key or client at all (consistent with `security-fe-technical.md`).

Response `200`:

```json
{
  "decklistId": "decklist_stage3_mattia",
  "playerId": "p_mattia",
  "playerName": "Mattia",
  "stageId": "stage_2026_03",
  "stageName": "Tappa 3 — March 2026",
  "visible": true,
  "mainboard": [
    {
      "cardName": "Lightning Bolt",
      "quantity": 4,
      "scryfallId": "e3285e6b-3e79-4d7c-bf96-d920f973b122",
      "imageUrl": "https://cards.scryfall.io/normal/front/e/3/e3285e6b-3e79-4d7c-bf96-d920f973b122.jpg",
      "manaCost": "{R}",
      "typeLine": "Instant"
    }
  ],
  "sideboard": [
    {
      "cardName": "Pyroblast",
      "quantity": 2,
      "scryfallId": "3e9a3a4b-2c3e-4c2c-8f7f-9d8b1a2c3e4d",
      "imageUrl": "https://cards.scryfall.io/normal/front/3/e/3e9a3a4b-2c3e-4c2c-8f7f-9d8b1a2c3e4d.jpg",
      "manaCost": "{R}",
      "typeLine": "Instant"
    }
  ]
}
```

Frontend responsibilities for this data: render `cardName`, `manaCost`, `typeLine` as plain text and `imageUrl` as a normal `<img src>` — never as injected HTML (see `security-fe-technical.md`). If `imageUrl` is ever `null` (a card Scryfall lookup failed on the backend), the frontend should render a text-only fallback (card name + a placeholder box) rather than a broken image.

`visible` reflects the configurable decklist-visibility setting from briefing §8a #6 (defaulting to hidden until the stage closes, toggled by an admin — see `POST /admin/settings/decklist-visibility` below). **A hidden decklist's full content (`mainboard`/`sideboard`) is not served to unauthenticated requests.** Per `prem-league-tracker-be/docs/decklists-technical.md` (source of truth for the exact shape), an unauthenticated `GET /decklists/:decklistId` for a decklist where `visible: false` returns a reduced payload — illustratively:

```json
{
  "decklistId": "decklist_stage3_mattia",
  "playerId": "p_mattia",
  "playerName": "Mattia",
  "stageId": "stage_2026_03",
  "stageName": "Tappa 3 — March 2026",
  "visible": false,
  "mainboard": null,
  "sideboard": null
}
```

The frontend must check `visible` before rendering card lists: when `false`, show a "decklist hidden until the stage closes" message instead of attempting to render `mainboard`/`sideboard` (which may be `null` or simply absent — treat both the same). This also means `GET /stages/:stageId` and `GET /players/:playerId` placement rows should not assume every non-null `decklistId` is safe to link to a fully-populated decklist page; the decklist page itself is responsible for the hidden-state fallback, so no extra visibility flag is needed on those summary rows. Whether a logged-in admin session sees hidden decklist contents when browsing the public pages (as opposed to only via the dedicated admin toggle endpoint) is a `decklists-technical.md`/`security-technical.md` decision, not fixed by this doc.

## Auth (2026-08-26, second corner-case review — supersedes the earlier flat-login design)

The admin auth surface is now the full role-based system described in `prem-league-tracker-be/docs/security-technical.md`: a `SUPER_ADMIN`/`ORGANIZER`/`MODERATOR` role model, a short-lived JWT access token plus a rotating httpOnly refresh cookie, account lockout, and IP rate limiting. Everything under `/admin/*` (including `/admin/auth/*`, except `login`) requires a valid access token; see `security-fe-technical.md` for how the frontend attaches and refreshes it.

### `POST /admin/auth/login`

The only unauthenticated admin-area endpoint.

Request body:

```json
{ "email": "mattia@example.com", "password": "••••••••" }
```

Response `201`:

```json
{
  "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "expiresIn": 900,
  "leagueAccess": [
    { "leagueId": "league_prem", "leagueName": "Prem League", "role": "ORGANIZER" }
  ]
}
```

- `accessToken` — the ~15-minute JWT; the frontend holds it **only in memory** (a Redux slice), never in `localStorage`/`sessionStorage`, and attaches it as `Authorization: Bearer <accessToken>` on every subsequent admin request (see `security-fe-technical.md`).
- `expiresIn` — seconds until the access token expires; used to schedule a proactive refresh (in addition to the reactive refresh-on-401 pattern below).
- `leagueAccess` — the leagues (and role within each) this admin can manage. **Empty for `SUPER_ADMIN`**, whose access is implicit/global — the frontend must not treat an empty `leagueAccess` array as "no permissions," it must check the admin's `role` (decoded from the JWT claims or returned alongside, see `admin-panel-technical.md`) first.
- Alongside the body, the response sets an `httpOnly`, `Secure`, `SameSite=Strict` `refresh_token` cookie (~30-day lifetime) — the frontend never reads or sets this cookie directly; it only needs to ensure `credentials: 'include'` is set on the request so the browser stores/sends it automatically.

Error case: `401` (shape per "Error responses" above), identical for unknown email, wrong password, **and** a currently-locked account — no distinguishing detail in the response, by design (anti-enumeration, see `security-technical.md`). The frontend shows one generic "invalid email or password" message for every `401` here, never a "your account is locked" variant.

### `POST /admin/auth/refresh`

Reads the `refresh_token` cookie (no request body) and, if valid/unrevoked/unexpired, issues a new access token and rotates the refresh cookie. Called by the frontend's silent-refresh interceptor (see `security-fe-technical.md`), not directly by any UI action.

Response `200`:

```json
{ "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...", "expiresIn": 900 }
```

Error case: `401` if the cookie is missing, expired, or already-rotated (theft-detection path — see `security-technical.md`, which also revokes the entire session family server-side in that case). The frontend treats any `401` here as "refresh failed, force re-login" — it does not retry.

### `POST /admin/auth/logout`

Revokes the current session's refresh-token family and clears the cookie. Response `200`, empty body. The frontend clears its in-memory access token/admin state regardless of the response (best-effort — a network failure here shouldn't strand the user in a "still looks logged in" state).

### `POST /admin/auth/logout-all`

Revokes every refresh-token session for this admin, across all devices ("log out everywhere"). Same response shape/handling as `logout`.

## Admin endpoints

All endpoints below require a valid access token (`AdminAuthGuard`) — a request without one, or with an expired one, gets `401`. Endpoints scoped to a specific league additionally require `LeagueAccessGuard` (`SUPER_ADMIN`, or an `AdminLeagueAccess` row for that `AdminUser`+`League`) — a valid but unauthorized-for-this-league request gets `403`, not `401`. These are consumed only by the admin views (see `admin-panel-technical.md`, `frontend-architecture-technical.md`); they are not used by any public page.

### League management (`SUPER_ADMIN` only)

```
POST /admin/leagues
```

Creates a `League`. Request body includes `name`, `slug`, `meleeOrgId`, and the melee.gg `clientId`/`clientSecret` pair (write-only — see below).

```json
{ "name": "Prem League", "slug": "prem-league", "meleeOrgId": "org_123", "meleeClientId": "…", "meleeClientSecret": "…" }
```

Response `201` — **never echoes the credential fields back**, per `security-technical.md`'s encryption-at-rest design (decrypted only at point of use, never for display):

```json
{ "leagueId": "league_prem", "name": "Prem League", "slug": "prem-league", "meleeOrgId": "org_123", "createdAt": "2026-08-26T09:00:00.000Z" }
```

```
GET /admin/leagues
PATCH /admin/leagues/:leagueId
```

`GET /admin/leagues` lists every league (SUPER_ADMIN's league-management screen); `PATCH` updates `name`/`slug`/`meleeOrgId`/credentials — a credential field omitted from the request body leaves the stored value unchanged, and the response for this endpoint never includes a real credential value either, only a boolean-ish masked indicator (e.g. `"meleeCredentialsConfigured": true`) so the admin panel can show "•••• configured" instead of a blank or a real secret.

### Season management (`SUPER_ADMIN` or league `ORGANIZER`/`MODERATOR`)

```
POST   /admin/leagues/:leagueId/seasons
PATCH  /admin/leagues/:leagueId/seasons/:seasonId/activate
PATCH  /admin/leagues/:leagueId/seasons/:seasonId/archive
```

Create, activate (flips `Season.isActive`, per `data-model-technical.md` at most one active season per league at a time — activating one implicitly deactivates whichever was previously active for that league, server-side), and archive a season. Response `200`/`201` returns the `Season` row shape from `GET /leagues/:leagueSlug/seasons` above.

### Stage exclude/include + manual sync

```
PATCH /admin/leagues/:leagueId/stages/:stageId/exclude
PATCH /admin/leagues/:leagueId/stages/:stageId/include
POST  /admin/leagues/:leagueId/stages/:stageId/sync
```

`exclude`/`include` toggle `Stage.excluded` (the admin safety-net for a wrongly-auto-synced stage, see `data-model-technical.md`) — no request body, response `200` with the updated stage's `excluded` value. `sync` re-runs the melee.gg ingestion for that stage (see `prem-league-tracker-be/docs/melee-integration-technical.md`); response `202`:

```json
{ "syncJobId": "sync_20260826_1", "status": "queued" }
```

A `202 Accepted` is used because sync runs asynchronously against a third-party API — the admin panel shows a "sync started" state, not an immediate result. Polling/status-check behavior, if any, follows the same model as the pre-multi-league version of this doc; confirm against `melee-integration-technical.md`/`tournament-stage-technical.md` before implementing.

### Manual data-correction

```
PATCH /admin/leagues/:leagueId/stages/:stageId/placements/:placementId
PATCH /admin/leagues/:leagueId/decklists/:decklistId/entries/:entryId
```

Corrects a single placement (`finalRank`, recomputes `points` server-side) or a single decklist entry (card name, quantity, sideboard flag) when melee.gg data has an error a re-sync won't fix (per `data-model-technical.md`'s note on `StagePlacement`/`Decklist` corrections). Each write produces an `AuditLog` row (`PLACEMENT_CORRECT` / `DECKLIST_ENTRY_CORRECT`) capturing before/after values — the admin panel does not need to build its own diff/history view on top of this, the audit log (below) already exposes it.

### Player merge

```
POST /admin/leagues/:leagueId/players/merge
```

```json
{ "duplicatePlayerId": "p_mattia_2", "canonicalPlayerId": "p_mattia" }
```

Reassigns the duplicate's placements/decklists to the canonical player and sets `Player.mergedIntoId` as a tombstone (never deletes the duplicate row) — see `data-model-technical.md`. Response `200` with both player ids and the merge timestamp. Irreversible via the API (per the backend's audit-trail-over-undo design) — the admin panel's confirmation step (see `admin-panel-technical.md`) is the only safeguard before this call fires.

### Admin-user + league-access management (`SUPER_ADMIN` only)

```
POST /admin/users
```

Creates an `ORGANIZER`/`MODERATOR` `AdminUser` and, optionally, an initial `AdminLeagueAccess` grant in the same call.

```json
{ "email": "moderator@example.com", "displayName": "Luca", "role": "MODERATOR", "leagueIds": ["league_prem"] }
```

`role` only ever accepts `ORGANIZER`/`MODERATOR` — the DTO rejects `SUPER_ADMIN` unconditionally, matching `security-technical.md`'s "no API path can mint a super-admin" rule. Response `201` returns the created `AdminUser` (no password in the response — a temporary password is generated and, per whatever out-of-band delivery `security-technical.md`'s eventual implementation specifies, is not necessarily returned in this response body at all; do not assume it is).

```
GET   /admin/users
POST  /admin/leagues/:leagueId/access
DELETE /admin/leagues/:leagueId/access/:adminUserId
```

Lists admins, grants an existing admin `AdminLeagueAccess` to another league, or revokes it. Each of these writes an `AuditLog` row (`ADMIN_USER_CREATE` / `ADMIN_LEAGUE_ACCESS_GRANT`).

### Audit log viewer (read-only)

```
GET /admin/audit-log?leagueId=&action=&adminUserId=
```

Response `200`, most-recent-first, paginated (this is the one admin endpoint expected to have enough rows to need it — see Pagination above's "revisit together" caveat, already anticipated here):

```json
{
  "page": 1,
  "pageSize": 50,
  "total": 312,
  "rows": [
    { "id": "audit_1", "adminUserId": "admin_mattia", "adminDisplayName": "Mattia", "action": "STAGE_EXCLUDE", "targetType": "Stage", "targetId": "stage_2026_09", "metadata": null, "createdAt": "2026-08-26T09:30:00.000Z" }
  ]
}
```

`SUPER_ADMIN` sees every league's entries (optionally filtered by `leagueId`); `ORGANIZER`/`MODERATOR` only ever see entries for leagues they have `AdminLeagueAccess` to — enforced server-side, the frontend does not filter this client-side. See `data-model-technical.md`/`security-technical.md` for the full `AuditLog.action` enum.

## Loading and error state convention

Every RTK Query hook usage in a page component follows this branch order, using the flags RTK Query provides on a query hook result (`isLoading`, `isFetching`, `isError`, `error`, `data`):

```tsx
const { data, isLoading, isError, error } = useGetStageQuery(stageId);

if (isLoading) return <Spinner />;
if (isError) return <ErrorMessage message={getErrorMessage(error)} />;
if (!data) return <NotFound />;
return <StagePlacementsTable stage={data} />;
```

`getErrorMessage` is a small shared helper (in `components/` or `api/`) that reads `error.data.message` when present (a real backend error response, per the shape above) and falls back to a generic "Something went wrong" string for network failures or unexpected shapes. `isFetching` (true during background refetches, as opposed to `isLoading`'s "first load") is used only where a subtle "refreshing…" indicator is wanted on top of already-displayed data — not required on every page.

## Client-side caching strategy (RTK Query tags)

Tag types, declared once on the shared `baseApi` (see `frontend-architecture-technical.md`) — grown from the original six to cover the multi-league/admin surface:

```ts
tagTypes: ['League', 'Season', 'Standings', 'Stage', 'Player', 'Decklist', 'FinalTournament', 'AdminUser', 'AuditLog']
```

Tagging plan (public read side unchanged in spirit, just re-keyed by `leagueSlug`+`seasonId`/id where relevant):

| Endpoint | `providesTags` | `invalidatesTags` |
|---|---|---|
| `getLeagues()` | `['League']` | — |
| `getStandings(leagueSlug, seasonId)` | `[{ type: 'Standings', id: \`${leagueSlug}:${seasonId}\` }]` | — |
| `getStage(leagueSlug, stageId)` | `[{ type: 'Stage', id: stageId }]` | — |
| `getPlayer(leagueSlug, playerId)` | `[{ type: 'Player', id: playerId }]` | — |
| `getDecklist(leagueSlug, decklistId)` | `[{ type: 'Decklist', id: decklistId }]` | — |
| `getFinalTournament(leagueSlug, seasonId)` | `[{ type: 'FinalTournament', id: \`${leagueSlug}:${seasonId}\` }]` | — |
| `getSeasons(leagueSlug)` | `[{ type: 'Season', id: leagueSlug }]` | — |
| `triggerStageSync` (mutation) | — | `['Standings', 'Stage', 'Player', 'Decklist', 'FinalTournament']` |
| `excludeStage` / `includeStage` (mutation) | — | `['Standings', 'Stage']` |
| `correctPlacement` / `correctDecklistEntry` (mutation) | — | `['Standings', 'Stage', 'Decklist', 'AuditLog']` |
| `mergePlayers` (mutation) | — | `['Player', 'Standings', 'Stage', 'AuditLog']` |
| `createLeague` / `updateLeague` (mutation) | — | `['League']` |
| `createSeason` / `activateSeason` / `archiveSeason` (mutation) | — | `['Season', 'Standings']` |
| `createAdminUser` / `grantLeagueAccess` / `revokeLeagueAccess` (mutation) | — | `['AdminUser', 'AuditLog']` |
| `getAuditLog(filters)` | `['AuditLog']` | — |

Every admin mutation that changes public-facing data invalidates the relevant public tags so an already-open standings/stage/player/decklist tab reflects the change on its next interaction, without a manual refresh. `AuditLog` is invalidated by any action the audit log itself records, so the audit-log viewer stays live without polling. See `admin-panel-technical.md` for where each of these mutations is actually called from in the admin UI.

Tags still earn their keep the same two ways as before:

1. They give each cached entry a stable identity RTK Query can dedupe on (two components requesting `getStage('stage_2026_03')` share one cache entry and one in-flight request).
2. They set up the app for both admin-triggered invalidation (above) and any future manual refresh action (e.g. a "refresh standings" button dispatching `baseApi.util.invalidateTags(['Standings'])`) without needing to restructure the API layer later.

Default RTK Query cache behavior is used as-is: `keepUnusedDataFor` default (60s) is fine given the low traffic and small data size — no custom cache lifetimes configured for v1. Data does not go stale mid-session in a way that matters for this app (standings only change when an admin ingests a newly-closed stage on the backend, which does not happen while a visitor is browsing), so no polling (`pollingInterval`) is configured either.

## Related docs

- `frontend-architecture-technical.md` — where `baseApi` and each feature's endpoint file live, and the routing that maps to these ids.
- `security-fe-technical.md` — CSP `connect-src`/`img-src` values needed to actually reach this API and Scryfall's image CDN.
- `hosting-deployment-fe-technical.md` — how `VITE_API_BASE_URL` is set per environment.
- `prem-league-tracker-be/docs/league-scoring-technical.md`, `tournament-stage-technical.md`, `decklists-technical.md`, `security-technical.md`, and the backend's player-profile docs — actual source of truth for all data shapes above, including the real auth mechanism, `Season` model, `isFinal` rules, and decklist-visibility enforcement.
