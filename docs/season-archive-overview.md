# Season Archive — Overview

## What this page is

New page added by the second corner-case review (2026-08-26): a way to browse a league's **past** seasons, now that the league runs fresh each season rather than as one endless competition. Before this page existed, the only way to see a season was the live standings page's own season selector — fine for "what was last season's final table," awkward as the number of past seasons grows.

## What the user sees

- A list of the league's seasons, most recent first, each showing: the season name/year, whether it's the currently active one, and (if it's finished) a short summary — who won the season-ending final, or the top few standings positions.
- Clicking a past season takes the visitor to that season's final standings — the same `league-standings-overview.md` table, just showing a completed season's frozen results instead of the live current one. Clicking the active season does the same thing the "current standings" link on the main league page already does.
- If the league has only ever had one season (true at launch), this page still works — it just lists that one season, so there's nothing special to build for "the first season ever."

## Related pages

- `league-standings-overview.md` — where a season entry here takes you (in either live or historical form).
- `final-tournament-overview.md` — a past season's champion, referenced from this page's season summaries.
- `rules-explainer-overview.md` — links here from its "seasons" section.
