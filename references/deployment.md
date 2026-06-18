# Deployment + Launch Checklist

## Secrets — first, always
- **Never commit secrets.** `.env` in `.gitignore`; commit only `.env.example`.
- A token pasted in chat is exposed → use it via env/credential file only, never write
  it into a tracked file, and recommend the user rotate it afterward.
- Confirm before pushing/deploying unless the user has clearly pre-authorized (e.g.
  handed you tokens and said "host it"). Approval for one push ≠ standing approval.

## GitHub (gh CLI)
```
# local creds (NOT committed) — set the host line in ~/.git-credentials
# https://<user>:<PAT>@github.com
git init && git add -A && git commit -m "..."   # in the project's OWN repo
GH_TOKEN="$PAT" gh repo create <user>/<repo> --public -d "<desc>"
git branch -M main
git remote add origin https://github.com/<user>/<repo>.git   # clean URL (no token)
git push -u origin main
```

## Vercel (CLI, non-interactive)
```
# CLI may not be on PATH → use npx vercel
npx vercel deploy --prod --yes --scope <team-slug> --token="$VERCEL_TOKEN"
```
- **Non-interactive requires `--scope <team>`** (no default). The error lists your team
  ids/slugs — re-run with the slug.
- First deploy creates the project (named after the dir), builds remotely, returns the
  prod URL + an alias like `<project>-<hash>.vercel.app`.
- A `.vercel/` link dir is created locally — gitignore it.
- It auto-detects Vite/Next; build `npm run build`, output `dist` (Vite). SPAs with no
  router need no `vercel.json`.
- Set env vars in the Vercel dashboard or `vercel env add` — `VITE_` vars are public.
- For auto-deploy-on-push, connect the GitHub repo in the Vercel dashboard (the CLI
  deploy is a one-shot; both can coexist).
- Verify live: `curl -s -o /dev/null -w "%{http_code}" <url>` == 200 and check the title.

## Alternatives
- **Cloudflare Pages / Netlify** — similar; Astro/static favor Cloudflare; Next favors
  Vercel. Pick per stack (see stacks.md / toolkit.md).

## Pre-launch checklist
- [ ] `npm run build` clean; no chunk-size warning (code-split heavy libs)
- [ ] No console errors at runtime (preview console)
- [ ] Responsive at mobile + desktop; dark mode if applicable
- [ ] `prefers-reduced-motion` honored (CSS *and* JS loops)
- [ ] Keyboard operable; focus-visible; WCAG-AA contrast; skip link
- [ ] `<title>`, meta description, OpenGraph image, favicon, theme-color
- [ ] sitemap.xml + robots.txt for content/marketing sites
- [ ] Lighthouse pass (perf/a11y/SEO/best-practices); Core Web Vitals green
- [ ] Lazy-load / static-image fallback for WebGL-unavailable & low-end devices
- [ ] No secrets in the repo; `.env.example` documents required vars
