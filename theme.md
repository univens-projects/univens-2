# Univens — Experience System Design

> **How to use this doc:** Read it cover-to-cover before making any changes. It defines the architecture, design language, and decision history of the Univens Experience System. This is NOT a homepage spec — it is the system from which all Univens pages (Home, About, Services, Work, Insights, Contact) will eventually be composed. Every principle here should be evaluated against: *"Would every page inherit this behavior?"* If yes, it's a system decision. If no, it's a page decision and does not belong here.

---

## 1. Project Identity

**Univens** is an accountable execution partner for growing businesses. The Univens Experience System defines how the brand communicates, behaves, and feels — independent of any specific page. This document codifies the visual, motion, interaction, typography, color, layout, host, cursor, scroll, and information philosophy that every Univens page will inherit.

**Foundation Files (SOURCE OF TRUTH):**
- `FOUNDATION_CONTEXT.md` — Brand philosophy, visitor intent model, positioning
- `DESIGN_TOKENS.md` — Frozen token system (colors, type, space, motion)
- `TYPOGRAPHY_SYSTEM.md` — Frozen typography architecture
- `HOMEPAGE_EXPERIENCE.md` — Homepage scene-by-scene specification

### Core principles
- **Visitor Intent First** — Visitors arrive with intent (solution-aware or problem-aware). The experience MUST respect and confirm that intent before expanding perception. See `FOUNDATION_CONTEXT.md` §2.
- **Absorption Model** — Typography occupies ≤30% of canvas; motion and whitespace carry the emotional weight. The visitor absorbs, not reads. See `TYPOGRAPHY_SYSTEM.md` §1.
- **System-first** — Every behavior must be evaluable against: *"Should every page inherit this?"* If no, it belongs in page-level composition, not the system.
- **Premium minimal** — Bone-white surface (`#FBFBFA`), deep black content (`#1A1C1E`), generous whitespace, dramatic typography contrast (Manrope headings vs IBM Plex Mono labels)
- **Scroll-driven narrative** — Stage stays fixed; opacity (smoothstep easing) and `.reveal` class handle transitions
- **Cinematic presentation** — Film grain noise (0.04 opacity), mechanical cursor with spring physics, host intelligence FSM in bottom-right
- **Deterministic design** — Every token is drawn from the frozen token system (`DESIGN_TOKENS.md`). No arbitrary values. 8pt modular rhythm.

---

## 1a. Project Context & History

### Origin
The project started as a standard landing page for Univens. The original layout was inspired by conventional agency websites. The user rejected this direction.

### The Charlie Osborne detour
The user initially referenced the Charlie Osborne website as a structural inspiration (fixed-stage scroll with opacity transitions). We built the first version using that pattern. The copy was rewritten in Univens' own CEO voice. The user later moved away from the Charlie Osborne layout, keeping only the fixed-stage scroll mechanic.

### V2.0 → V6.0 → v1.2 evolution
The site went through a fundamental restructuring:
- **V2.0**: 10 viewports with CSS-based text reveal system (abandoned)
- **V6.0**: Pivot to communication system, reduced to 7 viewports (abandoned)
- **v1.2** (current): 9-viewport "UI-first" architecture with JS-driven `.reveal` class transitions, 30-70 split layouts, chat-style narration, and custom interactive components

### Abandoned approaches (do NOT revisit)
| Approach | Why it was rejected |
|----------|-------------------|
| **Natural scroll layout** | User explicitly rejected moving text from viewport center |
| **Sticky-based section stacking** | Less reliable across browsers (Edge issues). Fixed-stage + spacer is the established approach. |
| **Blur/translateY on scroll** | Creates illusion of text movement. User wants pure opacity transitions. |
| **Image-based logo** | The `logo.png` existed but wasn't rendering reliably. Replaced with text logo + star icon. |
| **Nav with step counter + progress bar** | Previous navbar had step counters and progress bars. Stripped to just logo + hamburger. |
| **Marketing copy** | Original copy was standard agency language. Completely rewritten in CEO conversational voice. |
| **CSS phase system** | Old system used `.level-01`–`.level-05` CSS classes with opacity transitions controlled by `data-phase` attributes. Replaced with JS-driven `.reveal` class for reliable visibility control. |
| **Canvas blobs** | Background canvas with warm gradient blobs was removed (no decorative elements). |
| **30-70 split layout** | Split layouts (narration left, UI right) replaced by `.inner`-based centered/asymmetric layout in current version. |
| **Chat-style narration** | Avatar + bubble narration system replaced by direct headline/body structure with context memory. |
| **Narrative flow (`.nf-*`) classes** | Old `.nf-flow`, `.nf-line`, `.nf-visual`, `.nf-action` system was replaced by flexible `.inner` + `.inner-right`/`.inner-left` structure in Session 19. |
| **IBM Plex Mono** | Replaced with Fragment Mono (smaller x-height, more character for labels and section numbers). Was restored in Foundation v1.0 as official secondary font. |
| **Geist + Inter Tight + Fragment Mono stack** | Replaced by Manrope + IBM Plex Mono in Foundation v1.0 per TYPOGRAPHY_SYSTEM.md |
| **Old token system (--bg, --text-primary, --decision)** | Replaced by frozen DESIGN_TOKENS.md system (--color-surface, --color-content, --color-accent) |
| **8-section narrative (Hero → Conversation)** | Replaced by 7-act structure (Arrival → Partnership) per HOMEPAGE_EXPERIENCE.md |
| **Previous brand positioning ("execution partner")** | Expanded to include Sanskrit philosophical foundation, visitor intent model, and "Accountable Execution Partner" positioning per FOUNDATION_CONTEXT.md |

### Key decisions & rationale
| Decision | Rationale |
|----------|-----------|
| **JS `.reveal` class over CSS phase system** | CSS phase system required specific scroll thresholds and suffered from specificity battles. New system toggles `.reveal` class every frame with gated thresholds. |
| **Premium visual polish (Session 19)** | User requested Apple-level whitespace, dramatic typography contrast, and cinematic depth. Added: expanded padding, bigger Geist headlines + softer Inter Tight body, enhanced backdrop-blur, vignette, box-shadows on hover. |
| **Asymmetric layout (deprecated Session 22)** | Originally introduced in Session 19 (`.inner-right`/`.inner-left`). Removed in Session 22 — all sections now use centered `.inner`. Asymmetry was a page-level decision, not a system-level one. |
| **Geist + Inter Tight + Fragment Mono** | Geist for headings (modern geometric presence), Inter Tight for body (readable warmth), Fragment Mono for labels (more character than IBM Plex Mono). |
| **Cinematic presentation** | Letterbox bars (gradient), multi-stop vignette, film grain noise (2%, multiply), spring-physics cursor with morphing — create a premium film-like atmosphere without being decorative. |
| **Host FSM system** | Bottom-right contextual messenger with 8 states (ARRIVED→WELCOME→HOVERING→EXPLORING→RETURNING→DEEP_DIVE→READY_TO_LEAVE). Replaces traditional tooltips/onboarding with an intelligent guide. |
| **Contrast-based color system** | Semantic tokens: `--text-primary` (100%), `--text-secondary` (74%), `--text-tertiary` (48%), `--text-muted` (28%), `--text-disabled` (13%). Colors derive from `#1A1C1E` (dark gray), not `#000`. Background is warm off-white `#F8F9FA`. |
| **Single HTML file** | All CSS (inline `<style>`) and JS (inline `<script>`) remain embedded. No build step. |

### Copywriting approach
- Written from Univens' perspective (first-person "we")
- Directly addresses the visitor as "you" — 1:1 conversation
- No marketing buzzwords (no "innovation", "synergy", "digital transformation")
- Headlines are bold, declarative statements. Body subheads explain briefly. Interactive UI components carry the detailed storytelling.
- The tone is confident, direct, and premium — like a CEO in a boardroom conversation
- 8 sections with a natural narrative arc: what → how → proof → can they → show me → what's it like → who → let's talk

---

## 1b. Phase Architecture

The Univens project follows a phased approach. Each phase has a distinct objective and output. Earlier phases define the inputs for later phases.

