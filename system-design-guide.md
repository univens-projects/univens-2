# Univens Experience System — System Design Guide

> **Document Type:** Engineering Design Doc
> **Status:** Draft v2.0 (aligned to Foundation v1.0)
> **Audience:** Engineering, Design, Product
> **Foundation Alignment:** FOUNDATION_CONTEXT.md · DESIGN_TOKENS.md · TYPOGRAPHY_SYSTEM.md · HOMEPAGE_EXPERIENCE.md

---

## 1. Executive Summary

**Univens** is a scroll-driven narrative experience that functions as a brand's "Theme Prototype" — a single-page interactive sandbox that validates visual, motion, and interaction language against a frozen foundation.

The system is built on three immovable pillars:
1. **Visitor Intent First** — Visitors arrive with intent. The experience respects and confirms that intent before expanding perception.
2. **Absorption Model** — Typography occupies ≤30% of canvas; motion and whitespace carry the emotional weight. The visitor absorbs, not reads.
3. **Deterministic Design** — Every token (color, space, motion, type) is drawn from a frozen token system. No arbitrary values.

### 1.1 Key Metrics

| Metric | Target |
|--------|--------|
| Time to Interactive | < 2.5s (3G) |
| First Contentful Paint | < 1.5s |
| Scroll FPS | 60fps sustained |
| Bundle Size | Single HTML < 1300 lines |
| Dependencies | Zero (no frameworks, no build step) |
| Design Token Variance | 0% (all values from DESIGN_TOKENS.md) |

### 1.2 System Boundaries

```
┌──────────────────────────────────────────────────┐
│                  Univens System                   │
│  ┌────────────┐  ┌────────────┐  ┌────────────┐ │
│  │ Scroll     │  │ Cursor     │  │ Host FSM   │ │
│  │ Engine     │  │ Subsystem  │  │ Subsystem  │ │
│  └─────┬──────┘  └─────┬──────┘  └─────┬──────┘ │
│        │               │               │        │
│  ┌─────▼───────────────▼───────────────▼──────┐ │
│  │         Interactive Components             │ │
│  │  ┌──────┐┌──────┐┌──────┐┌──────┐┌──────┐ │ │
│  │  │M01   ││M02   ││M03   ││M04   ││M05   │ │ │
│  │  │Arri- ││Hero  ││Capa- ││Persp.││Evi-  │ │ │
│  │  │val   ││      ││bility││      ││dence │ │ │
│  │  └──────┘└──────┘└──────┘└──────┘└──────┘ │ │
│  │  ┌──────┐┌──────┐┌──────┐┌──────────┐     │ │
│  │  │M06   ││M07   ││M08   ││ M09/M10  │     │ │
│  │  │Team  ││Proc. ││Ind.  ││Founder + │     │ │
│  │  │      ││      ││      ││Conv.     │     │ │
│  │  └──────┘└──────┘└──────┘└──────────┘     │ │
│  └────────────────────────────────────────────┘ │
│                                                  │
│  ┌────────────────────────────────────────────┐ │
│  │         Frozen Design Token System          │ │
│  │  Colors · Type · Space · Motion · z-Index  │ │
│  └────────────────────────────────────────────┘ │
└──────────────────────────────────────────────────┘
```

---

## 2. Technical Architecture

### 2.1 Scroll Architecture: Fixed-Stage + Spacer

This is the core architectural decision and is immovable. The content layer (`.stage`) is `position: fixed` and never moves. A transparent spacer div generates the actual scroll distance. JavaScript maps scroll position to section opacity.

```
┌─────────────────────────────────────────────┐
│  Viewport                                    │
│  ┌─────────────────────────────────────────┐ │
│  │  .stage (position: fixed, z-index: 1)   │ │
│  │  ┌───────────────────────────────────┐  │ │
│  │  │  .section-block × N               │  │ │
│  │  │  ┌─────────────────────────────┐ │  │ │
│  │  │  │  opacity: 0→1 (smoothstep) │ │  │ │
│  │  │  │  pointer-events: auto/none  │ │  │ │
│  │  │  │  .phase-a / .phase-b       │ │  │ │
│  │  │  └─────────────────────────────┘ │  │ │
│  │  └───────────────────────────────────┘  │ │
│  ├─────────────────────────────────────────┤ │
│  │  #spacer (height: N × ~125vh)           │ │
│  │  pointer-events: none                   │ │
│  ├─────────────────────────────────────────┤ │
│  │  footer (z-index: 10)                   │ │
│  └─────────────────────────────────────────┘ │
└─────────────────────────────────────────────┘
```

