# Frontend Security — Technical

Scope: this app is a public, static, read-only SPA (React + Redux Toolkit, RTK Query, React Router) deployed to GitHub Pages, talking to a public unauthenticated backend API. There is no user authentication, no user-submitted content, and no frontend-held secrets by design. The concerns below are the ones that actually apply to that shape of app.

## 1. No secrets ship client-side

- Anything under `import.meta.env.VITE_*` (Vite's client-exposed env var prefix) ends up **inlined into the built JS bundle** and is publicly readable by anyone who opens the site's dev tools or downloads the bundle. Only non-sensitive values go there — in this app, that's just `VITE_API_BASE_URL` (the backend's public URL, not a secret).
- No API keys (Scryfall, melee.gg, or otherwise) are ever referenced in frontend code, `.env` files committed to this repo, or GitHub Actions secrets consumed by the frontend build. The frontend has no legitimate use for any such key: per `backend-api-contract-technical.md`, the backend resolves and embeds all Scryfall card data server-side, so the frontend never talks to Scryfall's API directly (only to Scryfall's public image CDN, to load `<img>` tags — no key required for that).
- If a future feature seems to need a secret in the frontend, that's a signal the feature belongs in the backend instead — flag it rather than adding a key to the SPA.
- `.gitignore` in this repo excludes local `.env*` files from being committed; CI/build environment variables are injected via GitHub Actions repository variables/secrets at build time, not committed to source (see `hosting-deployment-fe-technical.md` for the workflow).

## 2. Content Security Policy

Since GitHub Pages serves static files and does not let us set custom HTTP response headers, the CSP is delivered via a `<meta http-equiv="Content-Security-Policy">` tag in `index.html` (the one mechanism available on Pages; a header-based CSP would require a server we don't have).

Recommended policy:

```html
<meta
  http-equiv="Content-Security-Policy"
  content="
    default-src 'self';
    script-src 'self';
    style-src 'self' 'unsafe-inline';
    img-src 'self' https://cards.scryfall.io https://c2.scryfall.com data:;
    connect-src 'self' https://prem-league-tracker-be.onrender.com;
    font-src 'self';
    object-src 'none';
    base-uri 'self';
    frame-ancestors 'none';
  "
/>
```

Notes on each directive:
- `script-src 'self'` — only scripts served from our own GitHub Pages origin run. No inline `<script>` tags, no third-party script CDNs (no analytics/ad scripts either, consistent with this being a small friend-group site).
- `style-src 'self' 'unsafe-inline'` — `'unsafe-inline'` is included pragmatically because common React styling approaches (CSS-in-JS, or Vite's default injected `<style>` tags for CSS modules in dev) rely on inline styles/style tags. If the app ends up using only static `.css` files with no runtime style injection, tighten this to `style-src 'self'`.
- `img-src` — `'self'` for locally bundled images/icons, plus Scryfall's card image CDN domain(s) (`cards.scryfall.io`, and `c2.scryfall.com` if Scryfall's "small"/thumbnail image variants are ever used from a different subdomain — confirm exact domain(s) against whatever `imageUrl` values the backend actually returns, per `backend-api-contract-technical.md`), plus `data:` to allow any inline placeholder/blur-up images.
- `connect-src 'self' https://prem-league-tracker-be.onrender.com` — the only network calls this app makes (via `fetch`, which is what RTK Query's `fetchBaseQuery` uses under the hood) are to our own backend. Update this value to match `VITE_API_BASE_URL` for whatever the actual deployed backend URL is; if the backend uses a custom domain later, update both this policy and `VITE_API_BASE_URL` together.
- `object-src 'none'`, `base-uri 'self'`, `frame-ancestors 'none'` — standard hardening: disallow plugin content, prevent `<base>` tag hijacking, and prevent the site from being iframed elsewhere (clickjacking defense-in-depth; low stakes here but free to set).
- No `unsafe-eval` anywhere — not needed by React/RTK Query/React Router in production builds.

This meta-tag CSP is a defense-in-depth measure, not a substitute for the rendering discipline in the next section — CSP mainly limits the blast radius of an unexpected third-party script or a compromised dependency, not the app's own rendering logic.

## 3. Safe rendering of externally-sourced content

Card names, type lines, mana costs, and other decklist/card fields (from Scryfall, via the backend, per `backend-api-contract-technical.md`) and any melee.gg-derived text (player names, stage names) are **rendered exclusively as React text content or component props**, e.g.:

```tsx
// Correct
<p>{card.cardName}</p>
<img src={card.imageUrl} alt={card.cardName} />

// Never do this with backend/Scryfall/melee.gg-derived strings
<p dangerouslySetInnerHTML={{ __html: card.cardName }} />
```

Rules:
- **`dangerouslySetInnerHTML` is not used anywhere in this codebase** for content originating from the backend API. React's default JSX text/attribute interpolation already escapes content safely; there is no legitimate reason in this app to opt out of that with `dangerouslySetInnerHTML`, since nothing rendered is meant to contain real HTML (card text is plain text with occasional MTG-specific symbols, not markup).
- `imageUrl` values are used only as the `src` of an `<img>` tag (never interpolated into a `style` attribute as a CSS `url(...)`, and never used to construct a link that gets auto-navigated) — this, combined with `img-src` in the CSP, keeps image handling to the narrowest safe operation.
- If a future feature wants to support actual rich text (e.g. Markdown in a stage's manually-written recap), it must go through a vetted sanitizing Markdown renderer with a restricted tag allowlist — not raw `dangerouslySetInnerHTML` — and that decision should be documented as an update to this file when it happens. No such feature exists as of this writing.
- Route params (`stageId`, `playerId`, `decklistId` from the URL, per `frontend-architecture-technical.md`) are used only as opaque lookup keys passed to RTK Query endpoints — never rendered back into the page or into a request without going through the backend's own validation (a malformed id simply results in a `404` per `backend-api-contract-technical.md`, handled by the standard error-state UI).

## Related docs

- `backend-api-contract-technical.md` — exact response shapes referenced above (`imageUrl`, `cardName`, etc.) and the embedded-Scryfall-data decision.
- `hosting-deployment-fe-technical.md` — where the CSP meta tag lives in the build output and how `VITE_API_BASE_URL` is injected at build time.
- `frontend-architecture-technical.md` — component conventions (presentational components receiving props only) that make the rendering rules above easy to audit.
