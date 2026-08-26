# Admin Panel — Technical

See `admin-panel-overview.md` for the product description. This doc covers routing, auth/role state, components, and which backend endpoints are involved. **Rewritten 2026-08-26 (second corner-case review)** — supersedes the original single-role, 3-action version of this doc entirely; there is no flat/global admin mode left.

## Stack context

React + Redux Toolkit + RTK Query + React Router, per `frontend-architecture-technical.md` — see that doc's file tree for exactly where each file below lives (`src/features/admin/**`). Session/token mechanics (access token in memory, refresh via httpOnly cookie, silent refresh-on-401) are `security-fe-technical.md`'s concern; this doc assumes that flow and focuses on what the admin panel does once a session exists. Exact endpoint paths/payload shapes are owned by `backend-api-contract-technical.md` — treat shapes below as illustrative, confirm against that doc before implementing.

## Routes

| Path | Component | Guard |
|---|---|---|
| `/admin/login` | `LoginPage` | Public — redirects to `/admin` if already logged in. |
| `/admin` | `AdminDashboardPage` | `<RequireAdmin>` — any role. |
| `/admin/leagues` | `LeagueManagementPage` | `<RequireAdmin role="SUPER_ADMIN">` |
| `/admin/users` | `AdminUserManagementPage` | `<RequireAdmin role="SUPER_ADMIN">` |
| `/admin/audit-log` | `AuditLogPage` | `<RequireAdmin role="SUPER_ADMIN">` |
| `/admin/leagues/:leagueId/seasons` | `SeasonManagementPanel` | `<RequireAdmin leagueId>` — SUPER_ADMIN or `AdminLeagueAccess` for this league |
| `/admin/leagues/:leagueId/stages` | `StageAdminList` | `<RequireAdmin leagueId>` |
| `/admin/leagues/:leagueId/corrections` | `PlacementCorrectionForm` / `DecklistEntryCorrectionForm` | `<RequireAdmin leagueId>` |
| `/admin/leagues/:leagueId/player-matches` | `PendingMatchesPanel` | `<RequireAdmin leagueId>` |
| `/admin/leagues/:leagueId/players/merge` | `PlayerMergePanel` | `<RequireAdmin leagueId>` |
| `/admin/leagues/:leagueId/settings` | `VisibilitySettingPanel` | `<RequireAdmin leagueId>` |

`<RequireAdmin>` is one component with two modes:
- **No `leagueId` prop, no `role` prop**: just requires *some* valid admin session (used by `/admin` itself).
- **`role="SUPER_ADMIN"`**: requires `adminAuthSlice.role === 'SUPER_ADMIN'`, else renders a 403-style "not permitted" page (not a redirect to login — the admin *is* logged in, they're just not allowed here).
- **`leagueId` prop**: requires `role === 'SUPER_ADMIN'` OR `leagueId` present in `adminAuthSlice.leagueAccess`, else the same 403-style page.

All of this is a **UI convenience only** — every one of these checks is re-enforced server-side by `AdminAuthGuard` + `LeagueAccessGuard` regardless of what the client believes, per `security-fe-technical.md` §4.6. A stale/tampered client role can make the UI show the wrong thing but can never grant an actual capability.

## Auth/role state

Covered in full by `security-fe-technical.md` §4 (`adminAuthSlice` shape, in-memory access token, httpOnly refresh cookie, silent refresh-on-401, logout/logout-all) — not re-derived here. This doc adds:

- `adminAuthSlice.leagueAccess: { leagueId: string; leagueName: string; role: 'ORGANIZER' | 'MODERATOR' }[]` (empty array for `SUPER_ADMIN`, whose access is implicit) drives which leagues appear in `AdminDashboardPage`'s league list and the `LeagueSwitcher` component (shared with the public league picker's switcher pattern, see `league-picker-technical.md`).
- `adminAuthSlice.currentLeagueId: string | null` — which league's admin views are currently in scope, set when an admin navigates into a specific league's admin area, read by every league-scoped RTK Query hook below instead of re-deriving it from the URL on every call site.