**Scroll Math:**

| Parameter | Value | Description |
|-----------|-------|-------------|
| Fade-in window | `diff -0.18 → 0` | 18vh budget, smoothstep |
| Full visibility | `diff 0 → 0.82` | 82vh budget |
| Fade-out window | `diff 0.82 → 0.95` | 13vh budget, smoothstep |
| Phase-a threshold | `lp > 0.02` | Content reveals early |
| Phase-b threshold | `lp > 0.1` | UI reveals later |
| Smoothstep function | `t²(3-2t)` | Cubic Hermite interpolation |

### 2.2 Rendering Pipeline

```
User Scroll
    │
    ▼
wheel/keyboard event
    │
    ├──► snapLock check (prevent double-fire)
    │
    ├──► wheel: compute direction, snapTo(n)
    │       └──► requestAnimationFrame loop
    │               └──► cubic-bezier(0.16, 1, 0.3, 1) easing (800ms)
    │                       └──► window.scrollTo()
    │
    └──► scroll event (passive)
            └──► requestAnimationFrame (schedU)
                    └──► updateSlides()
```

### 2.3 Component Initialization Lifecycle

```
DOMContentLoaded
    │
    ├──► Preloader: brand emerge → phrase cycle → hide
    ├──► updateSlides() (initial render)
    ├──► cacheTargets() (cursor magnetic targets)
    │
    └──► IIFE Components (error-wrapped):
            ├──► M01: Mechanical brand reveal
            ├──► M02: Hero narrative anchor
            ├──► M03: Capability system map
            ├──► M04: Perspective shift
            ├──► M05: Evidence/metrics wall
            ├──► M06: Team / founder
            ├──► M07: Process timeline
            ├──► M08: Industries
            ├──► M09: Founder note
            └──► M10: Conversation input
```

All components initialize via `try{...}catch(e){}` IIFEs — intentional isolation so a single broken component never takes down the entire experience.

---

## 3. Subsystem Design: Scroll Engine

### 3.1 State

```
scrollProgress: number (0–1)    // global, normalized
snapLock: boolean               // prevents re-entry during animation
vpProgress: number[]            // per-section local progress (0–1)
prefersReducedMotion: boolean   // from media query
```

### 3.2 Core Loop: `updateSlides()`

Executed every rAF tick during scroll. No dependencies on external animation libraries.

```javascript
function updateSlides() {
  const maxScroll = spacer.offsetHeight - window.innerHeight;
  const progress = Math.min(1, window.scrollY / maxScroll);
  scrollProgress = progress;
  const rawIndex = progress * (TOTAL - 1);

  sections.forEach((sec, i) => {
    const diff = rawIndex - i;

    // Opacity with smoothstep
    let o;
    if (diff < -0.18) o = 0;
    else if (diff < 0) o = smoothFade((diff + 0.18) / 0.18);
    else if (diff < 0.82) o = 1;
    else if (diff < 0.95) o = 1 - smoothFade((diff - 0.82) / 0.13);
    else o = 0;

    sec.style.opacity = o;
    sec.style.pointerEvents = o > 0.5 ? 'auto' : 'none';
    sec.classList.toggle('active', o > 0.5);
  });
}
```

### 3.3 Snap Scroll

Wheel and keyboard events are intercepted to snap to the nearest section with a cubic-bezier ease.

```
snapTo(i):
    1. Calculate targetY = (i / (TOTAL-1)) * maxScroll
    2. Animate window.scrollTo() over 800ms
    3. Easing: cubic-bezier(0.16, 1, 0.3, 1)  ← Standard premium ease
    4. Reduced-motion fallback: immediate scrollTo (550ms)
    5. snapLock prevents re-entry during animation
```

### 3.4 Edge Cases

| Scenario | Handling |
|----------|----------|
| Fast scroll (>0.5px/ms) | Collapses phase delays to 0 |
| Window resize | `updateSlides()` re-runs, recalculates maxScroll |
| Address bar (mobile) | `100vh` accounts for viewport changes |
| Reduced motion | Snap scroll falls back, phase delays eliminated |

---

## 4. Subsystem Design: Smart Cursor

### 4.1 Architecture

