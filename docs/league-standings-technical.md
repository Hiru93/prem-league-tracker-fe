# League Standings — Technical

See `league-standings-overview.md` for the product description. This doc
covers implementation: routing, components, data fetching, and state.

## Stack context

React + Redux Toolkit + RTK Query + React Router, per the project's
architecture decisions (see `frontend-architecture-technical.md`). This page
needs no client-computed derived state beyond sorting/formatting — all
scoring math (points, totals) is performed by the backend. See
`backend-api-contract-technical.md` for the exact standings endpoint shape;
this doc assumes (and you should confirm against that file) a response
resembling a list of `{ playerId, playerName, totalPoints, stagesAttended }`
entries, already aggregated server-side.

## Season scoping (2026-08-26 decision)

Per §8a decision 4 (multi-season support) in the project briefing, standings
are no longer a single all-time list — they are scoped to a `Season`. The
page defaults to the **current active season** (whatever the backend flags
as active/open — see `backend-api-contract-technical.md` for the exact field
once that doc is updated) rather than requiring the visitor to pick one.

- Route: keep `/` (or `/standings`) as the default route for the current
  season, with an optional `?season=:seasonId` query param (or a
  `SeasonSelector` control, similar in spirit to `StageSelector` in
  `tournament-stage-technical.md`) to view a past season's final standings.
- `getStandings` becomes parameterized by season, e.g.
  `useGetStandingsQuery(seasonId)` where `seasonId` defaults to `undefined`/
  `'current'` and the backend resolves that to the active season server-side —
  do not have the frontend guess which season is "current" by date math.
- Rank/Top-8/tie-break logic (`rankPlayers`) is unchanged, but is now always
  computed **within one season's** `standings` array — never merge entries
  across seasons.
- A season switch is a data refetch (new `seasonId` param), not a route
  change to a different page — the page identity ("league standings") stays
  the same, only the season in view changes.

## i18n (2026-08-26 decision)

Per §8a decision 5, all user-facing strings on this page (table headers —
Rank/Player/Total Points/Stages Attended, the empty-state message, error
banner text, the season selector label) are sourced from the `en`/`it` string
sets defined in `frontend-architecture-technical.md`'s i18n setup, not
hardcoded. Numbers (points, rank ordinals) and dates (if a season's date
range is shown) should be formatted via the i18n library's locale-aware
formatting rather than manual string concatenation, so ordinals/pluralization
read correctly in both languages.

## Route

