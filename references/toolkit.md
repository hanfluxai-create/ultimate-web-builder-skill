# The Toolkit — what to reach for, and how to get it

You are never limited to what's loaded at session start. This is the menu plus how to
acquire each thing on demand.

## Sub-skills (compose these)
- **frontend-design** — MANDATORY before any frontend code. Anti-AI-slop design quality.
- **cinematic-content-studio** — 3D / interactive / game-like sites, video, motion graphics.
- **figma skills** (figma-use, figma-generate-design, figma-code-connect) — design↔code
  in either direction; use when a Figma file/URL is involved.
- **agent-skill-creator / skill-creator** — author NEW skills (e.g. to package a workflow
  you just perfected).
- Acquire more: drop a `SKILL.md` folder into `.claude/skills/`, or browse `/plugin`
  marketplace. Skills are auto-discovered by their `description`.

## Official Claude Code plugins (`/plugin` → marketplace `claude-plugins-official`)
Browse with `/plugin`; install with `/plugin install <name>@claude-plugins-official`.
Highest-value for web work (verify exact names in the live marketplace):
- **feature-dev** — full feature lifecycle (explore → design → implement → review).
- **code-review** — multi-agent PR review with confidence scoring (`/code-review`).
- **frontend-design** — the design-quality skill (above).
- **playground** — single-file interactive HTML explorers for fast prototyping.
- **plugin-dev / skill-creator** — build your own plugins/skills.
- **firecrawl** — scrape/crawl/search the web → clean markdown (research, design refs,
  competitor teardown). Great for "clone this design" inputs.
- **typescript-lsp** — IDE-grade TS intelligence while editing.

## MCP servers (acquire with `claude mcp add ...`)
Highest-leverage first:
- **Preview / Playwright** — run the dev server, read console, screenshot, eval, resize.
  *The* feedback loop. (This environment exposes a built-in Preview MCP — use it.)
- **Context7** — current docs for any library. `claude mcp add context7 -- npx -y
  @upstash/context7-mcp`. Use before API-heavy code; don't trust stale memory.
- **Chrome / browser MCP** — drive a real browser for DOM-aware testing of deployed sites.
- **Figma Dev Mode MCP** — pull designs into code, push code into Figma.
- **shadcn MCP** — add/scaffold shadcn/ui components programmatically.
- **GitHub MCP / `gh` CLI** — repos, PRs, pull reference code.
- **Vercel MCP / CLI** — deploy, env, logs.
- **21st.dev / "magic" MCP** — generate polished React UI components from a prompt.
Discover what's connected with `ToolSearch`; many tools are deferred until searched.

## UI component libraries (React/Next)
- **shadcn/ui** — copy-in, you own the code. The default. Add via its CLI/MCP.
- **Radix UI** — unstyled accessible primitives (under shadcn).
- **Aceternity UI / Magic UI / motion-primitives** — flashy animated marketing sections
  (study/adapt; mind licenses).
- **Tailwind UI / Origin UI** — polished marketing/app blocks.
- **lucide-react** — icons. **tabler/heroicons** alternatives.

## Animation / 3D / interaction
- **GSAP** (free, incl. SplitText/ScrollTrigger) — timelines, scroll, text reveals,
  complex sequencing. `npm i gsap`.
- **Motion** (ex-Framer Motion) — declarative React component animation, layout/gestures.
- **Lenis** — buttery smooth scroll. `npm i lenis`.
- **three.js + @react-three/fiber + drei + @react-three/postprocessing** — all real-time
  3D/WebGL. See `3d-webgl.md`.
- **Spline** — no-code 3D scenes embedded via `@splinetool/react-spline`.
- **Rive** — interactive vector animations/state machines. **Lottie** — After Effects JSON.
- **CSS** — view-transitions API + scroll-driven animations for lightweight cases.

## Typography & color
- **Fonts**: Fontshare (Clash Display, Cabinet Grotesk, General Sans, Satoshi, Author),
  Google Fonts (the better picks). Vary per project; avoid Inter/Space-Grotesk defaults.
- **Color/gradient**: hand-tuned CSS variables; tools like Coolors/Realtime Colors for
  exploration; mesh-gradient generators for backdrops.

## Reference repos / techniques (learn the technique, ship your own code)
- **Codrops (Tympanus)** — the single best source of WebGL particle/dissolve/transition
  demos with full source.
- **three.js `examples/`** — GPGPU, FBO sims, postprocessing.
- **Bruno Simon / Three.js Journey** — gold standard for GPU-particle + shader skills.
- **shadcn/ui repo**, **R3F examples**, **awwwards/FWA** galleries for art direction.

## Acquisition cheatsheet
- Need docs? → Context7.
- Need a UI component? → shadcn MCP/CLI, or 21st.dev/magic MCP, or hand-build.
- Need to see it? → Preview/Playwright MCP.
- Need a design from Figma? → Figma MCP + figma-use skill.
- Need a capability you don't have? → `ToolSearch` for an MCP, `claude mcp add`, or
  `/plugin` for a skill. If nothing fits, author one with agent-skill-creator.

> This list is enriched over time from the `web-toolkit-research` sweep and the
> learnings log. Verify install commands with Context7 / official docs before relying.
