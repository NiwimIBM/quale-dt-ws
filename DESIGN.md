# DESIGN.md — "Lumen" Prototype Design System

> A light, Apple-inspired design system for rapid prototyping.
> Zero dependencies. One CSS block. Feels premium on first load.

**For AI agents / builders:** Treat this file as the source of truth. Use the tokens below. Never hard-code colors, radii, shadows or durations. Copy the **Starter CSS** (§10) into every prototype, then build with the classes and patterns described here.

---

## 1. Principles

1. **Content first, chrome last.** Generous whitespace, few borders, one accent color. UI recedes; content leads.
2. **Depth through light, not lines.** Separate layers with soft shadows, translucency and blur, not hard 1px borders.
3. **Motion has physics.** Everything eases out like it has mass. Nothing linear, nothing abrupt, nothing over 600ms for UI.
4. **One hero moment per screen.** Each view gets exactly one expressive element (big headline, gradient glow, animated reveal). Everything else stays calm.
5. **Light to ship.** System fonts, pure CSS, ~5 KB of styles, no animation library. JS is only used for scroll reveals (≈10 lines).

---

## 2. Color

A neutral, slightly warm grayscale plus one vivid accent. Light mode is the default; dark mode switches automatically.

### Tokens

| Token | Light | Dark | Use |
|---|---|---|---|
| `--bg` | `#FBFBFD` | `#000000` | Page background |
| `--bg-elevated` | `#FFFFFF` | `#1C1C1E` | Cards, sheets |
| `--bg-subtle` | `#F5F5F7` | `#111113` | Alternating sections, inputs |
| `--fill` | `rgba(120,120,128,.12)` | `rgba(120,120,128,.24)` | Secondary buttons, chips |
| `--text` | `#1D1D1F` | `#F5F5F7` | Primary text |
| `--text-2` | `#6E6E73` | `#A1A1A6` | Secondary text |
| `--text-3` | `#AEAEB2` | `#636366` | Placeholder, disabled |
| `--separator` | `rgba(0,0,0,.08)` | `rgba(255,255,255,.1)` | Hairlines (use sparingly) |
| `--accent` | `#0071E3` | `#2997FF` | Primary actions, links, focus |
| `--accent-hover` | `#0077ED` | `#47A6FF` | Hover |
| `--success` | `#30D158` | `#30D158` | Status |
| `--warning` | `#FF9F0A` | `#FF9F0A` | Status |
| `--danger` | `#FF3B30` | `#FF453A` | Destructive |

### Hero gradient (the "glow")
Use once per page, behind a hero or a feature card:
```css
--glow: radial-gradient(60% 60% at 50% 0%, rgba(41,151,255,.35), transparent 70%),
        radial-gradient(40% 50% at 85% 20%, rgba(191,90,242,.25), transparent 70%),
        radial-gradient(40% 50% at 15% 30%, rgba(255,55,95,.18), transparent 70%);
```

**Rules**
- Only **one** accent color per prototype. If the client has a brand color, swap `--accent` and nothing else.
- Never put pure black text on pure white; use `--text` on `--bg`.
- Status colors only for status, never for decoration.

---

## 3. Typography

Uses the platform's system font, which is SF Pro on Apple devices. No web-font download.

```css
--font: -apple-system, BlinkMacSystemFont, "SF Pro Text", "Inter", "Segoe UI", Roboto, system-ui, sans-serif;
--font-display: -apple-system, BlinkMacSystemFont, "SF Pro Display", "Inter", system-ui, sans-serif;
--font-mono: ui-monospace, "SF Mono", "JetBrains Mono", Menlo, monospace;
```

| Style | Size | Weight | Line height | Tracking | Use |
|---|---|---|---|---|---|
| `display` | `clamp(48px, 8vw, 96px)` | 700 | 1.02 | -0.035em | Hero headline (one per page) |
| `title-1` | `clamp(32px, 4.5vw, 56px)` | 700 | 1.08 | -0.025em | Section headlines |
| `title-2` | `28px` | 600 | 1.15 | -0.02em | Card headlines |
| `title-3` | `21px` | 600 | 1.25 | -0.01em | Sub-sections |
| `body-lg` | `19px` | 400 | 1.5 | -0.005em | Intro / lead paragraphs |
| `body` | `17px` | 400 | 1.5 | 0 | Default text |
| `callout` | `15px` | 400 | 1.45 | 0 | UI text, buttons |
| `caption` | `13px` | 500 | 1.35 | 0.01em | Labels, metadata |
| `eyebrow` | `13px` | 600 | 1.2 | 0.08em, UPPERCASE | Kicker above headlines, in `--accent` |