### Phase 01 — Brand Core (Complete)
**Output:** Personality, Positioning, Communication, Mental Model
- Who Univens is and how it speaks
- The conversational 1:1 CEO voice established
- Completed before system design began

### Phase 02 — Experience System (Current)
**Output:** Visual language, motion language, interaction language, typography language, color language, layout language, host behavior, cursor behavior, scroll behavior, information hierarchy, component philosophy
- Everything that is *independent of pages*
- This document and `index.html` (Theme Prototype) are the outputs
- **Current question:** *"Does this strengthen the Univens Experience System?"*

### Phase 03 — Design System (Next)
**Output:** Grid, typography specs, color tokens, component library, iconography, image guidelines, cursor specs, motion tokens
- Translate philosophy into precise specifications
- Token-based, build-step-ready

### Phase 04 — Theme Prototype (In Progress)
**Output:** `index.html` — a single sandbox page
- No concern about sitemap, navigation, or SEO
- Purpose: Validate *"Does this feel like Univens?"*
- Every UI in the sandbox expresses a system behavior, not a page layout

### Phase 05 — Information Architecture (Future)
**Output:** Sitemap, page hierarchy, navigation model, content structure
- Only after the experience is validated

### Phase 06 — Content Architecture (Future)
**Output:** Homepage, About, Services, Work, Insights, Contact
- Apply the system consistently across all pages

---

## 2. Technical Architecture

### 2.1 Layout approach: Fixed-stage + spacer
This is the core architectural decision and must NOT be changed:

```
┌─────────────────────────────┐
│  .stage (position: fixed)   │  ← All content lives here, locked in viewport
│  ┌───────────────────────┐  │
│  │  .section-block × 9   │  │  ← Absolutely positioned, stacked, opacity-controlled
│  │  ┌─────────────────┐  │  │
│  │  │  .nf-flow       │  │  │  ← Vertical narrative: Topic → Sentence → Visual → Support → Action
│  │  │  .nf-topic      │  │  │  ← Section label (mono, uppercase)
│  │  │  .nf-arrow      │  │  │  ← ↓ connector between each step
│  │  │  .nf-sentence   │  │  │  ← Main message
│  │  │  .nf-visual     │  │  │  ← Primary UI component
│  │  │  .nf-support    │  │  │  ← Explainer text
│  │  │  .nf-action     │  │  │  ← CTA buttons
│  │  └─────────────────┘  │  │
│  └───────────────────────┘  │
├─────────────────────────────┤
│  #spacer (height: 1000vh)   │  ← Creates scroll distance, pushes footer down
├─────────────────────────────┤
│  footer                     │
└─────────────────────────────┘
```

**Why this works:** The `.stage` is `position: fixed` so its content never moves. The `#spacer` div (inline `height: 1000vh` = 8 slides × ~125vh scroll budget each) creates real scroll distance. JavaScript maps `window.scrollY` through the spacer to compute which section is active.

**Critical CSS:**
```css
.stage{position:fixed;top:0;left:0;width:100%;height:100vh;overflow:hidden;z-index:2}
.section-block{position:absolute;inset:0;top:clamp(80px,10vh,110px);display:flex;align-items:flex-start;padding:clamp(80px,10vh,180px) clamp(40px,8vw,120px);opacity:0;pointer-events:none;transition:opacity .7s cubic-bezier(.22,1,.36,1)}
.section-block.active{pointer-events:auto}
.section-block .inner{max-width:min(92vw,1100px);width:100%;position:relative}
.section-block .inner.inner-right{margin-left:auto;max-width:min(92vw,800px);padding-left:clamp(40px,8vw,120px)}
.section-block .inner.inner-left{margin-right:auto;max-width:min(92vw,800px);padding-right:clamp(40px,8vw,120px)}
#spacer{pointer-events:none}
```

### 2.2 Scroll math

```javascript
function smoothFade(t){ return t*t*(3-2*t) } // smoothstep

function updateSlides(){
  const maxScroll = spacer.offsetHeight - window.innerHeight;
  const progress = Math.min(1, window.scrollY / maxScroll);
  scrollProgress = progress; // global for cursor
  const rawIndex = progress * (TOTAL - 1); // TOTAL = 8

  sections.forEach((sec, i) => {
    const diff = rawIndex - i;
    let o;
    if(diff < -.18) o = 0;
    else if(diff < 0) o = smoothFade((diff + .18) / .18);
    else if(diff < .82) o = 1;
    else if(diff < .95) o = 1 - smoothFade((diff - .82) / .13);
    else o = 0;
    sec.style.opacity = o;
    sec.style.pointerEvents = o > .5 ? 'auto' : 'none';
    sec.classList.toggle('active', o > .5);

    const lp = Math.max(0, Math.min(1, (diff + .18) / 1.0));
    const isVisible = o > 0.01;
    sec.querySelectorAll('.phase-a').forEach(el => {
      el.classList.toggle('reveal', isVisible && lp > .02);
    });
    sec.querySelectorAll('.phase-b').forEach(el => {
      el.classList.toggle('reveal', isVisible && lp > .1);
    });
  });
  // Also updates: progress dot position, nav .scrolled class, context memory text, section label
}
```

- **Fade in:** 18vh budget (diff -0.18 → 0), smoothstep
- **Full visibility:** 82vh budget (diff 0 → 0.82)
- **Fade out:** 13vh budget (diff 0.82 → 0.95), smoothstep
- **Phase thresholds:** `lp > 0.02` for `.phase-a`, `lp > 0.1` for `.phase-b`
- **Snap scroll:** Wheel/key snaps to nearest section with 800ms cubic-bezier easing; fast scroll >0.5 px/ms collapses phase delays
- **Local progress (`lp`):** `clamp(0, (diff + 0.18) / 1.0, 1)` — phase reveal timing is relative to the section's full visibility window, not absolute scroll

### 2.3 Preloader

Custom preloader with letter-rise + cycling phrases:
- Fullscreen `var(--bg)` overlay, `z-index: 999999`
- "Univens" reveals letter by letter (0.07s delay per character, `@keyframes riseUpFade`: opacity 0→1, translateY 24px→0)
- After 1.1s, the text clears and cycles through 5 phrases at 800ms intervals:
  - "This is an interactive briefing."
  - "Each viewport answers one question."
  - "Explore. Hover. Click. Learn."
  - "Let's begin."
- Fades out 500ms after last phrase with `.hidden` class (`opacity:0; pointer-events:none`)
- Also hides immediately on tab switch (`visibilitychange`) or page unload (`pagehide`)
- When hidden, triggers `.visible` class on `#vignette` with 2s opacity transition

---

## 3. Design System

### 3.1 Colors (FROM FROZEN DESIGN_TOKENS.md)

High-contrast, low-saturation palette. Bone surfaces, Deep Black content. **All values are frozen and must NOT be changed.**

| Token | Value (HEX) | RGB | Usage |
|-------|-------------|-----|-------|
| `--color-surface` | `#FBFBFA` | `251, 251, 250` | Primary background, warm bone white |
| `--color-content` | `#1A1C1E` | `26, 28, 30` | Primary text, headings, core elements |
| `--color-muted` | `rgba(26,28,30,0.6)` | `26, 28, 30, 0.6` | Secondary text, labels, hints |
| `--color-divider` | `rgba(26,28,30,0.08)` | `26, 28, 30, 0.08` | Structural lines, borders, grids |
| `--color-accent` | `#1A1C1E` | `26, 28, 30` | Critical interactive focus |
| `--color-interactive` | `#1A1C1E` | `26, 28, 30` | Primary buttons, active states |
| `--color-success` | `#2D5A27` | `45, 90, 39` | Verified states |
| `--color-warning` | `#A67C00` | `166, 124, 0` | Cautionary alerts |
| `--color-danger` | `#B22222` | `178, 34, 34` | Error states |
| `--color-overlay` | `rgba(251,251,250,0.8)` | `251, 251, 250, 0.8` | Modals, overlays |
| `--color-noise` | `rgba(26,28,30,0.04)` | `26, 28, 30, 0.04` | Texture overlay |
_(cursor colors use `#fff` with `mix-blend-mode:difference` — excluded from token system)_