```
Input: mousemove events
    │
    ▼
[mx, my] (raw mouse position)
    │
    ├──► Dot: instant follow (no spring), 6px core
    │       └──► transform: translate(mx, my) scale(ds)
    │
    └──► Ring: spring-physics target, 28px
            │
            ├──► Magnetic pull (45px radius)
            │       └──► Compute pull vector from cached targets
            │
            └──► Spring: SK=0.12, SD=0.70
                    └──► Update [cx, cy] each frame
                            └──► transform: translate(cx, cy)
```

### 4.2 Spring Physics

```javascript
const SK = 0.12;  // Stiffness
const SD = 0.70;  // Damping

// Each frame:
const tx = mx + pullX;          // Target = mouse + magnetic offset
const ty = my + pullY;
const ax = (tx - cx) * SK - vx * SD;  // Acceleration
const ay = (ty - cy) * SK - vy * SD;
vx += ax; vy += ay;             // Velocity
cx += vx; cy += vy;             // Position
```

**Why spring over lerp?** Spring physics produces organic follow-behind motion with velocity-based overshoot. Lerp produces uniform, robotic movement. The damping ratio (0.70) is tuned for critical damping — fast response without oscillation.

### 4.3 Ring States

| State | Class | Size | Border | Background | Trigger |
|-------|-------|------|--------|------------|---------|
| Default | — | 28px | 1.2px, 65% white | transparent | No interaction |
| Interactive | `.hover` | 48px | 90% white | 7% white fill | Over button/link/stage/node |
| Input | `.input` | 18px | 30% white | transparent | Input focused |
| Thinking | `.thinking` | 28px | pulsating | oscillating opacity | System processing |
| Disabled | — | hidden | — | — | Non-interactive context |

### 4.4 Engagement Arc

The ring displays a conic-gradient arc proportional to how many interactive elements the user has explored in the current section.

### 4.5 Particle Trail

- Spawned when scroll/velocity > 0.3px/frame
- 2px white dots with `mix-blend-mode: difference`
- 0.4s lifetime with linear opacity fade
- Pooled allocation (no GC pressure)

### 4.6 Edge Cases

| Scenario | Handling |
|----------|----------|
| Mobile (<1024px) | Entire cursor hidden via CSS `display:none` |
| Mouse leaves window | Last position persists, idle timer starts |
| Touch devices | No touch events tracked; cursor never shown |

---

## 5. Subsystem Design: Host Intelligence FSM

### 5.1 State Machine Diagram

```
                    ┌─────────────────┐
                    │    ARRIVED       │
                    └────────┬────────┘
                             │ tick: 600ms elapsed
                             ▼
                    ┌─────────────────┐
              ┌────►│    WELCOME       │◄──── section change (unseen)
              │     └────────┬────────┘
              │              │
              │       ┌──────┴──────┐
              │       │             │
              │       ▼             ▼
              │  ┌──────────┐ ┌──────────┐
              │  │ HOVERING │ │EXPLORING │
              │  └────┬─────┘ └────┬─────┘
              │       │            │
              │       ▼            ▼
              │  ┌──────────────────────┐
              │  │     OBSERVING         │
              │  └──────┬───────┬───────┘
              │         │       │
              │         │       └──── section > 10s + interactions
              │         ▼               
              │  ┌────────────┐    ┌────┴─────┐
              │  │ RETURNING  │    │ DEEP_DIVE│
              │  └─────┬──────┘    └────┬─────┘
              │        │               │
              │        ▼               ▼
              │  ┌──────────────────────┐
              │  │     OBSERVING         │
              │  └──────┬───────┬───────┘
              │         │       │
              │         │ section = last act
              │         ▼
              │  ┌──────────────┐
              │  │READY_TO_LEAVE│
              │  └──────┬───────┘
              └─────────┴──────────────┘
```

### 5.2 State Data Model

```javascript
H = {
  state: 'ARRIVED',
  section: -1,
  entry: timestamp,
  lastAct: timestamp,
  seen: Set<sectionIndex>,
  rvs: Map<sectionIndex, returnCount>,
  hoverEl: Element|null,
  clickEl: Element|null,

  D: {
    arrive: 600,
    welcome: 5000,
    hover: 4000,
    explore: 3500,
    reflect: 4000,
    deep: 5000,
    idle: 8000
  },

  p: {
    sectionEntry: timestamp,
    sectionInts: 0,
    allInts: 0,
    deepShown: Set<sectionIndex>,
    ints: { caps: [], stages: [], projects: [], topics: [], events: [] }
  }
};
```

