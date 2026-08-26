# Decklists — Technical

See `decklists-overview.md` for the product description. This doc covers
grouping logic, card image handling, and safe rendering of external data.

## Decklist visibility (2026-08-26 decision)

Per §8a decision 6, decklists are now gated by a configurable
decklist-visibility setting (default: **hidden until the stage closes**, to
avoid meta-leaking mid-event), toggleable via `admin-panel-technical.md`. The
backend is the source of truth for whether a given decklist is currently
visible — the frontend never decides this itself, and a hidden decklist's
card data is not served to a logged-out/non-admin request in the first place
(don't rely on the frontend to hide data the API already sent).

- Expect the decklist reference on a stage placements row / player stage
  history row (see `tournament-stage-technical.md` /
  `player-profile-technical.md`) to now carry a visibility indicator (e.g.
  `decklistId: null` plus a separate `decklistHidden: true`-style flag, or an
  equivalent — confirm the exact field in `backend-api-contract-technical.md`
  once updated) distinct from "no decklist was ingested at all." The two
  cases render differently:
  - No decklist ingested → existing "no decklist available" affordance
    (disabled link), as already documented above.
  - Decklist exists but is currently hidden → the row's decklist control
    renders as a distinct, non-clickable "Hidden until stage closes" badge/
    affordance instead of a disabled link, so visitors understand *why* it's
    unavailable rather than assuming it's missing data.
- If a logged-out visitor navigates directly to
  `/stages/:stageId/players/:playerId/decklist` for a currently-hidden
  decklist (e.g. a stale/guessed URL), `DecklistPage` renders a dedicated
  `HiddenState` ("This decklist is hidden until the stage closes") in place
  of `EmptyState`/`ErrorBanner` — distinct from both, since it's neither a
  data-completeness gap nor an error, but a deliberate, expected gate.
- Visibility flips to visible automatically once the stage closes (a backend-
  side state transition, not something the frontend polls for or computes),
  or immediately if an admin uses the override in `admin-panel-technical.md`.
  Since RTK Query only refetches on demand/cache expiry, a visitor viewing a
  just-closed stage may see the hidden state until the next refetch — this is
  an acceptable staleness window given `keepUnusedDataFor` defaults
  documented in `backend-api-contract-technical.md`, not a bug to work around
  with polling.
- Being logged in as admin does not, by itself, need to bypass this gate in
  the UI — the admin panel's override (toggling the setting) is the
  documented path (see `admin-panel-technical.md`) rather than the public
  decklist page silently behaving differently for an authenticated admin.

## i18n (2026-08-26 decision)

Per §8a decision 5, `DecklistHeader` labels, section headings ("Mainboard"/
"Sideboard"), the new hidden-decklist message, and all loading/error/empty-
state copy are sourced from the `en`/`it` string sets (see
`frontend-architecture-technical.md`). Card names themselves are never
translated (they're external MTG card data, rendered as plain text per the
safe-rendering section below, regardless of UI language).

## Route

- Path: `/stages/:stageId/players/:playerId/decklist`.
- Component: `DecklistPage`.
- Both `stageId` and `playerId` are required route params — a decklist is
  always addressed as "this player, at this stage," matching how it's linked
  to from both `tournament-stage-technical.md` and `player-profile-technical.md`.

## Component structure

```
DecklistPage
├─ DecklistHeader                  (player name + link, stage name + link)
├─ CardSection ("Mainboard")
│   └─ CardTypeGroup[]             (Creatures, Instants/Sorceries, Artifacts,
│       └─ CardEntry[]              Enchantments, Planeswalkers, Lands, Other)
├─ CardSection ("Sideboard")       (same CardTypeGroup/CardEntry structure)
├─ CardPreview                     (optional hover/tap lightbox for larger image)
├─ LoadingSkeleton
├─ ErrorBanner
└─ EmptyState                      ("decklist not available")
```

## Data fetching (RTK Query)

```ts
getDecklist: builder.query<Decklist, { stageId: string; playerId: string }>({
  query: ({ stageId, playerId }) => `stages/${stageId}/players/${playerId}/decklist`,
  providesTags: (result, error, arg) => [
    { type: 'Decklist', id: `${arg.stageId}:${arg.playerId}` },
  ],
}),
```

`Decklist` shape mirrors `backend-api-contract-technical.md` — expect
something like:

```ts
type CardEntry = {
  cardName: string;
  quantity: number;
  board: 'main' | 'side';
  cardType: string;        // e.g. "Creature", "Land" — backend-resolved from Scryfall type line
  imageUrl: string | null; // null when Scryfall resolution failed
};
type Decklist = {
  stageId: string;
  playerId: string;
  playerName: string;
  stageName: string;
  cards: CardEntry[];
};
```

Treat the exact field names/nesting as authoritative in
`backend-api-contract-technical.md`; adapt the grouping code below to match.

## Grouping logic

Grouping decision (documented per the task): **mainboard/sideboard first,
then card type within each**. This mirrors melee.gg's own decklist structure
and is the grouping MTG players expect (curve-based grouping is common in
deck *builders*, but for *reading* someone else's list, type grouping answers
"how many lands/creatures/removal spells" more directly than curve does).

```ts
const CARD_TYPE_ORDER = [
  'Creature', 'Planeswalker', 'Instant', 'Sorcery',
  'Artifact', 'Enchantment', 'Land', 'Other',
] as const;

function groupDecklist(cards: CardEntry[]) {
  const byBoard = { main: [] as CardEntry[], side: [] as CardEntry[] };
  cards.forEach((c) => byBoard[c.board].push(c));

  const groupByType = (list: CardEntry[]) => {
    const buckets = new Map<string, CardEntry[]>();
    list.forEach((c) => {
      const key = CARD_TYPE_ORDER.includes(c.cardType as any) ? c.cardType : 'Other';
      buckets.set(key, [...(buckets.get(key) ?? []), c]);
    });
    return CARD_TYPE_ORDER
      .filter((t) => buckets.has(t))
      .map((t) => ({ type: t, cards: buckets.get(t)! }));
  };

  return {
    mainboard: groupByType(byBoard.main),
    sideboard: groupByType(byBoard.side),
  };
}
```

`cardType` is expected to already be a single resolved primary type from the
backend (it owns Scryfall resolution and presumably picks the primary/first
type off a card's type line, e.g. "Legendary Creature — ..." → "Creature").
The frontend does not parse Scryfall type lines itself; if the backend ever
sends a raw type line instead of a normalized bucket, that parsing should be
pushed back into the backend's card-cache layer, not duplicated here — see
the backend's Scryfall-cache docs for where that normalization happens.

## Card images and missing/unresolved cards

- `imageUrl` is a URL already served/proxied by our backend (per the
  architecture memo, the backend caches Scryfall data itself — the frontend
  never calls Scryfall directly, and does not need a Scryfall API key or
  client).
- When `imageUrl` is `null` (Scryfall resolution failed for that card name),
  render a local static placeholder asset (e.g.
  `/assets/card-placeholder.png`, bundled with the frontend, not fetched from
  the backend or Scryfall) in the image slot, sized identically to a normal
  card image so the grid/list layout doesn't jump. The card's name and
  quantity still render normally as text regardless of image resolution —
  only the image is substituted.
- `<img>` tags should always set `alt={cardName}` and `loading="lazy"`, and
  handle a broken/404 image URL (a resolved `imageUrl` that nonetheless fails
  to load) with an `onError` handler that swaps to the same placeholder
  asset, so a bad cached URL degrades the same way as a `null` one.

## Safe rendering of external data (security)

`cardName` and any card text/type data ultimately originate from Scryfall and
from melee.gg-sourced decklist text — both external, untrusted-for-markup
sources. Render them as plain text only:

- Use JSX text interpolation (`{cardName}`) or `.textContent`-equivalent
  rendering, never `dangerouslySetInnerHTML`, for any card name, type, or
  oracle/rules text shown on this page.
- Do not construct HTML strings by concatenating card data and pass them to
  any HTML-parsing API.
- This matters because card names can legitimately contain characters that
  look like markup-relevant symbols (e.g. `<`, `&`, quotes in some card
  names/flavor text) and because ingested text is one hop removed from a
  third-party site (melee.gg) whose formatting isn't controlled by us. Plain-
  text rendering neutralizes this regardless of content, without needing an
  allowlist/sanitizer library for this page.
- If a future feature adds rendering of Scryfall oracle text with mana
  symbols (e.g. `{T}: Add {R}.`) via some symbol-replacement rendering, that
  substitution must operate on a strict, backend- or frontend-owned symbol
  registry (mapping known symbol tokens to icons), never by interpreting
  arbitrary substrings of the text as HTML.

## Loading / error / empty states

- `isLoading` → `LoadingSkeleton` shaped like two card sections with a few
  placeholder rows each.
- `isError` (e.g. backend 404 because no decklist was ingested for this
  player/stage pair, or a real server error) → distinguish if possible: a 404
  should render `EmptyState` ("No decklist available for this player at this
  stage") rather than `ErrorBanner`, since it's an expected data-completeness
  gap, not a failure. A non-404 error renders `ErrorBanner` with `refetch()`.
- Empty sideboard (`sideboard` groups array is empty) → omit the Sideboard
  `CardSection` entirely rather than rendering an empty section with just a
  heading.

## Edge cases

- **Duplicate card names within the same board** (should be pre-aggregated by
  the backend into one entry with a summed quantity, but if not): the
  frontend does not merge rows itself — it renders whatever entries the API
  returns, using `cardName + board + index` as the React key to avoid
  collisions, since silently merging could hide a data bug rather than
  surface it.
- **Cards with the same name, different printings/art** (foils, alternate
  arts): the backend is responsible for picking one canonical image per card
  name for caching purposes (see backend Scryfall-cache docs); the frontend
  just renders the single `imageUrl` given.
- **A card whose type doesn't match any of `CARD_TYPE_ORDER`** (e.g. a
  backend enum drifts, or a card has an unusual type like "Battle" or
  "Kindred"): falls into the `'Other'` bucket rather than being dropped,
  so no card silently disappears from the list due to an unrecognized type.

## Cross-references

- Linked from `tournament-stage-technical.md` (stage placements rows) and
  `player-profile-technical.md` (a player's per-stage history rows).
- `backend-api-contract-technical.md` for the exact decklist endpoint,
  `CardEntry` shape, and the decklist-visibility field once documented.
- `admin-panel-technical.md` for the decklist-visibility setting toggle and
  the manual override.