**Variants:**
- **Hover:** `opacity: 0.6` for interactive elements
- **Disabled:** `--color-divider` for text, `opacity: 0.4` for elements
- **Active:** Full saturation of `--color-content`

### 3.2 Typography (FROM FROZEN TYPOGRAPHY_SYSTEM.md)

```
font-family: 'Manrope', sans-serif (weights 300, 400, 500, 600, 700) — narrative, editorial, UI
font-family: 'IBM Plex Mono', monospace (weights 400, 500) — technical data, labels, metrics
```

**Font Usage Matrix:**

| Element | Font Family |
|---------|-------------|
| Hero | Manrope |
| Narrative Anchors | Manrope |
| Body | Manrope |
| CTA | Manrope |
| Captions | IBM Plex Mono |
| Labels | IBM Plex Mono |
| Metrics | IBM Plex Mono |

**Type Scale (frozen):**

| Element | Desktop | Tablet | Mobile |
|---------|---------|--------|--------|
| Hero | 52px | 44px | 34px |
| Section Narrative Anchor | 36px | 32px | 28px |
| Supporting | 20px | 18px | 16px |
| Body | 16px | 16px | 15px |
| Label | 12px | 12px | 11px |

**Character Budget (frozen, per TYPOGRAPHY_SYSTEM.md §7):**
- Headline: max 42 characters
- Support: max 160 characters
- Label: max 12 characters

**Weights (frozen):**
- 300: Light thoughts
- 400: Body
- 500: Buttons
- 600: Subheadings
- 700: Narrative Anchors
- **800 and 900: Forbidden** — too loud

**Typography rules:**
- Manrope for all narrative and UI (neutral, modern, premium without being fashionable). IBM Plex Mono for technical data and labels (creates "systems" feeling).
- No italic Manrope — IBM Plex Mono handles emphasis in labels
- `text-wrap:balance` on headings
- Uppercase allowed only on: section labels, metrics, brand wordmark
- Uppercase forbidden in: paragraphs, buttons, narrative anchors
- **Weights 800 and 900 are forbidden**
- **Reading Width:** 65ch maximum. Hero: 10–12 words/line, max 4 lines.

### 3.3 Spacing (8pt Modular Rhythm — FROM FROZEN DESIGN_TOKENS.md)

| Token | Value | Usage |
|-------|-------|-------|
| `--space-xs` | 4px | Micro-gaps, tight labels |
| `--space-sm` | 8px | Small element gaps |
| `--space-md` | 16px | Component internal padding |
| `--space-lg` | 24px | Standard element spacing |
| `--space-xl` | 32px | Sectional gaps, large margins |
| `--space-xxl` | 48px | Major content breaks |
| `--space-huge` | 64px | Scene transitions, void spaces |
| `--space-epic` | 96px | Extreme void, high-end editorial |
| `--space-legend` | 128px | Hero margins |

**Layout Tokens:**

| Token | Value | Usage |
|-------|-------|-------|
| `--poster-padding-x` | 12vw | Safe area horizontal |
| `--poster-padding-top` | 100px | Safe area top (nav clearance) |
| `--poster-padding-bottom` | 15vh | Safe area bottom |
| `--content-max-width` | 1440px | Maximum viewport width |
| `--narrative-width` | 60% | Primary narrative focal area |
| `--visual-width` | 40% | Supporting visual area |

### 3.4 Layout variants per section

Per `HOMEPAGE_EXPERIENCE.md`, the narrative follows a 7-act psychological descent:

| Act | Module | Layout | Narrative Purpose |
|-----|--------|--------|-------------------|
| I: Arrival | M01 — Greeting | Mathematical center-center | Establish aesthetic authority |
| II: Recognition | M02 — Hero | Asymmetric editorial (anchor left, void right) | Confirm relevance to visitor intent |
| III: Capability | M03 — Capabilities | Distributed editorial / technical specification | Demonstrate depth |
| IV: Perspective | M04 — Perspective | Philosophy + visual metaphor | Shift to systemic thinking |
| V: Evidence | M05 — Evidence | Editorial evidence wall | Empirical proof |
| VI: People | M06 Team + M09 Founder | Human-centered | Humanize the engine |
| VII: Partnership | M07 Process + M08 Industries + M10 Conversation | Mixed | Invite conversation |

### 3.5 Buttons (FROM FROZEN DESIGN_TOKENS.md)

**Primary (`.btn`):**
- Text: `--color-content`, Manrope 500, sentence case
- Border: `1px solid --color-content`
- Background: transparent → `--color-content` on hover
- Text color on hover: `--color-surface`
- Padding: `--space-md --space-lg`
- Border-radius: `--border-radius-none` (0px — industrial default)
- Transition: `--duration-normal`, `--ease-out` (cubic-bezier(0.16, 1, 0.3, 1))
- Scale on press: `--interact-scale` (0.98)

**Secondary (`.btn-ot`):**
- Text only: no border, no background
- Opacity: `--opacity-60` → `--opacity-100` on hover
- Padding: `--space-sm --space-xs`
- Font: Manrope 400

---

## 4. Component Inventory

### 4.1 Fixed elements (z-index order — FROM FROZEN DESIGN_TOKENS.md)

| Component | z-index | Token | Description |
|-----------|---------|-------|-------------|
| Preloader | 999999 | — | Fullscreen `--color-surface` overlay, hides after brand animation |
| Cursor | 1000 | `--z-cursor` | 6px dot + 28px ring, spring physics, hidden on mobile |
| Menu overlay | 100 | `--z-overlay` | Fullscreen nav menu |
| Nav | 200 | `--z-nav` | Logo (left) + nav links (right) |
| Context memory | 99 | — | Previous scene's key sentence |
| Stage | 1 | `--z-scene` | Fixed container for all section content |
| Visuals | 2 | `--z-visual` | Floating diagrams, maps |
| Anchor text | 3 | `--z-anchor` | Primary headings |
| Host system | 98 | — | Bottom-right FSM contextual messenger |
| Footer | 10 | `--z-footer` | Contact info, relative positioning |
| Noise overlay | -1 | `--z-ambient` | SVG film grain, `opacity:0.04`, `mix-blend-mode:multiply` |

### 4.2 Content sections (7 acts per HOMEPAGE_EXPERIENCE.md)

| # | Act | Module | Content structure |
|---|-----|--------|-------------------|
| M01 | I: Arrival | Greeting | Full-screen brand reveal: UNIVENS wordmark + "Accountable Execution Partner" descriptor + "Start" CTA. Mechanical entrance. Absolute void. |
| M02 | II: Recognition | Hero | Asymmetric editorial: anchor left, void right. "High-end execution for growing businesses." + supporting statement mapping to Web Dev + Digital Marketing. |
| M03 | III: Capability | Capabilities | Technical specification layout. System map: Digital Infrastructure + Precision Acquisition + Growth System as pillars. Hover reveals detail. |
| M04 | IV: Perspective | Perspective | Philosophy statement shifting mindset from "help" to "systemic accountability." Visual metaphor for growth consulting. |
| M05 | V: Evidence | Evidence | Editorial evidence wall. Filterable case studies + metrics in IBM Plex Mono. Empirical proof of outcome. |
| M06 | VI: People | Team | Human-centered viewport. Team introduction with founder alignment. |
| M07 | VII: Partnership | Process | Engagement journey timeline from conversation to delivery. Expandable events. |
| M08 | VII: Partnership | Industries | Industry breadth demonstration (logos/grid). |
| M09 | VI: People | Founder Note | Personal credibility — founder speaks directly. |
| M10 | VII: Partnership | Conversation | Centered input field + "Start" CTA + 24h response note. |

### 4.3 Content architecture (no narrative flow system)

Each section uses a flexible structure with `.inner` containers and phase-based reveals:

```html
<div class="section-block vp-xxx" role="region">
  <div class="inner">
    <div class="phase-a"><span class="section-label">Label</span></div>
    <div class="phase-a">
      <h2 class="hero-headline">Heading or headline text.</h2>
      <p class="section-subhead">Supporting body text.</p>
    </div>
    <div class="phase-b">
      <!-- Primary UI component (SVG, grid, tabs, etc.) -->
    </div>
    <div class="phase-b">
      <a href="#" class="btn">CTA →</a>
    </div>
  </div>
</div>
```