### 5.3 Message Architecture

Each scene has a message object with 5 variants:

```javascript
MSGS[section] = {
  w:    'Welcome message on section entry',
  g:    'Guidance during hover/exploration',
  r:    'Return message for returning visitors',
  deep: 'Deep dive after significant exploration',
  ctx:  function(el) { /* context-aware message */ },
  ack:  function(el) { /* acknowledgment after click */ }
};
```

---

## 6. Interactive Component Specifications

### 6.1 M01 — Arrival / Greeting

| Property | Specification |
|----------|--------------|
| Narrative Purpose | Establish immediate aesthetic authority. Signal precision and restraint. |
| Primary Emotion | Quiet confidence; the feeling of entering a high-end architectural space |
| Composition | Mathematical center-center. Full-screen 100vh × 100vw. |
| Typography | Brand: Manrope Semibold Uppercase. Descriptor: IBM Plex Mono Regular Uppercase (0.2em tracking). |
| Visual | Noise overlay at 0.04 opacity for tactile paper-like quality |
| Action | "Start" CTA (top-right) — Geist Medium, 13px, underlined |
| Safe Area | 12vw horizontal, 15vh vertical |
| Whitespace | Extreme. The void is the primary design element. |
| Entrance | Mechanical reveal: noise settles → Brand emerges (opacity + 10px slide-up) → Descriptor emerges 600ms later → CTA fades in |
| Easing | `cubic-bezier(0.16, 1, 0.3, 1)` |

### 6.2 M02 — Hero / Recognition

| Property | Specification |
|----------|--------------|
| Narrative Purpose | Immediate confirmation of relevance. Map to commercial intent (Web Dev, Digital Marketing). |
| Primary Emotion | Relief; cognitive ease of immediate alignment |
| Composition | Asymmetric editorial. Anchor left-aligned, right half is void. |
| Typography | Anchor: Manrope Display LG Semibold. Support: Inter Tight Regular (max 65ch). |
| Entrance | Sequential reveal: Anchor (slide-up 30px + fade) → Support (600ms delay, same transition) |
| Easing | `cubic-bezier(0.16, 1, 0.3, 1)` |

### 6.3 M03 — Capabilities

| Property | Specification |
|----------|--------------|
| Narrative Purpose | Demonstrate depth and precision of execution engine |
| Primary Emotion | Assurance; being in the hands of specialists |
| Composition | Distributed editorial / technical specification. System map layout — capabilities as pillars, growth consulting as connecting tissue. |
| Typography | Anchor: Manrope Display MD Semibold. Labels: IBM Plex Mono Uppercase 11px (0.1em tracking). Descriptions: Inter Tight Regular 15px. |
| Interaction | Hover: label transitions to full opacity, 1px vertical divider illuminates to the left |
| Entrance | Staggered reveal: Anchor → Capabilities one-by-one (200ms stagger) |

### 6.4 M04 — Perspective

| Property | Specification |
|----------|--------------|
| Narrative Purpose | Shift mindset from "help" to "systemic accountability" |
| Composition | Narrative anchor + supporting philosophy statement + visual metaphor |

### 6.5 M05 — Evidence

| Property | Specification |
|----------|--------------|
| Narrative Purpose | Empirical proof of outcome over promise |
| Visual | Filterable case studies / metrics grid |
| Metrics | Statistics in IBM Plex Mono. Labels in Fragment Mono uppercase. |

### 6.6 M06 — Team

| Property | Specification |
|----------|--------------|
| Narrative Purpose | Humanize the engine and establish founder alignment |

### 6.7 M07 — Process

| Property | Specification |
|----------|--------------|
| Narrative Purpose | Show the engagement journey from conversation to delivery |
| Interaction | Expandable timeline events |

### 6.8 M08 — Industries

| Property | Specification |
|----------|--------------|
| Narrative Purpose | Demonstrate breadth of domain experience |

### 6.9 M09 — Founder Note

| Property | Specification |
|----------|--------------|
| Narrative Purpose | Personal credibility. The founder speaks directly. |

### 6.10 M10 — Conversation

| Property | Specification |
|----------|--------------|
| Narrative Purpose | Transition from observation to high-intent conversation |
| Action | Input field with cycling placeholders + CTA |
| Response | "Within 24 hours." |

---

## 7. Design Token System (FROM FROZEN DESIGN_TOKENS.md)