**Rules**
- Big headlines are tight (negative tracking); small text is loose.
- Max line length for body: `65ch`.
- Optional "gradient headline": `.text-gradient` (see §10), for the hero only.
- Use `text-wrap: balance` on headlines and `text-wrap: pretty` on paragraphs.

---

## 4. Spacing & Layout

4-point base scale:

`--s-1: 4px` · `--s-2: 8px` · `--s-3: 12px` · `--s-4: 16px` · `--s-5: 24px` · `--s-6: 32px` · `--s-7: 48px` · `--s-8: 64px` · `--s-9: 96px` · `--s-10: 140px`

- **Container:** `max-width: 1120px`, side padding `clamp(20px, 5vw, 40px)`.
- **Narrow container** (text-heavy): `max-width: 720px`.
- **Section rhythm:** vertical padding `clamp(80px, 12vw, 140px)`. Air is the luxury.
- **Grid:** CSS grid, `gap: var(--s-5)`. Feature grids use `repeat(auto-fit, minmax(280px, 1fr))`.
- **Bento grid:** for feature overviews, a 6-column grid with cards spanning 2, 3, 4 or 6 columns and `grid-auto-rows: 260px`.

---

## 5. Shape, Depth & Materials

### Radii
`--r-sm: 10px` · `--r-md: 14px` · `--r-lg: 22px` · `--r-xl: 32px` · `--r-full: 999px`

- Buttons and chips: `--r-full` (pill).
- Inputs: `--r-md`.
- Cards: `--r-lg`. Hero and media cards: `--r-xl`.
- Nested radius rule: `inner = outer - padding`.

### Shadows (soft, layered, low-contrast)
```css
--shadow-1: 0 1px 2px rgba(0,0,0,.04), 0 1px 1px rgba(0,0,0,.03);
--shadow-2: 0 2px 8px rgba(0,0,0,.04), 0 8px 24px rgba(0,0,0,.06);
--shadow-3: 0 4px 12px rgba(0,0,0,.05), 0 24px 60px rgba(0,0,0,.12);
```
In dark mode, shadows mostly vanish. Use `--bg-elevated` plus a 1px inner highlight (`inset 0 1px 0 rgba(255,255,255,.06)`) instead.

### Glass material
For nav bars, floating toolbars, modals and overlays over imagery:
```css
background: color-mix(in srgb, var(--bg-elevated) 72%, transparent);
backdrop-filter: saturate(180%) blur(20px);
border: 1px solid var(--separator);
```

---

## 6. Motion

Motion is the "experience" layer. It should feel physical, quick and quiet.

### Easing
```css
--ease-out:    cubic-bezier(0.16, 1, 0.3, 1);     /* default: expo-out, "settles" */
--ease-in-out: cubic-bezier(0.65, 0, 0.35, 1);    /* state swaps, crossfades */
--ease-spring: linear(0, 0.006, 0.025 2.8%, 0.101 6.1%, 0.539 18.9%, 0.721 25.3%,
               0.849 31.5%, 0.937 38.1%, 0.968 41.8%, 0.991 45.7%, 1.006 50.1%,
               1.015 55%, 1.017 63.9%, 1.001 85.9%, 1);  /* gentle overshoot */
```
`--ease-spring` uses CSS `linear()`. Older browsers fall back to `--ease-out` automatically (see §10).

### Durations
| Token | Value | Use |
|---|---|---|
| `--dur-1` | `120ms` | Press feedback, color changes |
| `--dur-2` | `240ms` | Hover, toggles, small UI |
| `--dur-3` | `420ms` | Cards, sheets, modals |
| `--dur-4` | `800ms` | Scroll reveals, hero entrances |

### Signature animations

| Name | Class | What it does |
|---|---|---|
| **Reveal** | `.reveal` | Fades up 24px and un-blurs (8px → 0) when scrolled into view |
| **Stagger** | `.stagger` | Children reveal in sequence, 70ms apart |
| **Hero entrance** | `.hero-in` | Headline scales from 0.96 and un-blurs on load |
| **Lift** | `.lift` | Card rises 4px with a deeper shadow on hover |
| **Press** | buttons | Scale to 0.97 on `:active` with the spring easing |
| **Glow drift** | `.glow` | Hero gradient slowly breathes (12s loop) |
| **Shimmer** | `.skeleton` | Loading placeholder sweep |
| **Scroll scale** | `.scroll-zoom` | Media scales from 0.9 → 1 as it scrolls in (CSS scroll-driven, progressive enhancement) |
| **Page transitions** | automatic | Crossfades between pages via View Transitions API, where supported |