- `.inner` default: centered, `max-width: min(92vw,1100px)`
- `.inner.inner-right`: pushed right with `margin-left:auto`, `max-width: 800px`, left padding for visual balance
- `.inner.inner-left`: pushed left with `margin-right:auto`, `max-width: 800px`, right padding for visual balance
- `.phase-a`/`.phase-b`: `opacity:0; transform:translateY(24px)` → `.reveal` sets `opacity:1; transform:translateY(0)`
- No rigid flow structure; each section arranges its content freely within `.inner`
- Asymmetry alternates sections for visual rhythm: centered → right → centered → left → centered → right → centered → centered

### 4.4 Navbar

```
[star] Univens                       [Let's talk →]  [☰]
```

- Always visible, no hide/show on scroll; `.scrolled` class adds border and more opaque backdrop-blur on scroll
- `pointer-events:none` on nav, `pointer-events:auto` on children (logo, CTA, hamburger)
- Hamburger menu opens overlay with 8 section links + CTA; hamburger lines animate to ✕
- `.menu-overlay` with `var(--bg)` background, `z-index:200`
- Backdrop-blur: 18px default, 24px scrolled; background opacity shifts `.55` → `.82`
- Desktop: logo (left), CTA button + hamburger (right). Mobile: logo (left), hamburger only (right); CTA moves inside menu overlay.

### 4.5 Preloader

- Fullscreen `var(--bg)` overlay with `z-index: 999999`
- "Univens" animates letter by letter (riseUpFade)
- Cycles through 5 brand phrases at 700ms intervals
- `transition: opacity .5s ease` for fade out
- Auto-hides on `visibilitychange` and `pagehide`

---

## 5. Animation System

### 5.1 Phase reveals (JS-driven `.reveal` class)

- `.phase-a` / `.phase-b` base: `opacity:0; transform:translateY(24px); transition:opacity var(--duration-slow) var(--ease-out), transform var(--duration-slow) var(--ease-out)`
- `.phase-a.reveal` / `.phase-b.reveal`: `opacity:1!important; transform:translateY(0)!important`
- Thresholds: `lp > 0.02` for `.phase-a`, `lp > 0.1` for `.phase-b`
- Gated by `isVisible = o > 0.01` flag to prevent premature removal
- `!important` guarantees override against competing opacity rules
- Escape hatch: fast scroll (>0.5 px/ms) collapses delays to 0 so phases appear simultaneously

### 5.2 Mechanical reveals (per TYPOGRAPHY_SYSTEM.md Absorption Model)
- Typography follows a timed choreography sequence: Visual → (1.0s) → Label → (0.5s) → Headline → (0.8s) → Support → (1.0s) → Micro-interaction
- **Easing**: `var(--ease-out)` — `cubic-bezier(0.16, 1, 0.3, 1)` (Standard premium ease)
- **Durations**: `var(--duration-fast)` 200ms for hovers, `var(--duration-normal)` 400ms for standard transitions, `var(--duration-slow)` 800ms for narrative reveals, `var(--duration-immersive)` 1600ms for cinematic shifts

### 5.3 Section transitions (scroll-driven)
- Each `.section-block` has `transition:opacity var(--duration-slow) var(--ease-out)` — CSS transition smoothing the JS-driven opacity updates
- Smoothstep easing (`t*t*(3-2*t)`) applied to the fade-in/fade-out windows

### 5.4 Cursor — mechanical precision system
White dot + ring with `mix-blend-mode:difference` for universal visibility. Designed for precision, not playfulness — deterministic and mechanical in feel.
- **Dot**: 6px white circle with subtle glow (`box-shadow: 0 0 8px rgba(255,255,255,.15)`), `mix-blend-mode:difference`, instant mouse-follow (not spring-positioned). Increased from 5px per DESIGN_TOKENS.md.
- **Ring**: 28px circle, 1.2px white border at 65% opacity, `mix-blend-mode:difference`, follows behind dot with spring physics
- **Ring.interactive**: Expands to 48px on interactive elements (per DESIGN_TOKENS.md — increased from 44px)
- **Ring.input**: Shrinks to 18px at 30% opacity when input field is focused
- **Ring.thinking**: Pulsing opacity oscillation for system processing states
- **Label**: Contextual text label (Manrope 11px, white) positioned above-left of cursor, dark pill background with 6px backdrop-blur
- **Spring physics**: `SK=0.12` (stiffness), `SD=0.70` (damping) — high-damping lag for mechanical feel
- **Idle blink**: Dot subtly shrinks after 15s of inactivity (4s cycle)
- **Particle trail**: 2px white dots with `mix-blend-mode:difference`, spawned during active motion, 0.4s fade-out lifetime, pooled
- **Magnetic pull (ring only)**: Gentle attraction toward interactive elements within 45px. Ring spring target offset — dot stays precise on mouse.
- **Engagement arc**: Ring tracks section exploration via conic-gradient arc proportional to `H.p.sectionInts`

### 5.5 Preloader animation
- Fullscreen `--color-surface` overlay with `z-index: 999999`
- Brand ("UNIVENS") emerges: opacity 0→1 with 10px vertical slide-up
- Descriptor ("Accountable Execution Partner") emerges 600ms later
- Cycles through 5 brand phrases at 800ms intervals
- `transition: opacity 0.5s` for fade out
- Auto-hides on `visibilitychange` and `pagehide`
- **Easing**: `var(--ease-out)` — `cubic-bezier(0.16, 1, 0.3, 1)`

### 5.6 Host intelligence FSM
Finite state machine with states: ARRIVED → WELCOME → HOVERING / EXPLORING / RETURNING / DEEP_DIVE / READY_TO_LEAVE → OBSERVING
- State transitions triggered by: `hover` (mouseenter interactive element), `click` (on interactive element), `section` (scroll to new section), `tick` (500ms interval)
- Each scene has customized messages for welcome, hover context, explore acknowledgment, return, deep dive
- Interaction tracking (`H.p`) records which interactive elements the user has explored

---

## 6. Background layers (rendering order, bottom to top — ALIGNED TO DESIGN_TOKENS.md)

| Order | Element | z-index | Token | Notes |
|-------|---------|---------|-------|-------|
| 1 | Noise | -1 | `--z-ambient` | SVG film grain at 4% opacity (increased from 2% per DESIGN_TOKENS.md), `mix-blend-mode: multiply` |
| 2 | Scene content | 1 | `--z-scene` | All section content, fixed position |
| 3 | Visual overlays | 2 | `--z-visual` | Floating diagrams, interactive SVGs |
| 4 | Anchor text | 3 | `--z-anchor` | Primary headings (above visual elements) |
| 5 | Footer | 10 | `--z-footer` | Contact info, relative positioning |
| 6 | Full-screen overlays | 100 | `--z-overlay` | Menu overlay, modals |
| 7 | Nav | 200 | `--z-nav` | Logo + navigation links |
| 8 | Host system | 98 | — | Bottom-right FSM contextual messenger |
| 9 | Context memory | 99 | — | Previous scene summary, top-left |
| 10 | Cursor | 1000 | `--z-cursor` | 6px dot + 28px ring, spring physics |
| 11 | Preloader | 999999 | — | Fullscreen `--color-surface` overlay |

---

## 7. Constraints (must NOT be changed)

### Immovable Architecture
- **No position:fixed alternative** — Must use `.stage` (fixed) + `#spacer` pattern
- **No blur/translateY/transform on scroll transitions** — Section-level opacity only
- **No text movement on scroll** — Only opacity fades between sections
- **Sections must not visibly overlap** — Only one section visible at any scroll position
- **Fixed-stage architecture is required** — Do not switch to natural scroll or sticky-based approaches
- **Single HTML file** — All CSS and JS must remain embedded

