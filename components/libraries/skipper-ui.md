# Skipper UI Verification Record (`skipper-ui.com` vs `skiper-ui.com`)

> [!WARNING]
> **Requested Domain Inaccessible:** Direct verification of `https://skipper-ui.com` (spelled with a double `p`) failed DNS resolution (`nodename nor servname provided, or not known`) on `2026-12-26`. Do not cite `skipper-ui.com` as an active registry or fabricate install commands for that domain.

## 1. Requested Target: `https://skipper-ui.com`
- **Status:** **Inaccessible / Unverified** (DNS lookup failed `2026-12-26`).
- **Action for AI Agents:** Never assume `skipper-ui.com` resolves, never invent package names or component lists under that URL, and notify users of the DNS failure if explicitly asked to pull from `skipper-ui.com`.

---

## 2. Verified Live Match: Skiper UI (`https://skiper-ui.com`)

Direct web and HTTP inspection confirms that the live registry matching *"un-common components, creative interactions, and niche animation patterns"* is **`https://skiper-ui.com`** (spelled with a **single `p`**, created by `gxuri`), returning **HTTP 200** on `2026-12-26`.

### Verified Profile (`skiper-ui.com`)
- **Purpose:** Specialized collection of **106+ uncommon single-file components**, micro-interactions, scroll effects, and experimental showcase patterns built for `shadcn/ui`.
- **Observed Component Examples:** Dynamic island *(Free)*, Image reveal, Hover members, Things drag and scroll, Devouring details sign-in, Vercel tooltip, Aave token swap, Image cursor trail *(Premium tier)*.
- **Tech Stack:** Next.js, Tailwind CSS, `Motion` (`motion.dev`), `GSAP`, `Lucide` icons, and `shadcn` CLI (`npx shadcn add @skiper-ui/<component>`).
- **Pricing & Licensing Model:** **Freemium / Mixed Commercial**—includes free components alongside paid **Pro** (`$129` one-time) and **Exclusive** (`$549` one-time) commercial tiers. Not purely MIT open source across the entire catalog.

### Appropriate Use Cases & Caution
- **Use when:** A React/Next.js project explicitly needs an uncommon micro-interaction or experimental showcase pattern from `skiper-ui.com`'s **free** tier (or the team holds a commercial Pro license) and you verify the exact component's license and dependencies (`Motion` vs `GSAP`).
- **Do NOT use when:**
  - Strict MIT/Apache-only open-source licensing is required without reviewing individual component license tiers.
  - Adding heavy `GSAP` + `Motion` overlap to simple product UI where native CSS transitions or existing `Motion` primitives suffice.
  - A standard accessible dialog, table, or form control is needed (use `Radix` / `Base UI` / `Watermelon UI`).