### 7.1 Color System

High-contrast, low-saturation palette. Bone surfaces, Deep Black content.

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

**Variants:**
- **Hover:** `opacity: 0.6` for interactive elements
- **Disabled:** `--color-divider` for text, `opacity: 0.4` for elements
- **Active:** Full saturation of `--color-content`

### 7.2 Typography System

| Family | Role | Weights |
|--------|------|---------|
| `Manrope` | Primary — narrative, editorial, UI | 300, 400, 500, 600, 700 |
| `IBM Plex Mono` | Secondary — technical data, markers, labels | 400, 500 |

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

**Type Scale:**

| Element | Desktop | Tablet | Mobile |
|---------|---------|--------|--------|
| Hero | 52px | 44px | 34px |
| Section Narrative Anchor | 36px | 32px | 28px |
| Supporting | 20px | 18px | 16px |
| Body | 16px | 16px | 15px |
| Label | 12px | 12px | 11px |

**Weights (frozen):**
- 300: Light thoughts
- 400: Body
- 500: Buttons
- 600: Subheadings
- 700: Narrative Anchors
- **800 and 900: Forbidden** — too loud

**Character Budget (frozen):**
- Headline: max 42 characters
- Support: max 160 characters
- Label: max 12 characters

**Reading Width:** 65ch maximum. Hero: 10–12 words/line, max 4 lines.

### 7.3 Spacing System (8pt Modular Rhythm)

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

### 7.4 Layout Tokens

| Token | Value | Usage |
|-------|-------|-------|
| `--grid-cols` | 12 | Base column count |
| `--grid-gutter` | 24px | Column gap |
| `--poster-padding-x` | 12vw | Safe area horizontal |
| `--poster-padding-top` | 100px | Safe area top (nav clearance) |
| `--poster-padding-bottom` | 15vh | Safe area bottom |
| `--content-max-width` | 1440px | Maximum viewport width |
| `--narrative-width` | 60% | Primary narrative focal area |
| `--visual-width` | 40% | Supporting visual area |

### 7.5 Border System

| Token | Value |
|-------|-------|
| `--border-thin` | 1px |
| `--border-medium` | 2px |
| `--border-radius-none` | 0px (Default — industrial, sharp) |
| `--border-radius-sm` | 4px (Minimal softening) |
| `--stroke-opacity` | 0.08 |

### 7.6 Elevation

| Token | Value |
|-------|-------|
| `--elevation-0` | none (Default) |
| `--elevation-1` | 0 2px 4px rgba(0,0,0,0.05) |
| `--elevation-2` | 0 10px 20px rgba(0,0,0,0.1) |

### 7.7 Motion Tokens

**Durations:**
| Token | Value | Usage |
|-------|-------|-------|
| `--duration-fast` | 200ms | Immediate feedback, hovers |
| `--duration-normal` | 400ms | Standard transitions |
| `--duration-slow` | 800ms | Narrative reveals |
| `--duration-immersive` | 1600ms | Cinematic scene shifts |

**Easing Curves:**
| Token | Value |
|-------|-------|
| `--ease-out` | `cubic-bezier(0.16, 1, 0.3, 1)` — Standard premium ease |
| `--ease-linear` | `linear` — Deterministic loops |
| `--ease-in-out` | `cubic-bezier(0.42, 0, 0.58, 1)` — Smooth transitions |

### 7.8 Opacity Tokens

| Token | Value |
|-------|-------|
| `--opacity-0` | 0 |
| `--opacity-20` | 0.2 |
| `--opacity-40` | 0.4 |
| `--opacity-60` | 0.6 |
| `--opacity-80` | 0.8 |
| `--opacity-100` | 1 |

### 7.9 Blur Tokens

| Token | Value |
|-------|-------|
| `--blur-none` | 0px |
| `--blur-sm` | 4px |
| `--blur-md` | 12px |
| `--blur-lg` | 24px |

### 7.10 Cursor States

| State | Behavior | Visual |
|-------|----------|--------|
| Default | Standard pointer | 6px core, 28px ring |
| Interactive | Magnetic pull | Ring expands to 48px |
| Thinking | Pulsing animation | Ring oscillates opacity |
| Disabled | No response | Ring vanishes |

### 7.11 Z-Index System

