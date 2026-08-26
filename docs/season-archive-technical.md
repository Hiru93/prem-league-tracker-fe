# Season Archive — Technical

See `season-archive-overview.md` for the product description. New doc pair, second corner-case review (2026-08-26).

## Stack context

React + Redux Toolkit + RTK Query + React Router, per `frontend-architecture-technical.md`.

## Route

- Path: `/leagues/:leagueSlug/seasons`.
- Component: `SeasonArchivePage`.

## Component structure

```
SeasonArchivePage
├─ SeasonListEntry[]           (name/year, active badge, short summary, click-through)
├─ LoadingSkeleton
├─ ErrorBanner
└─ EmptyState                  (shouldn't occur — a league always has at least one season, per data-model-technical.md — but must render gracefully)
```

`SeasonListEntry` links to `/leagues/:leagueSlug?season=:seasonId` (reusing `league-standings-technical.md`'s existing season-selector query param — this page is a *navigation entry point* into that page's season scoping, not a separate standings implementation) rather than introducing a second, parallel "historical standings" route/component.

## Data fetching (RTK Query)

```ts
// features/seasonArchive/seasonArchiveApi.ts
getSeasons: builder.query<SeasonSummary[], { leagueSlug: string }>({
  query: ({ leagueSlug }) => `leagues/${leagueSlug}/seasons`,
  providesTags: ['Season'],
}),
```

```ts
type SeasonSummary = {
  seasonId: string;
  name: string;
  year: number;
  isActive: boolean;
  startsAt: string | null;
  endsAt: string | null;
};
```

Matches `GET /leagues/:leagueSlug/seasons` in `backend-api-contract-technical.md` exactly. Note the response as currently documented does **not** include a per-season summary (final-tournament champion, top standings) — `SeasonListEntry`'s "short summary" line (per the overview doc) needs either an additional field added to that endpoint's response, or a per-entry follow-up call to `GET /leagues/:leagueSlug/final-tournament/:seasonId` for finished seasons. Flagged here rather than guessed: whoever implements this should confirm with `backend-api-contract-technical.md`'s owner which approach is preferred (a single enriched list response is the better fit for this page's "just list them" simplicity, and avoids N+1 requests for a league with many past seasons) before building against a per-entry fetch.

## Loading / error / empty states

- `isLoading` → `LoadingSkeleton`.
- `isError` → `ErrorBanner` with `refetch()`.
- `data.length === 0` → `EmptyState` — not expected (every league has at least one season once created, per `prem-league-tracker-be/docs/data-model-technical.md`) but handled defensively, consistent with every other list page in this app.

## Cross-references

- `league-standings-technical.md` — the page a season entry navigates into, and the season-selector query param this page reuses rather than duplicating.
- `final-tournament-technical.md` — a past season's champion/results, referenced from a season summary.
- `backend-api-contract-technical.md` — the authoritative `GET /leagues/:leagueSlug/seasons` shape, and the open question (above) about whether it needs a summary field added.
