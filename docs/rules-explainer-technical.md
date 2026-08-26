# Rules Explainer — Technical

See `rules-explainer-overview.md` for the product description. New doc pair, second corner-case review (2026-08-26).

## Stack context

React + React Router, per `frontend-architecture-technical.md`. Unlike every other page in this app, this one needs **no RTK Query endpoint at all** — its content is static copy (i18n strings), not server data. This is a deliberate simplification worth calling out since every other page in this doc set fetches something.

## Route

- Path: `/leagues/:leagueSlug/rules`.
- Component: `RulesExplainerPage`.

`leagueSlug` is read but not used for any data fetch — it exists purely so the page stays visually/navigationally inside the current league's context (shared league header/nav, per `frontend-architecture-technical.md`'s nested-route note) and so the "back to standings" link can point at the right league. If the scoring rule itself is ever configured differently per league (not true today — `BASE_POINTS`/tie-break rule are backend-global config, see `prem-league-tracker-be/docs/league-scoring-technical.md` §1), this page's copy would need to become data-driven; not needed as of this writing.

## Component structure

```
RulesExplainerPage
├─ PointsExplainerSection      (static copy — how points scale with placement and field size)
├─ StageDropSection            (static copy — no dropped stages)
├─ TieBreakSection             (static copy — stages-attended tiebreak, then organizer judgment)
├─ FinalTournamentSection      (static copy + link to /leagues/:leagueSlug/final)
└─ SeasonsSection              (static copy + link to /leagues/:leagueSlug/seasons)
```

All content is plain JSX pulling from the i18n string sets (`en`/`it`, per `frontend-architecture-technical.md`'s i18n setup) — no markdown rendering, no `dangerouslySetInnerHTML` (consistent with `security-fe-technical.md` §3's rendering discipline), just translated strings interpolated into normal elements.

## Content source of truth

The actual rule being described lives in `prem-league-tracker-be/docs/league-scoring-technical.md` — this page's copy is a **plain-language restatement**, not a re-derivation. Specifically:

- **Points formula** (§1 of that doc): `points(placement, N) = max(1, ceil(BASE_POINTS * (N - placement + 1) / N))`. This page describes the *shape* ("scales with field size and placement, always at least 1 point") — it never renders the formula itself or a specific `BASE_POINTS` value, since that's a backend config value (`SCORING_BASE_POINTS` env var) that could change and this is meant to be a stable, rarely-touched static page, not something that needs a deploy-time content sync with backend config. If a future requirement wants the exact current `BASE_POINTS` value shown, that becomes a small RTK Query addition (e.g. exposing it on `GET /leagues/:leagueSlug/standings`'s existing `basePoints` field, already present per `backend-api-contract-technical.md`) rather than hardcoding a number here.
- **No dropped stages** (§3 of that doc): every attended stage counts, full stop.
- **Tie-break rule** (§4 of that doc): total points, then stages attended, then organizer judgment call for a true dead tie — matches `league-standings-overview.md`'s "Ties" section exactly; this page and that one must stay in sync if the rule ever changes (both ultimately restate the same backend doc).
- **Final tournament display-only boundary**: matches `final-tournament-overview.md`'s "Display-only, by design" section.

## Loading / error / empty states

None — this page has no network request to fail or be pending. The only failure mode is a missing i18n string key, which is a build-time/lint concern (per `frontend-architecture-technical.md`'s i18n conventions), not a runtime state this page needs to handle.

## Cross-references

- `prem-league-tracker-be/docs/league-scoring-technical.md` — the actual formula/tie-break/aggregation rules this page restates in plain language; the source of truth if this page and the backend ever drift.
- `league-standings-technical.md` — the live data page this one provides context for.
- `final-tournament-technical.md`, `season-archive-technical.md` — linked-to pages.
