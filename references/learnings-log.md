# Learnings Log

Append a dated entry every session. Keep entries terse and reusable: what you tried,
what worked, what bit you, and the fix. Newest at the top. This is why the skill
compounds — read it before building, add to it after.

---

## 2026-06-19 — Hanflux AI immersive WebGL portfolio (Vite+R3F+GSAP)

**Built:** dark "DEEP SIGNAL" award-style site — GPGPU particle backdrop, particle-
dissolve 3D carousel, keyless AI-chat navigator, GSAP intro, perf tiering. Shipped to
GitHub (`hanfluxai-create/hanflux-ai-portfolio`) + Vercel (`hydra-portfolio-flax.vercel.app`).

**Process learnings:**
- ⚠️ **Efficiency feedback from user:** heavy sequential research+review workflows took
  ~20–25 min EACH for a result judged under-detailed. Fix → match effort to risk: one
  focused research-verify only for the hard shaders; build the rest directly; spend the
  saved time on *visible polish*. See `workflow.md`.
- Research workflows that **write verified code straight to disk** + return drop-in
  snippets are the highest-leverage use — they eliminated hallucinated three/R3F APIs.
- When Context7 was unavailable headless, agents verifying against **installed
  `node_modules/**/*.d.ts`** was *stronger* than docs and caught real defects
  (unused-import build breaks under `noUnusedLocals`, inverted facts, etc.).
- Build in an **isolated git repo** — the working dir was tracked by a stray parent repo
  at `$HOME/.git`; `git init` inside the project kept commits clean.
- Verified behavior headlessly with preview `console_logs` + `preview_eval` (read DOM/
  store, simulate clicks with a tick wait) — confirmed routing/keyboard nav without
  screenshots. Visual judgment handed to the user.

**Verified API gotchas (now in `3d-webgl.md`):** three 0.184 ShaderMaterial = `#version
300 es` auto-defines (write legacy GLSL); drei `useFBO` numeric size + NearestFilter;
HalfFloat targets need frame-0 seeding; R3F negative `useFrame` priority for off-screen
passes vs EffectComposer's priority-1; gsap SplitText/ScrollTrigger free + import paths;
`useProgress` is 0..100 and needs a real Suspense asset; Vite-import assets (no `/src`
strings); ai v6 `generateObject` enum mode + client key exposure; `@use-gesture` with
`target` returns void + wheel `passive:false`; tweakpane needs `@tweakpane/core` for
types; Vite 8 Rolldown `codeSplitting.groups`; dispose `useMemo`'d three objects manually.

**Perf wins that mattered:** lazy-load GSAP (`lazy()` intro controller) + dynamic-import
tweakpane → entry chunk **288KB → 18KB**. Code-split three/postprocessing via Rolldown
groups → cleared the 1.3MB warning. Tier-scale particle density via detect-gpu +
PerformanceMonitor; `key={tier}` remount to resize GPGPU buffers.

**A11y that's easy to forget:** honor `prefers-reduced-motion` *inside* `useFrame`
(snap, freeze sim) — CSS media query doesn't reach WebGL; arrow-key carousel nav; focus
the detail-panel close button on open; skip link; WCAG-AA text contrast (raised faint
ink to ~5.2:1); guard the custom-cursor rAF loop off touch devices.

**Deploy:** `npx vercel deploy --prod --yes --scope <team> --token=...` (non-interactive
needs `--scope`); gitignore `.vercel`; never commit `.env`.

---

<!-- Add new dated entries above this line. -->
