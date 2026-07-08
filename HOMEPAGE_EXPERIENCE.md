# Homepage Experience

## Design System Philosophy

### General Philosophy
The experience is a psychological descent. It is designed to move the visitor from identifying as a bottleneck to recognizing Univens as the systemic solution.

### Typography Philosophy (Information Hierarchy)
Typography does not dominate the canvas; it serves as subtitles to an experience. In a scroll-driven staged narrative, the visitor is not reading—they are **absorbing**.

**The Absorption Model**:
- **Attention Window**: Each scene has a finite window of 6–8 seconds before the transition begins.
- **Emotion via Motion**: Motion carries the emotional weight; typography provides the cognitive guide.
- **Subtlety as Authority**: Nothing feels oversized or loud. The authority comes from the precision of the timing and the restraint of the scale.

**Spatial Rule**:
- **Typography Allocation**: Maximum 30% of the canvas.
- **Experience Allocation**: 70% of the canvas is reserved for Motion, Interaction, Visual Explanation, and Whitespace.
- *Note: This is critical to ensure the experience remains cinematic and not text-heavy.*

**Desired Cognitive State**:
- **Passive Absorption**: The visitor absorbs the message effortlessly without "working" to read.
- **Guided Focus**: Typography directs the eye to the most critical point of the experience.
- **Cinematic Flow**: Text emerges and recedes in harmony with the motion, never interrupting the flow.

**Scene Rhythm**:
Every viewport must follow a specific cognitive tempo:
**Observe** $\rightarrow$ **Understand** $\rightarrow$ **Continue**.
- *Constraint*: Avoid the "Read $\rightarrow$ Read $\rightarrow$ Read" pattern typical of landing pages.
- *Objective*: Ensure the visitor is always moving through an experience, not a document.

**Anti-Patterns**:
- **Loud Typography**: Oversized headlines that compete with the motion for attention.
- **Reading-Heavy Layouts**: Paragraphs that require active reading and break the absorption rhythm.
- **Static Hierarchy**: Typography that feels like a document rather than a timed reveal.

---

## Introduction

### Purpose of Homepage
To serve as a psychological descent that transforms a visitor's immediate intent into deep trust in Univens as a strategic execution partner. It is designed to move the visitor from identifying as a bottleneck to recognizing Univens as the systemic solution.

### Homepage Objective
The primary objective is to create sufficient confidence and trust that a qualified, high-stakes operator willingly chooses to initiate a conversation by sharing their specific business objective.

### Homepage Narrative
A linear conversation organized into seven acts, mirroring the visitor's internal cognitive shift: from the pain of being the single point of failure to the realization that a systemic Execution Partner model is the only way to scale without increasing personal bandwidth.

### Homepage Progression
The experience is structured as a narrative descent:
- **ACT I: Arrival** $\rightarrow$ Establishing aesthetic authority and alignment.
- **ACT II: Recognition** $\rightarrow$ Immediate confirmation of relevance and intent.
- **ACT III: Capability** $\rightarrow$ Mapping a high-end solution to the visitor's needs.
- **ACT IV: Perspective** $\rightarrow$ Shifting the mindset from "help" to "systemic accountability."
- **ACT V: Evidence** $\rightarrow$ Empirical proof of outcome over promise.
- **ACT VI: People** $\rightarrow$ Humanizing the engine and establishing founder alignment.
- **ACT VII: Partnership** $\rightarrow$ Transitioning from observation to a high-intent conversation.

---

## ACT I: Arrival
## M01 Greeting

### Business Objective
Establish immediate aesthetic authority. Signal that Univens operates at a level of precision and restraint that matches the expectations of a high-stakes operator.

### Visitor Objective
Instantly recognize a departure from the "agency" norm. Feel a sense of professional alignment.

### Primary Message
Precision. Accountability. Arrival.

### Desired Visitor Thought
"Finally, something that doesn't try too hard to sell me."

### Desired Emotion
Quiet confidence; the feeling of entering a high-end architectural space.

### UI Specification
- **Canvas**: Full-screen immersive viewport (100vh x 100vw).
- **Navigation**: Fixed, architectural header.
    - **Left**: Brand identifier "UNIVENS" (Geist Semibold, 15px, -0.01em tracking).
    - **Right**: The navigation links are present but visually recessed. Fragment Mono (11px, 0.05em tracking, `--color-support` with 0.5 opacity). 
    - **Constraint**: Links are stripped of all "brochure" fluff. No "Services" or "Portfolio". Only the narrative markers: Capabilities, Method, Work, Journal, About.
    - **Action**: "Start" CTA (Geist Medium, 13px, underlined, `--color-content`).
