# 3D / WebGL / Animation Playbook

The award-site stack: **Vite + React + TS · three.js · @react-three/fiber (R3F) ·
@react-three/drei · @react-three/postprocessing · GSAP · zustand · tweakpane**.
Everything below is **version-verified** (three 0.184 / R3F 9.6 / drei 10.7 /
postprocessing 3 / gsap 3.15 / ai 6 / Vite 8). Re-verify with Context7 or
`node_modules/**/*.d.ts` when versions differ — but these are the traps that cost hours.

## Install (exact)
```
npm create vite@latest <name> -- --template react-ts && cd <name> && npm i
npm i three @react-three/fiber @react-three/drei @react-three/postprocessing postprocessing gsap zustand tweakpane
npm i -D @types/three @tweakpane/core   # @tweakpane/core REQUIRED for tweakpane types to resolve
# optional chat/LLM: npm i ai @ai-sdk/anthropic
# carousel gestures: @use-gesture/react (often already transitive via drei); detect-gpu ships transitively via drei
```

## ShaderMaterial GLSL (three 0.184)
- A `ShaderMaterial` (NOT `RawShaderMaterial`) compiles as **`#version 300 es`** and
  three auto-`#define`s `attribute`→`in`, `varying`→`out`, `texture2D`→`texture`,
  `gl_FragColor`→`pc_fragColor`, and auto-injects `position`, `uv`, `normal`,
  `modelViewMatrix`, `projectionMatrix`, `modelMatrix`, `viewMatrix`, `cameraPosition`,
  plus `precision`. → **Write legacy-style GLSL** (`attribute`/`varying`/`texture2D`/
  `gl_FragColor`). Do NOT redeclare the injected built-ins. Name your own attributes
  something else (`aUv`, `aRand`, `aDir`).
- Perspective test in GLSL: `projectionMatrix[2][3] != 0.0` (== `te[11]`: -1 perspective,
  0 ortho) — use it to gate point-size attenuation.
- Raw point materials have **no** size attenuation → `gl_PointSize = uSize * uDpr *
  (uPointScale / -mvPosition.z)` manually. `uDpr = Math.min(viewport.dpr, 2)`.

## GPGPU / FBO particle systems (drei `useFBO`)
- `useFBO(SIZE, SIZE, opts)` with **numeric** width/height → drei's resize layout-effect
  never refires (deps include width/height), so the target survives canvas resize.
- `opts` MUST set `minFilter` AND `magFilter` to `NearestFilter` (drei defaults to
  `LinearFilter`) or texel fetches bleed and the sim corrupts.
- Ping-pong targets: `type: HalfFloatType` (WebGL2 renders these natively; `FloatType`
  needs `EXT_color_buffer_float`). Seed/home **DataTexture**: `FloatType` + `Float32Array`
  (full precision, sampled not rendered).
- **Seed BOTH targets on frame 0** — HalfFloat targets start as NaN that curl noise
  amplifies into exploding particles.
- Clamp delta: `const dt = Math.min(delta, 1/30)` — tab refocus delivers a huge delta
  that detonates the integrator.
- A `<points>` still needs a dummy `position` BufferAttribute (length count*3) even
  though the vertex shader overrides position, or three throws on bounds.

## R3F render ordering (the EffectComposer trap)
- `useFrame(cb, priority)`: a **negative** priority orders your callback first WITHOUT
  taking over the render loop. A **positive** priority disables R3F's auto-render
  (the caller becomes responsible for drawing).
- `@react-three/postprocessing` `<EffectComposer>` registers a `useFrame` at
  `renderPriority` default **1** → it owns the screen render. So GPGPU sim passes that
  only write to off-screen FBOs must run at **priority -1** (first, no conflict).
- EffectComposer forces `NoToneMapping` while mounted → author colors in linear space;
  additive blending + Bloom = the neon glow.
- Conditional passes: `{cond ? <Bloom/> : <></>}` (or `: null`) both typecheck and are
  runtime-safe (composer keeps only `instanceof Effect` children). `key={qualityTier}`
  on `<EffectComposer>` to force clean pass disposal on tier change.

## Resource disposal (real memory leaks)
- JSX-declared materials/geometries are auto-disposed by R3F. **`useMemo`'d three
  objects are NOT** — `DataTexture`, `BufferGeometry`, `ShaderMaterial`, `WebGLRenderTarget`.
