# Design System Strategy: The Radiant Collective

## 1. Overview & Creative North Star
**Creative North Star: "The Luminous Embrace"**

This design system rejects the clinical, rigid grids of traditional corporate volunteering platforms. Instead, it adopts a high-end editorial approach that feels like a premium lifestyle magazine—warm, breathing, and deeply human. We move beyond "standard" UI by utilizing intentional asymmetry, overlapping layered surfaces, and a sophisticated typographic scale. 

The goal is to make the act of volunteering feel like an invitation to a high-end community. We achieve this through "The Luminous Embrace"—a visual strategy where soft pastel gradients and blurred "glass" containers create an atmosphere of safety, optimism, and modern trust.

---

## 2. Color & Surface Theory
The palette is a curated dialogue between the serenity of light blue (`primary`) and the warmth of pastel pink (`secondary`).

### The "No-Line" Rule
**Strict Mandate:** Designers are prohibited from using 1px solid borders to define sections or cards. 
Structure must be achieved through:
- **Tonal Transitions:** Moving from `surface` (#f5faff) to `surface-container-low` (#e9f5ff).
- **Soft Shadows:** Utilizing high-blur, low-opacity shadows tinted with `on-surface`.
- **Negative Space:** Using the `Spacing Scale` (specifically steps 8, 12, and 16) to create "islands" of content.

### Surface Hierarchy & Nesting
Think of the UI as physical layers of fine vellum paper.
1.  **Base Layer:** `surface` (#f5faff) – The global canvas.
2.  **Sectional Layer:** `surface-container-low` (#e9f5ff) – Used for large background blocks to break up the page.
3.  **Content Layer:** `surface-container-lowest` (#ffffff) – Reserved for cards and interactive modules to create a "pop" of clean white against the tinted background.
4.  **Accent Layer:** `secondary-container` (#ffd9e2) – Used sparingly for "soft highlights" behind important testimonials or callouts.

### The "Glass & Gradient" Rule
To elevate the "out-of-the-box" feel, use Glassmorphism for floating navigation bars or modal overlays. Use the `surface` token at 70% opacity with a `24px` backdrop-blur. 
*Pro-tip:* For Hero backgrounds, apply a subtle linear gradient from `primary-container` (#90cdfd) to `surface-container-lowest` (#ffffff) at a 45-degree angle to create a sense of rising light.

---

## 3. Typography
We utilize a pairing of **Plus Jakarta Sans** (Display/Headlines) and **Manrope** (Body/Labels) to balance modern authority with approachable friendliness.

*   **Display (Plus Jakarta Sans):** Use `display-lg` (3.5rem) with a tight letter-spacing (-0.02em). This is your editorial voice. Use it for impactful hero statements.
*   **Headlines (Plus Jakarta Sans):** `headline-lg` (2rem) should be used for section titles, always paired with a `secondary` color accent or an asymmetrical layout.
*   **Body (Manrope):** `body-lg` (1rem) is the workhorse. Ensure a line height of 1.6 to maintain the "airy" editorial feel.
*   **Hierarchy Note:** Always lead with a large Display style, followed by a wide `body-lg` paragraph. Avoid "mid-sized" clutter. Go big or go quiet.

---

## 4. Elevation & Depth
Depth in this system is organic, not mechanical.

*   **The Layering Principle:** To highlight a volunteer opportunity card, place a `surface-container-lowest` (pure white) card on a `surface-container` (#ddf1ff) background. The `0.5rem` difference in tone creates a sophisticated lift.
*   **Ambient Shadows:** For "floating" elements like FABs or active cards, use a shadow: `0px 20px 40px rgba(0, 55, 77, 0.06)`. Note the use of `on-surface` (#00374d) as the shadow base instead of black.
*   **The "Ghost Border" Fallback:** If a container lacks contrast (e.g., white on white), use `outline-variant` (#8bb8d4) at **15% opacity**. It should be felt, not seen.

---

## 5. Components

### Buttons: The Signature Pill
*   **Primary:** `primary` (#1d648f) background with `on-primary` text. Shape: `full` (9999px). 
*   **Secondary:** `secondary-container` (#ffd9e2) background with `on-secondary-container` text. This is our "warmth" button.
*   **Interaction:** On hover, buttons should scale 1.02x and increase shadow diffusion. No abrupt color flips.

### Cards: Editorial Containers
*   **Styling:** Radius: `xl` (3rem). Background: `surface-container-lowest`. 
*   **Constraint:** Absolutely no dividers. Separate card headers from body text using `3` (1rem) spacing from the scale. 
*   **Asymmetry:** In a grid of cards, offset every second card by `5` (1.7rem) on the Y-axis to break the "bootstrap" look.

### Input Fields: Soft Trust
*   **Styling:** `surface-container-highest` (#c5e7ff) background, `none` border, `md` (1.5rem) rounded corners.
*   **Focus State:** Transition background to `surface-container-lowest` and add a `2px` `outline-variant` shadow.

### Signature Component: The "Impact Float"
A custom component for this system: A large image with `lg` (2rem) rounded corners, with a smaller `surface-container-lowest` text box overlapping the bottom-right corner. This creates the "High-End Editorial" layering effect.

---

## 6. Do's and Don'ts

### Do:
*   **Do** use asymmetrical margins (e.g., more padding on the left than the right in hero sections) to create a custom, designed feel.
*   **Do** use the `secondary` pink shades for icons and small "heart-centered" accents to keep the "friendly" promise.
*   **Do** utilize large amounts of white space. If you think there's enough space, add `10` (3.5rem) more.

### Don't:
*   **Don't** use 100% black for anything. Use `on-surface` (#00374d) for maximum legibility without the harshness.
*   **Don't** use sharp corners. The minimum radius is `sm` (0.5rem) for the smallest UI elements; everything else should be `DEFAULT` (1rem) or higher.
*   **Don't** use "Card Dividers." If the content needs to be separated, use a `surface-container-low` horizontal band or simply more vertical space.