# Player Profile — Overview

## What this page is

The Player Profile page is the single place to see everything about one
player's participation in the league: their overall standing, and a full
history of every stage they've played, what they placed, what they scored, and
what deck they brought.

## What the user sees

- A header section with:
  - The player's name (their canonical display identity — see "Player
    identity" below).
  - Their **total league points** (the same number shown on the standings
    page).
  - Their **current rank** in the league (e.g. "3rd of 24 players"), including
    whether they currently fall inside or outside the Top-8 cutoff for the
    final tournament, shown clearly (e.g. a "Qualifying for Finals" badge)
    since that's usually the single most interesting fact about a player's
    season.
- A **stage history table**, one row per stage this player attended, showing:
  - Stage name/number.
  - Their placement in that stage.
  - Points earned for that stage.
  - A link to the decklist they played at that stage.
  Stages are listed in chronological order so the player's season arc reads
  top-to-bottom naturally.
- If the player skipped a stage entirely, that stage does not appear as a row
  (there's nothing to show — no placement, no points, no deck). The history
  table only ever lists stages they actually attended, which is also exactly
  the count used as the "stages attended" tie-break value shown on the
  standings page.

## Player identity

A player might have registered on melee.gg under a slightly different name at
different stages (typos, nicknames, "John Smith" vs "John S."). The backend is
responsible for reconciling these into one consistent player identity so that,
for example, a mistyped name at Stage 2 doesn't create a phantom second player
who's missing from every other stage. The frontend does not attempt any of
this matching itself — it simply requests "player X" from the backend and
trusts that all of that player's stage results have already been correctly
attributed to them. See `player-technical.md` in the backend repo
(`prem-league-tracker-be/docs/player-technical.md`) for how that reconciliation
actually works, and `player-profile-technical.md` in this repo for how the
frontend consumes the result.

## Seasons (2026-08-26 decision)

The league now runs fresh each season, and a player can have participated in
several. This page defaults to showing the player's **current season**
history (matching the default on the standings page), with a way to expand
and see their record from past seasons too — total points, final rank, and
whether they made the Top-8 final, for each season they played. This keeps
the profile as the single place to see a player's whole track record, not
just their current-season slice.

## Language

Available in both Italian and English via the site-wide language switcher —
see `league-standings-overview.md`.

## Navigation

- Reached by clicking a player's row on the League Standings page, or by
  clicking a player's name from a Tournament Stage placements list.
- From here, each stage row links onward to that stage's decklist view.

## Empty / edge states

- A player with zero recorded stages (should be rare, but possible right after
  they're first created/reconciled by the backend before any stage sync) shows
  an empty history with 0 total points rather than an error.

## Related pages

- `league-standings-overview.md` for how rank and Top-8 status are computed
  league-wide, and for the season default this page follows.
- `tournament-stage-overview.md` for the stage-level view this page's rows
  summarize.
- `decklists-overview.md` for what each stage row links to.
- `final-tournament-overview.md` for the season's Top-8 final results, if
  this player qualified.
