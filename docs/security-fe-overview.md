# Frontend Security — Overview

## The short version

This is a small, public, read-only site for tracking Magic: The Gathering leagues — now potentially several of them at once. For an ordinary visitor there's still no login, no user accounts, no payment data, nothing sensitive about any individual visit. The security concerns for that side of the app are narrow. What's new (2026-08-26) is a real, security-hardened admin login system for whoever operates a league (or the platform), so this document now also covers how the frontend handles a real authenticated session responsibly.

## Nothing secret ever ships to the browser

The frontend is a static site: once built, every file in it — HTML, CSS, JavaScript — is sitting on GitHub Pages' servers where anyone can download and read it, including any text that was baked into the JavaScript bundle. This means:

- No API keys, tokens, or credentials of any kind belong in the frontend code, `.env` files that get built into the bundle, or anywhere else in this repository.
- If the backend ever needs a secret (e.g. a melee.gg credential or a Scryfall API key), that secret lives only on the backend server, never in frontend code.
- The backend API this site talks to is a public, unauthenticated, read-only API — there is nothing to "protect" behind a frontend-held secret, and there shouldn't be.

## Only talk to what we trust

The page is configured to restrict, via a Content Security Policy, which servers it is allowed to load things from and send requests to. In practice that means: our own backend API, and Scryfall's image servers (for card art) — and nothing else. This limits the damage if a bug or a compromised dependency ever tried to sneak in a request to some other, unexpected server.

## Rendering data from the outside world safely

Card names, card text, and decklist contents ultimately come from external sources (Scryfall, melee.gg data ingested by the backend). None of that content is ever treated as HTML to inject into the page — it's always displayed as plain text through normal React rendering. This avoids a whole class of bugs where unexpected characters or malicious-looking strings in card text could otherwise be interpreted as code.

## How the admin login actually works (2026-08-26)

Whoever operates a league — or the platform's one super-admin — logs in with an email and password. On success:

- A short-lived (~15 minute) access token is handed to the browser and kept **only in memory** (a Redux slice) — never written to `localStorage`/`sessionStorage`, so it can't be read back out by any injected script even in the unlikely event one got past the rendering discipline above.
- A separate, longer-lived (~30 day) refresh credential is stored as an `httpOnly` cookie the frontend can't read or touch directly — the browser sends it automatically on requests to the backend, and only the backend ever inspects it.
- When the short-lived access token expires mid-session, the frontend quietly asks the backend for a new one using that cookie, without interrupting whatever the admin was doing — if that also fails (the session is truly over), the admin is sent back to the login screen.
- A wrong password and a temporarily locked-out account produce the exact same generic error message — the login form deliberately does not tell an attacker which one happened, matching the backend's anti-guessing design.
- "Log out" ends the current device's session; a separate "log out everywhere" action exists for a lost/stolen device or a suspected compromised session.

None of this exposes any new secret to the browser: the access token is short-lived and never persisted, and the refresh credential is never visible to frontend JavaScript at all. See `security-fe-technical.md` for the concrete mechanics.

## Related docs

- `security-fe-technical.md` — the concrete CSP policy, rendering rules, and the full admin auth/refresh flow.
- `admin-panel-overview.md` — what the admin login actually unlocks, and who can do what.
- `hosting-deployment-fe-overview.md` — how and where the site is actually hosted.
- `backend-api-contract-overview.md` — what data comes from the backend, including how card data is embedded in decklists and the shape of the admin/auth endpoints.
