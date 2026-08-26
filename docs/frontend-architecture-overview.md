# Frontend Architecture — Overview

## What this is

Prem League Tracker's frontend is a single-page application (SPA) built with **React** and **Redux Toolkit**. It's mostly a read-only companion site: fans and players pick a league, then browse its standings, look at how a given stage (tappa) played out, check a player's history, or look at a decklist — no login and no write actions for an ordinary visitor. On top of that, an admin area (grown significantly by the 2026-08-26 multi-league + security corner-case review) lets whoever operates a league — or the platform's one super-admin — log in and manage that league's data.

Because the site is "look things up," the architecture is organized around a handful of clear content areas rather than around generic technical layers:

- **League picker** — the root landing page: pick which league to enter (new, 2026-08-26).
- **Standings** — the overall league table, for a chosen league and season.
- **Stages** — a single tournament (tappa) and its placements, including the special season-final stage shown separately.
- **Decklists** — what a player brought to a stage, including the actual cards, when the decklist is visible.
- **Players** — a player's profile: which stages they attended, their placements, their point total.
- **Final tournament** — the season-ending Top-8, display-only, per league.
- **Rules explainer** — a static-ish page explaining the scoring formula and league rules (new, 2026-08-26).
- **Season archive** — browsing a league's past seasons (new, 2026-08-26).
- **Admin** — a login-gated area for whoever operates a league, or the platform overall: nothing an ordinary visitor sees or can reach.

Each of these areas has its own folder in the codebase, and each folder owns its own data-fetching and its own UI. This makes it easy to find "everything about decklists" in one place, and easy to add a new area later without disturbing existing ones.

## How data flows

The frontend never computes league logic itself — no scoring math, no aggregation. All of that lives in the backend (see the backend repo's docs for the scoring formula and data model). The frontend's job is:

1. Ask the backend for data for the page being viewed (e.g. "give me stage 3's placements").
2. Show a loading indicator while waiting.
3. Show the data once it arrives, or a friendly error message if the request failed.
4. Reuse already-fetched data when the user navigates back to something they've already seen, so the app feels fast.

That fetching, caching, and reuse is handled by **RTK Query**, a data-fetching toolkit built into Redux Toolkit. It's described in more detail in `frontend-architecture-technical.md` and in `backend-api-contract-technical.md` (which defines exactly what the backend returns).

## Navigation

The site has a handful of pages, reachable by URL, using React Router:

- The root URL (`/`) is the **league picker**: a list of active leagues to choose from.
- Once inside a league (`/leagues/:slug/...`), a standings page shows that league's overall table.
- A stage page shows one tournament's results.
- A player page shows one player's profile and history.
- A decklist page shows one player's cards for one stage.
- A final-tournament page shows the season-ending Top-8 and league champion.
- A rules-explainer page and a season-archive page round out the per-league public pages.

Every page other than the picker itself lives under a league's own stable URL — see "Routing" in `frontend-architecture-technical.md` for the exact route table. Because the site is a static SPA hosted on GitHub Pages, URLs and page routing need a little extra care — see `hosting-deployment-fe-overview.md` for why, and `hosting-deployment-fe-technical.md` for the concrete setup.

## What "Redux" is used for (and what it isn't)

A common misconception with Redux is that *all* state goes into it. In this project, Redux (specifically RTK Query) is used only for **data that comes from the backend** — standings, stage results, decklists, player profiles — because that data needs to be shared across components and cached. Purely local UI state — like "which column is the standings table currently sorted by" or "is this filter dropdown open" — stays as ordinary React component state, or in a small dedicated Redux slice only when multiple unrelated components genuinely need to share it. This keeps the app simple: most components don't touch Redux directly at all. The one other thing kept in a small Redux slice is whether an admin is currently logged in (see "Admin access" below) — that's session state, not fetched data, but it needs to be readable from anywhere in the app (to show/hide admin nav, to attach the right request headers), so it earns the same "shared, dedicated slice" treatment as a cross-cutting UI toggle would.

## Language (i18n)

The site is available in both **Italian and English**, with a switcher the visitor can use at any time; the choice is remembered (stored in the browser) so a returning visitor doesn't have to re-select it. All UI text across the four core screens — standings, stage, player, decklist — as well as the admin area, is translated; this is unrelated to the documentation/code convention of writing everything else (docs, code, commit messages) in English. See `frontend-architecture-technical.md` for the translation library and file layout.

## Admin access

A separate part of the site exists only for whoever operates a league, or the platform as a whole: a login page, and — once logged in — a role-scoped dashboard. What an admin sees depends on who they are: the platform's single super-admin sees every league plus platform-wide screens (creating leagues, managing other admins, a cross-league audit log); an organizer or moderator sees only the league(s) they've been granted access to, with a switcher if they have more than one. See `admin-panel-overview.md` for the full list of what's in there (sync, stage exclude/include, data corrections, player merge, season management, and more) and the role-based visibility rules. This area is invisible and unreachable to an ordinary visitor unless they explicitly navigate to it and log in, and every admin action still has to be independently approved by the backend, not just hidden behind a locked-looking page. See `frontend-architecture-technical.md`'s "Admin auth state" and `security-fe-overview.md` for how the logged-in session is kept and refreshed, and `backend-api-contract-technical.md` for the underlying endpoints.

## Related docs

- `backend-api-contract-overview.md` / `backend-api-contract-technical.md` — what data the backend provides and in what shape, including league scoping and the login/admin actions.
- `admin-panel-overview.md` / `admin-panel-technical.md` — the full admin surface and role-based navigation.
- `league-picker-overview.md` / `league-picker-technical.md` — the root landing page.
- `rules-explainer-overview.md`, `season-archive-overview.md` — the two other new per-league public pages.
- `hosting-deployment-fe-overview.md` / `hosting-deployment-fe-technical.md` — how the app gets built and published.
- `security-fe-overview.md` / `security-fe-technical.md` — how the app handles external, untrusted content safely, and how the admin session is protected client-side.
- Backend-side domain docs (in `prem-league-tracker-be/docs/`): `data-model-technical.md`, `league-scoring-technical.md`, `tournament-stage-technical.md`, `decklists-technical.md`, `security-technical.md`, and the player-profile docs — these define the actual data and rules the frontend displays.
