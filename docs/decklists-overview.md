# Decklists — Overview

## What this page is

The Decklist view shows the exact Magic: The Gathering deck a specific player
brought to a specific stage — every card, how many copies, and its card
image/text for reference. It's reached from a stage's placements list or from
a player's profile page, always scoped to "this player, this stage."

## What the user sees

- A header identifying whose deck this is and which stage it's from (e.g.
  "Alice — Stage 3"), linking back to both the player's profile and the stage
  page.
- The card list, split into two sections:
  - **Mainboard** — the deck played in games 1 of each match.
  - **Sideboard** — the up-to-15 additional cards available for games 2/3.
  This mirrors how Magic decks are actually built and how melee.gg itself
  records them, so it's the most recognizable grouping for the audience (MTG
  players), rather than grouping by color or card type, which would scramble
  the mainboard/sideboard distinction players actually care about.
- Within each section, cards are grouped further by **card type** (Creatures,
  Instants/Sorceries, Artifacts, Enchantments, Planeswalkers, Lands, etc.),
  which is the familiar convention from deck-building tools and helps a reader
  quickly gauge the shape of the deck (how many lands, how much removal, etc.).
- Each card entry shows:
  - Quantity (e.g. "4x").
  - Card name.
  - A card image (the small/normal Scryfall card face image), so readers who
    don't have every card memorized can see what it looks like.
- Hovering or tapping a card can show a larger preview of the image where
  space allows (e.g. a tooltip/lightbox), since deck lists are often dense and
  thumbnail images are small.

## Card data comes from Scryfall, via our backend

The site doesn't call Scryfall directly from the browser. Card names on a
decklist are matched to Scryfall's card database by the backend, which caches
the image URLs and card text so the frontend just asks our own API for "this
decklist" and gets back cards already enriched with image URLs. See
`decklists-technical.md` and the backend's card-data documentation for how
that resolution and caching works.

## When a card can't be resolved

Sometimes a card name from a decklist doesn't cleanly match anything in
Scryfall's database — a typo during data entry, a very new or oddly-named
card, a foreign-language name, etc. When this happens, the card still appears
in the list (with its name and quantity, since that's genuinely part of the
deck), but instead of a real card image the page shows a clear placeholder
image (a generic card-back or "image unavailable" graphic) rather than a
broken image icon or a blank gap. The deck list should never look broken just
because one card's art couldn't be fetched.

## Trust and safety of the data shown

Card names and any card text displayed originate from an external database
(Scryfall) and from decklist text that was itself scraped/ingested from
melee.gg. Because none of this content is authored by us, the page treats it
as untrusted display text: it is shown as plain text, never interpreted as
formatting or markup. A card with an unusual name (special characters,
non-Latin script, etc.) should render literally as text, not be executed or
styled as HTML.

## Decklists can be hidden until a stage closes (2026-08-26 decision)

To avoid revealing what someone brought to an event while it's still in
progress (meta-leaking), decklists are hidden by default until their stage
closes. A visitor browsing an in-progress stage sees a "Hidden until stage
closes" indicator in place of a decklist link, rather than a missing/broken
link — this makes clear the deck exists and will be viewable later, it's just
not public yet. Once the stage closes, the decklist becomes visible
automatically; an admin can also make one visible earlier via the admin panel
if needed (see `admin-panel-overview.md`). This is a site-wide setting an
admin can also turn off entirely, in which case decklists are visible as soon
as they're ingested.

## Language

Available in both Italian and English via the site-wide language switcher —
see `league-standings-overview.md`. Card names/text are shown as-is,
regardless of the chosen UI language, since they're MTG card data, not
site copy.

## Empty / edge states

- A decklist that hasn't been ingested yet (e.g. the stage is very recent and
  sync hasn't run) shows a "decklist not available yet" message rather than an
  empty card list.
- A decklist with an empty sideboard (some formats/players run 0-card
  sideboards) simply omits the Sideboard section or shows it as empty, rather
  than treating it as an error.

## Related pages

- Reached from `tournament-stage-overview.md` and `player-profile-overview.md`.
- The decklist-visibility setting is controlled from `admin-panel-overview.md`.
