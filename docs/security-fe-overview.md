# Frontend Security — Overview

## The short version

This is a small, public, read-only fan site for a friend group's Magic: The Gathering league. There's no login, no user accounts, no payment data, nothing sensitive about any individual visitor. The security concerns here are narrower than for a typical web app, but a few things still matter and are easy to get wrong, so we call them out explicitly.

## Nothing secret ever ships to the browser

The frontend is a static site: once built, every file in it — HTML, CSS, JavaScript — is sitting on GitHub Pages' servers where anyone can download and read it, including any text that was baked into the JavaScript bundle. This means:

- No API keys, tokens, or credentials of any kind belong in the frontend code, `.env` files that get built into the bundle, or anywhere else in this repository.
- If the backend ever needs a secret (e.g. a melee.gg credential or a Scryfall API key), that secret lives only on the backend server, never in frontend code.
- The backend API this site talks to is a public, unauthenticated, read-only API — there is nothing to "protect" behind a frontend-held secret, and there shouldn't be.

## Only talk to what we trust

The page is configured to restrict, via a Content Security Policy, which servers it is allowed to load things from and send requests to. In practice that means: our own backend API, and Scryfall's image servers (for card art) — and nothing else. This limits the damage if a bug or a compromised dependency ever tried to sneak in a request to some other, unexpected server.

## Rendering data from the outside world safely

Card names, card text, and decklist contents ultimately come from external sources (Scryfall, melee.gg data ingested by the backend). None of that content is ever treated as HTML to inject into the page — it's always displayed as plain text through normal React rendering. This avoids a whole class of bugs where unexpected characters or malicious-looking strings in card text could otherwise be interpreted as code.

## Related docs

- `security-fe-technical.md` — the concrete CSP policy and rendering rules.
- `hosting-deployment-fe-overview.md` — how and where the site is actually hosted.
- `backend-api-contract-overview.md` — what data comes from the backend, including how card data is embedded in decklists.
