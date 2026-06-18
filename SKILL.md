---
name: ultimate-web-builder
description: The master playbook for building ANY website from scratch at award quality with Opus 4.8 — landing pages, SaaS dashboards, e-commerce, blogs, docs, portfolios, and immersive WebGL/3D experiences. Use whenever the user wants to create, build, design, scaffold, redesign, or ship a website, web app, landing page, or web experience. Routes to the best stack, tools, sub-skills, MCPs, and reference repos for the job, encodes a fast research→build→verify→ship pipeline, and carries hard-won, version-verified API knowledge plus a self-improving learnings log. Trigger phrases: "build a website", "make a landing page", "create a web app", "design a site", "portfolio site", "scaffold a frontend", "clone this design", "immersive/3D/WebGL site", "deploy to Vercel".
---

# Ultimate Web Builder

The single best way to build a website with Opus 4.8. This skill makes you fast AND
exhaustive: it tells you which tools to reach for, how to assemble them, the exact
version-verified gotchas that waste hours, and how to ship. It improves every session
via `references/learnings-log.md` — **read that file first, and append to it at the end.**

## Operating doctrine (read once, internalize)

1. **Match effort to the job, not to a ritual.** Don't run heavy multi-agent
   workflows for a known stack — that wastes wall-clock for little gain. Reserve
   fan-out research/review for *genuinely risky* surfaces (custom shaders, unfamiliar
   v-bumped APIs, large migrations). For everything else, build directly and verify.
2. **Density over deliberation.** Spend the budget on visible craft — real content,
   micro-interactions, responsive polish, states — not on re-deciding settled things.
   A site should look *more* finished than the time spent suggests, never less.
3. **Verify, don't guess.** Before writing API-heavy code, confirm the API exists in
   the *installed* version: `Context7` (load via ToolSearch "context7") or, when
   unavailable, read `node_modules/**/*.d.ts` directly (stronger than docs).
4. **Prove it works.** After building, run the dev server and inspect via the preview
   MCP (console logs + `preview_eval` reading DOM/store state). Hand *visual* judgment
   to the user (or a Haiku screenshot pass) — never claim "looks great" unseen.
5. **Ship clean.** Own isolated git repo, no secrets in the tree, perf + a11y baked in,
   then deploy.

## The pipeline

```
0. PREP    → load design skills, pick the stack, gather assets/brand
1. SCAFFOLD→ create project in its OWN git repo, install exact deps, verify build
2. BUILD   → in reviewable slices; verify each (build + console + eval)
3. POLISH  → a11y, perf, responsive, reduced-motion, SEO
4. SHIP    → GitHub repo + Vercel deploy
5. LOG     → append what you learned to references/learnings-log.md
```

### 0 — PREP (always)
- **Invoke `frontend-design` before writing ANY frontend code, every session.** It is
  the anti-AI-slop guardrail (no Inter + purple-gradient defaults). For cinematic /
  3D / interactive / game-like sites, also use `cinematic-content-studio`.
- **Identify the site type → pick the stack.** See `references/stacks.md`.
- Commit to a *bold, specific* aesthetic direction up front (see `references/design.md`).
- Ask for brand/content/assets, or proceed with on-brand placeholders and say so.

### 1 — SCAFFOLD
- Create the project in its **own** git repo (`git init` inside the project folder) so
  commits never leak into a stray parent repo. Set `user.name`/`user.email`.
- Install the *exact* dependency set for the chosen stack; run a build immediately to
  confirm a green baseline before writing features.
- Put every tunable (colors, sizes, motion, breakpoints) in ONE config file.

### 2 — BUILD
- Work in slices that map to user-reviewable units (hero, nav, a section, a feature).
- After each slice: `npm run build` (typecheck), then preview console + `preview_eval`.
- For 3D/WebGL/shader work, follow `references/3d-webgl.md` to the letter — those are
  the failure modes that actually bite.

### 3 — POLISH — non-negotiable quality bars
- **Accessibility**: keyboard operability, focus management, WCAG-AA contrast, a skip
  link, `prefers-reduced-motion` honored **in JS animation loops too** (not just CSS).
- **Performance**: lazy-load heavy libs (three, gsap, tweakpane) into async chunks;
  code-split; dispose GPU resources; target 60fps desktop / 30fps+ mobile.
- **Responsive**: design mobile + desktop; test with `preview_resize`.
- **SEO/meta**: title, description, OpenGraph, favicon, theme-color, sitemap/robots.

### 4 — SHIP
- See `references/deployment.md` for the exact GitHub + Vercel steps. **Never commit
  secrets**; `.env` gitignored, `.env.example` only. Confirm before pushing unless the
  user has pre-authorized; a token in chat is exposed → recommend rotation.

### 5 — LOG (every session, before you finish)
- Append concrete, reusable learnings to `references/learnings-log.md`: any API gotcha
  you verified, a tool that worked, a mistake + the fix, an efficiency win. This file is
  why the skill keeps getting better. Keep entries terse and dated.

## Getting MORE tools mid-session
You are never limited to what's loaded. See `references/toolkit.md` for the full menu and:
- **More MCP servers** (browser/preview, Figma, shadcn, Context7, Vercel, GitHub):
  discover via `ToolSearch`; add with `claude mcp add ...`.
- **More skills/plugins**: drop a `SKILL.md` into `.claude/skills/`, or browse the
  `/plugin` marketplace. Use `agent-skill-creator` to author new ones.
- **Current docs**: `Context7` for any library/framework — never trust stale memory on
  fast-moving libs (three.js, R3F, Next, Tailwind).
- **Reference techniques**: clone/study repos from `references/toolkit.md` (Codrops,
  R3F examples, shadcn) — learn the technique, ship your own code.

## Reference map
- `references/stacks.md` — best stack per site type, decision table
- `references/toolkit.md` — plugins, skills, MCPs, UI libs, animation/3D, fonts, resources
- `references/workflow.md` — when to fan out vs build direct; verification recipes
- `references/design.md` — aesthetic direction, type, color, motion, anti-slop rules
- `references/3d-webgl.md` — the R3F/three/GSAP playbook + version-verified gotchas
- `references/deployment.md` — GitHub + Vercel + perf/SEO/a11y launch checklist
- `references/learnings-log.md` — accumulating, dated, cross-session knowledge
