# Workflow & Verification Methodology

## When to fan out (multi-agent workflow) vs build directly
Heavy multi-agent workflows are powerful but cost real wall-clock. Choose deliberately.

**Build directly (most of the time):**
- Known stack, well-trodden patterns (Next/Astro/Vite + Tailwind + shadcn).
- You can verify the few risky APIs yourself with Context7 / `node_modules`.
- Anything a single focused pass can do correctly.

**Fan out (Workflow tool) only when:**
- **Genuinely uncertain, version-bumped, API-heavy code** — e.g. custom GLSL/shaders,
  GPGPU, a library whose API changed and you'd otherwise guess. One *research → verify*
  pipeline (per technique) pays for itself by eliminating hallucinated APIs.
- **Large parallel surface** — auditing/ migrating many files, or a broad comprehensive
  review where independent perspectives catch what one pass misses.
- The user explicitly asked for exhaustive/comprehensive treatment.

**Lessons banked (don't repeat the mistakes):**
- A research workflow that *writes verified code straight to disk* is gold (it returned
  a working GPGPU field). Prefer schemas that return drop-in code, not prose.
- A 6-dimension adversarial review found ~40 real issues but took ~25 min — worth it for
  a flagship, overkill for a small site. **Scale the review to the artifact.** For small
  builds, a single targeted self-review pass is enough.
- Keep verifier agents reading the *actual installed sources*; when Context7 is
  unavailable headless, reading `node_modules/**/*.d.ts` is stronger than any doc.
- Parallel research = wall-clock of the slowest agent. Batch independent topics.

## Verification recipes (do these, don't skip)
1. **Typecheck + build** after each slice: `npm run build` (it runs `tsc -b` first).
2. **Runtime, headless** via the preview MCP:
   - `preview_start` (uses `.claude/launch.json`); wait a few seconds.
   - `preview_console_logs level:"error"` → must be empty.
   - `preview_eval` to read DOM/store state and prove behavior (e.g. nav switches
     section, a feature mutates state). React state is async — `await` a tick between a
     simulated click and the read.
   - `preview_resize` for responsive/dark-mode checks.
3. **Visual judgment** is the human's (or a Haiku screenshot pass). State plainly what
   you verified programmatically and what still needs eyes. Never assert "looks great"
   from code alone.

## Efficiency rules (this is the difference between fast and slow)
- Decide the stack and aesthetic ONCE, up front; don't re-litigate mid-build.
- Touch shared files (config, store, design tokens) once — batch their changes before
  fanning into feature files, so you don't churn them repeatedly.
- Spend saved time on *visible* polish (states, motion, responsive, real copy), which is
  what makes a site read as finished. Under-detailed output is the failure mode to avoid.
- Run independent tool calls in parallel in a single message.
- Commit after each meaningful slice with a descriptive message.
