# Final Tournament — Overview

## What this page is

At the end of a season, the top 8 players by league points play a separate,
season-ending final tournament (also run on melee.gg) to decide the league
champion. This page shows that final tournament's own results — its bracket/
standings and a clear callout of who won.

**This page is display-only.** It exists purely to show what happened in the
final. It never changes, and is never used to compute, the points-based
league standings shown on `league-standings-overview.md` — see "Display-only,
by design" below. This follows §8a decision 2 in the project briefing.

## What the user sees

- The eight qualifying players, shown in their final-tournament order (i.e.
  how they actually placed in the final itself — 1st through 8th in that
  event), not re-sorted by their league points.
- A clear **champion callout** — the player who won the final is highlighted
  prominently (e.g. a trophy badge, a larger name treatment, a short "League
  Champion" banner) since that's the headline fact of the whole season.
- Each player's placement in the final, and, if the data is available, basic
  match/bracket information (who played whom, in what round) — similar in
  spirit to a stage's placements table, but presented as belonging to its own
  distinct event, not folded into the regular stage list.
- A link to each qualifying player's profile (`player-profile-overview.md`)
  and, if decklists were captured for the final, the same decklist-viewing
  experience as a regular stage (`decklists-overview.md`) — the final is a
  real melee.gg tournament event, so the same building blocks apply, just
  displayed on this dedicated page instead of the regular per-stage page.

## Display-only, by design

The final tournament is ingested from melee.gg similarly to a regular stage
(see `tournament-stage-overview.md`'s note on the `isFinal` flag), but its
results are explicitly excluded from the points aggregation that produces
`league-standings-overview.md`'s table. In plain terms: winning the final
earns you the "League Champion" title and this page's spotlight, but it does
**not** add points, does not change anyone's rank, and does not retroactively
affect who "should have" qualified. The Top 8 is decided by the regular
season's stages first (see `league-standings-overview.md`); the final is the
reward/decider event that follows, not another scoring input. This boundary
is enforced on the backend (see `prem-league-tracker-be/docs/league-scoring-technical.md`)
and is a hard rule this page's design respects — there is no control here
that "applies" final results to the standings.

## Before the season ends / no final yet

If the season hasn't reached its final stage yet (Top 8 not yet finalized, or
the final hasn't been played), the page shows a clear "not yet available"
state — for example, naming who currently occupies the Top-8 qualifying spots
(cross-referencing the live standings) rather than showing an empty bracket.

## Related pages

- `league-picker-overview.md` — since the site now hosts multiple leagues, this page always belongs to one specific league, reached the same way every other league page is.
- `league-standings-overview.md` — the points-based standings that decide
  *who plays in* the final; explicitly not affected by this page's results.
- `tournament-stage-overview.md` — the regular per-stage results view; the
  final is conceptually similar but always shown here, not mixed into the
  regular stage list.
- `player-profile-overview.md` and `decklists-overview.md` — a qualifying
  player's profile and their decklist for the final follow the same patterns
  used for regular stages.
