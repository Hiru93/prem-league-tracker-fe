# Frontend Architecture — Technical

Stack (per the shared architecture decisions memo): React + Redux Toolkit, RTK Query for backend API calls, React Router for routing, built as a static SPA and deployed to GitHub Pages (see `hosting-deployment-fe-technical.md`).

## Folder / module breakdown

Organized primarily by **domain feature**, not by technical layer. Each feature folder owns its API slice, its UI components, and any feature-local client state.

```
src/
  api/
    baseApi.ts              # RTK Query base API: createApi(), baseQuery, tagTypes
  app/
    store.ts                 # configureStore, root reducer
    hooks.ts                 # typed useAppDispatch / useAppSelector
    router.tsx                # React Router route tree (see Routing below)
  features/
    standings/
      standingsApi.ts         # injectEndpoints on baseApi: getStandings
      StandingsPage.tsx        # route-level container: fetches + composes
      StandingsTable.tsx        # presentational: renders given rows
      standingsSlice.ts (optional) # only if there's real client-only UI state, e.g. sort column
    stages/
      stagesApi.ts             # getStage(stageId), getStageList (if needed)
      StagePage.tsx
      StagePlacementsTable.tsx
    players/
      playersApi.ts             # getPlayer(playerId)
      PlayerPage.tsx
      PlayerStageHistory.tsx
    decklists/
      decklistsApi.ts             # getDecklist(decklistId)
      DecklistPage.tsx
      DecklistCardList.tsx
      DecklistCard.tsx              # renders one card (name, mana cost, image)
  components/                       # shared, domain-agnostic presentational components
    Spinner.tsx
    ErrorMessage.tsx
    PageLayout.tsx
    NotFound.tsx
  types/
    api.ts                          # shared TS types mirroring backend-api-contract-technical.md response shapes
  main.tsx
  App.tsx
```

