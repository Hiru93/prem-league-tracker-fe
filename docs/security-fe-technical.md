# Frontend Security — Technical

Scope: this app is a public, static, mostly-read-only SPA (React + Redux Toolkit, RTK Query, React Router) deployed to GitHub Pages, talking to a public backend API. For ordinary visitors there is no authentication, no user-submitted content, and no frontend-held secrets by design — that part of the scope is unchanged. **Updated 2026-08-26 (second corner-case review)**: the app now also has a real, security-hardened admin login surface (`SUPER_ADMIN`/`ORGANIZER`/`MODERATOR` roles, JWT access token + rotating httpOnly refresh cookie, account lockout, per-league scoping) — see "Admin authentication" below, which supersedes any earlier assumption that the app has no auth at all. The concerns below cover both shapes: the public read-only majority of the app, and the admin surface layered on top.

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

## 4. Admin authentication (rewritten 2026-08-26, second corner-case review)

**Source of truth**: `prem-league-tracker-be/docs/security-technical.md`. This section states the frontend's implementation of that mechanism — it does not redesign it. Any prior version of this doc that hedged between "cookie session" and "bearer token in body" is superseded: the backend does both, for different tokens (see below).

### 4.1 What the frontend holds, and where

| Credential | Where it lives client-side | Frontend can read it? |
|---|---|---|
| Access token (JWT, ~15 min) | Redux slice (`adminAuthSlice`, in memory only) | Yes — it's the frontend's own copy, attached as `Authorization: Bearer <token>` |
| Refresh token (opaque, ~30 days) | `httpOnly`, `Secure`, `SameSite=None` cookie (`refresh_token`), set by the backend | No — never read, never set, never inspected by frontend JS; the browser handles it automatically on requests to the backend origin |

Neither token is ever written to `localStorage`/`sessionStorage`. This is a deliberate, unchanged-in-spirit continuation of this doc's original "no secrets in reachable storage" posture (§1 above), just now applied to a real session credential instead of only to API keys: a JWT in `localStorage` is readable by any script that ends up running on the page, and an XSS gap — however unlikely given §3's rendering discipline — would otherwise mean full admin account takeover instead of a time-boxed, in-memory-only exposure window.

### 4.2 `credentials: 'include'` and CORS

Every request to an admin endpoint (`/admin/*`) is made with `credentials: 'include'` (RTK Query's `fetchBaseQuery({ credentials: 'include' })`) so the browser attaches the `refresh_token` cookie automatically. This requires the backend's CORS config to echo back `Access-Control-Allow-Credentials: true` and a specific (non-wildcard) `Access-Control-Allow-Origin` — confirmed as the backend's actual configuration in `security-technical.md`'s CORS section.

**Resolved (was flagged as an open item, fixed 2026-08-26)**: the frontend (GitHub Pages) and backend (Vercel) are genuinely different sites, so a `SameSite=Strict` cookie — as an earlier draft of `security-technical.md` specified — would never actually be attached by the browser to this cross-site `fetch`, silently breaking the refresh flow in production while appearing to work in any same-site local setup. `security-technical.md` has been corrected to `SameSite=None; Secure`, with the backend verifying the request's `Origin` header against `CORS_ORIGIN` on every cookie-authenticated route as the CSRF mitigation that relaxing `SameSite` requires. No frontend-side workaround is needed — `credentials: 'include'` (above) is sufficient once the cookie itself is `SameSite=None`.

### 4.3 Silent refresh-on-401

Implemented as a `baseQuery` wrapper in `api/baseApi.ts` — full code and rationale in `frontend-architecture-technical.md`'s "Admin auth state" section; this doc states the security properties that implementation must uphold:

- Exactly one `POST /admin/auth/refresh` call per 401, even if multiple admin requests fail around the same time (de-duped via a shared in-flight promise) — avoids hammering the refresh endpoint and avoids a race where two refreshes both succeed and only one rotated cookie ends up valid.
- The original failed request is retried **at most once** after a successful refresh — no retry loop if the retried request also 401s (that's a real, non-recoverable auth failure, not a transient one).
- A failed refresh (cookie missing/expired, or the backend's theft-detection path revoking the whole session family — see `security-technical.md`) clears all client-held auth state (`adminAuthSlice`) and redirects to `/admin/login` — no state where the UI still shows "logged in" after refresh has definitively failed.

### 4.4 Account lockout — no distinguishing UI

Per `security-technical.md`'s anti-enumeration design, `POST /admin/auth/login` returns the same generic `401` for an unknown email, a wrong password, and a currently-locked account. The frontend's `LoginError` component renders one generic message ("Incorrect email or password") for every `401` from this endpoint — it does not branch on any response detail to show a distinct "account locked" state, since the backend deliberately doesn't provide one to distinguish. This is a case where less frontend cleverness is the correct, security-aligned behavior.

### 4.5 Logout / logout-all

`POST /admin/auth/logout` and `POST /admin/auth/logout-all` are plain RTK Query mutations, called from a visible "Log out" control (and a separate "Log out everywhere" control — see `admin-panel-technical.md`) always available once logged in. Both clear `adminAuthSlice` and reset the RTK Query cache client-side regardless of the network call's outcome, so a failed logout request never leaves the UI showing stale "still logged in" chrome.

### 4.6 Role/league scoping is a UI convenience, not a security boundary

The frontend reads `role` and `leagueAccess` (from the login response, see `backend-api-contract-technical.md`) to decide what to render — hiding league-management screens from a non-`SUPER_ADMIN`, hiding a league an `ORGANIZER` doesn't have access to. This is purely for a coherent UX (an admin shouldn't see controls they can't use); it provides **no actual access control** — every admin mutation is independently authorized server-side by `AdminAuthGuard` + `LeagueAccessGuard` (see `security-technical.md`), so a modified/stale client-side role check can never be the only thing standing between an admin and an action they're not allowed to perform.

## Related docs

- `backend-api-contract-technical.md` — exact response shapes referenced above (`imageUrl`, `cardName`, the `/admin/auth/*` and `/admin/*` endpoint shapes) and the embedded-Scryfall-data decision.
- `admin-panel-technical.md` — the admin UI built on top of the auth state described here, including role-based navigation.
- `frontend-architecture-technical.md` — where `adminAuthSlice` and the refresh-on-401 `baseQuery` wrapper actually live in the codebase.
- `hosting-deployment-fe-technical.md` — where the CSP meta tag lives in the build output and how `VITE_API_BASE_URL` is injected at build time.
- `prem-league-tracker-be/docs/security-technical.md` — source of truth for the actual login/refresh/lockout/audit-logging mechanism this section implements against.
