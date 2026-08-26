# Frontend Architecture — Technical

Stack (per the shared architecture decisions memo): React + Redux Toolkit, RTK Query for backend API calls, React Router for routing, built as a static SPA and deployed to GitHub Pages (see `hosting-deployment-fe-technical.md`).

## Folder / module breakdown

Organized primarily by **domain feature**, not by technical layer. Each feature folder owns its API slice, its UI components, and any feature-local client state.

```
src/
  api/
    baseApi.ts              # RTK Query base API: createApi(), baseQuery, tagTypes, refresh-on-401 wrapper
  app/
    store.ts                 # configureStore, root reducer
    hooks.ts                 # typed useAppDispatch / useAppSelector
    router.tsx                # React Router route tree (see Routing below)
  features/
    leaguePicker/
      leaguePickerApi.ts       # getLeagues
      LeaguePickerPage.tsx
      LeagueCard.tsx
    standings/
      standingsApi.ts         # injectEndpoints on baseApi: getStandings(leagueSlug, seasonId)
      StandingsPage.tsx        # route-level container: fetches + composes
      StandingsTable.tsx        # presentational: renders given rows
      standingsSlice.ts (optional) # only if there's real client-only UI state, e.g. sort column
    stages/
      stagesApi.ts             # getStage(leagueSlug, stageId), getStageList (if needed)
      StagePage.tsx
      StagePlacementsTable.tsx
    players/
      playersApi.ts             # getPlayer(leagueSlug, playerId)
      PlayerPage.tsx
      PlayerStageHistory.tsx
    decklists/
      decklistsApi.ts             # getDecklist(leagueSlug, decklistId)
      DecklistPage.tsx
      DecklistCardList.tsx
      DecklistCard.tsx              # renders one card (name, mana cost, image)
    finalTournament/
      finalTournamentApi.ts      # getFinalTournament(leagueSlug, seasonId)
      FinalTournamentPage.tsx
    rulesExplainer/
      RulesExplainerPage.tsx     # mostly static content, no API calls (see rules-explainer-technical.md)
    seasonArchive/
      seasonArchiveApi.ts        # getSeasons(leagueSlug)
      SeasonArchivePage.tsx
    admin/
      adminAuthApi.ts                  # login/refresh/logout/logout-all mutations (see below)
      adminAuthSlice.ts                # in-memory session/token/role/leagueAccess state (see "Admin auth state")
      RequireAdmin.tsx                  # route-gating wrapper for protected admin routes, role/league-access aware
      LoginPage.tsx
      AdminDashboardPage.tsx           # role-scoped landing screen (per-league or super-admin superset)
      leagues/
        leaguesAdminApi.ts             # SUPER_ADMIN league CRUD
        LeagueManagementPage.tsx
      seasons/
        seasonsAdminApi.ts             # create/activate/archive
        SeasonManagementPanel.tsx
      stages/
        stagesAdminApi.ts              # exclude/include, trigger sync
        StageAdminList.tsx
      corrections/
        correctionsAdminApi.ts         # placement/decklist-entry corrections
        PlacementCorrectionForm.tsx
        DecklistEntryCorrectionForm.tsx
      playerMerge/
        playerMergeApi.ts
        PlayerMergePanel.tsx
      adminUsers/
        adminUsersApi.ts               # SUPER_ADMIN admin-user + AdminLeagueAccess management
        AdminUserManagementPage.tsx
      auditLog/
        auditLogApi.ts
        AuditLogPage.tsx
  components/                       # shared, domain-agnostic presentational components
    Spinner.tsx
    ErrorMessage.tsx
    PageLayout.tsx
    NotFound.tsx
    LanguageSwitcher.tsx             # i18n language toggle (see "i18n" below)
    LeagueSwitcher.tsx                # shown to an admin with access to >1 league (see admin-panel-technical.md)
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
| The current admin login session (access token, role, `leagueAccess`, which league an admin is currently viewing) | `features/admin/adminAuthSlice.ts` — a deliberate, small hand-written slice (see "Admin auth state" below). It's not server *data* in the RTK Query cache sense; it's client-held session state that gates UI, is read by `baseApi`'s `prepareHeaders`, and is written to by the refresh-on-401 interceptor. |

Concretely: this app should end up with **zero or very few** hand-written slices — `adminAuthSlice` is one of the few legitimate exceptions, not a precedent for moving cacheable server data out of RTK Query. RTK Query's `injectEndpoints` covers essentially all state that matters for this app, since the app is read-mostly (public pages) and its few writes (admin mutations) still flow through RTK Query mutations, not hand-rolled `fetch` calls.

## RTK Query setup

`src/api/baseApi.ts`:

```ts
import { createApi, fetchBaseQuery } from '@reduxjs/toolkit/query/react';