- **Spacing**: Absolute Void. The brand block is not just centered; it is isolated. 
- **Typography**:
    - **Brand**: Geist, Semibold, Uppercase, Center-aligned. Kerning is tightened to feel like a solid object.
    - **Descriptor**: Fragment Mono, Regular, Uppercase, Center-aligned. Tracking expanded to 0.2em. It must look like a technical specification label on an industrial machine.
- **Alignment**: Mathematical center-center.
- **Hero Placement**: The Brand and Descriptor form a single vertical unit. Gap between them is exactly `var(--space-sm)` to maintain visual tension.
- **Visual Hierarchy**: 
    1. Brand (Immediate focal point)
    2. Descriptor (Secondary clarification)
    3. "Start" CTA (The only actionable exit)
    4. Navigation (Peripheral context)
- **Lighting**: High-contrast, low-saturation. No gradients.
- **Background**: Solid `--color-surface` (#FBFBFA) with a subtle, high-frequency noise overlay (0.04 opacity) to eliminate "digital flatness" and provide a tactile, paper-like quality.
- **Mouse Behavior**: Intelligence cursor. Core dot (6px) and Ring (28px) with high-damping lag. Blend mode: difference.
- **Micro Interactions**: Navigation links transition to 1.0 opacity on hover. No color change; only intensity.
- **Animations**:
    - **Entrance**: Mechanical reveal. 
        1. Background noise settles.
        2. Brand emerges from 0 opacity with a 10px vertical slide-up.
        3. Descriptor emerges 600ms later with a 10px vertical slide-up.
    - **Easing**: `cubic-bezier(0.16, 1, 0.3, 1)` (The "Standard" premium ease).
- **Whitespace**: Extreme. The void is the primary design element.
- **Safe Area**: `12vw` horizontal padding; `15vh` vertical safe area.
- **CTA Placement**: Restricted to the top-right "Start" link.

### Interaction
Passive arrival. The user is invited to observe the authority of the brand before moving forward.

### Motion
Deterministic and inevitable. No bounce, no playfulness. Only precision.

### Copy
**Brand**: UNIVENS
**Descriptor**: Accountable Execution Partner

### Transition to M02
Mechanical descent. As the user scrolls, the Brand and Descriptor do not simply fade; they scale down slightly and drift upwards, creating a sense of depth as the first act of the narrative (M02) slides up from the bottom to replace them.

---

## ACT II: Recognition
## M02 Hero

### Business Objective
Immediate confirmation of relevance. Transform the visitor's curiosity into a definitive "Yes, this is the right place" by explicitly mapping to their commercial intent.

### Visitor Objective
Confirm that Univens provides the specific, high-end capabilities they are seeking (Website Development and Digital Marketing) without having to hunt for a services page.

### Primary Message
High-end execution for high-stakes scale.

### Desired Thought
"They operate at my level. They provide exactly what I need, but they speak the language of outcomes, not deliverables."

### Desired Emotion
Relief; the cognitive ease of immediate alignment.

### UI Specification
- **Canvas**: Full-screen immersive viewport (100vh x 100vw).
- **Composition**: Asymmetric Editorial.
- **Grid Alignment**:
    - **Narrative Anchor (Anchor)**: Positioned at `col-start-2 row-start-3 col-span-6`. Left-aligned.
    - **Supporting Statement (Secondary)**: Positioned at `col-start-2 row-start-10 col-span-5`. Left-aligned.
- **Typography**:
    - **Narrative Anchor**: Geist, Display LG, Semibold. Large scale, tight line-height (0.95), -0.05em tracking. Text-wrap: balance.
    - **Supporting Statement**: Inter Tight, Statement, Regular. Reading width (max 65ch). Line-height 1.4.
- **Visual Hierarchy**: Narrative Anchor (Level 1) $\rightarrow$ Supporting Statement (Level 2) $\rightarrow$ Void (Level 3).
- **Lighting**: High-contrast. Pure black content on `--color-surface`.
- **Background**: Solid `--color-surface` with the same high-frequency noise overlay (0.04 opacity) for tactile consistency.
- **Mouse Behavior**: Intelligence cursor. Core dot (6px) and Ring (28px). Blend mode: difference.
- **Micro Interactions**: Subtle parallax on the headline as the user scrolls, moving slightly slower than the background to create a sense of layering.
- **Animations**:
    - **Entrance**: Sequential reveal.
        1. Narrative Anchor fades in and slides up 30px.
        2. Supporting statement fades in and slides up 30px with 600ms delay.
    - **Easing**: `cubic-bezier(0.16, 1, 0.3, 1)`.
- **Whitespace**: High Void. The right half of the screen is left entirely empty, signaling confidence and avoiding the "agency brochure" clutter.
- **Safe Area**: `12vw` horizontal padding; `15vh` vertical safe area.
- **CTA Placement**: None. The focus is purely on recognition.

### Interaction
Linear descent. The user consumes the message and continues the descent into the narrative.

### Motion
Cinematic and weighted. The elements don't just appear; they settle into place with a sense of gravitational permanence.

### Copy
**Narrative Anchor**: High-end execution for growing businesses.
**Supporting Statement**: We deliver the digital infrastructure and marketing precision required for high-stakes scale. Focused on Website Development and Digital Marketing.

### Transition to M03
Vertical slide. As the visitor scrolls, the M02 content drifts upwards and fades, while M03 (Confidence) slides up from the bottom, creating a seamless transition from "what we do" to "why you need us."

---

## ACT III: Capability
## M03 Capabilities

### Business Objective
Demonstrate the depth and precision of the execution engine. Move the visitor from "They do what I need" to "They have the technical and strategic depth to do it at my level."

### Visitor Objective
Understand the specific capabilities Univens provides and, more importantly, how those capabilities are geared toward business outcomes rather than just "deliverables."

### Primary Message
Technical precision meets strategic depth.

### Desired Thought
"This isn't a menu of services; it's a toolkit for growth. They understand that a website is an asset, not a project."

### Desired Emotion
Assurance. The feeling of being in the hands of specialists.

### UI Specification
- **Canvas**: Full-screen immersive viewport (100vh x 100vw).
- **Composition**: Distributed Editorial / Technical Specification.
- **Grid Alignment**:
    - **Narrative Anchor (Anchor)**: `col-start-2 row-start-2 col-span-5`. Left-aligned.
    - **Capability Map (Secondary)**: A structured, asymmetric layout starting at `col-start-8 row-start-2 col-span-4`. 
    - **Mapping Logic**: Capabilities are not listed as a list, but as a "System Map" where the primary services are the pillars and growth consulting is the connecting tissue.
- **Typography**:
    - **Narrative Anchor**: Geist, Display MD, Semibold. Tight line-height, -0.03em tracking.
    - **Capability Labels**: Fragment Mono, Regular, Uppercase. 11px, 0.1em tracking. `--color-support`.
    - **Capability Descriptions**: Inter Tight, Body, Regular. 15px, line-height 1.7.
- **Visual Hierarchy**:
    1. Narrative Anchor (The strategic framing)
    2. Capability Labels (Technical markers)
    3. Descriptions (The outcome-driven value)
- **Lighting**: Stark, industrial. High contrast.
- **Background**: Solid `--color-surface` with high-frequency noise overlay (0.04 opacity).
- **Mouse Behavior**: Intelligence cursor. Core dot (6px) and Ring (28px). Blend mode: difference.
- **Micro Interactions**: 
    - **Hover State**: When hovering over a capability block, the label transitions from `--color-support` to `--color-content`, and a subtle vertical divider line (1px, `--color-divider`) illuminates to the left of the block.
- **Animations**:
    - **Entrance**: Staggered reveal.
        1. Narrative Anchor emerges (slide-up 30px, fade-in).
        2. Capability blocks emerge one-by-one from top to bottom with a 200ms stagger.
    - **Easing**: `cubic-bezier(0.16, 1, 0.3, 1)`.
- **Whitespace**: Strategic Void. The gap between the headline and the capability map is wide, creating a clear distinction between the "Vision" and the "Mechanism."
- **Safe Area**: `12vw` horizontal padding; `15vh` vertical safe area.
- **CTA Placement**: None. The purpose is purely informative and confidence-building.

### Interaction
Exploratory. The user scans the "Map" of capabilities, recognizing the intersection of technology and marketing.

### Motion
Precise and mechanical. The entrance feels like a technical schematic being drawn on the screen.

### Copy
**Narrative Anchor**: Infrastructure for high-stakes scale.

**Capability 01**: 
- **Label**: DIGITAL INFRASTRUCTURE
- **Description**: High-performance website development engineered for conversion and speed. Not a template, but a custom-built asset designed to scale with your operation.

**Capability 02**: 
- **Label**: PRECISION ACQUISITION
- **Description**: Digital marketing and SEO focused on high-intent lead generation. We optimize for the quality of the conversation, not the quantity of the click.

**Capability 03**: 
- **Label**: GROWTH SYSTEM
- **Description**: Strategic consulting that aligns your digital assets with your business objectives. We ensure your execution serves your actual goal.

### Transition to M04
Cognitive shift. As the user scrolls, the "Map" of capabilities doesn't disappear; it compresses and shifts to the periphery, making room for the "Perspective" shift in M04, moving from "What" we do to "How" we think.

---

## ACT IV: Perspective
## M04 Perspective

## ACT V: Evidence
## M05 Evidence

## ACT VI: People
## M06 Team
## M09 Founder Note

## ACT VII: Partnership
## M07 Process
## M08 Industries
## M10 Conversation
