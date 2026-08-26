# Admin Panel — Overview

## What this is

The Admin Panel is a private, login-gated area of the site (not linked from the public navigation) for whoever operates a league to manage data that would otherwise require going into the database or melee.gg directly. It was originally scoped for 3 actions; the second corner-case review (2026-08-26) expanded both the scope of what admins can do and, more fundamentally, **who can do what** — the platform can now run multiple leagues at once, each with its own admins, plus a single super-admin (Mattia) with unrestricted access to everything.

## Roles, in plain terms

- **Super-admin** (exactly one account, Mattia's): sees and can manage *everything* — every league, every admin account, every piece of data. This is the only account that can create a league or create another admin account.
- **Organizer / Moderator**: attached to one or more specific leagues. They only see and manage the league(s) they've been given access to — a moderator helping run one league can't see a different league's data at all, let alone touch it.

Every admin, regardless of role, sees a navigation scoped to what they're allowed to do — a regular league admin never even sees a "create a new league" button, it isn't a matter of the button being disabled.

## Logging in

- A dedicated login page with an email + password form. This is a real login with a real session — an admin authenticates once and stays signed in, the same way any normal web app login works, including staying signed in across a page refresh.
- On success, the admin is taken to a dashboard scoped to their role — the super-admin sees a cross-league view, a league admin sees the league(s) they're assigned to (with a switcher if they have more than one).
- On failure, the form shows a generic "incorrect email or password" error, whether the email doesn't exist, the password is wrong, or the account is temporarily locked out from too many failed attempts — never revealing which case applies, standard login-security practice.
- Every admin page is a **protected route** — visiting it while not logged in redirects to the login page.
- A visible "Log out" control ends the current session; a separate "Log out everywhere" control ends every session this admin has open, on any device — useful if a device is lost or a session is suspected compromised.

## What a league admin (organizer/moderator) can do, per league

### 1. Trigger a melee.gg sync
A button that immediately ingests the latest data for this league from melee.gg, on top of the sync that already runs automatically once a day in the background — useful right after a stage closes, without waiting for the next scheduled run. The panel shows a clear in-progress state, then a success/error result.

### 2. Manage the stage list
Every tournament under the league's melee.gg org shows up here automatically once synced — there's no "add a stage" button, since inclusion is automatic. What an admin *can* do here:
- **Exclude/include a stage** — if a tournament auto-synced that shouldn't count (e.g. a test event created in the same melee.gg org), it can be hidden from public standings/listings with one action, without deleting anything or touching melee.gg. Un-excluding restores it instantly.
- See at a glance which stages are excluded (a subtle marker in the list), since an excluded stage isn't just silently missing — an admin should be able to tell the difference between "not yet synced" and "deliberately hidden."

### 3. Manage seasons
Create a new season, mark one as the league's active season (the one new stages attach to), or archive a past one. Exactly one season per league can be active at a time.

### 4. Resolve an ambiguous player match
Sometimes melee.gg registration data can't be confidently matched to an existing player (e.g. a near-miss name, or a genuinely new player). Surfaced as a list of pending matches, each showing the melee.gg-sourced name plus candidate existing players with enough context to decide. Actions: pick a candidate (merge into them), or reject (treat as a new, distinct player). No undo in the UI once resolved.

### 5. Merge duplicate players
Separately from the above (which catches ambiguity *during* a sync), an admin can notice after the fact that the same real person ended up as two different player profiles — pick the duplicate and the correct ("canonical") one, confirm, and their history is combined under the canonical profile. The duplicate isn't deleted outright — it's kept as a quiet historical record, but its results now belong to the canonical player everywhere on the public site.

### 6. Correct ingested data
For when melee.gg's data has an error that a re-sync won't fix — a manual form to edit a specific placement (final rank, points) or a specific decklist entry. Not a general-purpose data editor; scoped narrowly to the fields that are realistically wrong sometimes.

### 7. Toggle decklist visibility
Whether this league's decklists are hidden until their stage closes (the default) or always visible immediately upon ingestion. Takes effect immediately, no separate "publish" step.

## What only the super-admin can do

### 8. Manage leagues
Create a new league (name, which melee.gg organization it syncs from, and that org's API credentials) — the credentials are entered once and never shown again in the panel, only ever displayed as a masked placeholder afterward, the same way a payment form never shows a saved card number back to you.

### 9. Manage admin accounts
Create a new admin account (email, initial password they'll change on first login, and which league(s) they're granted access to as organizer or moderator). There's no self-service admin signup anywhere on the site — every admin account traces back to the super-admin creating it.

### 10. View the audit log
A read-only, searchable list of sensitive admin actions across every league — who did what, and when (logins, league/admin creation, data corrections, player merges, stage exclusions, and anything a regular league admin does within their league too). Nothing here can be edited or deleted from the panel — it's a record, not a management tool.

## Language

Like the public site, the admin panel supports both Italian and English via the same language switcher — an admin is also a user of the site's i18n setup, not a special English-only case.

## Related pages

- `decklists-overview.md` — what the visibility toggle controls.
- `final-tournament-overview.md`, `tournament-stage-overview.md`, `season-archive-overview.md` — league data a sync ingests and that seasons/stages organize.
- `league-picker-overview.md` — how a league admin with access to multiple leagues picks which one they're viewing (same switcher pattern as the public league picker, reused here).
- `admin-panel-technical.md` — implementation details: routes, components, state, and the backend endpoints this panel calls.
