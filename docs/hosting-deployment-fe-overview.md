# Frontend Hosting & Deployment — Overview

## Where the site lives

The frontend is published as a static site on **GitHub Pages**, deployed automatically by **GitHub Actions**. There is no separate hosting account or server to manage — GitHub builds and serves the site directly from this repository.

## How a change goes live

When a change is merged into the `master` branch (the production branch, per this repo's GitFlow workflow — see `workflow.md`), an automated workflow:

1. Installs dependencies and builds the production version of the app.
2. Uploads the built files as a "Pages artifact."
3. Publishes that artifact to GitHub Pages.

A few minutes after a merge to `master`, the live site reflects the change — no manual deploy step.

Pull requests (including PRs into `develop` or `staging`) run the build, lint, and test steps as a check to catch problems early, but they do **not** deploy anything. Only a push to `master` triggers an actual publish.

## Why a static SPA on GitHub Pages needs a little extra care

GitHub Pages just serves files — it has no server-side logic to say "this app has a page for `/stages/3`, please run the app and show that." When someone visits a URL like `.../stages/3` directly (rather than clicking to it from within the app), GitHub Pages needs to know to still serve the app's `index.html` so React Router can take over and show the right page client-side. This document's technical companion explains the approach chosen to handle that.

Similarly, because the site is published under a project subpath (`https://<username>.github.io/<repo-name>/` rather than its own domain root), the app needs to know that subpath so its internal links and asset references resolve correctly.

## Related docs

- `hosting-deployment-fe-technical.md` — the actual GitHub Actions workflow, the routing fallback approach, and the base-path configuration.
- `workflow.md` — branching model and where `master` fits into it.
- `frontend-architecture-technical.md` — the router setup this deployment strategy needs to be compatible with.
