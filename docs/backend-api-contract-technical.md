# Backend API Contract — Technical

## Status and source of truth

**This document is a frontend-facing contract, not the backend's implementation spec.** The actual source of truth for the data model, scoring rules, and ingestion behavior lives in the backend repository, `prem-league-tracker-be`, specifically:

- `prem-league-tracker-be/docs/league-scoring-technical.md` — scoring formula, `BASE_POINTS` config, overall standings aggregation, top-8 cutoff and tie-break rules.
- `prem-league-tracker-be/docs/tournament-stage-technical.md` — stage/tappa data model and per-stage placement data, including the `Season` dimension and the final-tournament (`isFinal`) flag.
- `prem-league-tracker-be/docs/decklists-technical.md` — decklist data model, Scryfall card data embedding, and the decklist-visibility setting.
- `prem-league-tracker-be/docs/security-technical.md` — the actual auth mechanism (login flow, session/token shape, `AdminUser` model, hardening) backing every admin endpoint below.
- The backend's player-profile docs — player entity shape and stage-history aggregation.

This document exists so frontend work can start without waiting on backend implementation details, by defining concrete example payloads. **If this document and the backend docs / actual backend implementation ever disagree, the backend is correct and this document must be updated to match.** Whoever notices a drift should raise it rather than silently coding to whichever version is convenient. This is also true of the JSON shapes below for the auth, admin, and final-tournament endpoints — they are illustrative examples in this doc's existing style, not a spec that overrides `security-technical.md`, `tournament-stage-technical.md`, or `decklists-technical.md`.

Per the 2026-08-26 corner-case review (multi-season support, a display-only final tournament, real admin authentication, and configurable decklist visibility — see the project briefing §8a), most endpoints below are now read-only public `GET`s, but a small set of **admin-only endpoints** exist behind a login-based auth flow. Those are new, additive scope on top of the original read-only contract, not a replacement for it.

## Base URL

