# Final Tournament — Technical

See `final-tournament-overview.md` for the product description. New doc area
added by §8a decision 2 in the project briefing. Points shown or implied
anywhere on this page are for informational/display purposes only; this page
must never contribute a value that feeds
`league-standings-technical.md`'s totals.

## Display-only boundary (read this first)

The final tournament is ingested like a regular stage but is flagged
`isFinal: true` on its stage record (see `tournament-stage-technical.md`).
Per `prem-league-tracker-be/docs/league-scoring-technical.md`, `isFinal`
stages are excluded server-side from the points aggregation behind
`GET /standings` and `GET /players/:playerId`. This page:

- Never calls, derives from, or cross-checks against the standings endpoint
  to compute anything shown here — it renders the final's own results
  endpoint (below) exclusively.
- Never renders a "points earned" figure implying league-points impact for a
  final placement — only the final's own placement/ordering and (if the
  data includes it) match/bracket detail.
- If a future change ever needs to show "this player's league rank" next to
  their final placement for context, that must be a clearly separate,
  explicitly-labeled value fetched from the standings/player endpoints, never
  computed from or blended with final-tournament data.

## Route

- Path: `/leagues/:leagueSlug/final` (per `frontend-architecture-technical.md`'s route table — added 2026-08-26 as this page's own dedicated route, confirming the corner-case review's decision that the final gets a real page rather than being folded into another screen). One final per season, scoped implicitly to
  the current/selected season the same way `league-standings-technical.md`
  resolves "current"; a past season's final is reached via that season's
  context, e.g. `/leagues/:leagueSlug/final?season=:seasonId`, mirroring the season-selector
  pattern documented there — or via `season-archive-technical.md`'s past-season browsing.
- Component: `FinalTournamentPage`.

## Component structure

```
FinalTournamentPage
├─ ChampionCallout                 (highlighted 1st-place player)
├─ FinalStandingsTable
│   └─ FinalStandingsRow[]         (placement, player name+link, decklist link)
├─ BracketView                     (optional — only if match/pairing data is available)
├─ LoadingSkeleton
├─ ErrorBanner
└─ EmptyState                      ("final not yet played" / Top-8 not yet finalized)
```

- `FinalStandingsRow`'s player-name link goes to `/leagues/:leagueSlug/players/:playerId` (see
  `player-profile-technical.md`); its decklist link follows the same
  `/leagues/:leagueSlug/decklists/:decklistId` pattern as a regular stage
  (see `decklists-technical.md`), using the final's own `stageId` — the final
  is a real melee.gg-sourced stage, so decklist visibility rules (hidden
  until stage closes / admin override) apply identically here.
- `TournamentStagePage` (see `tournament-stage-technical.md`) links or embeds
  a `FinalStageSummary` component into this page's route when its viewed
  stage has `isFinal: true`, rather than this page reimplementing stage
  navigation.

## Data fetching (RTK Query)

```ts
// features/finalTournament/finalTournamentApi.ts
getFinalTournament: builder.query<FinalTournamentResult, { leagueSlug: string; seasonId?: string }>({
  query: ({ leagueSlug, seasonId }) =>
    `leagues/${leagueSlug}/final${seasonId ? `?season=${seasonId}` : ''}`,
  providesTags: ['FinalTournament'],
}),
```

Expect a shape resembling:

```ts
type FinalStandingEntry = {
  playerId: string;
  playerName: string;
  placement: number;      // 1..8, this event's own placement
  decklistId: string | null;
};
type FinalTournamentResult = {
  stageId: string;        // the isFinal stage this corresponds to
  seasonId: string;
  championPlayerId: string;
  standings: FinalStandingEntry[];
  playedAt: string | null; // null if not yet played
};
```

Treat field names/nesting as illustrative — confirm the authoritative shape
in `backend-api-contract-technical.md` (being updated alongside this doc)
before implementing. Deliberately, this type has **no points field** — the
absence is intentional, reinforcing the display-only boundary above; do not
add one speculatively.

## Champion callout

`ChampionCallout` renders the `standings` entry matching `championPlayerId`
(normally `placement === 1`, but match on the explicit `championPlayerId`
field rather than assuming placement 1 always equals champion, in case a
disqualification/forfeit edge case is ever modeled) with a distinct visual
treatment (trophy iconography, larger name) and a link to that player's
profile.

## Loading / error / empty states

- `isLoading` → `LoadingSkeleton`.
- `isError` → `ErrorBanner` with `refetch()`.
- `playedAt === null` (Top-8 determined but final not yet played, or season
  still in progress) → `EmptyState` variant that, where possible, shows the
  *current* Top-8 standing (re-using `league-standings-technical.md`'s data
  for "who's currently qualifying," clearly labeled as provisional/live
  rather than final-tournament results) rather than a bare "nothing here."
  This is the one place this page legitimately reads standings data — for a
  "not yet decided" placeholder, never to compute a shown final result.
- No final exists yet for the season at all (very early season) → simpler
  `EmptyState` ("The season final hasn't been determined yet").

## Edge cases

- **Fewer than 8 confirmed qualifiers** (e.g. a tie at rank 8 per
  `league-standings-technical.md`'s tie-break rule means more than 8 players
  are nominally eligible): how ties at the Top-8 boundary are resolved into
  exactly 8 final-tournament seats is a league-organizer/backend ingestion
  concern (melee.gg registration reflects who actually played), not something
  this page decides — it renders whatever `standings` array the final
  endpoint returns, however many entries that is.
- **A qualifying player didn't show up to the final**: reflected however
  melee.gg recorded it (e.g. a bottom placement, a DNP marker) — the page
  renders the data as given, same faithful-rendering principle as
  `tournament-stage-technical.md`'s handling of stage ties.
- **Decklist hidden for a final-stage player**: identical handling to a
  regular stage — see `decklists-technical.md`'s hidden-state section.

## Cross-references

- `league-standings-technical.md` — the points-based standings that
  determine the Top 8 who play the final; explicitly not affected by this
  page's data. Also see `prem-league-tracker-be/docs/league-scoring-technical.md`
  for the backend-side exclusion of `isFinal` stages from scoring.
- `tournament-stage-technical.md` — the `isFinal` flag and how a regular
  stage page hands off to this one.
- `player-profile-technical.md`, `decklists-technical.md` — linked-to pages
  reused here for player and decklist detail.
- `backend-api-contract-technical.md` — authoritative endpoint/response
  shape for the final tournament data.