export const baseApi = createApi({
  reducerPath: 'api',
  baseQuery: baseQueryWithReauth, // wraps fetchBaseQuery — see "Admin auth state" below for the 401/refresh interceptor
  tagTypes: ['League', 'Season', 'Standings', 'Stage', 'Player', 'Decklist', 'FinalTournament', 'AdminUser', 'AuditLog'],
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

Using React Router (`createBrowserRouter` / `<RouterProvider>`). Route tree, defined in `app/router.tsx`. **Updated 2026-08-26**: the site is now multi-league — every public page other than the picker itself lives under a `/leagues/:leagueSlug/` prefix, and the root route is the picker, not standings.

| Path | Page component | Notes |
|---|---|---|
| `/` | `LeaguePickerPage` | Root landing page — lists active leagues (see `league-picker-technical.md`). No longer the standings page. |
| `/leagues/:leagueSlug` | `StandingsPage` | Overall standings for this league, defaulting to its active season. The "enter a league" destination from the picker. |
| `/leagues/:leagueSlug/stages/:stageId` | `StagePage` | One stage's placements. `stageId` is the backend's stage identifier (see `backend-api-contract-technical.md`). |
| `/leagues/:leagueSlug/players/:playerId` | `PlayerPage` | One player's profile and stage history, within this league. |
| `/leagues/:leagueSlug/decklists/:decklistId` | `DecklistPage` | One decklist's cards. Linked to from both `StagePage` and `PlayerPage`. If the decklist is hidden (`visible: false`, see `backend-api-contract-technical.md`), this page renders a "hidden until the stage closes" message instead of card lists. |
| `/leagues/:leagueSlug/final` | `FinalTournamentPage` | The season-ending Top-8 and league champion (see `final-tournament-technical.md`). |
| `/leagues/:leagueSlug/rules` | `RulesExplainerPage` | Scoring formula / tie-break explainer (see `rules-explainer-technical.md`). |
| `/leagues/:leagueSlug/seasons` | `SeasonArchivePage` | Browse this league's past seasons (see `season-archive-technical.md`). |
| `/admin/login` | `LoginPage` | Admin login form. Public route (not gated), but redirects to `/admin` if already logged in. Not league-scoped in the URL — which leagues an admin can act on is determined by their session's `leagueAccess`/role, not the route. |
| `/admin` | `AdminDashboardPage` | Role-scoped landing screen. Wrapped in `<RequireAdmin>` — see "Admin auth state" below and `admin-panel-technical.md` for the full route list under `/admin/*` (league management, season management, stage list, corrections, player merge, admin-user management, audit log). |
| `*` | `NotFound` | Catch-all for unknown paths. |

`leagueSlug` is the `League.slug` from the backend (see `backend-api-contract-technical.md`'s "League scoping" section) — a stable, human-readable identifier, never the internal `League.id`. Every feature's page component reads `leagueSlug` via `useParams()` alongside its other route params and passes it through to its RTK Query hook, the same way `stageId`/`playerId`/`decklistId` were already handled pre-multi-league.

Note on the base path (`/repo-name/`) and on `BrowserRouter` vs. a GitHub-Pages-specific fallback: see `hosting-deployment-fe-technical.md`, which is the authoritative doc for how routing interacts with GitHub Pages hosting. The router's `basename` option is set from the same `import.meta.env.BASE_URL` Vite exposes, so this file and the build config never drift apart. A nested route structure (`/leagues/:leagueSlug/*` as a layout route rendering a shared league header/nav, with the standings/stage/player/decklist/final/rules/season-archive pages as its children) is the natural way to express this table in `router.tsx` — avoids repeating `leagueSlug` param-reading boilerplate in every leaf page.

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
      leaguePicker.json
      standings.json
      stages.json
      players.json
      decklists.json
      finalTournament.json
      rulesExplainer.json
      seasonArchive.json
      admin.json                 # login form, admin nav, sync/exclude/corrections/merge/audit-log UI copy
    it/
      common.json
      leaguePicker.json
      standings.json
      stages.json
      players.json
      decklists.json
      finalTournament.json
      rulesExplainer.json
      seasonArchive.json
      admin.json
```

Each feature folder under `features/` reads only its own namespace plus `common` (`useTranslation(['stages', 'common'])`), keeping translation keys colocated with the feature that owns them the same way `*Api.ts` files are colocated per `frontend-architecture-overview.md`'s "one folder per content area" convention. Keys are nested by component concern (e.g. `stages.json`: `{ "placementsTable": { "placementHeader": "Placement", ... } }`), not flat, so large files stay navigable.

**Language switcher**: a small `LanguageSwitcher` component in `components/` (domain-agnostic, like `Spinner`/`ErrorMessage`), rendered in the page layout/header. It calls `i18n.changeLanguage('it' | 'en')`, and the chosen language is **persisted in `localStorage`** (e.g. under a `preferredLanguage` key) via the `i18next-browser-languagedetector` plugin, configured to check `localStorage` first and fall back to the browser's `navigator.language`, defaulting to `en` if neither yields a supported language. This is a pure client-side preference — no backend involvement, no cookie, consistent with the app having no user accounts for ordinary visitors.

## Admin auth state (rewritten 2026-08-26, second corner-case review)

The auth mechanism is now fully settled by the backend (`prem-league-tracker-be/docs/security-technical.md`), so this section states the actual design rather than accommodating two possibilities: a short-lived (~15 min) JWT **access token returned in the login response body**, held by the frontend **only in memory**, plus a rotating **httpOnly, `Secure`, `SameSite=Strict` refresh-token cookie** the frontend never reads or writes directly. See `security-fe-technical.md` for the full rationale and the account-lockout UX; this section covers where the state lives and how the interceptor is wired into `baseApi`.

```ts
// features/admin/adminAuthSlice.ts
interface AdminAuthState {
  accessToken: string | null;
  expiresAt: number | null;  // epoch ms, derived from login's expiresIn, used to schedule a proactive refresh
  role: 'SUPER_ADMIN' | 'ORGANIZER' | 'MODERATOR' | null;
  leagueAccess: { leagueId: string; leagueName: string; role: 'ORGANIZER' | 'MODERATOR' }[]; // empty for SUPER_ADMIN — see admin-panel-technical.md for how the UI reads this
  activeLeagueId: string | null; // which league an ORGANIZER/MODERATOR with multiple leagues is currently viewing (see LeagueSwitcher, admin-panel-technical.md)
}
```

Never persisted to `localStorage`/`sessionStorage` — a page refresh loses the session and the admin re-logs in (or, once the refresh-cookie flow below lands, silently re-authenticates via the cookie without a form). This is the same reasoning as before: a token in `localStorage` is readable by any injected script, and an XSS gap would mean full admin token theft.

**`baseApi` request setup:**

```ts
// api/baseApi.ts
const rawBaseQuery = fetchBaseQuery({
  baseUrl: import.meta.env.VITE_API_BASE_URL,
  credentials: 'include', // required on every admin request — sends/receives the httpOnly refresh_token cookie
  prepareHeaders: (headers, { getState }) => {
    const token = (getState() as RootState).adminAuth.accessToken;
    if (token) headers.set('Authorization', `Bearer ${token}`);
    return headers;
  },
});
```

`credentials: 'include'` is scoped to admin requests in practice — the public read endpoints don't need cookies and gain nothing from sending them, but `fetchBaseQuery` applies it per the shared `baseApi` instance, which is fine: the browser only actually attaches the cookie on requests to the backend's own origin regardless, and public endpoints simply ignore any `Authorization` header since they require none.

**Silent refresh-on-401 interceptor** — the core new piece of plumbing, wrapping `rawBaseQuery` before it's passed to `createApi`:

```ts
// api/baseApi.ts
let refreshInFlight: Promise<boolean> | null = null;

const baseQueryWithReauth: BaseQueryFn = async (args, api, extraOptions) => {
  let result = await rawBaseQuery(args, api, extraOptions);

  if (result.error?.status === 401 && (api.getState() as RootState).adminAuth.accessToken) {
    // De-dupe: if several admin requests 401 around the same time, only one /admin/auth/refresh call fires.
    refreshInFlight ??= (async () => {
      const refreshResult = await rawBaseQuery(
        { url: '/admin/auth/refresh', method: 'POST' },
        api, extraOptions,
      );
      if (refreshResult.data) {
        api.dispatch(adminAuthSlice.actions.setAccessToken(refreshResult.data as { accessToken: string; expiresIn: number }));
        return true;
      }
      api.dispatch(adminAuthSlice.actions.loggedOut());
      return false;
    })();
    const refreshed = await refreshInFlight;
    refreshInFlight = null;

    if (refreshed) {
      result = await rawBaseQuery(args, api, extraOptions); // retry the original request exactly once
    } else {
      // refresh itself failed (cookie missing/expired/already-rotated) — force re-login
      window.location.assign('/admin/login');
    }
  }

  return result;
};
```

Rules this encodes, matching `security-fe-technical.md`:
- A 401 on any admin request triggers **one** `POST /admin/auth/refresh` call (relying solely on the httpOnly cookie — no body needed), then retries the original request **once**. If the retry also 401s, that error is surfaced normally rather than looping.
- If refresh itself fails (the backend's theft-detection path, or the cookie is simply gone/expired), the frontend clears `adminAuth` and redirects to `/admin/login` — no silent partial-auth state.
- The interceptor only engages when `adminAuth.accessToken` was set to begin with — a 401 from a route that was never authenticated (shouldn't happen given route gating, but defensively) doesn't trigger a pointless refresh attempt.
- A proactive refresh (scheduled from `expiresAt`, firing a little before the ~15 min access token actually expires) is a reasonable enhancement on top of this reactive path but not required for correctness — the reactive 401-triggered refresh alone is sufficient and is what this doc specifies as the baseline.

**Protected route gating**: `RequireAdmin` in `features/admin/` checks `adminAuth.accessToken !== null` via `useAppSelector` (redirects to `/admin/login`, preserving the originally-requested path via `?redirect=`), and a second-level check per §"Role-based UI" in `admin-panel-technical.md` gates individual admin sub-routes by `role`/`leagueAccess` (e.g. `/admin/leagues` — league management — only renders for `role === 'SUPER_ADMIN'`, redirecting elsewhere otherwise). This is client-side gating for UX only — it is **not** the real security boundary; every admin mutation still requires the backend's `AdminAuthGuard`/`LeagueAccessGuard` to independently validate the request, per `security-technical.md`.

**Logout / logout-all**: `logout` and `logoutAll` mutations (`POST /admin/auth/logout` / `POST /admin/auth/logout-all`) clear `adminAuthSlice` state and reset the RTK Query cache (`baseApi.util.resetApiState()`) regardless of whether the network call itself succeeds, so a flaky logout request never strands the UI in a "looks logged in" state. See `admin-panel-technical.md` for where the "log out everywhere" action is surfaced.

## Related docs

- `backend-api-contract-technical.md` — endpoint list, tag types, request/response shapes this architecture is built to consume, including the auth/admin endpoints.
- `hosting-deployment-fe-technical.md` — build config (`base`), router `basename`, and the GitHub Pages SPA routing fallback.
- `security-fe-technical.md` — rendering rules that apply to `DecklistCard.tsx` and any component rendering externally-sourced text, and the frontend-side security posture for admin token handling.
- `prem-league-tracker-be/docs/security-technical.md` — source of truth for the actual login/session mechanism the "Admin auth state" section above is built to accommodate.