## Component structure

```
LoginPage
├─ LoginForm                       (email + password, submit)
└─ LoginError                      (shown on any 401 — unknown email, wrong password, or locked account, all identical, see security-fe-technical.md §4.4)

AdminDashboardPage
├─ LeagueSwitcher                  (only rendered if leagueAccess.length > 1, or always for SUPER_ADMIN)
└─ role-scoped section links       (League management / Admin users / Audit log for SUPER_ADMIN; per-league sections otherwise)

LeagueManagementPage (SUPER_ADMIN only)
├─ LeagueList
├─ LeagueCreateForm                (name, slug, meleeOrgId, meleeClientId, meleeClientSecret — write-only fields, see below)
└─ LeagueCredentialsStatus         (masked placeholder once set — "•••• configured" / "not configured", never the real value)

AdminUserManagementPage (SUPER_ADMIN only)
├─ AdminUserList
├─ AdminUserCreateForm             (email, initial password, role)
└─ AdminLeagueAccessGrantForm      (pick an admin, pick a league, pick ORGANIZER/MODERATOR)

AuditLogPage (SUPER_ADMIN only)
└─ AuditLogTable                   (paginated, filterable by action/adminUser/league — read-only, no row actions)

SeasonManagementPanel
├─ SeasonList
├─ SeasonCreateForm
└─ SeasonActivateButton / SeasonArchiveButton

StageAdminList
├─ StageAdminRow[]                 (name, status, excluded marker)
│   ├─ ExcludeToggle
│   └─ ManualSyncButton            (per-league sync trigger, not per-stage — see below)
└─ SyncStatus                      (idle / in-progress / success / error, for the league-wide manual sync)

PendingMatchesPanel
└─ PendingMatchCard[]              (melee.gg name, candidate players, Pick / Reject actions)

PlayerMergePanel
├─ DuplicatePlayerPicker
├─ CanonicalPlayerPicker
└─ MergeConfirmDialog              (explicit confirm step — this is a destructive-feeling, non-undoable action from the UI's point of view)

PlacementCorrectionForm / DecklistEntryCorrectionForm
└─ (plain controlled forms scoped to the specific correctable fields, submit-to-mutate, no draft/autosave)

VisibilitySettingPanel
└─ VisibilityToggle                (current state + on/off control, per league)
```

## Data fetching / mutations (RTK Query)

Split across the API files `frontend-architecture-technical.md` lists under `features/admin/**`. Illustrative shapes — confirm exact fields against `backend-api-contract-technical.md`:

