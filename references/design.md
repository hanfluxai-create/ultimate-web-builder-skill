# Design Direction (anti-AI-slop)

> Always invoke the `frontend-design` skill before writing frontend code. This file is
> the durable distillation of how to make sites that don't look AI-generated.

## The cardinal rule
Commit to ONE bold, specific aesthetic and execute it with precision. Both refined
minimalism and maximalism win — the enemy is timid, generic, evenly-distributed design.

## Banned defaults (the "AI slop" tells)
- **Inter / Roboto / Arial / system-ui** as the display face. Pick a characterful one.
- **Purple-on-white gradients.** Cliché. Pick a real, committed palette.
- Predictable centered hero + 3 feature cards + generic footer with no point of view.
- Evenly distributed, low-contrast color with no dominant + accent relationship.

## Typography
- Pair a **distinctive display font** with a clean body font. Free + characterful:
  Fontshare (Clash Display, Cabinet Grotesk, General Sans, Satoshi, Author), plus
  Google's better picks. Vary across projects — do NOT default to Space Grotesk every time.
- Set `font-synthesis: none`, antialiasing, sensible `letter-spacing` on labels
  (uppercase + tracked), tight tracking on large display.

## Color & atmosphere
- Dominant color + 1–2 sharp accents beats a flat palette. Use CSS variables.
- Build depth, not flat fills: gradient meshes, noise/grain, layered transparencies,
  dramatic shadows, glows, vignettes, subtle grids.
- Dark, near-black backgrounds with neon/bioluminescent accents read as premium for
  tech/immersive brands; warm paper + ink for editorial; etc. — match the brand.

## Motion (high-impact, not scattered)
- One well-orchestrated page-load reveal (staggered) > many random micro-interactions.
- Scroll-triggered reveals, hover states that surprise, a custom cursor where it fits.
- Use GSAP (timelines, SplitText) or Motion; CSS for simple cases.
- ALWAYS honor `prefers-reduced-motion` — including inside JS/WebGL animation loops.

## Composition
- Asymmetry, overlap, diagonal flow, grid-breaking elements, generous negative space OR
  controlled density. Avoid the default symmetric grid unless it's a deliberate choice.

## Match implementation complexity to the vision
Maximalist → elaborate animation/effect code. Minimal/refined → restraint, precise
spacing, typographic detail. Elegance = executing the chosen vision fully.

## Brand/content hygiene
- Keep ALL copy/brand/projects in one editable content config so rebranding is trivial.
- Use on-brand procedural placeholders (canvas gradients, generated textures) when real
  assets aren't supplied — and say so — rather than blocking.
