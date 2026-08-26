# Tournament Stage — Technical

See `tournament-stage-overview.md` for the product description. Points shown
on this page are pre-computed by the backend using the field-size-scaled
formula in the architecture memo (`ceil(BASE_POINTS * (N - placement + 1) / N)`,
floored at 1); this page never performs that calculation — see
`backend-api-contract-technical.md` for the exact fields the stage-results
endpoint returns.

## `isFinal` stages (2026-08-26 decision)

Per §8a decision 2, the season-ending Top-8 final tournament is ingested like
any other stage but flagged `isFinal: true` on the stage record (see
`backend-api-contract-technical.md` and the backend's
`league-scoring-technical.md`, which excludes `isFinal` stages from the
points aggregation). This page must not present a final stage's placements as
if they earned league points:

- When `StageMeta`/`StagePlacements` for the currently viewed `stageId` has
  `isFinal: true`, `PlacementsTable` either (a) does not render its usual
  "Points earned" column at all for this stage, or (b) renders it but with a
  visible note that these placements are for the final only and are excluded
  from league standings — pick (a) for a cleaner UI, since the two states
  (regular stage vs. final) look meaningfully different anyway.
- Instead of (or alongside) the placements table, an `isFinal` stage links to
  (or embeds a compact summary card for) the dedicated
  `final-tournament-technical.md` page/component, which is the canonical
  place the final's bracket/standings and champion callout live. Preferred
  approach: `TournamentStagePage` detects `isFinal` and renders a
  `FinalStageSummary` component (stage meta + a "View Final Tournament →"
  link to `/final`, see `final-tournament-technical.md`) in place of the
  normal `PlacementsTable`, rather than duplicating the bracket rendering
  logic on this page.
- `StageSelector` may visually distinguish the final stage in its list (e.g.
  a trophy icon/badge) so users don't mistake it for a regular tappa before
  navigating into it.

## i18n (2026-08-26 decision)

Per §8a decision 5, `StageMeta` labels, `PlacementsTable` column headers
("Placement"/"Player"/"Points"/"Decklist"), the final-stage note/link text,
and all loading/error/empty-state copy on this page are sourced from the
`en`/`it` string sets (see `frontend-architecture-technical.md`), not
hardcoded — including the stage name/date if the backend ever localizes those,
otherwise dates are formatted via the i18n library's locale-aware formatter.

## Route

- Path: `/stages/:stageId`.
- Component: `TournamentStagePage`.
- `stageId` is a route param read via React Router's `useParams<{ stageId: string }>()`.

## Component structure

```
TournamentStagePage
├─ StageSelector                   (list/dropdown of all stages; navigates via <Link>/navigate())
├─ StageMeta                       (stage name/number, date, field size — if provided by API)
├─ PlacementsTable
│   └─ PlacementsTableRow[]        (placement, player name+link, points, decklist link)
├─ LoadingSkeleton
├─ ErrorBanner
└─ EmptyState                      ("stage not yet played" / no results)
```

- `StageSelector` needs the list of all stages (id + label, e.g. "Stage 3") to
  render itself. This is a separate, small, cheap query (e.g.
  `useGetStagesQuery()`) from the detailed per-stage results query, so the
  selector can render immediately without waiting on the (potentially larger)
  placements payload, and so it can be reused/cached across stage navigations
  without refetching.
- Each `PlacementsTableRow`'s player name links to `/players/:playerId`
  (see `player-profile-technical.md`), and has a separate link/button to the
  decklist for that player at this stage: `/stages/:stageId/players/:playerId/decklist`
  (see `decklists-technical.md` for that route and page).

## Data fetching (RTK Query)

```ts
getStages: builder.query<StageSummary[], void>({
  query: () => 'stages',
  providesTags: ['Stage'],
}),

getStagePlacements: builder.query<StagePlacements, string /* stageId */>({
  query: (stageId) => `stages/${stageId}/placements`,
  providesTags: (result, error, stageId) => [{ type: 'Stage', id: stageId }],
}),
```

`StageSummary` and `StagePlacements` types mirror
`backend-api-contract-technical.md`'s definitions — import/reuse rather than
redefine. Expect `StagePlacements` to include, per the memo's scoring model,
something like `stageId`, field size (`playerCount`), and a `placements`
array of `{ playerId, playerName, placement, points }`.

In the component:

```ts
const { stageId } = useParams<{ stageId: string }>();
const { data: stages } = useGetStagesQuery();
const { data: placements, isLoading, isError, refetch } = useGetStagePlacementsQuery(stageId!, {
  skip: !stageId,
});
```

## Navigation between stages

`StageSelector` renders each stage as a `<Link to={`/stages/${stage.id}`}>`
(or uses `useNavigate()` on selection change for a `<select>`-style control).
Switching stages is a route change, not local state — this keeps the URL
shareable/bookmarkable to a specific stage, and lets the browser back button
move between previously viewed stages naturally. RTK Query's cache means
re-visiting a previously loaded stage within the cache lifetime does not
trigger a new network request.

No Redux slice is needed here: which stage is "selected" is fully derived
from the URL param, not duplicated into app state.

## Loading / error / empty states

- While `getStages` is loading, `StageSelector` can render a lightweight
  skeleton (a row of placeholder chips) — this should resolve quickly since
  it's a small payload.
- While `getStagePlacements` is loading for the current `stageId`,
  `PlacementsTable`'s area shows `LoadingSkeleton`; `StageSelector` (if
  already loaded) stays interactive so the user isn't blocked from switching
  stages again while one loads.
- `isError` on placements → `ErrorBanner` with `refetch()`. Do not block the
  `StageSelector` on this error — a broken single stage shouldn't prevent
  navigating to a different one.
- Placements resolved but empty (`placements.length === 0`) → `EmptyState`
  ("This stage hasn't been played yet" or "No results recorded for this
  stage").
- Invalid/unknown `stageId` (404 from backend, or not present in the
  `getStages` list) → render a distinct "Stage not found" state rather than
  a generic error, and offer a link back to `league-standings-overview.md`'s
  page or the stage selector's first valid entry.

## Edge cases

- **A player with a placement but no decklist link resolvable** (decklist not
  ingested, or the row's decklist reference is null per the API contract):
  render the decklist link as disabled/absent with a "no decklist available"
  affordance rather than a dead link — see `decklists-technical.md`'s note on
  missing decklists for the equivalent state on that page.
- **Ties within a stage** (two players sharing a placement number, e.g. two
  players both eliminated at the same round in a bracket, or a melee.gg
  tie-break quirk): the page displays whatever `placement` value the backend
  provides per row as-is; it does not attempt to detect or re-rank ties
  itself. If two rows show the same placement number, that's expected,
  faithful rendering of the source data.
- **Field size of 1** (a degenerate/test stage): formula still resolves
  server-side to a defined number; the frontend has no special case since it
  never computes the formula itself.
- **Very large field (100+ players)**: `PlacementsTable` should support
  virtualization or at least avoid layout thrash for large row counts, but
  this is a performance nicety, not a correctness requirement, given the
  stated ~100 visits/day traffic profile means field sizes are realistically
  small (friend-league scale).

## Cross-references

- `decklists-technical.md` — destination of each row's decklist link.
- `player-profile-technical.md` — destination of each row's player-name link.
- `league-standings-technical.md` — where this stage's points roll up into
  the league total (not applicable for `isFinal` stages).
- `final-tournament-technical.md` — where an `isFinal` stage's results are
  actually displayed (bracket/standings, champion callout).
- `backend-api-contract-technical.md` — exact endpoint/response shapes,
  including the `isFinal` flag.