| Token | Value | Layer |
|-------|-------|-------|
| `--z-ambient` | -1 | Noise, background patterns |
| `--z-scene` | 1 | Base scene content |
| `--z-visual` | 2 | Floating visuals, diagrams |
| `--z-anchor` | 3 | Primary headings, text |
| `--z-footer` | 10 | Epilogue / Footer |
| `--z-overlay` | 100 | Modals, full-screen overlays |
| `--z-nav` | 200 | Navigation |
| `--z-cursor` | 1000 | The Cursor |

### 7.12 Component States

| State | Opacity | Border | Scale |
|-------|---------|--------|-------|
| Default | 1.0 | `--border-thin` | 1.0 |
| Hover | 0.6 | `--border-medium` | 1.0 |
| Pressed | 1.0 | `--border-medium` | 0.98 |
| Focused | 1.0 | `--color-content` | 1.0 |
| Disabled | 0.4 | `--color-divider` | 1.0 |

### 7.13 Interaction Tokens

| Token | Value |
|-------|-------|
| `--interact-distance` | 4px |
| `--interact-delay` | 100ms |
| `--interact-scale` | 0.98 |

### 7.14 Narrative Tokens

| Token | Value | Usage |
|-------|-------|-------|
| `--scene-reading-time` | 8s | Target duration per scene |
| `--narrative-delay-short` | 400ms | Micro-stagger |
| `--narrative-delay-medium` | 800ms | Standard stagger |
| `--narrative-delay-long` | 1200ms | Major stagger |
| `--anchor-reveal-delay` | 0ms | Entry timing for anchor |
| `--support-reveal-delay` | 600ms | Entry timing for support |
| `--visual-reveal-delay` | 1200ms | Entry timing for visual |

---

## 8. Performance Budget

### 8.1 Animation Performance

| Animation | Cost | Optimization |
|-----------|------|-------------|
| Section opacity transitions | CSS property, GPU-composited | `will-change: opacity` on sections |
| Cursor spring physics | JS rAF, no DOM writes | Batched style updates |
| Cursor particle trail | DOM writes, pooled elements | Object pool avoids GC |
| Mechanical reveals | CSS transforms + opacity | GPU-composited properties only |

### 8.2 Memory

| Concern | Approach |
|---------|----------|
| Particle pool | Max ~20 active particles, pooled |
| DOM nodes | ~300 total (static + generated) |
| Event listeners | Delegated where possible; ~50 direct listeners |
| Resize handlers | Single listener per component |

### 8.3 Loading

| Resource | Strategy |
|----------|----------|
| Google Fonts (Manrope + IBM Plex Mono) | `preconnect` + `preconnect` crossorigin |
| SVG noise | Data URI (inline, no network request) |
| Script | Inline, no blocking external resources |
| Images | Zero image dependencies |

---

## 9. Error Handling Strategy

| Failure Mode | Handling |
|-------------|----------|
| Single component JS error | Caught by `try{...}catch(e){}` IIFE — other components unaffected |
| Missing DOM element | Null check before initialization |
| Font load failure | Fallback stacks defined in `font-family` declarations |
| Resize during animation | `updateSlides()` recalcs on next rAF |
| Browser does not support backdrop-filter | `@supports` guard; solid background fallback |
| Reduced motion preference | `prefers-reduced-motion` media query; snap duration reduced to 550ms |
| Tab becomes hidden | `visibilitychange` immediately hides preloader |

---

## 10. Integration Points

### 10.1 Component Communication

```
Scroll Engine ───► updateSlides()
    │                    │
    │                    ├──► sections[i].style.opacity
    │                    ├──► sections[i].classList.toggle('active')
    │                    ├──► .phase-a/b .reveal toggling
    │                    ├──► prgDot.style.top
    │                    ├──► nav.classList.toggle('scrolled')
    │                    └──► onSectionChange(si) → Host FSM
    │
    └──► snapTo(i) on wheel/key
            └──► rAF loop → window.scrollTo()

Host FSM
    ├──► H.section ← monkey-patched updateSlides()
    ├──► onHostHover(el) ← mouseenter
    ├──► onHostUnhover() ← mouseleave (80ms debounce)
    └──► onHostSelect(el) ← click

Cursor
    ├──► mousemove → mx, my
    ├──► cacheTargets() → magnetic pull array
    └──► scroll sv → velocity-based particles
```

### 10.2 Global Variables

| Variable | Type | Owner |
|----------|------|-------|
| `scrollProgress` | number (0–1) | Scroll Engine |
| `H` | Host FSM object | Host Intelligence |
| `TOTAL` | number | Constants |
| `vpProgress` | number[] | Scroll Engine |
| `sv` | number | Cursor (scroll velocity) |

