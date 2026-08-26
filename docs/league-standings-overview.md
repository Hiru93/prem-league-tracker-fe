# League Standings — Overview

## What this page is

The League Standings page answers the question "who's winning this league right now?" by showing every player who has participated in at least one stage (tappa) of the current season, ranked by their total points accumulated across all stages. **Updated 2026-08-26 (second corner-case review)**: since the site now hosts multiple leagues, this is no longer the site's home/landing view — the home page is the league picker (`league-picker-overview.md`); this page is what a visitor sees after choosing a league.

## What the user sees

- A single table (or ranked list on narrow screens) with one row per player,
  sorted by total points, highest first.
- Each row shows:
  - **Rank** — the player's current position in the league (1st, 2nd, 3rd, ...).
  - **Player name** — the display name the league organizer/backend has settled
    on for that player (see "Player identity" below).
  - **Total points** — the sum of the points the player has earned across every
    stage they attended.
  - **Stages attended** — how many of the league's stages this player has shown
    up to. This isn't just trivia: it's the official tie-break when two players
    have the same total points (see "Ties" below), so it's shown next to the
    points column, not buried in a details view.
- The **Top 8** rows are visually distinguished from the rest of the table (for
  example, a divider line after rank 8, a highlighted background, or a badge on
  those rows) because those are the players currently on track to qualify for
  the season-ending final tournament. This is a live, moving picture — it
  reflects standings after however many stages have happened so far, not a
  final result until the league's stages are all complete.
- Clicking or tapping anywhere on a player's row navigates to that player's
  profile page, which shows their full stage-by-stage history and decklists.
- The table can be re-sorted by the user (e.g. sort by name alphabetically, or
  by stages attended) but the **default and "reset" sort is always total points
  descending**, since that's the meaningful league ranking.

## Ties

If two or more players are tied on total points, they are ordered by stages
attended (more stages attended ranks higher) — this is a league rule, not just
a display nicety, because it affects who is shown inside vs. outside the Top-8
highlighted zone. If players are still tied after that (same points, same
stages attended), the page does not invent a further tiebreaker: it shows them
adjacently with equal rank numbering (see the technical doc for exact
rendering), since resolving a true dead tie is an manual decision left to the
league organizer, not something the UI silently decides.

## Player identity

Player names shown here are whatever canonical identity the backend has
resolved a person to (a player might have signed up on melee.gg under slightly
different names across stages, or with typos — the backend's reconciliation
process is what unifies those into one player). The frontend does not do any
name-matching or deduplication itself; it trusts and displays what the backend
returns. See `player-profile-overview.md` for how this shows up on a player's
own page.

## Seasons (2026-08-26 decision)

The league now runs as a fresh season each year rather than one endless
league. This page always shows one season's standings at a time, defaulting
to the **currently active season** so a visitor landing on the site sees
"who's winning right now" without having to choose anything. A season
selector lets a visitor look back at a completed season's final standings;
switching seasons swaps the table's contents in place — it does not take the
visitor to a different page. Points, ranks, and Top-8 status are always
computed within the selected season only; a player's history across multiple
seasons is on their profile page instead (see `player-profile-overview.md`).

## Language

The page is available in both Italian and English via a language switcher
(see `frontend-architecture-overview.md` for where the switcher lives in the
overall layout). All labels, column headers, and messages shown here are
translated — this page has no hardcoded English/Italian text.

## Empty / not-yet-started states

If the league has no stages recorded yet, the page shows a friendly empty
state ("No stages have been played yet") rather than an empty table with just
headers.

## Related pages

- `league-picker-overview.md` — the site's actual home page; how a visitor gets here.
- Clicking a player row goes to their profile — see `player-profile-overview.md`.
- The stages that feed into these totals are documented in
  `tournament-stage-overview.md`.
- The season-ending Top-8 final tournament has its own display-only page,
  `final-tournament-overview.md` — its results never change the totals shown
  here.
- `season-archive-overview.md` — browsing a *past* season's final standings from outside this page, rather than switching seasons in place here.
