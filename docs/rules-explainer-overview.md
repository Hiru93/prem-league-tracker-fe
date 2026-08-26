# Rules Explainer — Overview

## What this page is

New page added by the second corner-case review (2026-08-26): a plain-language explanation of how the league works — how points are earned, how ties are broken, and how the season-ending final fits in. It exists because a new/casual visitor landing directly on a standings table with no context has no way to answer "wait, why does 2nd place have fewer points than I'd expect" without asking someone.

## What the user sees

- **How points work**: a player's points for a stage scale with how many people played that stage and how well they placed — winning a big stage is worth more than winning a small one, and even a modest placement in a big stage is still worth something (there's always a small minimum reward for attending, never zero). No formulas or math notation — this page describes the *shape* of the rule in words a non-technical visitor can follow, not the literal computation.
- **Why stages aren't dropped**: every stage a player attends counts toward their season total — there's no "your worst result is dropped" rule. Showing up consistently matters.
- **How ties are broken**: if two players end up with the exact same total points, whoever attended more stages ranks higher. If they're still tied after that, the page is upfront that this is a rare case left to the league organizer to resolve, not something the site decides automatically.
- **The season-ending final**: a short explanation that the Top 8 players by points play a separate final tournament to decide the league champion, and that the final's own results are a trophy, not more points — it doesn't change anyone's season ranking. Links to `final-tournament-overview.md` for the actual results once played.
- **Seasons**: a brief note that the league runs fresh each season, with a link to `season-archive-overview.md` for browsing past seasons' final standings.

## What this page is not

- Not a live data page — it explains the *rule*, it doesn't compute or display any specific player's current points (that's `league-standings-overview.md`'s job). This page is mostly static content, safe to cache aggressively.
- Not a place for league announcements/news — purely a rules reference.

## Language

Available in both Italian and English via the same language switcher used across the site — this page in particular benefits from careful translation since it's explaining a formula in prose, where a literal/awkward translation would be more confusing than the English original.

## Related pages

- `league-standings-overview.md` — the live table this page explains the rules behind.
- `final-tournament-overview.md` — the season-ending final this page introduces.
- `season-archive-overview.md` — browsing past seasons, linked from this page's "seasons" section.