---

## 11. Testing Strategy

### 11.1 Functional Tests

| Component | Test Case | Expected |
|-----------|-----------|----------|
| Scroll Engine | Scroll to section 3 | Section at index 3 has `opacity: 1` |
| Snap Scroll | Press ArrowDown | Snaps to next section within 800ms |
| Cursor | Hover over button | Ring expands to 48px, `.hover` class added |
| Host FSM | Enter section unseen | Welcome message shown |
| Cursor | Dot size | 6px core at all times |
| Noise | Opacity | 0.04 (frozen token) |

### 11.2 Token Compliance Tests

| Token | Expected Value | Method |
|-------|---------------|--------|
| `--color-surface` | `#FBFBFA` | `getComputedStyle(document.documentElement)` |
| Noise opacity | 0.04 | CSS checker |
| Font stack | Manrope + IBM Plex Mono | Font load verification |
| Paragraph width | ≤ 65ch | Layout clamp check |

### 11.3 Regression Checks

- Each section maintains correct opacity at all scroll positions
- Phase content reveals in correct order (phase-a before phase-b)
- Cursor states switch correctly between default/interactive/input
- Host messages update on section change
- Mobile (<768px) hides cursor
- Preloader hides after animation completes
- Fonts load: Manrope for narrative, IBM Plex Mono for labels

---

## 12. Appendix: Narrative Architecture

| Act | Module | Narrative Purpose | Phase-a | Phase-b |
|-----|--------|-------------------|---------|---------|
| I: Arrival | M01 — Greeting | Establish aesthetic authority | Brand + Descriptor | "Start" CTA |
| II: Recognition | M02 — Hero | Confirm relevance to visitor intent | Anchor + Support | — |
| III: Capability | M03 — Capabilities | Demonstrate depth | Headline | System map |
| IV: Perspective | M04 — Perspective | Shift to systemic thinking | Philosophy statement | Visual metaphor |
| V: Evidence | M05 — Evidence | Empirical proof | Headline | Case grid + metrics |
| VI: People | M06 — Team + M09 — Founder | Humanize the engine | Team intro | Founder note |
| VII: Partnership | M07 — Process + M08 — Industries + M10 — Conversation | Invite conversation | Process + Industries | Contact input |

---

## 13. Appendix: z-Index Layer Map

| Layer | z-index | Token | Description | Pointer Events |
|-------|---------|-------|-------------|----------------|
| Noise | -1 | `--z-ambient` | Background texture (0.04 opacity) | none |
| Scene | 1 | `--z-scene` | Base section content | auto/none per section |
| Visuals | 2 | `--z-visual` | Floating diagrams, maps | auto |
| Anchor text | 3 | `--z-anchor` | Primary headings | none |
| Footer | 10 | `--z-footer` | Contact info | auto |
| Overlay | 100 | `--z-overlay` | Modals | auto when open |
| Nav | 200 | `--z-nav` | Logo + hamburger | none on nav, auto on children |
| Cursor | 1000 | `--z-cursor` | Dot + ring + particles | none |

---

## 14. Appendix: Visitor Intent Model

From FOUNDATION_CONTEXT.md — the experience structure is driven by visitor intent, not brand storytelling.

### Group A: Solution-Aware
> "I know what I need. I need someone who can do it properly."
- Website Development
- Digital Marketing
- Branding, SEO, Automation, CRM, Business Technology

### Group B: Problem-Aware
> "I have a business problem. I need an expert who already knows how to solve it."
- Website not converting
- Marketing not generating leads
- Growth stalled, operations inefficient

### Trust Progression
```
Capability → Thinking → Evidence → Reliability → Relationship
```
The homepage MUST follow this order. Testimonials alone MUST NOT establish trust.

### Decision Rule (every implementation)
1. Does this immediately tell visitors they are in the right place?
2. Does this strengthen confidence?
3. Does this communicate reliability?
4. Does this reinforce our hero services?
5. Does this naturally expand perception toward Growth Consulting?

---

## 15. Change Log

| Date | Version | Change |
|------|---------|--------|
| Current | v2.0 | Aligned to Foundation v1.0 — new tokens, typography, brand philosophy, 7-act narrative structure |
| Previous | v1.0 | Original system-design-guide.md with 8-section UI-first architecture |
