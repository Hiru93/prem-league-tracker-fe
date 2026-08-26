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
    admin/
      adminApi.ts                     # login mutation + admin mutations (see below)
      adminAuthSlice.ts                # in-memory session/token state (see "Admin auth state")
      RequireAdmin.tsx                  # route-gating wrapper for protected admin routes
      LoginPage.tsx
      AdminDashboardPage.tsx
  components/                       # shared, domain-agnostic presentational components
    Spinner.tsx
    ErrorMessage.tsx
    PageLayout.tsx
    NotFound.tsx
    LanguageSwitcher.tsx             # i18n language toggle (see "i18n" below)
  i18n/
    index.ts                         # i18next.init() + language persistence (see "i18n" below)
    en/ ...
    it/ ...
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
| The current admin login session (token/session presence, the logged-in `adminUser`) | `features/admin/adminAuthSlice.ts` — a deliberate, small hand-written slice (see "Admin auth state" below). It's not server *data* in the RTK Query cache sense; it's client-held session state that gates UI and is read by `baseApi`'s `prepareHeaders`. |

Concretely: this app should end up with **zero or very few** hand-written slices — `adminAuthSlice` is one of the few legitimate exceptions, not a precedent for moving cacheable server data out of RTK Query. RTK Query's `injectEndpoints` covers essentially all state that matters for this app, since the app is read-mostly (public pages) and its few writes (admin mutations) still flow through RTK Query mutations, not hand-rolled `fetch` calls.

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
| `/decklists/:decklistId` | `DecklistPage` | One decklist's cards. Linked to from both `StagePage` (a placement row links to that player's decklist for that stage) and `PlayerPage`. If the decklist is hidden (`visible: false`, see `backend-api-contract-technical.md`), this page renders a "hidden until the stage closes" message instead of card lists. |
| `/admin/login` | `LoginPage` | Admin login form. Public route (not gated), but redirects to `/admin` if already logged in. |
| `/admin` | `AdminDashboardPage` | Melee sync trigger, unresolved player-match resolution, decklist-visibility toggle. Wrapped in `<RequireAdmin>` — see "Admin auth state" below. |
| `*` | `NotFound` | Catch-all for unknown paths. |

Note on the base path (`/repo-name/`) and on `BrowserRouter` vs. a GitHub-Pages-specific fallback: see `hosting-deployment-fe-technical.md`, which is the authoritative doc for how routing interacts with GitHub Pages hosting. The router's `basename` option is set from the same `import.meta.env.BASE_URL` Vite exposes, so this file and the build config never drift apart.

## Component organization conventions

- **Container ("page") components** — one per route, named `*Page.tsx` (e.g. `StagePage.tsx`). Responsible for: reading route params, calling the relevant RTK Query hook(s), branching on `isLoading` / `isError` / data-present, and composing presentational components. Containers do not contain complex markup themselves beyond that branching and layout composition.
- **Presentational components** — named after what they render, not how (`StagePlacementsTable.tsx`, not `StagePlacementsTableContainer.tsx`). They receive data via props only — no RTK Query hooks, no `useAppSelector` for server data. This makes them trivially testable/storyboard-able with fixture data and keeps the "what calls the API" surface limited to page components.
- **Naming**: PascalCase for component files and exports; the file name matches the default export name. Non-component modules (`*Api.ts`, `*Slice.ts`, `types/*.ts`) use camelCase.
- **One component per file**, colocated with tightly-coupled sub-components only if they are not reused elsewhere (e.g. a tiny row-renderer used only inside one table may live in the same file as that table).

## Loading / error UI convention

Every page component follows the same branch order, sourced directly from RTK Query's query result flags (`isLoading`, `isError`, `error`, `data`) — see `backend-api-contract-technical.md` for the exact convention and the shared `<ErrorMessage>` / `<Spinner>` components in `components/`.

## i18n (internationalization)

