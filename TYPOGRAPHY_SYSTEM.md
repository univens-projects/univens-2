# TYPOGRAPHY SYSTEM
**Version**: 1.1
**Status**: Frozen
**Objective**: Consistency, clarity, and premium perception. This document is the single source of truth for every text element across the Univens website.

---

## 0. The Core Principle
The animation is the hero. Typography is the narrator. UI is the stage.
- **The Visitor** is the protagonist.
- **Univens** is the guide.

Every layout and timing decision must be filtered through this hierarchy. Typography never competes with the animation; it guides the understanding of it.

---

## 1. Typography Philosophy
Typography does not dominate the canvas; it serves as subtitles to an experience. In a scroll-driven staged narrative, the visitor is not reading—they are **absorbing**.

**The Absorption Model**:
- **Attention Window**: Each scene has a finite window of 6–8 seconds before the transition begins.
- **Emotion via Motion**: Motion carries the emotional weight; typography provides the cognitive guide.
- **Subtlety as Authority**: Nothing feels oversized or loud. The authority comes from the precision of the timing and the restraint of the scale.

**Spatial Rule**:
- **Typography Allocation**: Maximum 30% of the canvas.
- **Experience Allocation**: 70% of the canvas is reserved for Motion, Interaction, Visual Explanation, and Whitespace.
- *Note: This is critical to ensure the experience remains cinematic and not text-heavy.*

**Copy Timing (Typography as Choreography)**:
Typography is not static; it is revealed in a timed sequence to guide the eye and match the absorption rhythm:
Visual $\rightarrow$ (1.0s) $\rightarrow$ Label $\rightarrow$ (0.5s) $\rightarrow$ Headline $\rightarrow$ (0.8s) $\rightarrow$ Support $\rightarrow$ (1.0s) $\rightarrow$ Micro-interaction.

**Vertical Rhythm**:
Since every viewport is fixed, avoid the tendency to vertically center all elements. Instead, follow this structural flow:
- **15% Safe Top**: Empty breathing room.
- **Headline Block**: Primary cognitive anchor.
- **Visual**: The core experiential element.
- **Supporting Copy**: Contextual resolution.
- **15% Safe Bottom**: Empty breathing room.
- *Reason*: This creates essential space for transitions and prevents the UI from feeling "trapped" in the center.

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

## 2. Font Families
The system is strictly limited to two font families.

- **Primary**: `Manrope`
  - *Role*: The voice of Univens. Used for all narrative, editorial, and primary interface elements.
  - *Reason*: Neutral, modern, excellent readability, and premium without being fashionable.
- **Secondary**: `IBM Plex Mono`
  - *Role*: The voice of the system. Used for technical data, markers, and utility information.
  - *Reason*: Creates a subtle "systems" feeling.

---

## 3. Font Usage Matrix
| Element | Font Family |
| :--- | :--- |
| Hero | Manrope |
| Narrative Anchors | Manrope |
| Body | Manrope |
| CTA | Manrope |
| Captions | IBM Plex Mono |
| Labels | IBM Plex Mono |
| Metrics | IBM Plex Mono |
| Statistics | IBM Plex Mono |

---

## 4. Type Scale
Designed for staged scenes, not marketing posters. The scale is restrained to ensure the typography feels like subtitles to the experience.

| Element | Desktop | Tablet | Mobile |
| :--- | :--- | :--- | :--- |
| **Hero** | 52px | 44px | 34px |
| **Section Narrative Anchor** | 36px | 32px | 28px |
| **Supporting** | 20px | 18px | 16px |
| **Body** | 16px | 16px | 15px |
| **Label** | 12px | 12px | 11px |

*Constraint: No other sizes permitted. Avoid oversized 72–96px type.*

---

## 5. Font Weights (Frozen)
Weights are restricted to ensure a disciplined visual rhythm.

- **300**: Light thoughts
- **400**: Body
- **500**: Buttons
- **600**: Subheadings
- **700**: Narrative Anchors
- *Note: Weights 800 and 900 are forbidden as they feel too loud.*

---

## 6. Reading Width
To ensure optimal legibility and cognitive ease.

- **Maximum Width**: 65 characters.
- **Hero Constraints**: 
  - 10–12 words per line.
  - Maximum 4 lines total.
- **Core Principle**: Whitespace is typography.

---

## 7. Information Hierarchy
Strict structural limits per screen to prevent cognitive overload and ensure passive absorption.

**Layout Rule**:
Every viewport follows a simple, linear cognitive path:
Anchor $\rightarrow$ Visual $\rightarrow$ Supporting.

**Cognitive Flow (Eye Movement)**:
Visuals attract; text explains. The sequence of absorption must be:
Visual $\rightarrow$ Narrative Anchor $\rightarrow$ Support $\rightarrow$ Next visual cue.

**Forbidden Patterns (Landing Page Tropes)**:
The following sequence is strictly prohibited:
Narrative Anchor $\rightarrow$ Visual (or Narrative Anchor $\rightarrow$ Paragraph $\rightarrow$ Paragraph $\rightarrow$ Paragraph $\rightarrow$ Cards $\rightarrow$ Buttons).

**Standard Screen Structure**:
- **Narrative Anchor**: 4–8 words.
- **Supporting Paragraph**: 18–30 words.
- **Optional Label**: 1 word.
- **CTA**: Only if strictly needed.
- **Constraint**: Absolutely nothing else.

**Extension Rule**: If more information is required, use **cards**. Do not add additional paragraphs or text elements.

**Maximum Character Budget**:
To force absolute clarity and ensure passive absorption, strict character limits are enforced:
- **Headline**: Maximum 42 characters.
- **Support**: Maximum 160 characters.
- **Label**: Maximum 12 characters.

---

## 8. Line Heights
- **Narrative Anchors**: 105%
- **Body**: 145%
- **Captions**: 150%

---

## 9. Letter Spacing
- **Narrative Anchors**: -1% or -2%
- **Body**: Normal

---

## 10. CTA Typography
- **Scale**: 16px
- **Weight**: 600
- **Casing**: Sentence case (e.g., "Start a conversation").
- **Constraint**: Never use all-caps.

---

## 11. Number Styling
All numerical data must use the system font to signal precision.

- **Font**: `IBM Plex Mono`
- **Examples**: 42+, 13, 7 Years, 150+
- **Constraint**: Never use Manrope for numbers.

---

## 12. Section Labels
Functional anchors that mark the progression of the narrative.

- **Scale**: 12px
- **Font**: `IBM Plex Mono`
- **Case**: Uppercase (e.g., CAPABILITIES, PROCESS, WORK, TEAM)

---

## 13. Anti-Patterns
Avoid the following to maintain premium perception:

- **No Bold Sentences**: Never bold an entire sentence. Bold only one single word per instance.
- **Highlight Frequency**: Maximum one highlighted word every two paragraphs.
- **No Walls of Text**: Maximum 3 lines per paragraph, followed by whitespace.
- **No Hype**: Avoid generic marketing language, "SaaS" energy, or corporate stiffness.
- **No Futuristic Clichés**: Avoid excessive mono-spacing or "glow" effects.
