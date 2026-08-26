# League Picker — Technical

See `league-picker-overview.md` for the product description. New doc pair, second corner-case review (2026-08-26).

## Stack context

React + Redux Toolkit + RTK Query + React Router, per `frontend-architecture-technical.md`. This page needs no client-computed state at all — it renders exactly what the backend returns, in the order given.

## Route

- Path: `/` — the site's actual landing route (see `frontend-architecture-technical.md`'s route table; this supersedes the pre-multi-league assumption that `/` was the standings page).
- Component: `LeaguePickerPage`.

## Component structure

```
LeaguePickerPage
├─ LeagueCard[]                    (name, active-season preview, click-through)
├─ LoadingSkeleton
├─ ErrorBanner
└─ EmptyState                      ("No leagues are set up yet" — shouldn't happen in practice, but the page must not crash on an empty array)
```

`LeagueCard` wraps its contents in a React Router `<Link>` to `/leagues/:leagueSlug` (the standings page, see `league-standings-technical.md`) — the whole card is clickable, not just the league name.

## Data fetching (RTK Query)

```ts
// features/leaguePicker/leaguePickerApi.ts
getLeagues: builder.query<LeagueSummary[], void>({
  query: () => 'leagues',
  providesTags: ['League'],
}),
```

```ts
type LeagueSummary = {
  leagueId: string;
  slug: string;
  name: string;
  activeSeasonId: string | null;
  activeSeasonName: string | null;
};
```

Matches `GET /leagues` in `backend-api-contract-technical.md` exactly — do not redefine the shape here, import/mirror it from the shared API types module. `activeSeasonId`/`activeSeasonName` are `null` for a league currently between seasons; `LeagueCard` renders without the season-preview line in that case rather than showing "Season: null".

## Loading / error / empty states

- `isLoading` → `LoadingSkeleton` (a card-grid-shaped skeleton, not a bare spinner).
- `isError` → `ErrorBanner` with a "Retry" action calling `refetch()`.
- `data` resolved but `data.length === 0` → `EmptyState`. Not expected in practice (the platform launches with at least one league) but must render gracefully, not blank/crash — this is the same defensive posture the rest of the site takes toward empty API responses.

## Cross-references

- `league-standings-technical.md` — the destination route/page for each `LeagueCard`.
- `backend-api-contract-technical.md` — the authoritative `GET /leagues` shape.
- `admin-panel-technical.md` — `LeagueManagementPage`, the SUPER_ADMIN-only counterpart that creates the leagues this page lists; entirely separate route/component tree.
