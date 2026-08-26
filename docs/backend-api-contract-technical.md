# Backend API Contract — Technical

## Status and source of truth

**This document is a frontend-facing contract, not the backend's implementation spec.** The actual source of truth for the data model, scoring rules, and ingestion behavior lives in the backend repository, `prem-league-tracker-be`, specifically:

- `prem-league-tracker-be/docs/league-scoring-technical.md` — scoring formula, `BASE_POINTS` config, overall standings aggregation, top-8 cutoff and tie-break rules.
- `prem-league-tracker-be/docs/tournament-stage-technical.md` — stage/tappa data model and per-stage placement data.
- `prem-league-tracker-be/docs/decklists-technical.md` — decklist data model and Scryfall card data embedding.
- The backend's player-profile docs — player entity shape and stage-history aggregation.

This document exists so frontend work can start without waiting on backend implementation details, by defining concrete example payloads. **If this document and the backend docs / actual backend implementation ever disagree, the backend is correct and this document must be updated to match.** Whoever notices a drift should raise it rather than silently coding to whichever version is convenient.

All endpoints below are read-only (`GET`); there are no frontend-initiated writes.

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
- `404 Not Found` — requested stage/player/decklist id does not exist.
- `500 Internal Server Error` — unexpected backend failure.

No `401`/`403` — there is no authentication on read endpoints (public API, no login, per `security-fe-technical.md`).

### Pagination

Not used for v1. The league is small (~a few dozen players, single-digit-to-low-double-digit stages per season), so standings, stage placements, and a player's stage history are all returned in full, unpaginated, in one response. If this stops being true (many seasons of history), this doc and the backend docs should be revisited together to add pagination (e.g. `?page=&pageSize=` query params) — not introduced unilaterally by one side.

## Endpoints

### `GET /standings`

Overall league standings: every player who has attended at least one stage, ranked by total points across all stages (no stage dropped), per `league-scoring-technical.md`.

Response `200`:

```json
[
  {
    "playerId": "p_mattia",
    "playerName": "Mattia",
    "totalPoints": 284,
    "stagesAttended": 4,
    "rank": 1
  },
  {
    "playerId": "p_luca",
    "playerName": "Luca",
    "totalPoints": 271,
    "stagesAttended": 4,
    "rank": 2
  }
]
```

`rank` is pre-computed by the backend (including tie handling per `league-scoring-technical.md`'s tie-break rule) so the frontend never re-derives ranking order itself — it renders rows in the array order given, using `rank` only for display.

### `GET /stages/:stageId`

A single stage's (tappa's) placements.

Response `200`:

```json
{
  "stageId": "stage_2026_03",
  "name": "Tappa 3 — March 2026",
  "date": "2026-03-14",
  "fieldSize": 12,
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

`fieldSize` is the `N` used in the scoring formula (see `league-scoring-technical.md`) and is included so the UI can show it for context (e.g. "12 players"), not so the frontend recomputes points. `decklistId` may be `null` if no decklist was submitted/ingested for that player in that stage — the frontend must handle a missing decklist link (e.g. don't render a "view decklist" link).

Error case: `404` with the shape above if `stageId` doesn't exist.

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

Four tag types, declared once on the shared `baseApi` (see `frontend-architecture-technical.md`):

```ts
tagTypes: ['Standings', 'Stage', 'Player', 'Decklist']
```

Tagging plan:

| Endpoint | `providesTags` |
|---|---|
| `getStandings` | `[{ type: 'Standings', id: 'LIST' }]` |
| `getStage(stageId)` | `[{ type: 'Stage', id: stageId }]` |
| `getPlayer(playerId)` | `[{ type: 'Player', id: playerId }]` |
| `getDecklist(decklistId)` | `[{ type: 'Decklist', id: decklistId }]` |

Since this is a read-only frontend with **no mutations**, there is no `invalidatesTags` side of the equation — the frontend never writes data that would need to bust another endpoint's cache. Tags here still earn their keep for two reasons:

1. They give each cached entry a stable identity RTK Query can dedupe on (two components requesting `getStage('stage_2026_03')` share one cache entry and one in-flight request).
2. They set up the app for a future manual refresh action (e.g. a "refresh standings" button that dispatches `baseApi.util.invalidateTags(['Standings'])`) without needing to restructure the API layer later.

Default RTK Query cache behavior is used as-is: `keepUnusedDataFor` default (60s) is fine given the low traffic and small data size — no custom cache lifetimes configured for v1. Data does not go stale mid-session in a way that matters for this app (standings only change when an admin ingests a newly-closed stage on the backend, which does not happen while a visitor is browsing), so no polling (`pollingInterval`) is configured either.

## Related docs

- `frontend-architecture-technical.md` — where `baseApi` and each feature's endpoint file live, and the routing that maps to these ids.
- `security-fe-technical.md` — CSP `connect-src`/`img-src` values needed to actually reach this API and Scryfall's image CDN.
- `hosting-deployment-fe-technical.md` — how `VITE_API_BASE_URL` is set per environment.
- `prem-league-tracker-be/docs/league-scoring-technical.md`, `tournament-stage-technical.md`, `decklists-technical.md`, and the backend's player-profile docs — actual source of truth for all data shapes above.
