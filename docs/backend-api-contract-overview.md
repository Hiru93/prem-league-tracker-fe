# Backend API Contract — Overview

## What this document is for

The frontend and backend are two separate repositories (`prem-league-tracker-fe` and `prem-league-tracker-be`), often worked on independently. For the frontend to be built without constantly cross-checking the backend's implementation, both sides need to agree on a shared contract: what URLs exist, what you send, and what you get back.

This document describes that contract from the frontend's point of view — what the frontend calls, and what shape of data it expects in response. **The backend repository's own docs are the actual source of truth** for the real implementation (see `backend-api-contract-technical.md` for exactly which files). This document should stay in sync with them, but if the two ever disagree, the backend docs win, and this doc should be updated to match.

## The shape of the data, in plain terms

- **Overall league standings**: a ranked list of players, each with a total point score (summed across every stage they've played) and how many stages they've attended. This powers the home page table.
- **A single stage's results**: for one tournament (tappa), the list of players who played it, their final placement, and the points that placement earned them.
- **A player's profile**: one player's name, their overall total, and a breakdown of every stage they attended with their placement and points in each.
- **A decklist**: which cards a player played in a given stage. Card details — name, mana cost, an image — are included directly in the decklist response, already resolved. The frontend never has to go and fetch card art itself; the backend has already looked that up (from Scryfall, the Magic card database) and cached it.

## Loading and errors, from the user's perspective

Every page that shows backend data goes through three states: loading (a spinner or skeleton), loaded (the real content), or errored (a plain-language message like "Couldn't load standings right now — please try again"). The frontend never shows a broken or half-filled page; if something didn't load, it says so clearly instead of silently displaying nothing.

## Keeping data fresh without over-fetching

The frontend avoids re-requesting data it already has when the user is just clicking around (e.g. going from the standings page to a player's profile and back). It only re-fetches when it has a good reason to believe the data might have changed. The technical document describes exactly how this is configured.

## Related docs

- `backend-api-contract-technical.md` — the actual endpoints, request/response JSON, and status codes.
- `frontend-architecture-technical.md` — how the frontend code is organized to consume this contract.
- Backend repo docs (source of truth): `prem-league-tracker-be/docs/league-scoring-technical.md`, `tournament-stage-technical.md`, `decklists-technical.md`, and the player-profile docs.