- Path: `/leagues/:leagueSlug` (per `frontend-architecture-technical.md`'s route table — this is the entry point *into* a league, not the site's landing route; the site's actual landing route is `/`, the league picker, see `league-picker-technical.md`).
- Component: `StandingsPage` (renamed from `LeagueStandingsPage` — "league" is now implicit in every route under `/leagues/:leagueSlug`, so the component names in this feature area dropped the redundant prefix; see `frontend-architecture-technical.md`'s file tree).
- `leagueSlug` is read via `useParams()` and passed to `getStandings` below — it is never used to filter/derive anything client-side, purely a routing/query key.

## Component structure

```
LeagueStandingsPage
├─ StandingsTable
│   ├─ StandingsTableHeader        (column headers, sort controls)
│   └─ StandingsTableRow[]         (one per player, Top-8 styling applied here)
├─ LoadingSkeleton                 (shown while query is pending)
├─ ErrorBanner                     (shown on query error, with retry action)
└─ EmptyState                      (shown when the resolved list has 0 players)
```

- `StandingsTableRow` wraps its contents in a React Router `<Link>` to
  `/players/:playerId` (see `player-profile-technical.md` for that route),
  making the whole row clickable, not just the name text.
- The Top-8 boundary is a pure rendering concern: after client-side sorting
  and tie-break ordering (see below) produce a final ordered array, rows at
  index `0..7` (0-based) render with a `topEight` modifier class/prop; rows at
  index `8+` render normally. A visual divider can be rendered between index 7
  and 8 rather than (or in addition to) per-row styling.

## Data fetching (RTK Query)

Define (or consume, if already defined in the shared API slice) an endpoint,
e.g.:

```ts
// features/standings/standingsApi.ts (injectEndpoints on baseApi, per frontend-architecture-technical.md)
getStandings: builder.query<StandingsEntry[], { leagueSlug: string; seasonId?: string }>({
  query: ({ leagueSlug, seasonId }) => ({
    url: `leagues/${leagueSlug}/seasons/${seasonId ?? 'current'}/standings`,
    // seasonId omitted/'current' resolves server-side to the league's active season — see Season scoping above
  }),
  providesTags: ['Standings'],
}),
```

`StandingsEntry` type matches whatever `backend-api-contract-technical.md`
defines for the standings response — do not redefine the shape here, import/
mirror it from the shared API types module.

In the component:

```ts
const { leagueSlug } = useParams();
const [seasonId] = useSearchParams(); // or the SeasonSelector's own state, per "Season scoping" above
const { data: standings, isLoading, isError, refetch } = useGetStandingsQuery({ leagueSlug, seasonId });
```

No Redux slice (local UI state) is required for the base table — sort order
can be plain component state (`useState`) since it's ephemeral, page-local
display preference, not app state that needs to be shared or persisted.

```ts
const [sortKey, setSortKey] = useState<'points' | 'name' | 'stages'>('points');
const [sortDir, setSortDir] = useState<'asc' | 'desc'>('desc');
```

If a future requirement needs sort preference persisted across navigation
(e.g. remembered when returning from a player profile), promote this to a
small Redux Toolkit slice (`uiSlice` with `standingsSort: { key, dir }`)
rather than RTK Query state, since it's UI preference, not server data.

## Ranking and tie-break logic

Regardless of the user's chosen display sort, **rank numbers** and **Top-8
membership** are always computed from the league rule (total points desc,
then stages attended desc), not from whatever column the user happens to be
sorting by. Compute this once from the raw `standings` array before applying
any user-driven display sort:

```ts
function rankPlayers(entries: StandingsEntry[]): RankedEntry[] {
  const ordered = [...entries].sort((a, b) =>
    b.totalPoints - a.totalPoints || b.stagesAttended - a.stagesAttended
  );
  const ranked: RankedEntry[] = [];
  let rank = 0;
  let prev: { points: number; stages: number } | null = null;
  ordered.forEach((entry, i) => {
    const isTiedWithPrev =
      prev !== null &&
      entry.totalPoints === prev.points &&
      entry.stagesAttended === prev.stages;
    if (!isTiedWithPrev) rank = i + 1; // standard competition ranking (1,2,2,4)
    ranked.push({ ...entry, rank });
    prev = { points: entry.totalPoints, stages: entry.stagesAttended };
  });
  return ranked;
}
```

- A genuine dead tie (same points AND same stages attended) results in both
  players sharing the same `rank` number (competition ranking, e.g.
  `1, 2, 2, 4`) and both may fall exactly on the Top-8 boundary. Per the
  architecture memo, the UI does **not** invent a further tiebreak; if two
  players share rank 8, both are shown with Top-8 styling (better to
  over-include at the boundary than silently exclude one of two tied
  players). Consider a small note/tooltip on such boundary ties indicating
  "tied — pending organizer ruling," but this is a nice-to-have, not required
  for correctness.
- `rankPlayers` output (`RankedEntry[]`, i.e. `StandingsEntry & { rank: number }`)
  is what feeds both the Top-8 styling and the "rank" column, independent of
  the user's chosen display sort key.
- The user-facing sort (`sortKey`/`sortDir`) only reorders which row appears
  where visually; it never changes the `rank` value attached to a row, nor
  which rows are flagged `topEight`.

## Loading / error / empty states

- `isLoading` → render `LoadingSkeleton` (a table-shaped skeleton with
  shimmering placeholder rows; avoid a bare spinner since the table layout is
  known ahead of time).
- `isError` → render `ErrorBanner` with a human-readable message and a
  "Retry" button calling `refetch()`. Do not render a stale/partial table
  alongside the error.
- `data` resolved but `data.length === 0` → render `EmptyState` ("No stages
  have been played yet").

## Edge cases

- **Single player league / single stage played**: rank logic still works
  (trivially rank 1 for whoever exists); Top-8 styling applies to all rows if
  fewer than 8 players exist — no special-casing needed since `index < 8`
  naturally covers "fewer than 8 total."
- **Player with 0 points but stages attended > 0**: still ranked and listed
  normally (a player can score a minimum of 1 point per attended stage per
  the scoring floor in the memo, so 0 total points should not actually occur
  once they've attended ≥1 stage — treat a 0-point entry with stages
  attended > 0 as a data anomaly worth logging, not a UI branch).
- **Duplicate `playerId` in the response**: should not happen (backend
  reconciliation, see `player-technical.md` in the backend repo), but if it
  did, React key collisions would surface it during development — use
  `playerId` as the React `key` for `StandingsTableRow` so this fails loudly
  rather than silently.

## Cross-references

- `league-picker-technical.md` — how a visitor arrives at `:leagueSlug` in the first place.
- `player-profile-technical.md` — the destination of each row's link (now `/leagues/:leagueSlug/players/:playerId`), and how
  it independently re-derives/fetches this same player's rank, also scoped to
  a season.
- `tournament-stage-technical.md` — where the underlying per-stage points
  that sum into `totalPoints` are displayed per-stage, and where the `isFinal`
  stage flag is documented (final-tournament results are excluded from this
  page's totals). `excluded` stages (backend `Stage.excluded`) are likewise never reflected in `totalPoints` — the backend's aggregation already filters them out server-side, so this page never needs to filter by `excluded` itself.
- `final-tournament-technical.md` — the display-only Top-8 final results page;
  explicitly does **not** feed into the totals shown here.
- `backend-api-contract-technical.md` — exact response shape for the
  standings endpoint, including the league/season path parameters.
