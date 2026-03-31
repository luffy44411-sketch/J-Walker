# Design System Specification: Architectural Precision & Tonal Depth

## 1. Overview & Creative North Star
**The Creative North Star: "The Monolith"**
This design system is built on the philosophy of "The Monolith"—the intersection of raw, industrial strength and high-end architectural refinement. It moves away from the "web-template" aesthetic by treating the digital screen as a physical construction site. We prioritize structural integrity through heavy typography and intentional voids (negative space). 

By utilizing **intentional asymmetry**, we mimic the perspective of a modern architectural blueprint. Elements should feel "anchored" rather than "floating," using a rigid 12-column grid that is occasionally broken by overlapping high-contrast imagery to create a sense of depth and three-dimensional space.

---

## 2. Colors & Surface Logic
The palette is rooted in the "Deep Construction Red" (`primary_container: #991118`), contrasted against a sterile, surgical white and the raw tones of concrete.

### The "No-Line" Rule
To maintain a premium, architectural feel, **1px solid borders for sectioning are strictly prohibited.** Separation of concerns must be achieved through:
- **Background Shifts:** Moving from `surface` (#f9f9f9) to `surface_container_low` (#f3f3f3) to define a new content area.
- **Tonal Transitions:** Using the subtle difference between `surface_container` (#eeeeee) and `surface_bright` (#f9f9f9) to create natural boundaries.

### Surface Hierarchy & Nesting
Treat the UI as a series of stacked materials. 
*   **Base Layer:** `surface` (#f9f9f9)
*   **In-set Details:** `surface_container_lowest` (#ffffff) for high-focus content cards.
*   **Structural Blocks:** `surface_container_high` (#e8e8e8) for utility sidebars or secondary navigation.

### The "Glass & Gradient" Rule
For floating navigational elements or overlays, use **Glassmorphism**. Apply a background blur (12px - 20px) to `surface_container_lowest` at 80% opacity. This prevents the UI from feeling "pasted on" and instead makes it feel like a glass overlay on a physical blueprint. Use a subtle linear gradient on CTA buttons, transitioning from `primary` (#72000a) to `primary_container` (#991118) at a 45-degree angle to provide a "metallic" luster.

---

## 3. Typography
The typography is the "steel frame" of this system. We use **Epilogue** for its geometric, heavy-duty presence and **Manrope** for its technical, modern clarity.

*   **Display (Epilogue):** Set with tight letter-spacing (-0.02em). This is for high-impact architectural statements.
*   **Headline (Epilogue):** Use `headline-lg` (2rem) for section titles. These should be paired with a `primary` (#72000a) accent line or "ghost" numbering.
*   **Body (Manrope):** All body text (`body-lg`, `body-md`) must have an increased line-height (1.6) to ensure the "Industrial Luxury" feel.
*   **Labels (Manrope):** Use uppercase with wide tracking (+0.1em) for technical specs, mimicking the labels on a construction drawing.

---

## 4. Elevation & Depth
In this system, depth is a result of material weight, not artificial shadows.

*   **The Layering Principle:** Rather than shadows, stack tiers. A `surface_container_highest` (#e2e2e2) element placed on a `surface` (#f9f9f9) background creates a "carved out" look.
*   **Ambient Shadows:** For premium floating cards (e.g., project showcases), use a shadow color derived from `on_surface` (#1a1c1c) at 4% opacity with a 40px blur and 20px Y-offset. It should feel like a soft glow, not a hard drop.
*   **The "Ghost Border" Fallback:** If accessibility requires a container edge, use `outline_variant` (#e2bebb) at 15% opacity. It must be almost invisible, acting as a "hint" of a boundary.
*   **Zero Roundedness:** All corners are `0px`. Rounding is forbidden. Precision in brickwork and architecture is defined by sharp 90-degree angles.

---

## 5. Components

### Premium Buttons
*   **Primary:** Solid `primary_container` (#991118) with `on_primary` (#ffffff) text. **Interaction:** Magnetic hover effect—the button follows the cursor within a 20px radius, and the text shifts slightly to create a high-end, bespoke feel.
*   **Tertiary:** No background. Underlined with a 2px `primary` line that expands from center on hover.

### Inputs & Fields
*   **Text Inputs:** No bounding box. Use a bottom-border only (`outline_variant` #e2bebb). On focus, the border transitions to `primary` (#72000a) and the label (using `label-sm`) slides vertically 8px.

### Cards & Projects
*   **Project Cards:** Use `surface_container_lowest`. **Prohibit divider lines.** Separate the header from the description using `Spacing Scale 6` (2rem). Use high-contrast imagery with a subtle parallax effect where the image moves 5% slower than the scroll.

### Chips & Tags
*   **Status Chips:** Rectangular, using `surface_container_highest` with `on_surface_variant` (#5a413e) text. No icons; typography alone carries the weight.

### The "Structural" List
*   **List Items:** Forbid horizontal lines. Use a `3.5rem` (`spacing 10`) vertical gap. Use a `primary` vertical "needle" (2px wide) that appears only on the active or hovered item.

---

## 6. Do's and Don'ts

### Do
*   **Do** use extreme white space. If a section feels finished, add one more level of padding from the Spacing Scale.
*   **Do** use "Deep Construction Red" (#991118) sparingly. It is a signature, not a filler. It should highlight the most critical actions only.
*   **Do** align all text to a strict baseline grid to reinforce the "precision-focused" brand pillar.

### Don'ts
*   **Don't** use any border-radius. Every element must have sharp, architectural corners.
*   **Don't** use generic icons. If an icon is needed, use ultra-thin (1pt) stroke weights that match the `outline` token.
*   **Don't** use "Grey" for text. Use `on_surface_variant` (#5a413e) for secondary text to maintain the warmth of the brickwork palette.
*   **Don't** use standard transitions. Use `cubic-bezier(0.16, 1, 0.3, 1)` for all animations to create a "weighted," expensive movement.