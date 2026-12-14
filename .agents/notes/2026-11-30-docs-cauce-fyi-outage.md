# docs.cauce.fyi outage: docmd version tree + Pages functions

Date: 2026-11-30.

README already pointed at `https://docs.cauce.fyi`; the link was correct and the outage was in the docs Pages deploy, not the README.

Root causes found on `main`:

- `docmd.config.js` set `versions.current = "0.9"` but `versions.all` only listed `0.8`. docmd renders only the trees named in `all`, so the current `docs/` tree was never built and the site shipped only the archived `0.8` tree. Fixed by 346b72c, which added `{ id: "0.9", dir: "docs", label: "v0.9 (Latest)" }` to `all` and added `docs-versions/0.8/index.md`.
- The repo-root `functions/` directory belongs to the apex SPA Pages project (`cauce.fyi`) and proxies `/api/*`, `/mcp`, `/health`, etc. Cloudflare Pages compiled that same directory for the docs project too, so those routes ran with `API_ORIGIN` unset and returned error 1101 instead of docs. Fixed by 14cb086, which makes `deploy/cf-pages/build-docs.sh` remove `functions/` before the docmd build.

Verification after the fixes: `https://docs.cauce.fyi/` returns 200 with the v0.9 Quickstart, `/0.8/` returns 200, nav pages (`/agents/`, `/threads/`, `/api/`, `/install/`, `/reporting/`, `/deploy/`) return 200, and `/llms.txt`, `/llms-full.txt`, `/sitemap.xml`, and image assets return 200.

Caveat: `deploy/cf-pages/build-docs.sh` is for the ephemeral Cloudflare Pages checkout. It deletes the tracked `functions/` directory during the build, so do not run it casually in a developer checkout you want to keep clean.
