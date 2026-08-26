# Backend API Contract — Overview

## What this document is for

The frontend and backend are two separate repositories (`prem-league-tracker-fe` and `prem-league-tracker-be`), often worked on independently. For the frontend to be built without constantly cross-checking the backend's implementation, both sides need to agree on a shared contract: what URLs exist, what you send, and what you get back.

This document describes that contract from the frontend's point of view — what the frontend calls, and what shape of data it expects in response. **The backend repository's own docs are the actual source of truth** for the real implementation (see `backend-api-contract-technical.md` for exactly which files). This document should stay in sync with them, but if the two ever disagree, the backend docs win, and this doc should be updated to match.

## The platform is now multi-league (2026-08-26)

The site is no longer a tracker for one league — it can host several leagues running concurrently, each pulling from its own melee.gg organization. Every piece of data below (standings, stages, players, decklists, the final) belongs to exactly one league, and almost every public endpoint is now addressed as "for league X" first, "for season Y within it" second. A new public endpoint, the league list, powers the site's root landing page — a picker where a visitor chooses which league to browse before anything else loads.

## The shape of the data, in plain terms

- **The league list**: every active league on the platform, with its name and a stable URL slug — what the root landing page ("which league?") shows.
- **Overall league standings**: a ranked list of players for a given league and season, each with a total point score (summed across every regular stage they've played that season, not the final tournament) and how many stages they've attended. This powers that league's standings page.
- **A single stage's results**: for one tournament (tappa) in a league's season, the list of players who played it, their final placement, and the points that placement earned them. A stage can be flagged as the season's final tournament, in which case it's shown differently (see below) and doesn't feed the points table. A stage can also be flagged "excluded" by an admin (e.g. a test event that auto-synced by mistake) — excluded stages are hidden from standings/display without deleting anything.
- **A player's profile**: one player's name, their overall total, and a breakdown of every stage they attended with their placement and points in each, within their league.
- **A decklist**: which cards a player played in a given stage. Card details — name, mana cost, an image — are included directly in the decklist response, already resolved. The frontend never has to go and fetch card art itself; the backend has already looked that up (from Scryfall, the Magic card database) and cached it. A decklist can also be hidden (typically until its stage closes, to avoid spoiling the meta mid-event) — a hidden decklist's cards are not sent to the browser at all until an admin makes it visible.
- **The season final**: at the end of a season, the top 8 players by points play a separate final tournament. Its results and the resulting "league champion" are shown on the site, but purely for display — the final does not change anyone's point total or the standings ranking.
- **A league's season archive**: the list of past seasons for a league, so a visitor can browse history, not just the current season.

## Admin access

A small part of the site is not public: whoever operates a league (or the whole platform) can log in and, once authenticated, perform a much larger set of actions than before — trigger a fresh sync, exclude/include a wrongly-synced stage, correct a placement or decklist entry, merge duplicate player profiles, manage a league's seasons, and (for the platform's one super-admin only) create/edit leagues and other admin accounts, and review an audit log of everything any admin has done. This requires a real login (email/password) and a short-lived session token; ordinary GitHub-Pages-style "it's just a public site" visitors never see or need any of this. See `security-fe-overview.md` for how the frontend handles the login/session mechanics, and `admin-panel-overview.md` for the full list of what an admin can do and who can do what.

## Loading and errors, from the user's perspective

Every page that shows backend data goes through three states: loading (a spinner or skeleton), loaded (the real content), or errored (a plain-language message like "Couldn't load standings right now — please try again"). The frontend never shows a broken or half-filled page; if something didn't load, it says so clearly instead of silently displaying nothing.

## Keeping data fresh without over-fetching

The frontend avoids re-requesting data it already has when the user is just clicking around (e.g. going from the standings page to a player's profile and back). It only re-fetches when it has a good reason to believe the data might have changed. The technical document describes exactly how this is configured.

## Related docs

- `backend-api-contract-technical.md` — the actual endpoints, request/response JSON, and status codes, including the login and admin endpoints.
- `frontend-architecture-technical.md` / `frontend-architecture-overview.md` — how the frontend code is organized to consume this contract, and how admin login state is kept client-side.
- Backend repo docs (source of truth): `prem-league-tracker-be/docs/league-scoring-technical.md`, `tournament-stage-technical.md`, `decklists-technical.md`, `security-technical.md`, and the player-profile docs.