- Dispose them in a `useEffect` cleanup. Especially when a component remounts via
  `key={tier}` to rebuild buffers at a new size — old GPU memory orphans otherwise.
- `CanvasTexture`s you generate: `.dispose()` on unmount / regen.

## GSAP 3.15 (all plugins free)
- `SplitText` and `ScrollTrigger` are **free**. Import `import { SplitText } from
  'gsap/SplitText'`, `import { ScrollTrigger } from 'gsap/ScrollTrigger'`,
  `gsap.registerPlugin(SplitText, ScrollTrigger)` (idempotent).
- Wrap timelines in `gsap.context(() => {...})` and `return () => ctx.revert()` for
  React 19 StrictMode double-mount safety; `split.revert()` removes injected wrappers.
- `new SplitText(el, { type:'chars', charsClass:'char', autoSplit:true })` — `autoSplit`
  re-splits on font swap so a late-loading display font doesn't garble char widths.
- Animate an R3F camera by tweening a proxy `Object3D` (or a `{v:0}` object) and copying
  it onto the camera in `useFrame` — don't tween the camera directly across React.
- **Lazy-load GSAP**: it's ~120KB. Put intro logic behind a `lazy()` component so GSAP
  streams off the critical path.

## drei loaders / preloader
- `useProgress()` returns `{ active, progress (0..100!), loaded, total, item, errors }`.
  Divide progress by 100. It's fed only by three's `DefaultLoadingManager` → you need a
  real asset under `<Suspense>` (e.g. `useTexture(importedUrl)`) or `total` stays 0.
- Fire an intro on `active === false && total > 0` (never on `total === 0`).
- Vite assets: `import url from './hero.png'` then `useTexture(url)`. A raw
  `'/src/assets/hero.png'` string 404s in the production build.

## Vercel AI SDK v6 (optional chat/LLM)
- `generateObject({ model, output:'enum', enum: [...] })` — classify into a string union
  with **no zod**. Returns `{ object }`; cast to your union type.
- `createAnthropic({ apiKey, baseURL, headers })`; valid id e.g. `'claude-haiku-4-5'`.
- The provider does NOT auto-add `anthropic-dangerous-direct-browser-access` → a direct
  in-browser call is CORS-blocked. **`VITE_`-prefixed keys are baked into the client
  bundle** → use a serverless proxy in prod; keyless local fallback always works.

## @use-gesture/react (drag/wheel/inertia carousels)
- Bind to the canvas: `useGesture(handlers, { target: gl.domElement, ... })`. With
  `target` set, `useGesture` returns **void** — do NOT spread a `bind()`.
- Wheel `event.preventDefault()` requires `wheel: { eventOptions: { passive: false } }`.
- Drag on touch: `drag: { pointer: { touch: true }, filterTaps: true }` (taps still fire
  mesh `onClick`). Raycast hover/click on the meshes; `e.stopPropagation()` so only the
  front-most reacts.

## Perf tiering (drei)
- `useDetectGPU()` (detect-gpu, ships via drei) **suspends** → mount under `<Suspense>`;
  seeds an initial tier. `<PerformanceMonitor onDecline onIncline flipflops={3}
  onFallback>` corrects over ~2.5s. `<AdaptiveDpr/>` + `<AdaptiveEvents/>`.
- Scale particle/point counts per tier; `key={tier}` to rebuild GPGPU buffers. Sync
  `uDpr` each frame (AdaptiveDpr changes `viewport.dpr` at runtime).
- Reduced-motion: honor it **inside `useFrame`** (snap instead of damp; freeze sim), not
  just in CSS — the WebGL loop ignores the CSS media query.

## tweakpane 4
- Install `@tweakpane/core` (build-only dep of tweakpane → types `addFolder`/`addBinding`
  won't resolve without it). **Dynamic-import** tweakpane on first open so its ~40KB
  never ships in the production bundle.

## Vite 8 = Rolldown (chunking)
- Use `build.rolldownOptions.output.codeSplitting.groups` (`rollupOptions` is a deprecated
  alias; `manualChunks` is function-only and ignored if `codeSplitting` is set). Give
  `three` higher `priority` than the `@react-three/*` groups. `chunkSizeWarningLimit: 800`
  + groups clears the big-chunk warning; `lazy()`-loading the scene makes three async and
  shrinks the entry chunk dramatically.

> See the reference build `hanflux-ai-portfolio` (Vite+R3F+GSAP, GPGPU field + dissolve
> carousel + chat nav) for a complete worked example of every pattern above.