### Motion rules
- Animate **only** `transform`, `opacity` and `filter`. Never animate `width`, `height`, `top` or `left`.
- Enter = `--ease-out`. Exit = faster (≈ 60% of the enter duration).
- One reveal per element, once. Don't re-animate on scroll back up.
- `prefers-reduced-motion: reduce` turns every animation into an instant fade. This is built into the Starter CSS; don't remove it.

---

## 7. Components

### Buttons
| Variant | Class | Look |
|---|---|---|
| Primary | `.btn` | Pill, `--accent` bg, white text, 44px tall |
| Secondary | `.btn.btn-secondary` | Pill, `--fill` bg, `--text` |
| Ghost | `.btn.btn-ghost` | Text-only in `--accent`, with arrow `→` that nudges 3px right on hover |
| Large | `.btn-lg` | 52px tall, 17px text |

Min touch target: 44 × 44px. Focus: 3px `--accent` ring at 40% opacity, offset 2px.

### Card
`.card`: `--bg-elevated`, `--r-lg`, `--shadow-2`, padding `--s-6`. Add `.lift` for interactive cards. Media inside cards bleeds to the edge with the same top radius.

### Navigation bar
`.nav`: sticky, 52px tall, glass material, logo left, links center/right in `callout`, one primary `.btn` on the right. Hairline bottom border appears only after scrolling (`.nav.scrolled`).

### Inputs
`.input`: 44px tall, `--bg-subtle` fill, no border, `--r-md`. On focus: `--bg-elevated`, accent ring. Labels in `caption` above the field.

### Chip / Badge
`.chip`: pill, `--fill` bg, `caption` text, 28px tall. Status variant uses the status color at 15% opacity as background and full color as text.

### Segmented control
`.segmented`: pill container in `--fill`; the active segment is an `--bg-elevated` pill with `--shadow-1` that slides between options (`transition: transform var(--dur-3) var(--ease-spring)`).

### Sheet / Modal
Centered on desktop, bottom sheet on mobile. Glass backdrop (`rgba(0,0,0,.3)` + 8px blur). Panel enters with `translateY(16px) scale(.98)` → `0 / 1` over `--dur-3`.

### Toast
Bottom-center glass pill, slides up 12px and fades in. Auto-dismisses after 3s.

---

## 8. Page patterns

- **Hero:** eyebrow → display headline (≤ 8 words, optional `.text-gradient`) → `body-lg` subline in `--text-2` (≤ 2 lines) → primary + ghost button. `.glow` behind it. `.hero-in` on load.
- **Feature section:** centered `title-1` + one-line lead, then a bento or 3-column card grid with `.stagger`.
- **Showcase:** large rounded media (`--r-xl`) with `.scroll-zoom`.
- **Stat row:** 3–4 large numbers in `title-1`, labels in `caption` / `--text-2`.
- **CTA band:** `--bg-subtle` section, centered headline + one button.
- **Footer:** `caption` size, `--text-2`, hairline on top, lots of bottom padding.

---

## 9. Accessibility (non-negotiable, still light)

- Text contrast ≥ 4.5:1 (all `--text` / `--text-2` pairs pass on their backgrounds).
- Visible focus ring on every interactive element (`:focus-visible`).
- Reduced motion is respected globally.
- Don't use color as the only signal; pair status colors with an icon or label.

---

## 10. Starter CSS (copy into every prototype)

