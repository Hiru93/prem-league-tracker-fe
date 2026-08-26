# Frontend Hosting & Deployment — Technical

Per the shared architecture decisions memo: frontend is deployed to **GitHub Pages via GitHub Actions**, triggered on push to `master`.

## GitHub Actions workflow

`.github/workflows/deploy.yml`:

```yaml
name: Deploy frontend

on:
  push:
    branches: [master]
  pull_request:
    branches: [develop, staging, master]

permissions:
  contents: read
  pages: write
  id-token: write

concurrency:
  group: pages
  cancel-in-progress: true

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: npm
      - run: npm ci
      - run: npm run lint
      - run: npm test -- --run
      - run: npm run build
        env:
          VITE_API_BASE_URL: ${{ vars.VITE_API_BASE_URL }}
      - name: Upload build artifact
        if: github.event_name == 'push' && github.ref == 'refs/heads/master'
        uses: actions/upload-pages-artifact@v3
        with:
          path: dist

  deploy:
    if: github.event_name == 'push' && github.ref == 'refs/heads/master'
    needs: build
    runs-on: ubuntu-latest
    environment:
      name: github-pages
      url: ${{ steps.deployment.outputs.page_url }}
    steps:
      - name: Setup Pages
        uses: actions/configure-pages@v5
      - name: Deploy to GitHub Pages
        id: deployment
        uses: actions/deploy-pages@v4
```

Behavior:
- **Any push to `master`** builds, lints, tests, then publishes via `configure-pages` → `upload-pages-artifact` → `deploy-pages`. Since `master` is protected and only reachable via PR (per `workflow.md`), in practice every deploy corresponds to a merged, reviewed PR.
- **Pull requests** (into `develop`, `staging`, or `master`) run the `build` job's lint/test/build steps as a required check, but the artifact-upload and `deploy` job are gated to only run on the `push`-to-`master` event, so PRs never publish anything — they only prove the build is healthy.
- `VITE_API_BASE_URL` is injected at build time from a GitHub Actions repository variable (`vars.VITE_API_BASE_URL`, not a `secrets.*` — it's a public URL, not sensitive, per `security-fe-technical.md`), so different environments (if ever needed) could point at different backend URLs without a code change.
- GitHub Pages itself is configured (repo Settings → Pages) with source set to "GitHub Actions" rather than "deploy from a branch," which is what makes `actions/deploy-pages` the mechanism of record.

## SPA client-side routing on GitHub Pages

**Problem**: GitHub Pages serves static files with no server-side rewrites. `react-router`'s `createBrowserRouter` relies on the server responding to any path (e.g. `/stages/3`) with the app's `index.html`, so the client-side router can inspect the URL and render the right page. A plain static host has no concept of "any path → index.html"; a direct visit or a page refresh on `/stages/3` returns a real 404 from GitHub Pages, because no file exists at that path.

**Decision: use `BrowserRouter` (clean URLs) with the well-known `404.html` redirect trick, rather than `HashRouter`.**

Rationale: `HashRouter` (`/#/stages/3`) sidesteps the problem entirely with no extra build step, and is a legitimate simpler alternative — but it produces uglier URLs, doesn't work well with anchor-link scrolling within a page, and can be mildly confusing when shared (`.../#/stages/3` looks unusual to non-technical friends being sent a link to a stage). Since this project is not in a rush and the `404.html` trick is a well-established, low-maintenance pattern, clean URLs via `BrowserRouter` are worth the small extra setup.

Implementation:

1. `public/404.html` — a redirect script (the standard `spa-github-pages` approach) that encodes the requested path into a query string and redirects to the site root:

```html
<!DOCTYPE html>
<html>
  <head>
    <meta charset="utf-8" />
    <script>
      // Redirects a deep-link 404 (e.g. /repo-name/stages/3) to
      // /repo-name/?/stages/3 so index.html can restore the real path.
      var segmentCount = 1; // number of path segments to preserve as the Pages "base" (the repo name)
      var l = window.location;
      l.replace(
        l.protocol + '//' + l.hostname + (l.port ? ':' + l.port : '') +
        l.pathname.split('/').slice(0, 1 + segmentCount).join('/') + '/?/' +
        l.pathname.slice(1).split('/').slice(segmentCount).join('/').replace(/&/g, '~and~') +
        (l.search ? '&' + l.search.slice(1).replace(/&/g, '~and~') : '') +
        l.hash
      );
    </script>
  </head>
  <body></body>
</html>
```

2. A small snippet in `index.html`, before the app's bundled script loads, that reverses the encoding back into a real path via `history.replaceState`:

```html
<script>
  (function () {
    var l = window.location;
    if (l.search[1] === '/') {
      var decoded = l.search.slice(1).split('&').map(function (s) {
        return s.replace(/~and~/g, '&');
      });
      window.history.replaceState(
        null,
        null,
        l.pathname.slice(0, -1) + decoded.shift() + (decoded.length ? '?' + decoded.join('&') : '') + l.hash
      );
    }
  })();
</script>
```

3. Vite's build automatically copies `public/404.html` into `dist/404.html`, which GitHub Pages serves for any unmatched path — no extra build config needed beyond making sure the file exists in `public/`.

With this in place, a direct visit/refresh on `/repo-name/stages/3` round-trips through `404.html` → redirected root with an encoded path → `index.html`'s snippet restores `/repo-name/stages/3` in the address bar before React Router ever renders — the user never sees the intermediate redirect URL.

## Base path configuration

The site is served as a GitHub **project page** (`https://<username>.github.io/<repo-name>/`), not a user/org root page, so both the build tool and the router need to know the `/repo-name/` prefix.

**Vite config** (`vite.config.ts`):

```ts
import { defineConfig } from 'vite';
import react from '@vitejs/plugin-react';

export default defineConfig({
  plugins: [react()],
  base: '/prem-league-tracker-fe/', // must match the GitHub Pages project path exactly, including trailing slash
});
```

This makes Vite emit all asset URLs (`<script src>`, `<link href>`, etc.) in `dist/index.html` prefixed with `/prem-league-tracker-fe/`, matching where GitHub Pages actually serves the files from.

**React Router `basename`**, in `app/router.tsx` (see `frontend-architecture-technical.md` for the surrounding route tree):

```ts
import { createBrowserRouter } from 'react-router-dom';

export const router = createBrowserRouter(
  [
    /* route tree */
  ],
  {
    basename: import.meta.env.BASE_URL, // Vite exposes the configured `base` value here at runtime, e.g. "/prem-league-tracker-fe/"
  }
);
```

Using `import.meta.env.BASE_URL` (rather than hardcoding the string a second time) means the Vite `base` config and the router's `basename` can never drift apart — one value, read in two places.

If the repo is ever renamed, or the site moves to a custom domain (a `CNAME` file in `public/`, served at the domain root instead of a subpath), both `base` in `vite.config.ts` and the corresponding env/config need to be updated together — a custom domain at root would set `base: '/'`.

## Related docs

- `frontend-architecture-technical.md` — the route tree this `basename` config applies to.
- `security-fe-technical.md` — where the CSP `<meta>` tag sits in `index.html` relative to the routing-restoration snippet above (the CSP tag and the routing snippet are independent and can appear in either order in `<head>`).
- `workflow.md` — branch protection on `master`, which is what makes "push to `master`" a reliable proxy for "reviewed, merged change."