```ts
// features/admin/leagues/leaguesAdminApi.ts (SUPER_ADMIN only)
getLeagues: builder.query<AdminLeagueSummary[], void>({
  query: () => 'admin/leagues',
  providesTags: ['League'],
}),
createLeague: builder.mutation<League, CreateLeagueRequest>({
  query: (body) => ({ url: 'admin/leagues', method: 'POST', body }),
  invalidatesTags: ['League'],
}),

// features/admin/adminUsers/adminUsersApi.ts (SUPER_ADMIN only)
getAdminUsers: builder.query<AdminUserSummary[], void>({
  query: () => 'admin/users',
  providesTags: ['AdminUser'],
}),
createAdminUser: builder.mutation<AdminUserSummary, CreateAdminUserRequest>({
  query: (body) => ({ url: 'admin/users', method: 'POST', body }),
  invalidatesTags: ['AdminUser'],
}),
grantLeagueAccess: builder.mutation<void, { adminUserId: string; leagueId: string; role: 'ORGANIZER' | 'MODERATOR' }>({
  query: ({ adminUserId, ...body }) => ({ url: `admin/users/${adminUserId}/league-access`, method: 'POST', body }),
  invalidatesTags: ['AdminUser'],
}),

// features/admin/auditLog/auditLogApi.ts (SUPER_ADMIN only)
getAuditLog: builder.query<Paginated<AuditLogEntry>, AuditLogFilters>({
  query: (filters) => ({ url: 'admin/audit-log', params: filters }),
  providesTags: ['AuditLog'],
}),

// features/admin/seasons/seasonsAdminApi.ts
getSeasons: builder.query<Season[], { leagueId: string }>({
  query: ({ leagueId }) => `admin/leagues/${leagueId}/seasons`,
  providesTags: ['Season'],
}),
createSeason: builder.mutation<Season, { leagueId: string } & CreateSeasonRequest>({
  query: ({ leagueId, ...body }) => ({ url: `admin/leagues/${leagueId}/seasons`, method: 'POST', body }),
  invalidatesTags: ['Season'],
}),
activateSeason: builder.mutation<void, { leagueId: string; seasonId: string }>({
  query: ({ leagueId, seasonId }) => ({ url: `admin/leagues/${leagueId}/seasons/${seasonId}/activate`, method: 'POST' }),
  invalidatesTags: ['Season'],
}),

// features/admin/stages/stagesAdminApi.ts
triggerSync: builder.mutation<SyncLeagueResponse, { leagueId: string }>({
  query: ({ leagueId }) => ({ url: `admin/leagues/${leagueId}/sync`, method: 'POST' }),
  invalidatesTags: ['Stage', 'Standings', 'AuditLog'],
}),
setStageExcluded: builder.mutation<void, { leagueId: string; stageId: string; excluded: boolean }>({
  query: ({ leagueId, stageId, excluded }) => ({ url: `admin/leagues/${leagueId}/stages/${stageId}/excluded`, method: 'PATCH', body: { excluded } }),
  invalidatesTags: ['Stage', 'Standings'],
}),

// features/admin/playerMerge/playerMergeApi.ts
mergePlayers: builder.mutation<MergePlayersResponse, { leagueId: string; duplicateId: string; canonicalId: string }>({
  query: ({ leagueId, duplicateId, canonicalId }) =>
    ({ url: `admin/leagues/${leagueId}/players/${duplicateId}/merge-into/${canonicalId}`, method: 'POST' }),
  invalidatesTags: ['Player', 'Standings', 'AuditLog'],
}),

// features/admin/corrections/correctionsAdminApi.ts
correctPlacement: builder.mutation<void, { leagueId: string; placementId: string } & PlacementCorrection>({
  query: ({ leagueId, placementId, ...body }) => ({ url: `admin/leagues/${leagueId}/placements/${placementId}`, method: 'PATCH', body }),
  invalidatesTags: ['Standings', 'Stage'],
}),

// features/admin/... (decklist visibility, unchanged in shape from before, now league-scoped)
getDecklistVisibilitySetting: builder.query<{ hiddenUntilStageCloses: boolean }, { leagueId: string }>({
  query: ({ leagueId }) => `admin/leagues/${leagueId}/settings/decklist-visibility`,
  providesTags: ['Settings'],
}),
setDecklistVisibilitySetting: builder.mutation<void, { leagueId: string; hiddenUntilStageCloses: boolean }>({
  query: ({ leagueId, ...body }) => ({ url: `admin/leagues/${leagueId}/settings/decklist-visibility`, method: 'PUT', body }),
  invalidatesTags: ['Settings', 'Decklist'],
}),
```

## League credential write-only handling

`LeagueCreateForm`'s `meleeClientId`/`meleeClientSecret` fields are submit-once, never pre-filled from a `GET` — `getLeagues`'s response never includes the real credential values (per `security-technical.md`, the backend only decrypts them internally at melee.gg call time and never returns them in any API response). `LeagueCredentialsStatus` reflects only a boolean-ish "configured" state the backend does return, rendered as a masked placeholder. If credentials ever need changing, that's a distinct "update credentials" mutation that again only accepts new values, never displays old ones — there is no "reveal" affordance anywhere in this panel, by design.

## Sync flow

