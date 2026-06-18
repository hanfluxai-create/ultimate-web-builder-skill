# Stack Selection by Site Type

First classify the site, then pick the stack. Defaults below are 2026-current; confirm
versions with Context7. Tailwind v4 + shadcn/ui is the default UI layer for React/Next.

| Site type | Framework | Styling / UI | Data / CMS | Host | Notes |
|---|---|---|---|---|---|
| **Marketing / landing** | Astro (or Next) | Tailwind v4 + shadcn/ui | MDX / Sanity | Vercel / Cloudflare | Astro ships ~0 JS → fastest LCP; add React islands for interactivity |
| **SaaS app + dashboard** | Next.js (App Router) | Tailwind + shadcn/ui + Radix | Postgres + Drizzle/Prisma, tRPC/Server Actions | Vercel | Auth: Auth.js/Clerk; charts: Recharts/visx |
| **E-commerce** | Next.js | Tailwind + shadcn/ui | Shopify Hydrogen / Medusa / Stripe | Vercel | Use platform's headless API; ISR for catalog |
| **Content / blog** | Astro | Tailwind + typography plugin | MDX / Contentlayer / Sanity | Cloudflare / Vercel | Astro content collections; RSS + sitemap |
| **Docs** | Astro Starlight / Nextra / Fumadocs | built-in theme + Tailwind | MDX | Cloudflare / Vercel | Search (Pagefind/Algolia), versioned nav |
| **Personal / portfolio** | Vite+React or Astro | Tailwind or hand-CSS | content config file | Vercel | Where bold design + motion shines |
| **Immersive / WebGL / award** | **Vite + React + TS** | hand-CSS + tokens | content config | Vercel | R3F + drei + postprocessing + GSAP — see `3d-webgl.md` |

## Framework chooser
- **Astro** — content-heavy, marketing, docs, blogs. Minimal JS, island hydration,
  great Lighthouse out of the box.
- **Next.js (App Router)** — apps with auth, server data, dynamic routes, API routes,
  SSR/ISR, e-commerce. The default for "web app".
- **Vite + React** — SPAs, dashboards-without-SSR, and especially **immersive/WebGL**
  experiences where you want full control and no framework overhead. Fastest dev loop.
- **SvelteKit / Nuxt / Remix** — valid if the user prefers that ecosystem; otherwise
  default to the above.

## Always-on layers (most React/Next sites)
- **Tailwind CSS v4** (CSS-first config) + **shadcn/ui** (own the components; add via its
  CLI/MCP) + **Radix** primitives + **lucide-react** icons.
- **Motion** (formerly Framer Motion) for component animation; **GSAP** for timelines/
  scroll/SplitText; **Lenis** for smooth scroll.
- Distinctive type from Fontshare/Google (see `design.md`).

## Hosting chooser
- **Vercel** — Next.js first-class; great DX; preview deploys. Default for React/Next.
- **Cloudflare Pages** — cheapest at scale, fast edge, great for Astro/static.
- **Netlify** — solid all-rounder.

> When the type is ambiguous, ask one clarifying question (type + must-have features),
> then commit. Don't survey every option to the user — recommend and proceed.
