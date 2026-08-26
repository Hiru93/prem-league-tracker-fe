# Frontend Architecture — Overview

## What this is

Prem League Tracker's frontend is a single-page application (SPA) built with **React** and **Redux Toolkit**. It's a read-mostly companion site: fans and players browse league standings, look at how a given stage (tappa) played out, check a player's history, or look at a decklist. There's no user login and no write actions from the browser — everything the frontend does is fetch data from our backend API and display it.

Because the site is "look things up," the architecture is organized around a handful of clear content areas rather than around generic technical layers:

- **Standings** — the overall league table.
- **Stages** — a single tournament (tappa) and its placements.
- **Decklists** — what a player brought to a stage, including the actual cards.
- **Players** — a player's profile: which stages they attended, their placements, their point total.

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

- The home page shows overall league standings.
- A stage page shows one tournament's results.
- A player page shows one player's profile and history.
- A decklist page shows one player's cards for one stage.

Because the site is a static SPA hosted on GitHub Pages, URLs and page routing need a little extra care — see `hosting-deployment-fe-overview.md` for why, and `hosting-deployment-fe-technical.md` for the concrete setup.

## What "Redux" is used for (and what it isn't)

A common misconception with Redux is that *all* state goes into it. In this project, Redux (specifically RTK Query) is used only for **data that comes from the backend** — standings, stage results, decklists, player profiles — because that data needs to be shared across components and cached. Purely local UI state — like "which column is the standings table currently sorted by" or "is this filter dropdown open" — stays as ordinary React component state, or in a small dedicated Redux slice only when multiple unrelated components genuinely need to share it. This keeps the app simple: most components don't touch Redux directly at all.

## Related docs

- `backend-api-contract-overview.md` / `backend-api-contract-technical.md` — what data the backend provides and in what shape.
- `hosting-deployment-fe-overview.md` / `hosting-deployment-fe-technical.md` — how the app gets built and published.
- `security-fe-overview.md` / `security-fe-technical.md` — how the app handles external, untrusted content safely.
- Backend-side domain docs (in `prem-league-tracker-be/docs/`): `league-scoring-technical.md`, `tournament-stage-technical.md`, `decklists-technical.md`, and the player-profile docs — these define the actual data and rules the frontend displays.
