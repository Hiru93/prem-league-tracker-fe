# League Standings — Overview

## What this page is

The League Standings page is the home/landing view of the tracker. It answers the
question "who's winning the league right now?" by showing every player who has
participated in at least one stage (tappa) of the current league, ranked by their
total points accumulated across all stages.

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

## Empty / not-yet-started states

If the league has no stages recorded yet, the page shows a friendly empty
state ("No stages have been played yet") rather than an empty table with just
headers.

## Related pages

- Clicking a player row goes to their profile — see `player-profile-overview.md`.
- The stages that feed into these totals are documented in
  `tournament-stage-overview.md`.
