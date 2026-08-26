# Tournament Stage — Overview

## What this page is

The Tournament Stage page shows the results of a single stage (tappa) of the
league: how everyone who played in that specific melee.gg tournament placed,
and how many league points that placement earned them.

## What the user sees

- A **stage selector** — a list or dropdown of all stages in the league (e.g.
  "Stage 1", "Stage 2", ...), typically ordered chronologically, letting the
  user jump between stages without going back to the standings page. The
  currently viewed stage is clearly indicated as selected/active.
- For the selected stage, a table of every player who competed in it, showing:
  - **Placement** — their final finishing position in that stage's tournament
    (1st, 2nd, 3rd, ...).
  - **Player name** — same canonical identity used everywhere else in the app.
  - **Points earned** — the league points this placement was worth for this
    stage. This number already accounts for how many players were in the
    field that stage (a 1st-place finish in a 40-player stage is worth more
    than a 1st-place finish in an 8-player stage) — the page simply displays
    the number the backend computed; it performs no scoring math itself.
- Each row links to that player's **decklist for this specific stage** — i.e.
  what deck they brought to this tournament. Since a player might play
  different decks at different stages, this link is always scoped to "the deck
  they played at *this* stage," not their decklist in general.
- The page may also show basic stage metadata if available (e.g. stage name/
  number, date, number of players in the field), since field size is directly
  relevant to understanding why the points column looks the way it does.

## Navigating stages

Switching stages via the selector updates the placements table and points
column for the newly selected stage; it does not navigate away from the page
(the user stays in the "stage view" context, just looking at a different
stage's data).

## Field size and points

Users may notice that the same placement (e.g. "3rd place") is worth different
points at different stages. This is intentional and by design — larger fields
weight higher placements more heavily. The exact formula lives in the
backend's scoring documentation; this page is purely a consumer of the
already-computed number and never recalculates or second-guesses it.

## The final tournament is a different kind of stage (2026-08-26 decision)

The season-ending Top-8 final tournament is technically ingested the same way
a normal stage is, but it is **not** a normal stage for scoring purposes: its
placements are display-only and never earn league points (see §8a decision 2
in the project briefing). When the selected "stage" is the final, this page
does not show a points column implying otherwise — instead it points the
visitor to the dedicated final-tournament page, which shows the bracket/
standings and highlights the champion. See `final-tournament-overview.md`.

## Language

Available in both Italian and English via the site-wide language switcher —
see `league-standings-overview.md` for the equivalent note. All labels on
this page (including the final-tournament callout) are translated.

## Empty / edge states

- A stage with no recorded results yet shows an empty/"not yet played" state.
- If a stage exists but a specific player's decklist wasn't captured (e.g. they
  didn't submit one, or ingestion couldn't find it), the placement/points still
  show, but the decklist link leads to a "no decklist available" state rather
  than a broken page — see `decklists-overview.md`.

## Related pages

- Points shown here roll up into `league-standings-overview.md` (regular
  stages only — see above).
- Decklist links lead to `decklists-overview.md`.
- A player's full stage history (across all stages) is on their
  `player-profile-overview.md` page.
- The final tournament's own results page is `final-tournament-overview.md`.