### Frozen Token System (DESIGN_TOKENS.md)
- **Font stack** — Manrope (narrative, UI) + IBM Plex Mono (technical data, labels). No other font families permitted.
- **Font weights** — 300, 400, 500, 600, 700 only. **800 and 900 are forbidden.**
- **Color system** — `--color-surface: #FBFBFA` (bone white), `--color-content: #1A1C1E` (deep black). All values from DESIGN_TOKENS.md §1. No arbitrary opacities.
- **Cursor** — Must be present on desktop (≥1024px), hidden on mobile (≤1023px). 6px dot, 28px ring. Spring physics (SK=0.12, SD=0.70). Magnetic pull within 45px.
- **Spacing** — 8pt modular rhythm only (DESIGN_TOKENS.md §3). No arbitrary pixel values.
- **Border radius** — 0px default (industrial). 4px maximum for minimal softening. No rounded containers.
- **No elevation** — Flat by design. `--elevation-0` is the default. Depth via contrast, not shadows.

### Experience System
- **Phase system** — Phase-a at `lp > 0.02`, Phase-b at `lp > 0.1`, gated by `isVisible`
- **Typography on canvas** — Maximum 30% of canvas. 70% reserved for motion, interaction, whitespace.
- **Host intelligence** — FSM-based bottom-right system with contextual messaging per scene, must remain
- **Preloader** — Must remain light mode (`--color-surface` background), brand emerge + descriptor + cycling phrases; must hide on `visibilitychange`/`pagehide`
- **Scene narrative** — 7 acts per FOUNDATION_CONTEXT.md and HOMEPAGE_EXPERIENCE.md
- **Snap scroll** — Wheel/key snaps to nearest section with 800ms `cubic-bezier(0.16, 1, 0.3, 1)` easing; 550ms fallback on reduced motion
- **Easing** — `--ease-out: cubic-bezier(0.16, 1, 0.3, 1)` for all reveals. No bounce, no playfulness.

### Foundation Compliance
- **Visitor intent** — Design MUST lead with visitor intent. Hero services (Web Dev, Digital Marketing) receive highest visibility.
- **Trust sequence** — Capability → Thinking → Evidence → Reliability → Relationship. MUST NOT use testimonials alone.
- **Character budgets** — Headline max 42 chars, Support max 160 chars, Label max 12 chars.

---

## 8. Preferences (can be adjusted with care)

- Preloader phrase content and timing
- Phase threshold values (`lp > 0.02` / `lp > 0.1`)
- Section copy and content
- Button hover effect depth, shadow intensity
- Typography scale if the premium feel is maintained
- Grid column counts and breakpoints
- Cursor behavior parameters (spring constants, magnetic radius)
- Snap scroll duration and easing
- Footer content and structure
- Asymmetry alignment: which sections use `.inner-right`/`.inner-left`
- Box-shadow values on interactive hover states

---

## 9. File structure

```
univens/
├── index.html                     # Theme Prototype / Experience Sandbox
│   ├── <head>                     # Fonts (Manrope + IBM Plex Mono), inline CSS
│   ├── <body>                     # Preloader, cursor, noise, host, nav, stage (7 acts), spacer, footer
│   └── <script>                   # Cursor FSM, host FSM, interactive components, scroll engine, snap
│
├── DESIGN_TOKENS.md               # FROZEN — Token system (colors, type, space, motion, z-index)
├── TYPOGRAPHY_SYSTEM.md           # FROZEN — Typography architecture (fonts, scale, weights, budgets)
├── FOUNDATION_CONTEXT.md          # FROZEN — Brand philosophy, visitor intent model, positioning
├── HOMEPAGE_EXPERIENCE.md         # FROZEN — Scene-by-scene homepage specification (7 acts)
├── theme.md                       # This document — Experience System Design
│                                  # Purpose: codify the system, not spec the homepage
│                                  # References foundation files as source of truth
└── system-design-guide.md         # Engineering design guide — architecture, components, tokens
```

---

## 10. Common pitfalls for AI agents

1. **Don't remove the fixed-stage pattern** — It's the core UX. Natural scroll breaks the "text stays fixed" constraint.
2. **The `.reveal` class is toggled every frame** — `updateSlides()` runs on every rAF tick and sets/removes `.reveal` based on current scroll position. `.active` is *additive* (never removed) — `.reveal` is *toggled*.
3. **Phase thresholds are gated by `isVisible`** — Without `isVisible = o > 0.01`, `.reveal` would be removed too early as section opacity crosses zero.
4. **`!important` on `.reveal` is intentional** — It guarantees override against competing opacity rules from transition base states.
5. **`.section-block` selector prefix on phase rules** — Rules use `.section-block .phase-a` not `.inner .phase-a` to catch elements outside `.inner`.
6. **Preloader must hide on `visibilitychange`** — Without this, the preloader could persist when returning to the tab via browser cache.
7. **8 sections, not 9** — Sections are: Hero, Thinking, Proof, Capabilities, Execution, Relationship, About, Conversation. The `ST` array in JS must match.
8. **Tag mismatches break all JS** — A single unclosed `<div>` or `<span>` can halt the entire script. Verify tag balance after edits.
9. **Section blocks use class-based targeting** — Each section has a unique class (`vp-hero`, `vp-thinking`, `vp-proof`, `vp-capabilities`, `vp-execution`, `vp-relationship`, `vp-about`, `vp-conversation`) for section-specific CSS overrides and distinct atmospheric treatments. All sections use `.inner` (centered) — `.inner-right`/`.inner-left` asymmetry classes are deprecated.
10. **The cursor has spring physics** — Do NOT replace with lerp. The spring constants (`SK=0.12, SD=0.70`) produce the mechanical follow-behind motion. Magnetic pull activates within 45px of interactive elements.
11. **Font tokens are frozen** — Manrope for narrative/UI, IBM Plex Mono for labels/metrics. Do NOT use Geist, Inter Tight, Fragment Mono, or Instrument Serif. These have been replaced by the Foundation v1.0 token system.
12. **Color tokens are renamed** — The old `--bg`, `--text-primary`, `--decision`, `--connected` system is replaced by `--color-surface`, `--color-content`, `--color-accent`, `--color-divider`. See DESIGN_TOKENS.md.
13. **Spacing is modular** — Use the 8pt rhythm (`--space-xs` through `--space-legend`). No arbitrary pixel values.
14. **Host FSM has its own section index** — `H.section` is synced with the scene array via monkey-patched `updateSlides()`. Adding or removing scenes requires updating the MSGS array.
15. **Section blocks use `pointer-events:auto/none`** — `pointer-events` is set to `auto` when opacity > 0.5, `none` otherwise.
16. **Character budgets are enforced** — Headline max 42 chars, Support max 160 chars, Label max 12 chars per TYPOGRAPHY_SYSTEM.md §7.
17. **Typography ≤30% of canvas** — 70% of each viewport is motion, interaction, whitespace. Do not exceed this ratio.

---

## 11. Cross-device workflow

Since opencode does not persist conversation history between machines, `theme.md` serves as the project's long-term memory. Follow this workflow to maintain continuity:

### For the human
1. **Before committing/pushing**, verify that `theme.md` reflects the latest state of the project
2. If you made decisions or requests that aren't captured, tell the AI to update `theme.md` before closing the session
3. Commit and push both `index.html` and `theme.md`

### For the AI agent (on a new machine)
1. **Start by reading `theme.md`** — it contains the full project context, architecture, design system, constraints, and session history
2. Check the **Session Log** below to understand the most recent changes and the current state
3. Read `index.html` to see the live code
4. Proceed with the task, and **append to the Session Log** when you make changes

---

## 12. Session Log

Append entries here at the end of each work session.

---

### Session 1 — Initial setup & architectural foundation
- Built the single-file `index.html` with fixed-stage + spacer scroll architecture
- Wrote all 10 sections of conversational CEO copy
- Implemented scroll-driven opacity with smoothstep easing
- Added atmospheric canvas (4 warm blobs, mouse parallax, scroll drift)
- Added custom cursor (white dot, mix-blend-mode: difference)
- Added SVG film grain noise overlay at 2%
- Built minimal navbar (logo + step counter + CTA + progress bar, initially hidden, appears on scroll)
- Added footer with contact, social, legal links
- Set up Inter font, clamp-based fluid sizing, white/black color scheme

