# Player Profile — Technical

See `player-profile-overview.md` for the product description.

## Route

- Path: `/players/:playerId`.
- Component: `PlayerProfilePage`.

## Component structure

```
PlayerProfilePage
├─ PlayerHeader
│   ├─ PlayerName
│   ├─ TotalPointsBadge
│   ├─ RankBadge                   (e.g. "3rd of 24")
│   └─ QualifyingBadge             (shown only if within Top-8, see below)
├─ StageHistoryTable
│   └─ StageHistoryRow[]           (stage, placement, points, decklist link)
├─ LoadingSkeleton
├─ ErrorBanner
└─ EmptyState                      (player exists but has 0 stages attended)
```

## Data fetching (RTK Query)

```ts
getPlayer: builder.query<PlayerProfile, string /* playerId */>({
  query: (playerId) => `players/${playerId}`,
  providesTags: (result, error, playerId) => [{ type: 'Player', id: playerId }],
}),
```

Expect `PlayerProfile` (per `backend-api-contract-technical.md`) to look
roughly like:

```ts
type StageHistoryEntry = {
  stageId: string;
  stageName: string;
  placement: number;
  points: number;
};
type PlayerProfile = {
  playerId: string;
  playerName: string;
  totalPoints: number;
  stagesAttended: StageHistoryEntry[];
};
```

In the component:

```ts
const { playerId } = useParams<{ playerId: string }>();
const { data: player, isLoading, isError, refetch } = useGetPlayerQuery(playerId!, {
  skip: !playerId,
});
```

## Rank and Top-8 status

The backend endpoint for a single player may or may not include this
player's league-wide `rank` and `isTopEight` flag directly (check
`backend-api-contract-technical.md` first — if the contract already returns
it, use it directly and skip the client-side derivation below).

If the per-player endpoint does **not** include rank/Top-8 status, derive it
client-side by also calling the standings endpoint and locating this player
within it, reusing the exact same ranking function documented in
`league-standings-technical.md` (`rankPlayers`) rather than reimplementing
tie-break logic a second time:

```ts
const { data: standings } = useGetStandingsQuery();
const ranked = useMemo(() => (standings ? rankPlayers(standings) : []), [standings]);
const playerRank = useMemo(
  () => ranked.find((r) => r.playerId === playerId),
  [ranked, playerId]
);
const isTopEight = playerRank ? playerRank.rank <= 8 : false;
```

Move `rankPlayers` into a shared module (e.g. `src/features/standings/rank.ts`)
imported by both `LeagueStandingsPage` and `PlayerProfilePage`, so the
tie-break rule is defined once. This avoids the rank shown on a player's
profile ever disagreeing with the rank implied by their row on the standings
table.

Prefer having the backend return `rank`/`isTopEight` directly on the player
endpoint if that's what `backend-api-contract-technical.md` specifies — the
client-side derivation above is a fallback for if it doesn't, not the
preferred approach, since it costs an extra request and duplicates data the
backend already has to compute for the standings endpoint anyway.

## Player identity / reconciliation

The `playerId` in the URL and in all links pointing here is the backend's
reconciled player identifier — a single stable ID per real person, even if
that person registered under different names/spellings on melee.gg across
different stages. The frontend never attempts to merge or match player
identities itself; it always identifies a player purely by this ID and
displays whatever `playerName` the backend returns for it. See
`player-technical.md` in the backend repo
(`prem-league-tracker-be/docs/player-technical.md`) for how melee.gg
registrations get reconciled into one `playerId`, and
`backend-api-contract-technical.md` for how that ID surfaces in API
responses (standings rows, stage placements rows, and this endpoint all use
the same `playerId` value for the same person, which is what makes the
cross-linking between these pages consistent).

## StageHistoryTable

- Rendered directly from `player.stagesAttended`, in the order the backend
  provides (expected chronological; if not guaranteed by the contract, sort
  by `stageId`/date client-side — confirm ordering guarantee in
  `backend-api-contract-technical.md`).
- Each row's decklist link goes to
  `/stages/:stageId/players/:playerId/decklist` (see
  `decklists-technical.md`), constructed from the row's `stageId` and the
  page's own `playerId`.
- `stagesAttended.length` is the same "stages attended" count shown on the
  standings page for this player — no separate calculation needed; it's
  simply `array.length` of the list already being rendered.

## Loading / error / empty states

- `isLoading` → `LoadingSkeleton` (header placeholder + a few placeholder
  history rows).
- `isError` → if the error is a 404 (unknown `playerId`), render a distinct
  "Player not found" state with a link back to the standings page, rather
  than the generic `ErrorBanner`. Other errors → `ErrorBanner` with
  `refetch()`.
- `player.stagesAttended.length === 0` (a reconciled player record exists,
  e.g. from a very recent sync, but no stage results are attached yet) →
  render the header normally (0 total points, no rank / rank undefined) and
  `EmptyState` in place of `StageHistoryTable` ("This player hasn't recorded
  any stage results yet").

## Edge cases

- **Player qualifies for Top-8 with a tie at exactly rank 8** (see
  `league-standings-technical.md`'s tie handling): `QualifyingBadge` shows
  based on the shared `rank <= 8` check, so a player tied at rank 8 shows as
  qualifying, consistent with how the standings table renders that boundary.
- **`playerId` in the URL doesn't match the canonical form** (e.g. a stale
  bookmark from before a backend-side player merge changed IDs): this is a
  backend reconciliation concern, not a frontend one — the frontend simply
  surfaces whatever the API returns for that ID (404 if it's gone) per the
  "Player not found" state above. If the backend contract defines a redirect/
  alias mechanism for merged player IDs, follow `backend-api-contract-technical.md`
  for how that's signaled (e.g. a 301-equivalent response field) rather than
  assuming one exists.

## Cross-references

- `league-standings-technical.md` — source of the ranking/tie-break logic
  reused here.
- `tournament-stage-technical.md` — the per-stage view this page's rows
  summarize a subset of.
- `decklists-technical.md` — destination of each stage row's decklist link.
- `backend-api-contract-technical.md` — exact endpoint/response shapes.
- `prem-league-tracker-be/docs/player-technical.md` — backend player
  reconciliation logic (identity resolution) referenced above.