```css
/* ===== Lumen — tokens ===== */
:root {
  color-scheme: light dark;
  --bg:#FBFBFD; --bg-elevated:#FFFFFF; --bg-subtle:#F5F5F7; --fill:rgba(120,120,128,.12);
  --text:#1D1D1F; --text-2:#6E6E73; --text-3:#AEAEB2; --separator:rgba(0,0,0,.08);
  --accent:#0071E3; --accent-hover:#0077ED;
  --success:#30D158; --warning:#FF9F0A; --danger:#FF3B30;

  --font:-apple-system,BlinkMacSystemFont,"SF Pro Text","Inter","Segoe UI",Roboto,system-ui,sans-serif;
  --font-display:-apple-system,BlinkMacSystemFont,"SF Pro Display","Inter",system-ui,sans-serif;
  --font-mono:ui-monospace,"SF Mono","JetBrains Mono",Menlo,monospace;

  --s-1:4px; --s-2:8px; --s-3:12px; --s-4:16px; --s-5:24px; --s-6:32px; --s-7:48px; --s-8:64px; --s-9:96px; --s-10:140px;
  --r-sm:10px; --r-md:14px; --r-lg:22px; --r-xl:32px; --r-full:999px;

  --shadow-1:0 1px 2px rgba(0,0,0,.04),0 1px 1px rgba(0,0,0,.03);
  --shadow-2:0 2px 8px rgba(0,0,0,.04),0 8px 24px rgba(0,0,0,.06);
  --shadow-3:0 4px 12px rgba(0,0,0,.05),0 24px 60px rgba(0,0,0,.12);

  --ease-out:cubic-bezier(.16,1,.3,1);
  --ease-in-out:cubic-bezier(.65,0,.35,1);
  --ease-spring:var(--ease-out);
  --dur-1:120ms; --dur-2:240ms; --dur-3:420ms; --dur-4:800ms;

  --glow:radial-gradient(60% 60% at 50% 0%,rgba(41,151,255,.35),transparent 70%),
         radial-gradient(40% 50% at 85% 20%,rgba(191,90,242,.25),transparent 70%),
         radial-gradient(40% 50% at 15% 30%,rgba(255,55,95,.18),transparent 70%);
}
@supports (transition-timing-function: linear(0, 1)) {
  :root { --ease-spring:linear(0,.006,.025 2.8%,.101 6.1%,.539 18.9%,.721 25.3%,.849 31.5%,
          .937 38.1%,.968 41.8%,.991 45.7%,1.006 50.1%,1.015 55%,1.017 63.9%,1.001 85.9%,1); }
}
@media (prefers-color-scheme: dark) {
  :root {
    --bg:#000; --bg-elevated:#1C1C1E; --bg-subtle:#111113; --fill:rgba(120,120,128,.24);
    --text:#F5F5F7; --text-2:#A1A1A6; --text-3:#636366; --separator:rgba(255,255,255,.1);
    --accent:#2997FF; --accent-hover:#47A6FF; --danger:#FF453A;
    --shadow-1:inset 0 1px 0 rgba(255,255,255,.06);
    --shadow-2:inset 0 1px 0 rgba(255,255,255,.06),0 8px 24px rgba(0,0,0,.4);
    --shadow-3:inset 0 1px 0 rgba(255,255,255,.08),0 24px 60px rgba(0,0,0,.6);
  }
}

/* ===== Base ===== */
*,*::before,*::after { box-sizing:border-box; margin:0; }
html { -webkit-font-smoothing:antialiased; text-rendering:optimizeLegibility; scroll-behavior:smooth; }
body { font:17px/1.5 var(--font); color:var(--text); background:var(--bg); }
img,video { display:block; max-width:100%; }
a { color:var(--accent); text-decoration:none; }
:focus-visible { outline:3px solid color-mix(in srgb,var(--accent) 40%,transparent); outline-offset:2px; border-radius:var(--r-sm); }
::selection { background:color-mix(in srgb,var(--accent) 25%,transparent); }

/* ===== Type ===== */
.display,.title-1,.title-2,.title-3 { font-family:var(--font-display); text-wrap:balance; }
.display { font-size:clamp(48px,8vw,96px); font-weight:700; line-height:1.02; letter-spacing:-.035em; }
.title-1 { font-size:clamp(32px,4.5vw,56px); font-weight:700; line-height:1.08; letter-spacing:-.025em; }
.title-2 { font-size:28px; font-weight:600; line-height:1.15; letter-spacing:-.02em; }
.title-3 { font-size:21px; font-weight:600; line-height:1.25; letter-spacing:-.01em; }
.body-lg { font-size:19px; letter-spacing:-.005em; color:var(--text-2); text-wrap:pretty; }
.callout { font-size:15px; }
.caption { font-size:13px; font-weight:500; letter-spacing:.01em; color:var(--text-2); }
.eyebrow { font-size:13px; font-weight:600; letter-spacing:.08em; text-transform:uppercase; color:var(--accent); }
.muted { color:var(--text-2); }
.text-gradient { background:linear-gradient(135deg,var(--text) 30%,var(--accent) 70%,#BF5AF2);
  -webkit-background-clip:text; background-clip:text; color:transparent; }

/* ===== Layout ===== */
.container { max-width:1120px; margin-inline:auto; padding-inline:clamp(20px,5vw,40px); }
.narrow { max-width:720px; }
.section { padding-block:clamp(80px,12vw,140px); }
.section-subtle { background:var(--bg-subtle); }
.stack > * + * { margin-top:var(--s-4); }
.center { text-align:center; margin-inline:auto; }
.grid { display:grid; gap:var(--s-5); grid-template-columns:repeat(auto-fit,minmax(280px,1fr)); }
.bento { display:grid; gap:var(--s-4); grid-template-columns:repeat(6,1fr); grid-auto-rows:260px; }
.span-2{grid-column:span 2} .span-3{grid-column:span 3} .span-4{grid-column:span 4} .span-6{grid-column:span 6} .tall{grid-row:span 2}
@media (max-width:760px){ .bento{grid-template-columns:1fr} .bento>*{grid-column:auto!important} }

/* ===== Components ===== */
.btn { display:inline-flex; align-items:center; justify-content:center; gap:var(--s-2);
  height:44px; padding:0 22px; border:0; border-radius:var(--r-full); cursor:pointer;
  font:500 15px var(--font); color:#fff; background:var(--accent);
  transition:background var(--dur-2) var(--ease-out),transform var(--dur-2) var(--ease-spring),box-shadow var(--dur-2); }
.btn:hover { background:var(--accent-hover); box-shadow:0 6px 20px color-mix(in srgb,var(--accent) 35%,transparent); }
.btn:active { transform:scale(.97); transition-duration:var(--dur-1); }
.btn-lg { height:52px; padding:0 28px; font-size:17px; }
.btn-secondary { background:var(--fill); color:var(--text); }
.btn-secondary:hover { background:color-mix(in srgb,var(--fill),var(--text) 6%); box-shadow:none; }
.btn-ghost { background:none; color:var(--accent); padding:0 8px; }
.btn-ghost:hover { background:none; box-shadow:none; }
.btn-ghost::after { content:"→"; transition:transform var(--dur-2) var(--ease-spring); }
.btn-ghost:hover::after { transform:translateX(3px); }

.card { background:var(--bg-elevated); border-radius:var(--r-lg); box-shadow:var(--shadow-2); padding:var(--s-6); overflow:hidden; }
.lift { transition:transform var(--dur-3) var(--ease-out),box-shadow var(--dur-3) var(--ease-out); }
.lift:hover { transform:translateY(-4px); box-shadow:var(--shadow-3); }

.glass { background:color-mix(in srgb,var(--bg-elevated) 72%,transparent);
  -webkit-backdrop-filter:saturate(180%) blur(20px); backdrop-filter:saturate(180%) blur(20px); border:1px solid var(--separator); }
.nav { position:sticky; top:0; z-index:50; height:52px; display:flex; align-items:center;
  border-width:0 0 1px; border-color:transparent; transition:border-color var(--dur-2); }
.nav.scrolled { border-color:var(--separator); }

.input { width:100%; height:44px; padding:0 var(--s-4); border:0; border-radius:var(--r-md);
  font:15px var(--font); color:var(--text); background:var(--bg-subtle);
  transition:background var(--dur-2),box-shadow var(--dur-2); }
.input::placeholder { color:var(--text-3); }
.input:focus { outline:0; background:var(--bg-elevated); box-shadow:0 0 0 3px color-mix(in srgb,var(--accent) 40%,transparent); }

.chip { display:inline-flex; align-items:center; gap:6px; height:28px; padding:0 12px; border-radius:var(--r-full);
  background:var(--fill); font-size:13px; font-weight:500; }

.skeleton { border-radius:var(--r-md);
  background:linear-gradient(90deg,var(--fill) 25%,color-mix(in srgb,var(--fill),#fff 30%) 50%,var(--fill) 75%) 0 0/200% 100%;
  animation:shimmer 1.4s linear infinite; }

/* ===== Motion ===== */
.glow { position:relative; isolation:isolate; }
.glow::before { content:""; position:absolute; inset:-20% -10% auto; height:120%; z-index:-1;
  background:var(--glow); filter:blur(40px); animation:drift 12s var(--ease-in-out) infinite alternate; pointer-events:none; }

.hero-in { animation:heroIn 1.1s var(--ease-out) both; }
.hero-in:nth-child(2){animation-delay:.08s} .hero-in:nth-child(3){animation-delay:.16s} .hero-in:nth-child(4){animation-delay:.24s}

.reveal,.stagger > * { opacity:0; transform:translateY(24px); filter:blur(8px);
  transition:opacity var(--dur-4) var(--ease-out),transform var(--dur-4) var(--ease-out),filter var(--dur-4) var(--ease-out); }
.reveal.in,.stagger.in > * { opacity:1; transform:none; filter:none; }
.stagger.in > *:nth-child(2){transition-delay:70ms} .stagger.in > *:nth-child(3){transition-delay:140ms}
.stagger.in > *:nth-child(4){transition-delay:210ms} .stagger.in > *:nth-child(5){transition-delay:280ms}
.stagger.in > *:nth-child(6){transition-delay:350ms}

@supports (animation-timeline: view()) {
  .scroll-zoom { animation:zoomIn linear both; animation-timeline:view(); animation-range:entry 0% cover 40%; }
}

@keyframes heroIn { from { opacity:0; transform:scale(.96) translateY(12px); filter:blur(12px); } }
@keyframes drift  { to { transform:translate3d(2%,3%,0) scale(1.08) rotate(3deg); } }
@keyframes shimmer{ to { background-position:-200% 0; } }
@keyframes zoomIn { from { transform:scale(.9); opacity:.4; border-radius:var(--r-xl); } }

@view-transition { navigation:auto; }
::view-transition-old(root),::view-transition-new(root) { animation-duration:var(--dur-3); animation-timing-function:var(--ease-out); }

@media (prefers-reduced-motion: reduce) {
  *,*::before,*::after { animation-duration:1ms!important; animation-iteration-count:1!important;
    transition-duration:1ms!important; scroll-behavior:auto!important; }
  .reveal,.stagger > * { opacity:1; transform:none; filter:none; }
}
```