New cross-cutting concern from the 2026-08-26 UI-language decision (briefing §8a #5): the site ships in both Italian and English with a switcher, not English-only.

**Library**: `react-i18next` (with its `i18next` core). Justification: it's the de-facto standard for React, integrates as plain hooks (`useTranslation()`) with no wrapper-component ceremony around existing presentational components, supports namespaced/lazy-loaded translation files if the string set grows, and has no runtime dependency on a backend translation service — everything is static JSON shipped in the build, which fits this app's "small static SPA on GitHub Pages" shape better than a hosted localization platform would.

**Translation file structure**: one JSON file per language per feature area, under `src/i18n/`:

```
src/
  i18n/
    index.ts                  # i18next.init(), language detection/persistence wiring
    en/
      common.json              # shared strings: nav labels, buttons, error/loading text
      standings.json
      stages.json
      players.json
      decklists.json
      admin.json                 # login form, admin nav, sync/resolve/visibility UI copy
    it/
      common.json
      standings.json
      stages.json
      players.json
      decklists.json
      admin.json
```

Each feature folder under `features/` reads only its own namespace plus `common` (`useTranslation(['stages', 'common'])`), keeping translation keys colocated with the feature that owns them the same way `*Api.ts` files are colocated per `frontend-architecture-overview.md`'s "one folder per content area" convention. Keys are nested by component concern (e.g. `stages.json`: `{ "placementsTable": { "placementHeader": "Placement", ... } }`), not flat, so large files stay navigable.

**Language switcher**: a small `LanguageSwitcher` component in `components/` (domain-agnostic, like `Spinner`/`ErrorMessage`), rendered in the page layout/header. It calls `i18n.changeLanguage('it' | 'en')`, and the chosen language is **persisted in `localStorage`** (e.g. under a `preferredLanguage` key) via the `i18next-browser-languagedetector` plugin, configured to check `localStorage` first and fall back to the browser's `navigator.language`, defaulting to `en` if neither yields a supported language. This is a pure client-side preference — no backend involvement, no cookie, consistent with the app having no user accounts for ordinary visitors.

## Admin auth state

New cross-cutting concern from the admin-access decision (briefing §8a #3): a login flow and protected admin views (trigger melee sync, resolve a player match, toggle decklist visibility — see `backend-api-contract-technical.md`'s Auth/Admin endpoints).

**Token storage: in-memory (a slice), not `localStorage`, not a client-readable cookie.** Given this is a public static SPA on GitHub Pages with no backend-rendered pages and no server-side session store of its own, the two realistic options are an `httpOnly` cookie set by the backend, or a token held in JS memory:

- An `httpOnly` cookie (unreadable by JS, immune to XSS token theft) is the stronger option *if* the backend and frontend can share a cookie reliably — but they're on different origins (GitHub Pages vs. the backend's own host), so it requires the cookie to be set `SameSite=None; Secure` and the browser to accept a cross-site cookie for a fetch with `credentials: 'include'`. This is the preferred mechanism **if** `security-technical.md` confirms the backend issues such a cookie; this doc defers to that file as source of truth per `backend-api-contract-technical.md`.
- Regardless of which of the two `POST /auth/login` response shapes the backend actually implements (cookie session vs. `accessToken` in the JSON body — see `backend-api-contract-technical.md`), the frontend **never persists the token itself in `localStorage`/`sessionStorage`**: a JWT sitting in `localStorage` is readable by any injected script, and this app renders externally-sourced content (decklist card names, player names sourced from melee.gg) where an XSS gap, however unlikely given `security-fe-technical.md`'s rendering rules, would otherwise mean full admin token theft. If the backend returns an `accessToken` in the login response body rather than setting a cookie, the frontend holds it **only in a Redux slice (in-memory)**, attached as `Authorization: Bearer <token>` via `baseApi`'s `prepareHeaders`, and it is lost on a hard page refresh (the admin re-logs in) — an accepted tradeoff for this low-traffic, low-friction admin surface.

```ts
// features/admin/adminAuthSlice.ts
interface AdminAuthState {
  accessToken: string | null;   // null if using an httpOnly cookie session instead
  adminUser: { adminUserId: string; email: string; displayName: string } | null;
}
```

`baseApi`'s `prepareHeaders` reads this slice (only relevant when the backend uses the bearer-token variant):

```ts
baseQuery: fetchBaseQuery({
  baseUrl: import.meta.env.VITE_API_BASE_URL,
  credentials: 'include', // sends the httpOnly cookie, when that's the mechanism in use
  prepareHeaders: (headers, { getState }) => {
    const token = (getState() as RootState).adminAuth.accessToken;
    if (token) headers.set('Authorization', `Bearer ${token}`);
    return headers;
  },
}),
```

**Protected route gating**: a `RequireAdmin` wrapper component in `features/admin/` (not `components/`, since it has domain knowledge of admin auth) checks `adminAuth.adminUser !== null` via `useAppSelector`; admin routes in `app/router.tsx` (e.g. `/admin`, `/admin/login`) render their page element wrapped in `<RequireAdmin>`, which redirects to `/admin/login` when unauthenticated. This is client-side route gating for UX only (hiding admin nav/forms from a logged-out visitor) — it is **not** the real security boundary; every admin mutation still requires the backend to independently validate the session/token on each request, per `security-technical.md` and `security-fe-technical.md`. A 401 response from any admin mutation (e.g. the session expired) clears `adminAuth` and redirects to `/admin/login`, handled centrally in `baseApi`'s error-handling middleware rather than duplicated in every admin component.

## Related docs

- `backend-api-contract-technical.md` — endpoint list, tag types, request/response shapes this architecture is built to consume, including the auth/admin endpoints.
- `hosting-deployment-fe-technical.md` — build config (`base`), router `basename`, and the GitHub Pages SPA routing fallback.
- `security-fe-technical.md` — rendering rules that apply to `DecklistCard.tsx` and any component rendering externally-sourced text, and the frontend-side security posture for admin token handling.
- `prem-league-tracker-be/docs/security-technical.md` — source of truth for the actual login/session mechanism the "Admin auth state" section above is built to accommodate.
