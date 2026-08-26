# League Picker — Overview

## What this page is

New page added by the second corner-case review (2026-08-26): the platform now hosts more than one league at once, so the site needs a starting point that isn't already "inside" a specific league's standings. The League Picker is that starting point — it's the site's actual home page (`/`), replacing what used to be the standings table at that route.

## What the user sees

- A simple list or grid of active leagues, each shown as a card with: the league's name, and — if it currently has an active season — a small preview (e.g. "Season 2026 · 4 stages so far") so a returning visitor can tell at a glance whether there's anything new to look at without clicking in.
- Clicking a league card takes the visitor straight into that league's standings — the same page `league-standings-overview.md` describes, just entered from here instead of being the landing page itself.
- If there's only one league on the whole platform (true for the project at launch), the picker still shows — it doesn't auto-redirect into the single league. This keeps the mental model consistent ("this site can host multiple leagues") from day one, rather than behaving differently once a second league is ever added.

## What this page is not

- Not a search engine or filterable catalog — the platform is expected to host a small handful of leagues, not hundreds. No search box, no pagination.
- Not where an admin manages leagues — creating/configuring a league is a super-admin-only action in the admin panel (`admin-panel-overview.md`), entirely separate from this public, read-only list.
- Doesn't show inactive/archived leagues — a league that's no longer running isn't listed here (its past seasons, if it's still reachable at all, live under its own URL, not surfaced from this picker).

## Language

Available in both Italian and English via the same language switcher used across the site.

## Related pages

- `league-standings-overview.md` — where a league card takes you.
- `admin-panel-overview.md` — how a league actually gets created (super-admin only, unrelated to this public page).