### Session 2 — Nav redesign & layout revamp
- Changed logo from image (`logo.png`) to text ("Univens") for reliability
- Stripped nav to ultra-minimal: logo (left) + "Book a Call" (right), always visible
- Added vertical progress indicator on right edge
- Removed fixed-stage → switched to natural scroll (user later rejected)

### Session 3 — Restored fixed-stage architecture
- Reverted natural scroll → restored fixed-stage + spacer as the core UX
- Kept visual improvements: narrow editorial column (36em), progress dot, minimal nav, improved typography
- Fixed spacer height: moved from JS-set to inline `style="height:600vh"`
- Upgraded typography: larger body text, darker colors, bolder ledes

### Session 4 — Text transitions & button redesign
- Added word-by-word blur reveal on lede text
- Added paragraph stagger animation
- Redesigned buttons: primary (outlined → fills black), secondary (text-only with arrow reveal)
- Created this `theme.md` document

### Session 5 — Bidirectional text transitions
- Changed `.active` from additive to toggled for scroll-back support
- Switched paragraph stagger from CSS animation to CSS transition for bidirectional replay
- Removed `@keyframes fpi`

### Session 6 — Heading-first content reveal
- Shifted body paragraph delays by +2s so lede word-reveal completes before body content

### Session 7 — Enhanced progress indicator
- Replaced subtle progress bar with 2px × `min(55vh,360px)` bar
- Added 10 section markers + section number label

### Session 8 — Cursor redesign (gap-ring system)
- Completely redesigned the cursor around the concept of "completion"
- Gap-ring rendered via `conic-gradient` + `mask` for dynamic arc
- Scroll-responsive gap, hover completion, idle breath, click snap
- Default cursor hidden on desktop, hidden entirely on mobile
- Removed `mix-blend-mode: difference` — uses explicit dark colors

### Session 9 — Value-driven cursor features
- Contextual whisper labels for interactive elements
- Element-type-aware ring response (primary, secondary, links, cards)
- Section-type resonance (problem, solution, closing)
- Scroll velocity fade

### Session 10 — Cursor state machine
- Full cursor JS restructured as a state machine
- Magnetic attraction (gravity well within 60px)
- Curiosity stretch along velocity vector
- Continuous organic breathing (~4.8s cycle)
- Resting blink after 20s inactivity
- Section transition pulse
- Scroll particle trail
- Text reading mode (ring gap opens over `<p>` elements)

### Session 11 — Full blueprint implementation & cinematic experience system
- **Complete rewrite**: Replaced all 10 sections with 11 viewports matching Experience Blueprint
- **Architecture scaled**: spacer from 600vh→660vh, progress indicator to 11 markers
- **New interactions**: Hero word-fade, V2 choices, V3 nodes canvas, V4 logo wall, V5 gravity, V6 timeline, V7 conv snippets, V8 wrong hire flow, V9 poster typography, V10 workspace scene, V11 input field
- **Cursor upgrades**: Spring physics replaces lerp, arrow/pencil morph
- **Phase system**: `.phase-a`/`.phase-b` layers controlled by `data-phase` attribute
- **Snap scroll**: Replaced continuous scroll with section-by-section snapping
- **Spacer resized** to 1100vh (11 × 100vh)
- **Modern typographic refinements**: CSS custom properties, warm off-white `#faf8f5` background
- **Chapter 15 Typography Motion Language**: Sentence-by-sentence reveal, Soft Fade Up, Context Memory
- **Conversation V3 rewrite**: Full 11-viewport content replacement
- **Chapter 02 Design Concept**: Removed borders/containers, whitespace replaces containers

### Session 12 — v1.2 UI-first architecture (major restructure)
- **9 viewports**: Reduced from 11 (V6.0) to 9 (v1.2). Sections: Hero, Expectations, Credibility, Capabilities, Work, Process, Experience, About, Start.
- **30-70 split layouts**: All sections restructured to 30% narration (left) + 70% UI (right). Hero kept at 70-30.
- **Micro-chat copy**: Complete rewrite. Each heading is a single conversational line. Subtext only when heading alone cannot deliver the message.
- **New UI components**: Philosophy Cards, Metric Wall, Case Study Grid, Workspace Grid, Conversation Snippets, Capability Map, Process Map.
- **JS-driven `.reveal` class**: Replaced CSS `data-phase` system. `updateSlides()` toggles `.reveal` class every frame with gated thresholds.
- **CSS cleanup**: Removed all unused selectors (`.stmts`, `.stmt`, `.outcome-wrap`, `.outcome`, `.eco-viz`, `.net-viz`, etc.). Removed old `level-01` through `level-04` classes. Removed `.inner p` base rule.
- **Border radius**: Standardized to 4px for cards, 2px for small elements per Chapter 18.
- **Chapter 18 compliance**: No glassmorphism, no decorative canvas, no card containers, no shadows, noise ≤2%.
- **Color system**: Replaced arbitrary opacities with controlled tokens (`--text-primary:#111`, etc.).
- **Font stack**: Inter Tight + Instrument Serif + IBM Plex Mono.

### Session 13 — Micro-chat narration system
- **Chat-style left column**: Replaced static headings with `.narration` system: avatar ("U" in circle), "UNIVENS" label, subtle bubble background, asymmetric border-radius.
- **Narration CSS**: `.narration`, `.narration-msg`, `.narration-sender`, `.narration-avatar`, `.narration-name`, `.narration-text`.
- **Context memory synced**: 9 entries matching new section headings.
- Removed `.inner p` base rule and `.inner p.sub` (unused or conflicting with footnote specificity).

### Session 14 — Custom preloader
- **Preloader added**: Inspired by nikolaradeski.com.
- Light mode: `var(--bg)` background, `var(--text-primary)` text.
- "Univens" letter-by-letter reveal via `riseUpFade` animation.
- Cycling phrases: "The conversation starts here." → "One decision at a time." → "Built on execution." → "Strategy meets reality." → "Let's build."
- Initially dark mode (`#111` bg, `#fff` text), changed to light mode per user request.
- 700ms interval per phrase, 500ms fade out.
- Auto-hide on `visibilitychange`/`pagehide`.

### Session 21 — Smart cursor: context-aware with magnetic pull + engagement arc
- **Upgraded to "Smart Cursor"**: Rebuilt cursor with section awareness, magnetic intelligence, and engagement tracking
- **Magnetic pull**: Ring is gently attracted (7px max) toward interactive elements within 45px. Dot stays precise on mouse for accurate clicking — only the ring's spring target is offset, creating a visual anticipation stretch
- **Engagement arc**: Ring shows a subtle conic-gradient white arc that fills (0→360°) as the user explores interactive elements in the current section. Uses `H.p.sectionInts` data. Resets per section.
- **Idle hints**: After 6s of no hover activity, a section-relevant cue appears at bottom-center (e.g., "Filter by industry →", "Expand an event →"). Each of the 8 sections has a tailored hint. Displays for 5s then fades.
- **Target caching**: `cacheTargets()` rebuilds interactive element positions on scroll/resize for accurate magnetic pull calculations
- **Section tracking**: `lastSec` state tracks section changes to reset engagement and idle hint state

### Session 23 — Experience System reframe (strategic reset)
- **Fundamental reframe**: User identified that we were optimizing for "launching a website" when we should be optimizing for "creating a design language." The project was reset to focus on the **Univens Experience System** — the visual, motion, interaction, typography, color, layout, host, cursor, scroll, and information philosophy from which all pages will be composed.
- **Phase Architecture defined**: 6 phases — Brand Core (complete) → Experience System (current) → Design System (next) → Theme Prototype (in progress) → Information Architecture (future) → Content Architecture (future).
- **New evaluation question**: Every idea is now evaluated against: *"If this becomes part of the Univens design language, should every page inherit this behavior?"* If yes, it's a system decision. If no, it's a page decision.
- **`index.html` redefined**: No longer "homepage" — now **Theme Prototype** / **Experience Sandbox**. Its purpose is to validate system behaviors, not page content, CTAs, SEO, or navigation.
- **theme.md updated**: Project Identity reframed as Experience System Design. Phase Architecture added as section 1b. Asymmetric layout marked as deprecated. File structure comments updated. Session 23 appended.

