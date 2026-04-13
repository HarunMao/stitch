# Design System: Editorial Utility

This document outlines the visual language and structural logic for a mobile-first experience designed for small businesses. We are moving away from the "generic SaaS" look toward a **"Tactile Digital Editorial"** aesthetic. The goal is to make a high-utility tool feel like a premium, custom-tailored physical object.

## 1. Creative North Star: The Digital Curator
The design system is built on the philosophy of **"The Digital Curator."** In a world of cluttered dashboards, this system acts as a sophisticated filter. It prioritizes clarity over density, using expansive white space as a functional tool rather than a luxury. We eschew rigid grids and harsh borders in favor of soft, tonal layering and asymmetric breathing room. It should feel less like a "database" and more like a "well-organized desk."

## 2. Colors & Surface Logic
The palette is a sophisticated interplay of cool neutrals and high-energy blues. 

### The "No-Line" Rule
**Explicit Instruction:** You are prohibited from using 1px solid borders to define sections. Layout boundaries must be defined exclusively through background color shifts.
*   **Action:** Use `surface` as your base, then place `surface-container-low` or `surface-container-high` blocks to differentiate content areas.

### Surface Hierarchy & Nesting
Treat the UI as a series of physical layers, like stacked sheets of fine, heavy-weight paper.
*   **Base Layer:** `background` (#f7f9fc).
*   **The Content Well:** `surface-container-low` (#f2f4f7) for secondary groupings.
*   **The Hero Card:** `surface-container-lowest` (#ffffff) to make primary information "pop" forward without a shadow.
*   **Interactive Elements:** Use `surface-bright` to draw the eye toward actionable but non-primary zones.

### The "Glass & Gradient" Rule
To elevate the "Take App" aesthetic:
*   **Floating Elements:** Navbars or sticky headers must use `surface` with a 80% opacity and a `20px` backdrop-blur.
*   **Vibrant CTAs:** Never use a flat color for primary buttons. Apply a subtle linear gradient from `primary` (#0050cb) to `primary_container` (#0066ff) at a 135-degree angle. This adds "soul" and depth.

## 3. Typography: The Editorial Voice
We use a dual-typeface system to balance authority with approachability.

*   **The Anchor (Display & Headlines):** **Manrope**. Used for all `display` and `headline` tokens. Its geometric yet warm construction provides a professional, "editorial" feel.
    *   *Implementation:* Use `display-md` for hero stats to make them feel like a magazine headline.
*   **The Utility (Body & Labels):** **Inter**. Used for all `title`, `body`, and `label` tokens. It is chosen for its exceptional x-height and readability on small mobile screens.
    *   *Implementation:* Increase `letter-spacing` by 0.01em on `body-md` to ensure the "generous spacing" requested.

## 4. Elevation & Depth
In this system, depth is a result of light and material, not artificial CSS effects.

*   **Tonal Layering:** Avoid shadows for static cards. Instead, nest `surface-container-lowest` (#ffffff) cards inside a `surface-container-low` (#f2f4f7) page body. This creates a natural "lift."
*   **Ambient Shadows:** When an element must float (e.g., a Modal or a FAB), use a "Tinted Ambient Shadow." 
    *   *Value:* `0px 12px 32px rgba(25, 28, 30, 0.06)`. The shadow color is derived from `on-surface`, making it feel like natural light rather than a gray smudge.
*   **The "Ghost Border":** If a border is required for accessibility in input fields, use the `outline-variant` (#c2c6d8) at **20% opacity**. 100% opaque borders are strictly forbidden.

## 5. Components & Primitives

### Buttons: Tactile Touchpoints
*   **Primary:** Gradient (`primary` to `primary-container`), `xl` (1.5rem) roundedness. Minimum height: `56px` for mobile accessibility.
*   **Secondary:** No background. Use `surface-variant` text with a `Ghost Border`.
*   **Tertiary:** `on-surface-variant` text, no background. Used for low-priority actions like "Cancel."

### Cards & Lists: The Vertical Flow
*   **No Dividers:** Forbid the use of `1px` lines between list items. Use `16px` or `24px` of vertical white space to separate items.
*   **The "Pocket" List:** Group list items inside a `surface-container-high` wrapper with an `lg` (1rem) corner radius.

### Input Fields: Clarity First
*   **Surface:** `surface-container-lowest` (#ffffff).
*   **State:** On focus, transition the "Ghost Border" to a 2px `primary` border.
*   **Labeling:** Labels should use `label-md` and always sit outside the input field to maintain persistent context.

### Chips: The Navigation Filter
*   **Visual:** Use `surface-container-highest` with `full` (9999px) roundedness. When active, switch to `primary` with `on-primary` text.

## 6. Do's and Don'ts

### Do:
*   **Embrace Asymmetry:** Align text to the left but allow imagery or accent icons to bleed off the right edge of a card.
*   **Use Generous Padding:** A card should have at least `24px` of internal padding to feel "premium."
*   **Leverage Soft Corners:** Always use the `xl` (1.5rem) or `lg` (1rem) tokens for main containers to mimic the friendly "Take App" feel.

### Don't:
*   **Don't use pure black:** Use `on-surface` (#191c1e) for text to maintain a softer, high-end contrast.
*   **Don't use "Drop Shadows" on buttons:** The gradient provides enough depth; a shadow creates unnecessary visual noise.
*   **Don't crowd the screen:** If three items fit, show two and a half to signal horizontal scroll, maintaining "speed and clarity."