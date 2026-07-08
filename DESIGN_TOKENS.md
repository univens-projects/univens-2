# DESIGN TOKENS
**Version**: 1.0
**Status**: FROZEN
**Philosophy**: Editorial, Industrial, Asymmetric. High Void. Precision over Ornament.

---

## 1. Color System
High-contrast, low-saturation palette. Bone surfaces, Deep Black content.

| Token | Value (HEX) | RGB | Usage |
| :--- | :--- | :--- | :--- |
| `--color-surface` | `#FBFBFA` | `251, 251, 250` | Primary background, a warm bone white. |
| `--color-content` | `#1A1C1E` | `26, 28, 30` | Primary text, headings, and core elements. |
| `--color-muted` | `rgba(26, 28, 30, 0.6)` | `26, 28, 30, 0.6` | Secondary text, labels, and hints. |
| `--color-divider` | `rgba(26, 28, 30, 0.08)` | `26, 28, 30, 0.08` | Structural lines, borders, and grids. |
| `--color-accent` | `#1A1C1E` | `26, 28, 30` | Reserved for critical interactive focus. |
| `--color-interactive` | `#1A1C1E` | `26, 28, 30` | Primary buttons, active states. |
| `--color-success` | `#2D5A27` | `45, 90, 39` | Verified states, success indicators. |
| `--color-warning` | `#A67C00` | `166, 124, 0` | Cautionary alerts, pending states. |
| `--color-danger` | `#B22222` | `178, 34, 34` | Error states, critical failure. |
| `--color-overlay` | `rgba(251, 251, 250, 0.8)` | `251, 251, 250, 0.8` | Modals, overlays, blurred backgrounds. |
| `--color-noise` | `rgba(26, 28, 30, 0.04)` | `26, 28, 30, 0.04` | Texture overlay for industrial feel. |

### Variants
- **Hover**: `opacity: 0.6` for interactive elements.
- **Disabled**: `--color-divider` for text, `opacity: 0.4` for elements.
- **Active**: Full saturation of `--color-content`.

---

## 2. Typography Tokens
Editorial rigor. No arbitrary sizing.

### Families
- `--font-primary`: `'Manrope', sans-serif` (Geometric, authoritative)
- `--font-system`: `'IBM Plex Mono', monospace` (Technical, precise)

### Weights
- `--weight-light`: `300`
- `--weight-regular`: `400`
- `--weight-medium`: `500`
- `--weight-semibold`: `600`
- `--weight-bold`: `700`

### Type Scale
| Token | Size | Line Height | Letter Spacing | Usage |
| :--- | :--- | :--- | :--- | :--- |
| `--size-hero` | `52px` | `1.05` | `-0.02em` | Main Narrative Anchors |
| `--size-anchor` | `36px` | `1.05` | `-0.01em` | Section Headings |
| `--size-support` | `20px` | `1.45` | `normal` | Subheadings, Lead paragraphs |
| `--size-body` | `16px` | `1.45` | `normal` | Standard reading text |
| `--size-label` | `12px` | `1.5` | `0.15em` | Meta, Labels, Technical data |

### Layout Constraints
- `--reading-width`: `65ch` (Optimal reading measure)
- `--max-paragraph-width`: `60ch`
- `--max-line-length`: `80ch`

---

## 3. Spacing System
8pt Modular Rhythm. No arbitrary pixels.

| Token | Value | Usage |
| :--- | :--- | :--- |
| `--space-xs` | `4px` | Micro-gaps, tight labels |
| `--space-sm` | `8px` | Small element gaps |
| `--space-md` | `16px` | Component internal padding |
| `--space-lg` | `24px` | Standard element spacing |
| `--space-xl` | `32px` | Sectional gaps, large margins |
| `--space-xxl` | `48px` | Major content breaks |
| `--space-huge` | `64px` | Scene transitions, void spaces |
| `--space-epic` | `96px` | Extreme void, high-end editorial |
| `--space-legend` | `128px` | Hero margins |

---

## 4. Layout Tokens
Deterministic alignment via the 12x12 Grid.

| Token | Value | Usage |
| :--- | :--- | :--- |
| `--grid-cols` | `12` | Base column count |
| `--grid-gutter` | `24px` | Column gap |
| `--poster-padding-x` | `12vw` | Safe area horizontal |
| `--poster-padding-top` | `100px` | Safe area top (Navigation) |
| `--poster-padding-bottom`| `15vh` | Safe area bottom (Breathing room) |
| `--content-max-width` | `1440px` | Maximum viewport width |
| `--narrative-width` | `60%` | Primary narrative focal area |
| `--visual-width` | `40%` | Supporting visual area |

---

## 5. Border System
Industrial and minimal.

| Token | Value | Usage |
| :--- | :--- | :--- |
| `--border-thin` | `1px` | Default dividers, borders |
| `--border-medium` | `2px` | Active focus, highlighted nodes |
| `--border-radius-none` | `0px` | Industrial, sharp edges (Default) |
| `--border-radius-sm` | `4px` | Minimal softening |
| `--stroke-opacity` | `0.08` | Default divider opacity |

---

## 6. Elevation System
Flat by design. Depth is communicated via contrast and overlap.