### Session 22 — Brand website transformation: from product UI to cinematic chapters
- **Major critique addressed**: User identified the site still felt like "product UI" / "software dashboard" rather than a "premium brand website". Initiated section-by-section visual transformation to make each feel like a distinct cinematic chapter.
- **Hero (V00)**: Restructured HTML — network SVG moved to absolute-positioned background (z-index:-1, centered, 60s orbit rotation, opacity:0.1). Giant typography with atmospheric radial gradient. Clean centered layout with minimal CTA at 50% opacity.
- **Thinking (V01)**: Removed `.inner-right` (returned to centered `.inner`). Added proper heading + subhead. Exhibition-style horizontal journey with large typographic numbers (28–52px), no borders/boxes, elegant underline on hover, active state shows full opacity, inactive at 0.3.
- **Proof (V02)**: Added proper heading + subhead. Editorial logo wall with text-only filters, massive typographic metrics (28–56px), no borders, generous spacing.
- **Capabilities (V03)**: Removed `.inner-left` (returned to centered `.inner`). Added heading + subhead. Organic floating nodes with individual CSS float animations (7–9s cycles), subtle shadow glow, no dashed connection lines, hover stops animation with scale.
- **Execution (V04)**: Added heading + subhead. Editorial project file with slash-separated tabs, larger title and content metrics (22–40px values).
- **Relationship (V05)**: Removed `.inner-right` (returned to centered `.inner`). Added heading + subhead. Cinematic timeline with 9px dot markers, more whitespace, cleaner labels.
- **About (V06)**: Added heading + subhead. Typographic philosophy with large topic labels (18–28px), no borders, clean vertical rhythm.
- **Conversation (V07)**: Underline-style input (no box), generous sizing, clean typography.
- **Chapter atmospheres**: Each section gets a unique radial gradient `::after` overlay (`.vp-hero` ellipse at 50%40%, `.vp-thinking` at 60%50%, etc.) at 1.5–2.5% opacity with subtly different color tones — making each feel like a different "chapter" rather than a uniform template.
- **Deprecated asymmetry classes**: `.inner-right`/`.inner-left` no longer used on any section. All 8 sections now use centered `.inner`.
- **theme.md updated**: Director's Briefs layout columns corrected, pitfalls updated for asymmetry deprecation.

### Session 20 — Modern cursor redesign
- **Complete cursor visual overhaul**: Replaced dark gap-ring cursor with premium white dot+ring system using `mix-blend-mode:difference`
- **Dot**: 5px white circle with subtle glow, instant mouse-follow (no spring lag)
- **Ring**: 28px circle, 1.2px white border (65% opacity), spring-physics follow (SK=0.12, SD=0.70)
- **States**: `.hover` (expands to 44px, fills 7% white, border to 90%) and `.input` (shrinks to 18px, 30% opacity)
- **Label**: Inter Tight 11px on dark pill (`rgba(26,28,30,.72)`) with 6px backdrop-blur, positioned above-left
- **Particles**: 2px white dots with mix-blend-mode:difference, 0.4s lifetime, pooled, spawned during motion
- **SIMPLIFIED JS**: Removed gap-ring (conic-gradient), magnetic pull, breathing, scroll velocity fade, section transition pulse, morph-to-arrow/pencil, element-specific scale variants, cacheTargets, `isP` tracking — reduced from ~170 lines to ~55 lines
- **Cleaned up**: Removed unused CSS vars `--cursor-dot`, `--cursor-ring`, `--cursor-halo` from `:root`
- **Idle blink**: Reduced threshold to 15s (was 20s)

### Session 19 — Premium visual polish: whitespace, typography, asymmetry, depth
- **Whitespace expansion**: `section-block` vertical padding increased from `clamp(64px,7vw,110px)` to `clamp(80px,10vh,180px)` for more breathing room
- **Dramatic typography**: Hero headline boosted to `clamp(28px,3.4vw,60px)` with tighter tracking (`-.03em`). Section headings increased to `clamp(22px,2.2vw,40px)`. Body text (`section-subhead`) reduced and softened to `--text-tertiary` for greater contrast
- **Asymmetry introduced**: Added `.inner-right`/`.inner-left` modifiers. V02 (Thinking) pushed right, V04 (Capabilities) pushed left, V06 (Relationship) pushed right — breaking the predictable centered column
- **Cinematic depth**: Nav backdrop-blur increased (18px default, 24px scrolled). Vignette enhanced with multi-stop radial gradient. Letterbox bars use gradient. Button/interactive hover states now include subtle box-shadows. `.section-block` ambient glow expanded to 100vw/80vh
- **Host system**: Added backdrop blur and padding for depth layering
- **Internal spacing**: `.ewall` gap increased, `.ophilo` gap increased for more generous internal whitespace

### Session 18 — Clean narrative flow: no arrows, no topics, minimal copy
- **Removed all arrows (↓)**: Every `.nf-arrow` element stripped from all 9 sections. The sequential flow is implied by vertical stacking alone.
- **Removed all topic labels**: `.nf-topic` (Introduction, Expectations, Credibility, etc.) removed. Sections speak for themselves.
- **Removed all support text**: `.nf-support` removed. No footnotes, no explainers — just the essential message.
- **Copy simplified to 1–2 punchy lines per section**: Hero → "Good to have you here. / Let's start with what we do." | Expectations → "What brings businesses to Univens? / Execution." | Credibility → "Different businesses. / Different challenges." | Others trimmed to single lines.
- **New `.nf-line` class**: Single class for all message lines (replaces `.nf-topic`, `.nf-sentence`, `.nf-support`). Stacked via `.nf-line + .nf-line` margin.
- **CSS cleanup**: Removed `.nf-topic`, `.nf-arrow`, `.nf-sentence`, `.nf-support`, `.scroll-hint`, `.status-arrow`, `@keyframes hintIn`. Cursor scroll-hint logic removed. File reduced 956 → 889 lines.
- **Context memory refreshed**: Messages updated to match new copy. No section prefix — just the raw line.

### Session 17 — Narrative flow restructure (v1.3)
- **Complete viewport redesign**: Every section restructured to `Topic → ↓ → Sentence → ↓ → Visual → ↓ → Support → ↓ → Action` vertical narrative flow. Replaces the 30-70 split + narration bubble system.
- **New CSS**: `.nf-flow` (flex column container), `.nf-topic` (mono section label), `.nf-arrow` (↓ connector), `.nf-sentence` (main message), `.nf-visual` (component wrapper), `.nf-support` (explainer text), `.nf-action` (CTA wrapper). Added `.nf-centered` modifier for centered alignment.
- **All 9 sections rewritten**: Hero (Introduction), Expectations, Credibility, Capabilities, Selected Work, How We Work, Client Experience, About, Start (centered) — each using the 5-element flow structure with phase-a (topic+sentence) and phase-b (visual+support+action) reveal.
- **CSS cleanup**: Removed `.narration*`, `.split-layout*`, `.level-05`, `.principles-note`, `.capability-footnote`, `.process-footnote`, `.conv-footnote`, `.mlogos-footnote`, `.ws-footnote`, `.timeline*`, `.experience-stack`, `.invite-large`, `.invite-support`, `.status-hint`, `.timeline-footnote` classes. Removed `.vp-hero .inner{max-width:none}`. Updated `.inner` default to `min(92vw,800px)`.
- **JS updates**: Context memory messages updated to `"Topic — Sentence"` format. `ST` array updated (last entry `'invitation'`). Menu label "Hero" → "Introduction".
- **File size reduced**: ~1008 → ~956 lines.

### Session 16 — Workspace URL fix & conv-stack ID
- Fixed truncated Unsplash photo IDs in V08 workspace grid (`index.html:526-529`): photo IDs were cut off at `//auto=format`, replaced with valid Unsplash IDs for Planning, Design, Code, and Team images.
- Added `id="conv-stack"` to V07 conversation stack container (`index.html:502`) so JS finds it via `getElementById` instead of falling back to `querySelector('.conv-stack')`.