### Starter JS (scroll reveals + nav state, ~10 lines)
```html
<script>
  const io = new IntersectionObserver((entries) => entries.forEach(e => {
    if (e.isIntersecting) { e.target.classList.add('in'); io.unobserve(e.target); }
  }), { threshold: 0.15, rootMargin: '0px 0px -40px 0px' });
  document.querySelectorAll('.reveal, .stagger').forEach(el => io.observe(el));

  const nav = document.querySelector('.nav');
  addEventListener('scroll', () => nav?.classList.toggle('scrolled', scrollY > 8), { passive: true });
</script>
```

---

## 11. Skeleton page (reference)

```html
<nav class="nav glass"><div class="container" style="display:flex;justify-content:space-between;align-items:center;width:100%">
  <strong>Product</strong><a class="btn" href="#">Get started</a></div></nav>

<header class="section glow center container narrow">
  <p class="eyebrow hero-in">New</p>
  <h1 class="display hero-in"><span class="text-gradient">Think faster.</span></h1>
  <p class="body-lg hero-in" style="margin-top:var(--s-5)">One sentence that explains the value, calmly.</p>
  <div class="hero-in" style="margin-top:var(--s-6);display:flex;gap:var(--s-3);justify-content:center">
    <a class="btn btn-lg" href="#">Try it</a><a class="btn btn-ghost btn-lg" href="#">Learn more</a></div>
</header>

<section class="section container">
  <h2 class="title-1 center reveal">Everything in one place.</h2>
  <div class="bento stagger" style="margin-top:var(--s-8)">
    <div class="card lift span-4 tall">…</div><div class="card lift span-2">…</div>
    <div class="card lift span-2">…</div><div class="card lift span-3">…</div><div class="card lift span-3">…</div>
  </div>
</section>
```

---

## 12. Do / Don't (for agents)

**Do**
- Use tokens for every color, radius, shadow, spacing and duration.
- Keep each screen to one accent, one hero moment and plenty of whitespace.
- Add `.reveal` to section headlines and `.stagger` to grids. That's 90% of the "wow".
- Use real-looking content. Placeholder text kills the premium feel.

**Don't**
- Add UI frameworks, icon fonts or animation libraries. (Use inline SVG icons, 1.5px stroke, rounded caps, if needed.)
- Use borders to separate cards. Use shadow and spacing.
- Stack effects (glow + gradient text + glass + zoom) on the same element.
- Use emojis as icons, drop shadows on text, or more than two font weights per view.
- Copy Apple's logo, product imagery or exact marketing copy. The *feel* is the reference, not the brand.