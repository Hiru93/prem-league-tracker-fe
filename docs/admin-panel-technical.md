# Admin Panel — Technical

See `admin-panel-overview.md` for the product description. This doc covers
routing, auth state, components, and which backend endpoints are involved.
This is new frontend scope added by §8a decision 3 in the project briefing
(the backend gains a real auth module; this doc covers the frontend half of
that).

## Stack context

React + Redux Toolkit + RTK Query + React Router, per
`frontend-architecture-technical.md`. Unlike the rest of the site (fully
read-only, per `backend-api-contract-technical.md`), this area introduces the
app's **only** authenticated and mutating requests — sync trigger, match
resolution, and the visibility toggle are all writes. Exact endpoint paths/
payload shapes are owned by `backend-api-contract-technical.md`, which
another pass is updating with the auth/admin endpoints — treat the shapes
below as illustrative, not authoritative; confirm against that doc before
implementing.

## Routes

- `/admin/login` — `AdminLoginPage`, public (not protected).
- `/admin` — `AdminPanelPage`, protected.

A `ProtectedRoute` wrapper (or React Router's `loader`/route-guard
equivalent, per whatever pattern `frontend-architecture-technical.md`
settles on for guarded routes) checks auth state before rendering any
`/admin/*` route other than the login page, redirecting to `/admin/login`
(preserving the originally-requested path, e.g. via a `?redirect=` param, so
the admin lands where they meant to go after logging in).

## Auth state

Session-based, real login — not a bearer token pasted client-side. Concretely:

- `AdminLoginPage` submits credentials to a backend login endpoint (e.g.
  `POST /auth/login`); on success the backend sets an httpOnly session cookie
  (preferred — keeps the token out of JS-reachable storage entirely, per the
  hardening posture in `security-fe-technical.md`) or returns a short-lived
  token the frontend stores in memory (not `localStorage`) if the backend's
  auth module is cookie-incompatible for some deployment reason — confirm
  the actual mechanism in `backend-api-contract-technical.md` once written,
  and prefer the cookie approach if both are viable.
- A small `authSlice` (Redux Toolkit) or an RTK Query `getSession`/`getMe`
  endpoint holds `{ isAuthenticated, adminName }`-shaped state, checked once
  on app load (e.g. a `GET /auth/me` call) so a page refresh while logged in
  doesn't bounce the admin back to the login page unnecessarily.
- Logout calls a backend logout endpoint (clears the session cookie
  server-side) and resets local auth state; RTK Query's cache for any admin
  data (pending matches, sync status) should be cleared on logout
  (`baseApi.util.resetApiState()`) so a subsequent login by a different admin
  never shows stale data from the previous session.
- All admin-mutating RTK Query endpoints are defined with `credentials:
  'include'` (or the token-header equivalent) on the base query, scoped so
  only admin endpoints send credentials — the public read-only endpoints
  documented in `backend-api-contract-technical.md` remain anonymous
  requests, unaffected by login state.

## Component structure

```
AdminLoginPage
├─ LoginForm                       (username/email + password, submit)
└─ LoginError                      (shown on 401, generic message)

AdminPanelPage
├─ SyncPanel
│   ├─ SyncButton
│   └─ SyncStatus                  (idle / in-progress / success / error)
├─ PendingMatchesPanel
│   └─ PendingMatchCard[]          (melee.gg name, candidate players, actions)
└─ VisibilitySettingPanel
    └─ VisibilityToggle            (current state + on/off control)
```

## Data fetching / mutations (RTK Query)

```ts
login: builder.mutation<{ adminName: string }, { username: string; password: string }>({
  query: (body) => ({ url: 'auth/login', method: 'POST', body }),
}),

logout: builder.mutation<void, void>({
  query: () => ({ url: 'auth/logout', method: 'POST' }),
}),

getSession: builder.query<{ isAuthenticated: boolean; adminName?: string }, void>({
  query: () => 'auth/me',
}),

triggerSync: builder.mutation<{ syncId: string }, void>({
  query: () => ({ url: 'admin/sync', method: 'POST' }),
  invalidatesTags: ['PendingMatches', 'SyncStatus'],
}),

getSyncStatus: builder.query<SyncStatus, string /* syncId */>({
  query: (syncId) => `admin/sync/${syncId}`,
  providesTags: ['SyncStatus'],
}),

getPendingMatches: builder.query<PendingMatch[], void>({
  query: () => 'admin/player-matches',
  providesTags: ['PendingMatches'],
}),

resolvePendingMatch: builder.mutation<void, { matchId: string; resolution: 'pick' | 'reject'; targetPlayerId?: string }>({
  query: ({ matchId, ...body }) => ({ url: `admin/player-matches/${matchId}/resolve`, method: 'POST', body }),
  invalidatesTags: ['PendingMatches'],
}),

getDecklistVisibilitySetting: builder.query<{ hiddenUntilStageCloses: boolean }, void>({
  query: () => 'admin/settings/decklist-visibility',
  providesTags: ['Settings'],
}),

setDecklistVisibilitySetting: builder.mutation<void, { hiddenUntilStageCloses: boolean }>({
  query: (body) => ({ url: 'admin/settings/decklist-visibility', method: 'PUT', body }),
  invalidatesTags: ['Settings', 'Decklist'],
}),
```

