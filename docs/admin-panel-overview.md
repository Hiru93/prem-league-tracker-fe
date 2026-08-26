# Admin Panel — Overview

## What this is

The Admin Panel is a private, login-gated area of the site (not linked from
the public navigation) for whoever operates the league — Mattia, and
potentially other moderators later — to manage data that would otherwise
require going into the database or melee.gg directly. It was added per §8a
decision 3 in the project briefing: real authentication (a proper login, not
a hidden bearer-token endpoint) gating three specific admin actions:

1. Triggering a melee.gg sync.
2. Resolving an ambiguous player match found during that sync.
3. Toggling the decklist-visibility setting (see `decklists-overview.md`).

## Logging in

- A dedicated login page (e.g. `/admin/login`) with a username/email +
  password form (or whatever credential shape the backend's auth module
  settles on — see `admin-panel-technical.md`). This is a real login, not a
  bearer token pasted into a header — an admin authenticates once and stays
  signed in for a session, the same way any normal web app login works.
- On success, the admin is taken to the admin panel itself. On failure, the
  form shows a clear "incorrect username or password"-style error without
  revealing which of the two was wrong (standard login-security practice).
- Every other admin page (the panel itself, and anything reachable from it)
  is a **protected route** — visiting it while not logged in redirects to the
  login page rather than showing any admin content or controls.
- A visible "Log out" control ends the session and returns the admin to the
  public site.

## The admin panel itself

Once logged in, the admin sees a small dashboard-style page with three
sections:

### 1. Trigger a melee.gg sync

A button ("Sync now" or similar) that kicks off ingestion of the latest data
from melee.gg for the active league/season. Since a sync can take a moment
and can encounter issues (a stage not yet closed, an ambiguous player match,
melee.gg being unreachable), the panel shows:

- A clear in-progress state while the sync runs (it's not instant).
- A success confirmation when it completes cleanly.
- A visible prompt to go resolve it if the sync surfaces an ambiguous player
  match (see below) — the admin shouldn't have to guess that something needs
  their attention.

### 2. Resolve an ambiguous player match

Sometimes melee.gg registration data can't be confidently matched to an
existing player in our system (e.g. a name that's a near-miss for two
different known players, or a genuinely new name that might be an existing
player's alt spelling). When this happens during a sync, it's surfaced here
as a list of pending "ambiguous matches," each showing:

- The name/registration data as it came from melee.gg.
- The candidate existing player(s) it might match, with enough context
  (other names they've registered under, stages they've played) for the
  admin to make an informed call.
- Three actions per ambiguous match:
  - **Pick** one of the candidates — merge this registration into that
    existing player.
  - **Merge** — same idea, an explicit "these are the same person" action if
    the UI separates "pick an existing candidate" from "confirm a merge" as
    two steps.
  - **Reject** — treat this as a genuinely new/distinct player (create a new
    player identity), or dismiss it as not a real registration, depending on
    what the backend's contract distinguishes here (see
    `admin-panel-technical.md`).

Once resolved, the pending match disappears from the list — there is no undo
in the UI for a resolved match (a mistaken merge/reject is a rare, backend-
side data-fix situation, not something this panel is built to reverse
casually).

### 3. Toggle decklist visibility

A single, clearly-labeled on/off setting: whether decklists are hidden until
their stage closes (the default, see `decklists-overview.md`) or always
visible immediately upon ingestion. Changing it takes effect immediately for
the public site — no separate "publish" step. The current state of the
setting is always visible at a glance (not just after opening a sub-menu),
since it directly affects what every visitor currently sees.

## Language

Like the public site, the admin panel supports both Italian and English via
the same language switcher — an admin is also a user of the site's i18n
setup, not a special English-only case.

## Related pages

- `decklists-overview.md` — what the visibility toggle here controls.
- `final-tournament-overview.md` and `tournament-stage-overview.md` — stages
  (including the final) that a melee.gg sync ingests.
- `admin-panel-technical.md` — implementation details: routes, components,
  state, and the backend endpoints this panel calls.