Rules of thumb:
- A new domain area (e.g. a future "seasons" or "admin" area) gets its own folder under `features/`.
- `api/baseApi.ts` is the single `createApi()` call; every feature's `*Api.ts` file uses `baseApi.injectEndpoints(...)` rather than creating separate `createApi()` instances. This keeps one shared cache and one shared middleware registration in the store.
- `components/` is for components with zero domain knowledge (a spinner doesn't know what a "stage" is). Anything that renders standings/stage/player/decklist-shaped data lives under its `features/` folder, even if only used once — it can be promoted to `components/` later if it turns out to be reused across features.

## Redux slice vs. local component state — decision rule

| Kind of state | Where it lives |
|---|---|
| Anything that comes from the backend (standings rows, stage placements, decklist contents, player profile) | RTK Query cache (`*Api.ts` endpoints), **not** a slice. Never copy RTK Query data into a slice "to make it easier to use" — read it directly via the generated hooks (`useGetStandingsQuery()`, etc.). |
| UI state local to one component and not needed elsewhere (a dropdown's open/closed state, an input's current text before submit) | `useState` in the component. Default choice — most UI state ends up here. |
| UI state that must be shared across sibling/distant components but is **not** server data (e.g. a standings sort-column-and-direction that both the table header and a "reset sort" button need to read/write; a global "compact view" toggle) | A dedicated Redux slice (e.g. `standingsSlice.ts`) holding only that client-only UI state. Keep these slices small and named after the concern, not the feature (`standingsSortSlice` is fine to fold into `standingsSlice` if it's the only client state that feature needs). |

Concretely: this app should end up with **zero or very few** hand-written slices. RTK Query's `injectEndpoints` covers essentially all state that matters for this app, since the app is read-only and has no client-side-authored data.

## RTK Query setup

`src/api/baseApi.ts`:

```ts
import { createApi, fetchBaseQuery } from '@reduxjs/toolkit/query/react';

export const baseApi = createApi({
  reducerPath: 'api',
  baseQuery: fetchBaseQuery({
    baseUrl: import.meta.env.VITE_API_BASE_URL, // e.g. https://prem-league-tracker-be.onrender.com/api
  }),
  tagTypes: ['Standings', 'Stage', 'Player', 'Decklist'],
  endpoints: () => ({}),
});
```

Each feature injects its endpoints and tags (see `backend-api-contract-technical.md` for the full tag/invalidation strategy and endpoint definitions — this file just fixes where that code lives). Example shape for one feature file:

```ts
// features/stages/stagesApi.ts
import { baseApi } from '../../api/baseApi';
import type { StageDetail } from '../../types/api';

export const stagesApi = baseApi.injectEndpoints({
  endpoints: (builder) => ({
    getStage: builder.query<StageDetail, string>({
      query: (stageId) => `/stages/${stageId}`,
      providesTags: (result, error, stageId) => [{ type: 'Stage', id: stageId }],
    }),
  }),
});

export const { useGetStageQuery } = stagesApi;
```

The store only needs to register `baseApi`'s reducer and middleware once, in `app/store.ts`:

```ts
import { configureStore } from '@reduxjs/toolkit';
import { baseApi } from '../api/baseApi';

export const store = configureStore({
  reducer: {
    [baseApi.reducerPath]: baseApi.reducer,
    // any hand-written slices go here
  },
  middleware: (getDefault) => getDefault().concat(baseApi.middleware),
});
```

## Routing

Using React Router (`createBrowserRouter` / `<RouterProvider>`). Route tree, defined in `app/router.tsx`:

| Path | Page component | Notes |
|---|---|---|
| `/` | `StandingsPage` | Overall league standings (home page). |
| `/stages/:stageId` | `StagePage` | One stage's placements. `stageId` is the backend's stage identifier (see `backend-api-contract-technical.md`). |
| `/players/:playerId` | `PlayerPage` | One player's profile and stage history. |
| `/decklists/:decklistId` | `DecklistPage` | One decklist's cards. Linked to from both `StagePage` (a placement row links to that player's decklist for that stage) and `PlayerPage`. |
| `*` | `NotFound` | Catch-all for unknown paths. |

Note on the base path (`/repo-name/`) and on `BrowserRouter` vs. a GitHub-Pages-specific fallback: see `hosting-deployment-fe-technical.md`, which is the authoritative doc for how routing interacts with GitHub Pages hosting. The router's `basename` option is set from the same `import.meta.env.BASE_URL` Vite exposes, so this file and the build config never drift apart.

## Component organization conventions

- **Container ("page") components** — one per route, named `*Page.tsx` (e.g. `StagePage.tsx`). Responsible for: reading route params, calling the relevant RTK Query hook(s), branching on `isLoading` / `isError` / data-present, and composing presentational components. Containers do not contain complex markup themselves beyond that branching and layout composition.
- **Presentational components** — named after what they render, not how (`StagePlacementsTable.tsx`, not `StagePlacementsTableContainer.tsx`). They receive data via props only — no RTK Query hooks, no `useAppSelector` for server data. This makes them trivially testable/storyboard-able with fixture data and keeps the "what calls the API" surface limited to page components.
- **Naming**: PascalCase for component files and exports; the file name matches the default export name. Non-component modules (`*Api.ts`, `*Slice.ts`, `types/*.ts`) use camelCase.
- **One component per file**, colocated with tightly-coupled sub-components only if they are not reused elsewhere (e.g. a tiny row-renderer used only inside one table may live in the same file as that table).

## Loading / error UI convention

Every page component follows the same branch order, sourced directly from RTK Query's query result flags (`isLoading`, `isError`, `error`, `data`) — see `backend-api-contract-technical.md` for the exact convention and the shared `<ErrorMessage>` / `<Spinner>` components in `components/`.

## Related docs

- `backend-api-contract-technical.md` — endpoint list, tag types, request/response shapes this architecture is built to consume.
- `hosting-deployment-fe-technical.md` — build config (`base`), router `basename`, and the GitHub Pages SPA routing fallback.
- `security-fe-technical.md` — rendering rules that apply to `DecklistCard.tsx` and any component rendering externally-sourced text.