Configured via `VITE_API_BASE_URL` (see `frontend-architecture-technical.md`). In production this points at the Render-hosted NestJS API (see `hosting-deployment-fe-technical.md` and the backend's own hosting doc). All paths below are relative to that base URL and assumed to be under an `/api` prefix, e.g. `GET {VITE_API_BASE_URL}/standings`.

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
- `201 Created` — successful `POST /auth/login`.
- `400 Bad Request` — malformed request body (e.g. admin endpoints called with missing fields).
- `401 Unauthorized` — missing or invalid credentials/session on `POST /auth/login`, or a missing/expired/invalid session on an admin endpoint.
- `403 Forbidden` — a valid session that is not an `AdminUser` (reserved for a future moderator-role distinction; today every authenticated session is an admin).
- `404 Not Found` — requested stage/player/decklist/season id does not exist.
- `500 Internal Server Error` — unexpected backend failure.

All the **public read** endpoints (`standings`, `stages/:stageId`, `players/:playerId`, `decklists/:decklistId`, `final-tournament/:seasonId`) remain unauthenticated, per `security-fe-technical.md` — no login is required to browse the site. `401`/`403` only appear on the **admin** endpoints introduced below (`/auth/login` and everything under `/admin/*`), which are new scope from the 2026-08-26 admin-access decision (briefing §8a #3) and are gated by a real login flow, not a static bearer token. The concrete session/token mechanism (cookie vs. bearer JWT, expiry, hashing) is defined in `prem-league-tracker-be/docs/security-technical.md` — this doc only fixes the request/response shape the frontend codes against.

### Pagination

Not used for v1. The league is small (~a few dozen players, single-digit-to-low-double-digit stages per season), so standings, stage placements, and a player's stage history are all returned in full, unpaginated, in one response. If this stops being true (many seasons of history), this doc and the backend docs should be revisited together to add pagination (e.g. `?page=&pageSize=` query params) — not introduced unilaterally by one side.

## Endpoints

### `GET /standings`

Overall league standings for a season: every player who has attended at least one stage in that season, ranked by total points across all of that season's stages (no stage dropped), per `league-scoring-technical.md`. Per the 2026-08-26 multi-season decision (briefing §8a #4), standings are now scoped to a `Season` rather than being one global all-time table — the backend's `Season`/`League` entity is the source of truth for how a season is identified; `seasonId` below is illustrative.

Query: `GET /standings?seasonId=season_2026`. `seasonId` is required per `tournament-stage-technical.md`'s season model; if omitted the backend defaults to the current/active season (exact default behavior is defined there, not here).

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

`rank` is pre-computed by the backend (including tie handling per `league-scoring-technical.md`'s tie-break rule) so the frontend never re-derives ranking order itself — it renders rows in the array order given, using `rank` only for display. The final tournament (see `GET /final-tournament/:seasonId` below) is **excluded** from this aggregation — `totalPoints`/`rank` here reflect regular-stage points only, per the display-only final-tournament decision.

### `GET /stages/:stageId`

A single stage's (tappa's) placements, scoped to the season it belongs to.

Response `200`:

```json
{
  "stageId": "stage_2026_03",
  "seasonId": "season_2026",
  "name": "Tappa 3 — March 2026",
  "date": "2026-03-14",
  "fieldSize": 12,
  "isFinal": false,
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

### `GET /final-tournament/:seasonId`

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

### `GET /players/:playerId`

A player's profile: identity, running total, and per-stage breakdown.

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

### `GET /decklists/:decklistId`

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

## Auth

### `POST /auth/login`

Issues a session for an `AdminUser` (briefing §8a #3 — a proper login system, not a static bearer token). This is the only unauthenticated admin-area endpoint; every `/admin/*` endpoint below requires the resulting session to be presented on the request.

Request body:

```json
{
  "email": "mattia@example.com",
  "password": "••••••••"
}
```

Response `201`:

```json
{
  "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "expiresAt": "2026-08-27T10:00:00.000Z",
  "adminUser": {
    "adminUserId": "admin_mattia",
    "email": "mattia@example.com",
    "displayName": "Mattia"
  }
}
```

This example shows a bearer-token style response (a JWT the frontend attaches as `Authorization: Bearer <accessToken>` on subsequent admin requests); the backend may instead set an `httpOnly` session cookie and omit `accessToken` from the body, in which case the frontend never touches the token directly. **`prem-league-tracker-be/docs/security-technical.md` is the source of truth for which of these two mechanisms is actually implemented** — see `frontend-architecture-technical.md`'s "Admin auth state" section for how the frontend is built to accommodate either. Error case: `401` (shape per "Error responses" above) on bad credentials — the frontend shows a generic "invalid email or password" message, never revealing which field was wrong.

## Admin endpoints

All endpoints below require a valid `AdminUser` session from `POST /auth/login` — a request without one gets `401`. These are new scope from briefing §8a #3 and are consumed only by the admin views (see `frontend-architecture-technical.md`); they are not used by the public standings/stage/player/decklist pages.

### `POST /admin/sync/melee`

Triggers an ingestion sync against the melee.gg API for a given stage/tournament. The actual sync mechanics (what's fetched, how conflicts/partial failures are handled) are defined in `prem-league-tracker-be/docs/melee-integration-technical.md`, not here — this is just the trigger shape.

Request body:

```json
{ "meleeTournamentId": "12345" }
```

Response `202`:

```json
{
  "syncJobId": "sync_20260826_1",
  "status": "queued"
}
```

A `202 Accepted` (not `200`) is used because the sync runs asynchronously against a third-party API — the frontend should show a "sync started" state rather than expecting immediate completion. Polling/status-check behavior, if any, is defined alongside the actual job model in the backend's melee-integration doc.

### `POST /admin/player-matches/:matchId/resolve`

Resolves an ambiguous `UnresolvedPlayerMatch` produced during melee.gg ingestion (briefing §8a #3) — i.e. an admin picks which existing `Player` a melee.gg roster entry actually corresponds to (or confirms it's a new player). The `UnresolvedPlayerMatch` entity itself is defined in the backend's player-profile docs / `melee-integration-technical.md`.

Request body:

```json
{ "resolvedPlayerId": "p_mattia" }
```

Response `200`:

```json
{
  "matchId": "match_2026_03_unresolved_1",
  "resolvedPlayerId": "p_mattia",
  "resolvedAt": "2026-08-26T09:15:00.000Z"
}
```

### `POST /admin/settings/decklist-visibility`

Toggles the configurable decklist-visibility setting (briefing §8a #6 — defaults to hidden until a stage closes). Scope (global vs. per-season/per-stage) is a `decklists-technical.md` decision; the request/response shape below assumes a single toggle, extend it if the backend scopes the setting more granularly.

Request body:

```json
{ "hiddenUntilStageCloses": false }
```

Response `200`:

```json
{
  "hiddenUntilStageCloses": false,
  "updatedAt": "2026-08-26T09:20:00.000Z"
}
```

Any decklist previously served with `visible: false` becomes visible (or vice versa) on subsequent `GET /decklists/:decklistId` calls once this setting changes, without needing per-decklist edits.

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

Six tag types, declared once on the shared `baseApi` (see `frontend-architecture-technical.md`):

```ts
tagTypes: ['Standings', 'Stage', 'Player', 'Decklist', 'FinalTournament', 'AdminSettings']
```

Tagging plan:

| Endpoint | `providesTags` | `invalidatesTags` |
|---|---|---|
| `getStandings(seasonId)` | `[{ type: 'Standings', id: seasonId }]` | — |
| `getStage(stageId)` | `[{ type: 'Stage', id: stageId }]` | — |
| `getPlayer(playerId)` | `[{ type: 'Player', id: playerId }]` | — |
| `getDecklist(decklistId)` | `[{ type: 'Decklist', id: decklistId }]` | — |
| `getFinalTournament(seasonId)` | `[{ type: 'FinalTournament', id: seasonId }]` | — |
| `triggerMeleeSync` (mutation) | — | `['Standings', 'Stage', 'Player', 'Decklist', 'FinalTournament']` |
| `resolvePlayerMatch` (mutation) | — | `['Player', 'Standings']` |
| `setDecklistVisibility` (mutation) | `[{ type: 'AdminSettings', id: 'decklist-visibility' }]` (query, for reading current setting in the admin UI) | `['Decklist']` (mutation) |

Unlike the original all-`GET` contract, the admin endpoints **are** RTK Query mutations, and their `invalidatesTags` is exactly what busts the public read cache after an admin action: a successful melee sync can change standings/stage/player/decklist/final-tournament data, resolving a player match can change player identity and therefore standings display, and toggling decklist visibility changes every decklist's servable content. This is new: the original read-only contract had no mutations and therefore no `invalidatesTags` at all; see `frontend-architecture-technical.md` for where the admin feature's API slice lives.

Tags still earn their keep the same two ways as before:

1. They give each cached entry a stable identity RTK Query can dedupe on (two components requesting `getStage('stage_2026_03')` share one cache entry and one in-flight request).
2. They set up the app for both admin-triggered invalidation (above) and any future manual refresh action (e.g. a "refresh standings" button dispatching `baseApi.util.invalidateTags(['Standings'])`) without needing to restructure the API layer later.

Default RTK Query cache behavior is used as-is: `keepUnusedDataFor` default (60s) is fine given the low traffic and small data size — no custom cache lifetimes configured for v1. Data does not go stale mid-session in a way that matters for this app (standings only change when an admin ingests a newly-closed stage on the backend, which does not happen while a visitor is browsing), so no polling (`pollingInterval`) is configured either.

## Related docs

- `frontend-architecture-technical.md` — where `baseApi` and each feature's endpoint file live, and the routing that maps to these ids.
- `security-fe-technical.md` — CSP `connect-src`/`img-src` values needed to actually reach this API and Scryfall's image CDN.
- `hosting-deployment-fe-technical.md` — how `VITE_API_BASE_URL` is set per environment.
- `prem-league-tracker-be/docs/league-scoring-technical.md`, `tournament-stage-technical.md`, `decklists-technical.md`, `security-technical.md`, and the backend's player-profile docs — actual source of truth for all data shapes above, including the real auth mechanism, `Season` model, `isFinal` rules, and decklist-visibility enforcement.