| Token | Value | Usage |
| :--- | :--- | :--- |
| `--elevation-0` | `none` | Base layer (Default) |
| `--elevation-1` | `0 2px 4px rgba(0,0,0,0.05)` | Subtle lift for interactive elements |
| `--elevation-2` | `0 10px 20px rgba(0,0,0,0.1)` | Modals, high-priority overlays |

---

## 7. Motion Tokens
Mechanical and deterministic.

### Durations
| Token | Value | Usage |
| :--- | :--- | :--- |
| `--duration-fast` | `200ms` | Immediate feedback, hovers |
| `--duration-normal` | `400ms` | Standard transitions |
| `--duration-slow` | `800ms` | Narrative reveals |
| `--duration-immersive` | `1600ms` | Cinematic scene shifts |

### Easing Curves
- `--ease-out`: `cubic-bezier(0.16, 1, 0.3, 1)` (The "Standard" - snap and settle)
- `--ease-linear`: `linear` (Deterministic loops, beams)
- `--ease-in-out`: `cubic-bezier(0.42, 0, 0.58, 1)` (Smooth transitions)

---

## 8. Opacity Tokens
Semantic transparency.

| Token | Value | Usage |
| :--- | :--- | :--- |
| `--opacity-0` | `0` | Hidden |
| `--opacity-20` | `0.2` | Ambient, ghost states |
| `--opacity-40` | `0.4` | Muted content, disabled |
| `--opacity-60` | `0.6` | Secondary, hover-start |
| `--opacity-80` | `0.8` | Overlays, semi-transparent |
| `--opacity-100` | `1` | Active, primary |

---

## 9. Blur Tokens
Focused industrial blur.

| Token | Value | Usage |
| :--- | :--- | :--- |
| `--blur-none` | `0px` | Sharp focus |
| `--blur-sm` | `4px` | Subtle depth |
| `--blur-md` | `12px` | Glassmorphism, overlays |
| `--blur-lg` | `24px` | Background abstraction |

---

## 10. Cursor States
Contextual intelligence.

| State | Behavior | Visual |
| :--- | :--- | :--- |
| `Default` | Standard pointer | 6px core, 28px ring |
| `Interactive` | Magnetic pull | Ring expands to 48px |
| `Thinking` | Pulsing animation | Ring oscillates opacity |
| `Disabled` | No response | Ring vanishes |

---

## 11. Z-Index System
Deterministic layer stack.

| Token | Value | Layer |
| :--- | :--- | :--- |
| `--z-ambient` | `-1` | Noise, background patterns |
| `--z-scene` | `1` | Base scene content |
| `--z-visual` | `2` | Floating visuals, diagrams |
| `--z-anchor` | `3` | Primary headings, text |
| `--z-footer` | `10` | Epilogue / Footer |
| `--z-overlay` | `100` | Modals, full-screen overlays |
| `--z-nav` | `200` | Navigation |
| `--z-cursor` | `1000` | The Cursor |

---

## 12. Component States
Uniform behavior for all UI elements.

| State | Opacity | Border | Scale |
| :--- | :--- | :--- | :--- |
| `Default` | `1.0` | `--border-thin` | `1.0` |
| `Hover` | `0.6` | `--border-medium` | `1.0` |
| `Pressed` | `1.0` | `--border-medium` | `0.98` |
| `Focused` | `1.0` | `--color-content` | `1.0` |
| `Disabled` | `0.4` | `--color-divider` | `1.0` |

---

## 13. Interaction Tokens
The "feel" of the interface.

| Token | Value | Usage |
| :--- | :--- | :--- |
| `--interact-distance` | `4px` | Hover translation distance |
| `--interact-delay` | `100ms` | Anticipation delay |
| `--interact-scale` | `0.98` | Press compression |
| `--reveal-delay` | `400ms` | Staggered reveal interval |

---

## 14. Scroll Tokens
Cinematic pacing.

| Token | Value | Usage |
| :--- | :--- | :--- |
| `--scroll-threshold` | `0.5` | IntersectionObserver trigger |
| `--scroll-entry-opacity` | `0` | Initial state of reveal elements |
| `--scroll-entry-translate`| `20px` | Initial vertical offset |
| `--scroll-exit-opacity` | `0.3` | Faded state for previous nodes |

---

## 15. Responsive Tokens
Deterministic scaling.

| Breakpoint | Value | Scaling Factor |
| :--- | :--- | :--- |
| `Desktop` | `> 1200px` | `1.0` |
| `Laptop` | `1024px - 1200px` | `0.9` |
| `Tablet` | `768px - 1023px` | `0.8` |
| `Mobile` | `< 768px` | `0.7` |

---

## 17. Narrative Tokens
The rhythm of the experience. These control the storytelling pace.

| Token | Value | Usage |
| :--- | :--- | :--- |
| `--scene-reading-time` | `8s` | Target duration for a user to absorb a scene |
| `--scene-transition-threshold` | `0.5` | Intersection trigger for scene activation |
| `--narrative-delay-short` | `400ms` | Micro-stagger between related elements |
| `--narrative-delay-medium` | `800ms` | Standard stagger between distinct thoughts |
| `--narrative-delay-long` | `1200ms` | Major stagger for climax/conclusion |
| `--anchor-reveal-delay` | `0ms` | Entry timing for the primary anchor |
| `--support-reveal-delay` | `600ms` | Entry timing for supporting context |
| `--visual-reveal-delay` | `1200ms` | Entry timing for visual evidence |
