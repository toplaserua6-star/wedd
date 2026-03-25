# Design System Document: High-End Editorial Wedding Experience

## 1. Overview & Creative North Star

**Creative North Star: "The Digital Keepsake"**
This design system moves away from the rigid, modular nature of standard web templates and moves toward the fluid, tactile elegance of fine stationery. It treats the screen as a canvas of premium paper rather than a grid of containers. We achieve a "high-end editorial" feel by embracing **intentional asymmetry**, **overwhelming white space**, and **tonal depth**. 

The goal is to evoke the feeling of opening a heavy, cream-colored envelope. We break the "template" look by overlapping botanical elements with typography and using a sophisticated scale of serifs to guide the user through a romantic narrative.

---

## 2. Color Philosophy & Surface Layering

The palette is rooted in organic, earthy sophistication—creams (`surface`), muted golds (`primary`), and dusty roses (`secondary`).

### The "No-Line" Rule
To maintain the illusion of fine stationery, **1px solid borders are strictly prohibited for sectioning.** Boundaries must be defined solely through background color shifts or subtle tonal transitions. 
- A section transition should be handled by moving from `surface` (#fbf9f4) to `surface-container-low` (#f5f3ee).
- Use `surface-bright` for hero areas to create a sense of ethereal light.

### Surface Hierarchy & Nesting
Treat the UI as a series of physical layers—like stacked sheets of vellum or handmade paper.
- **Base Layer:** `surface` (#fbf9f4).
- **Secondary Narrative Layer:** `surface-container-low` (#f5f3ee) for large content blocks.
- **Interactive Floating Elements:** `surface-container-lowest` (#ffffff) to create a "lifted" effect for cards or RSVP modals.

### The "Glass & Gradient" Rule
For floating navigation or mobile menus, use **Glassmorphism**. Apply a semi-transparent `surface` color with a `backdrop-filter: blur(12px)`. To provide visual "soul," use subtle gradients for primary CTAs, transitioning from `primary` (#735c00) to `primary_container` (#d4af37). This mimics the way light hits metallic gold foil.

---

## 3. Typography: The Editorial Voice

The typography system is a dialogue between classical tradition and modern clarity, optimized for the Ukrainian language (Cyrillic).

- **The Serif (Headline/Display):** `notoSerif`. This is our "Signature" voice. Use `display-lg` (3.5rem) for the names of the couple and `headline-md` for section titles (e.g., "Наша Історія"). In Ukrainian, pay special attention to the letterforms of "Д", "Л", and "Щ"—ensure the tracking is slightly loose (+2-5%) for display sizes to feel premium.
- **The Sans-Serif (Body/Labels):** `plusJakartaSans`. This provides a clean, functional contrast. It ensures that technical details (dates, locations, RSVP forms) remain highly legible.
- **Hierarchy as Identity:** Use a high contrast between `display-lg` and `body-md`. Large, sweeping serifs should overlap botanical SVGs, while sans-serif body text remains grounded in generous margins.

---

## 4. Elevation & Depth (Tonal Layering)

Traditional drop shadows are too "software-heavy" for a wedding. Instead, we use **Tonal Layering**.

- **The Layering Principle:** Place a `surface-container-lowest` (#ffffff) card on a `surface-container` (#f0eee9) background to create a soft, natural lift.
- **Ambient Shadows:** If a floating effect is required (e.g., a "Save the Date" pop-over), shadows must be extra-diffused. 
  - *Value:* `0px 20px 40px rgba(27, 28, 25, 0.06)` (using a tinted version of `on-surface`).
- **The "Ghost Border" Fallback:** If a border is required for input accessibility, use `outline-variant` (#d0c5af) at 20% opacity. Never use 100% opaque borders.
- **Glassmorphism:** Use semi-transparent layers for elements that sit above floral graphics, allowing the "botanical" textures to bleed through.

---

## 5. Components

### Buttons
- **Primary:** Background `primary` (#735c00), text `on-primary` (#ffffff). Use `md` (0.375rem) roundedness. 
- **Secondary:** Background `surface-container-lowest` (#ffffff) with a "Ghost Border."
- **Interaction:** On hover, shift background to `primary_container` (#d4af37) for a "gold leaf shimmer" effect.

### Input Fields (RSVP Forms)
- **Styling:** Minimalist. No heavy boxes. Use a bottom-border only in `outline` (#7f7663) or a very soft `surface-container-high` (#eae8e3) background fill.
- **Labels:** Always use `label-md` in `on-surface-variant` (#4d4635).

### Cards & Lists
- **Rule:** Forbid divider lines.
- **Separation:** Use `spacing-8` (2.75rem) to separate list items (e.g., the Wedding Schedule items). Use a subtle background shift to `surface-container-low` for every second item if a visual distinction is needed.

### Botanical Accents (Custom Component)
- **Implementation:** Delicate SVG floral line-work in `tertiary` (#526253) or `secondary` (#7c5357) at 30% opacity. Position these asymmetrically, breaking the container bounds to "creep" into the margins.

---

## 6. Do’s and Don’ts

### Do:
- **Use "White Space" as a Luxury:** High-end design breathes. If in doubt, increase the spacing (use `spacing-16` or `spacing-20`).
- **Embrace Asymmetry:** Place an image on the left and typography slightly offset to the right. It feels more "bespoke" and less like a template.
- **Ukrainian Localization:** Use proper Ukrainian typography rules (e.g., use "« »" for quotes, not " “ ” "). Ensure serif fonts support Cyrillic characters properly without defaulting to system fonts.

### Don’t:
- **No Harsh Contrast:** Avoid pure black text on pure white. Use `on-surface` (#1b1c19) on `surface` (#fbf9f4).
- **No Standard Grids:** Do not align everything to a rigid 12-column grid. Let elements overlap and float.
- **No Generic Icons:** Avoid heavy, filled icons. Use thin-stroke botanical line icons or nothing at all—let the typography do the work.