Confirm every path, payload field name, and the `PendingMatch`/`SyncStatus`
shapes against `backend-api-contract-technical.md` before implementing —
above is a plausible mapping onto the actions described in
`admin-panel-overview.md`, not a guaranteed final contract. Note the last
mutation invalidates the `Decklist` tag (shared with
`decklists-technical.md`'s tagging plan) so any already-cached decklist pages
refetch and reflect the new visibility setting immediately.

## Sync flow

1. Admin clicks `SyncButton` → `triggerSync()` fires, `SyncPanel` shows an
   in-progress state immediately (optimistic UI is not needed here — just
   reflect the mutation's own pending state).
2. If the backend's sync is synchronous (completes within the request), the
   mutation's resolution is the final result — show success/error directly.
   If it's asynchronous (returns a `syncId` immediately and runs in the
   background), poll `getSyncStatus(syncId)` (RTK Query `pollingInterval`)
   until it reports a terminal state (`succeeded`/`failed`/
   `needs-attention`), then stop polling. Confirm which model
   `backend-api-contract-technical.md` specifies — do not assume.
3. On a terminal state of `needs-attention` (ambiguous matches found) or on
   plain success, refetch `getPendingMatches` (already handled by
   `invalidatesTags` above) so `PendingMatchesPanel` reflects the sync's
   findings without a manual refresh.

## Pending player match resolution

- `PendingMatchCard` renders the melee.gg-sourced registration data plus its
  candidate existing player(s), each candidate showing enough identifying
  context (other known names, stages played) for the admin to decide — this
  data comes from the same `getPendingMatches` payload, not a separate
  per-candidate fetch.
- "Pick"/"Merge" and "Reject" both call `resolvePendingMatch` with a
  `resolution` discriminator; which concrete values that field takes (and
  whether "pick an existing candidate" and "confirm merge" are one action or
  two) is defined by `backend-api-contract-technical.md` — the UI copy in
  `admin-panel-overview.md` describes the admin-facing intent, not the wire
  shape.
- On success, `invalidatesTags: ['PendingMatches']` removes the resolved card
  from the list via refetch; no client-side optimistic removal, to avoid the
  list showing a card as gone if the mutation actually failed.
- No undo control in the UI, per the product decision in
  `admin-panel-overview.md` — a mistaken resolution is a backend-side data
  fix, not a frontend feature.

## Decklist-visibility toggle

- `VisibilityToggle` is a controlled binary switch backed directly by
  `getDecklistVisibilitySetting`/`setDecklistVisibilitySetting` — no local
  "draft" state or separate save button; toggling calls the mutation
  immediately (matches the overview's "no separate publish step").
- Show a brief pending/disabled state on the toggle while the mutation is
  in flight, and roll back to the previous visual state on mutation failure
  (RTK Query mutations don't auto-revert UI state that isn't derived from the
  query cache, so if the toggle reads its value from
  `getDecklistVisibilitySetting`'s cache rather than local state, the
  "rollback" is automatic — prefer that approach over local `useState` for
  this reason).

## Loading / error / empty states

- `AdminLoginPage`: `isLoading` disables the submit button; a failed login
  (401) shows a generic `LoginError` — do not surface backend messages that
  could hint whether the username exists.
- `AdminPanelPage` while `getSession` is resolving: render nothing/a full-page
  loading state rather than flashing the panel then redirecting, to avoid a
  content flash for a not-actually-authenticated visitor.
- `getPendingMatches` empty (`length === 0`) → `PendingMatchesPanel` renders
  a plain "No pending matches" message, not an error.
- Any admin mutation failing (network error, 403 from an expired session)
  shows an inline error near the relevant control; a 401/403 specifically
  should also clear local auth state and redirect to `/admin/login`, since it
  most likely means the session expired.

## Cross-references

- `decklists-technical.md` — what the visibility setting controls, and the
  `Decklist` cache tag shared with the toggle's `invalidatesTags`.
- `tournament-stage-technical.md`, `final-tournament-technical.md` — data a
  melee.gg sync ingests (including `isFinal` stages).
- `security-fe-technical.md` — session/cookie handling, CSRF considerations
  for the mutating endpoints introduced here.
- `backend-api-contract-technical.md` — authoritative endpoint paths and
  payload/response shapes for `auth/*` and `admin/*` (being added there
  alongside this doc).