### Session 15 — theme.md rewrite
- Full document rewrite to reflect v1.2 architecture, design system, and constraints.
- Updated all sections: Project Identity, Architecture, Design System, Components, Animation, Constraints, Director's Briefs.
- Preserved all historical session entries (sessions 1-11), appended sessions 12-14.
- Removed Cinematic Experience System section (no longer maintained for current v1.2).
- Updated Director's Briefs to match 9 viewports.

---

### Session 24 — Foundation Alignment (v2.0)
- **Foundation files created**: `FOUNDATION_CONTEXT.md` (brand philosophy + visitor intent), `DESIGN_TOKENS.md` (frozen token system), `TYPOGRAPHY_SYSTEM.md` (frozen typography architecture), `HOMEPAGE_EXPERIENCE.md` (7-act homepage spec).
- **Font stack replaced**: Geist + Inter Tight + Instrument Serif + Fragment Mono → Manrope (primary) + IBM Plex Mono (secondary). IBM Plex Mono restored as official system font.
- **Color system replaced**: Old `--bg`, `--text-primary`, `--decision`, `--connected` → New `--color-surface: #FBFBFA`, `--color-content: #1A1C1E`, `--color-divider`, `--color-accent`, etc.
- **Spacing system changed**: Clamp-based → 8pt modular rhythm (`--space-xs` through `--space-legend`).
- **Noise opacity updated**: 2% → 4% (`--color-noise: rgba(26,28,30,0.04)`).
- **Cursor dot updated**: 5px → 6px. Ring.hover: 44px → 48px.
- **Easing curve updated**: `cubic-bezier(.22,1,.36,1)` → `cubic-bezier(0.16, 1, 0.3, 1)` (`--ease-out`).
- **Narrative structure**: 8 sandbox sections → 7-act psychological descent per HOMEPAGE_EXPERIENCE.md.
- **Border radius**: 4px default → 0px default (industrial). 4px maximum for minimal softening.
- **Brand positioning**: Expanded to include Sanskrit philosophical foundation (`FOUNDATION_CONTEXT.md`), visitor intent model (solution-aware vs problem-aware), and "Accountable Execution Partner" positioning.
- **Character budgets established**: Headline max 42 chars, Support max 160 chars, Label max 12 chars.
- **Typography ≤30% rule**: Canvas allocation enforced — 30% typography, 70% motion/interaction/whitespace.
- **`system-design-guide.md` created**: Engineering design doc covering scroll engine, cursor FSM, host FSM, component specs, and frozen token system.
- **`theme.md` updated**: All sections aligned to foundation files. Core principles, tokens, components, constraints, and pitfalls revised.

---

## 13. Director's Briefs (Per HOMEPAGE_EXPERIENCE.md)

These scenes exist in the Theme Prototype to validate system behaviors against the foundation. They are **not** page content — they validate the system from which all pages will be composed.

The narrative follows a 7-act psychological descent: Arrival → Recognition → Capability → Perspective → Evidence → People → Partnership.

### M01 — Greeting (ACT I: Arrival)
| Field | Value |
|---|---|
| **Narrative Purpose** | Establish immediate aesthetic authority. Signal precision and restraint. |
| **Primary Emotion** | Quiet confidence; entering a high-end architectural space |
| **Headline** | "UNIVENS" (wordmark, Manrope Semibold uppercase) |
| **Descriptor** | "Accountable Execution Partner" (IBM Plex Mono, 0.2em tracking) |
| **Visual** | High-frequency noise overlay (4% opacity) for tactile paper-like quality |
| **Action** | "Start" CTA (top-right, underlined, Manrope Medium 13px) |
| **Phase-a** | Brand emerges (opacity + 10px slide-up) |
| **Phase-b** | Descriptor (600ms delay) + CTA |
| **Layout** | Mathematical center-center. Full-screen 100vh × 100vw. Absolute void. |
| **Safe area** | 12vw horizontal, 15vh vertical. Gap between brand and descriptor: `--space-sm`. |
| **Easing** | `cubic-bezier(0.16, 1, 0.3, 1)` |

### M02 — Hero (ACT II: Recognition)
| Field | Value |
|---|---|
| **Narrative Purpose** | Immediate confirmation of relevance. Map to commercial intent. |
| **Primary Emotion** | Relief; cognitive ease of immediate alignment |
| **Headline** | "High-end execution for growing businesses." (Manrope Display LG Semibold) |
| **Support** | "We deliver the digital infrastructure and marketing precision required for high-stakes scale. Focused on Website Development and Digital Marketing." (Inter Tight Regular, max 65ch) |
| **Visual** | Asymmetric void — right half of screen empty |
| **Action** | None (pure recognition phase) |
| **Phase-a** | Anchor (slide-up 30px + fade) |
| **Phase-b** | Support (600ms delay, same transition) |
| **Layout** | Asymmetric editorial. Anchor at col-2/row-3, span-6. Support at col-2/row-10, span-5. |

### M03 — Capabilities (ACT III: Capability)
| Field | Value |
|---|---|
| **Narrative Purpose** | Demonstrate depth and precision of execution engine |
| **Primary Emotion** | Assurance; being in the hands of specialists |
| **Headline** | "Infrastructure for high-stakes scale." (Manrope Display MD Semibold) |
| **Capability 01** | DIGITAL INFRASTRUCTURE — High-performance website development engineered for conversion and speed |
| **Capability 02** | PRECISION ACQUISITION — Digital marketing and SEO focused on high-intent lead generation |
| **Capability 03** | GROWTH SYSTEM — Strategic consulting aligning digital assets with business objectives |
| **Visual** | System map layout. Capabilities as pillars, growth consulting as connecting tissue. |
| **Interaction** | Hover: label transitions to full opacity, 1px vertical divider illuminates left |
| **Entrance** | Staggered: Anchor → Capabilities one-by-one (200ms stagger) |

### M04 — Perspective (ACT IV: Perspective)
| Field | Value |
|---|---|
| **Narrative Purpose** | Shift mindset from "help" to "systemic accountability" |
| **Primary Emotion** | Cognitive shift |
| **Headline** | TBD per HOMEPAGE_EXPERIENCE.md |
| **Visual** | Philosophy statement + visual metaphor for growth consulting |
| **Layout** | Narrative anchor + supporting philosophy |

### M05 — Evidence (ACT V: Evidence)
| Field | Value |
|---|---|
| **Narrative Purpose** | Empirical proof of outcome over promise |
| **Primary Emotion** | Confidence |
| **Visual** | Filterable case studies / metrics grid. All statistics in IBM Plex Mono. |
| **Layout** | Editorial evidence wall |

### M06 — Team (ACT VI: People)
| Field | Value |
|---|---|
| **Narrative Purpose** | Humanize the engine and establish founder alignment |
| **Primary Emotion** | Connection |
| **Visual** | Team introduction + founder alignment |

### M07 — Process (ACT VII: Partnership)
| Field | Value |
|---|---|
| **Narrative Purpose** | Show the engagement journey from conversation to delivery |
| **Primary Emotion** | Trust in process |
| **Visual** | Expandable timeline with engagement events. IBM Plex Mono for all temporal labels. |

### M08 — Industries (ACT VII: Partnership)
| Field | Value |
|---|---|
| **Narrative Purpose** | Demonstrate breadth of domain experience |
| **Visual** | Industry grid / logo wall |

### M09 — Founder Note (ACT VI: People)
| Field | Value |
|---|---|
| **Narrative Purpose** | Personal credibility — founder speaks directly to the visitor |
| **Primary Emotion** | Trust |
| **Visual** | Typographic note from founder |

### M10 — Conversation (ACT VII: Partnership)
| Field | Value |
|---|---|
| **Narrative Purpose** | Transition from observation to high-intent conversation |
| **Primary Emotion** | Readiness, openness |
| **Headline** | "Let's begin with your objective." |
| **Visual** | Input field with cycling placeholders + "Start the Conversation" CTA |
| **Response** | "Response within 24 hours." |
| **CTA** | Manrope 600, sentence case — "Start a conversation" |