1. Admin clicks `ManualSyncButton` on `StageAdminList` (league-wide, not per-stage — matches the backend's `POST /admin/leagues/:leagueId/sync` shape, see `melee-integration-technical.md` §2a in the backend repo) → `triggerSync()` fires, `SyncStatus` shows an in-progress state.
2. The endpoint is synchronous per its documented response shape (`SyncLeagueResponse` with `stagesCreated`/`stagesUpdated` counts) — show the result directly on resolution, no polling needed.
3. On success, `invalidatesTags: ['Stage', 'Standings', 'AuditLog']` refreshes `StageAdminList` and any cached public standings/stage data for this league, so newly-auto-included stages appear without a manual refresh.
4. If the sync surfaces new pending player matches, `PendingMatchesPanel` picks them up via its own `getPendingMatches` query (not returned inline from the sync mutation) — the admin dashboard should visibly flag "N matches need review" so this isn't something they have to remember to check.

## Excluding a stage

- `ExcludeToggle` is a controlled binary control backed directly by the stage's `excluded` field from `StageAdminList`'s query — no local draft state, toggling calls `setStageExcluded` immediately (matches the overview's "one action, no undo dance" framing, though unlike a player merge this one *is* freely reversible by toggling again).
- Excluded stages stay visible in `StageAdminList` (with a visual marker), unlike the public-facing stage list which omits them entirely (per `tournament-stage-technical.md` §1b in the backend repo) — an admin needs to be able to find and un-exclude a stage, which isn't possible if the admin view also hid it.

## Player merge

- `PlayerMergePanel` requires picking both a duplicate and a canonical player explicitly (two separate pickers, not "select two and guess which is which") to avoid an admin accidentally merging in the wrong direction.
- `MergeConfirmDialog` shows a summary before submitting (both players' names, how many placements/decklists will move) — this is the one admin action in the panel with an explicit confirm step, because it's not freely reversible the way an exclude-toggle or a visibility-toggle is (per `player-technical.md` §8 in the backend repo, a merge chain isn't supported — undoing one requires a `SUPER_ADMIN`-level manual correction, not a button in this panel).
- On success, `invalidatesTags: ['Player', 'Standings', 'AuditLog']`; on the backend's `409` conflict response (a placement/decklist collision on the same stage, see `player-technical.md` §9), show the colliding stage(s) from the error payload so the admin knows what to fix before retrying, rather than a generic failure message.

## Loading / error / empty states

- `LoginPage`: `isLoading` disables submit; any `401` (unknown email, wrong password, or locked account) shows the same generic `LoginError`, per `security-fe-technical.md` §4.4 — never branch UI on which case it was.
- Any route behind `<RequireAdmin>` while the session is still being established (initial silent-refresh attempt on app load) renders a full-page loading state, not a flash of the protected content or a premature redirect.
- A `403` from `<RequireAdmin>`'s own checks (wrong role/league) renders an in-app "not permitted" page, distinct from the `401` → redirect-to-login case — the admin is authenticated, just not authorized here.
- `getPendingMatches` / `getAuditLog` / `getAdminUsers` empty results render a plain "nothing here yet" message, not an error.
- Any admin mutation failing with a genuine `401` (session actually expired past what silent-refresh could recover) clears local auth state and redirects to `/admin/login`; a `403` (authenticated but not authorized for this specific league/role) shows an inline error instead — these are not the same failure and shouldn't be handled identically.

## Cross-references

- `security-fe-technical.md` — the full auth/session/refresh mechanism this panel is built on top of, including why role checks here are UI-only.
- `decklists-technical.md` — what the visibility setting controls.
- `tournament-stage-technical.md`, `final-tournament-technical.md` — data a melee.gg sync ingests, including `isFinal`/`excluded` stages.
- `league-picker-technical.md` — the `LeagueSwitcher` pattern shared between the public picker and this panel's multi-league admins.
- `backend-api-contract-technical.md` — authoritative endpoint paths and payload/response shapes for every `admin/*` route referenced above.
